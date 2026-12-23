---
id: native-service-in-lxc
title: A Native Service in an Unprivileged LXC
sidebar_label: Native Service
sidebar_position: 1
description: The repeatable path for every service container — an unprivileged LXC, a dedicated system user, code separated from data, a hardened systemd unit, and a restore test that compares checksums. Uptime Kuma is the worked example.
---

# A Native Service in an Unprivileged LXC

The goal is one **repeatable path** for every service in the lab: one container per service, the
service installed directly on Debian (no Docker inside), and nothing running as root. The worked
example is [Uptime Kuma](https://github.com/louislam/uptime-kuma), a Node.js application that keeps
its data in SQLite.

Why native instead of Docker inside the container: the LXC already provides the isolation, the
snapshot and the backup. A second container layer would add moving parts without adding much.

## 1. Create the container

```bash
# on the Proxmox host
pct create <id> local:vztmpl/<debian-13-template>.tar.zst --hostname uptime-kuma \
  --cores 1 --memory 512 --swap 256 \
  --rootfs local-lvm:6 --unprivileged 1 --features nesting=1 \
  --net0 name=eth0,bridge=vmbr0,ip=<app-ip>/24,gw=<gateway> \
  --nameserver <dns-ip> --timezone host --onboot 1
```

- **`--unprivileged 1`**: root inside the container maps to a powerless user on the host.
- **`--memory`** is a **ceiling, not a reservation**. Unused memory stays with the host.
- **`--features nesting=1`**: systemd on Debian 13 needs it to sandbox its own services.
- **`--nameserver`**: without it, the container inherits the host's resolver. If the host runs
  Tailscale with MagicDNS, that resolver (`100.100.100.100`) is unreachable from a container that is
  not on the tailnet: pinging IPs works, resolving names does not.
- **`--timezone host`**: templates default to UTC, which makes logs and alerts confusing.

`npm` needs more memory to install than the service needs to run. Raise the ceiling for the install
(`pct set <id> --memory 1024`) and lower it afterwards.

## 2. A dedicated user, with code and data apart

```bash
# inside the container
apt install -y nodejs npm git ca-certificates curl iputils-ping
useradd --system --home-dir /opt/uptime-kuma --shell /usr/sbin/nologin kuma
install -d -o kuma -g kuma /opt/uptime-kuma /var/lib/uptime-kuma

TAG=<release-tag>
runuser -u kuma -- git clone --branch "$TAG" --depth 1 \
  https://github.com/louislam/uptime-kuma.git /opt/uptime-kuma
cd /opt/uptime-kuma
runuser -u kuma -- env npm_config_cache=/tmp/kuma-npm \
  bash -c 'npm ci --omit dev --no-audit && npm run download-dist'
```

- The install runs as the service user, because npm packages can execute scripts while installing.
- `/opt` holds the **code**, which can be replaced. `/var/lib` holds the **data**, which cannot. An
  upgrade only ever touches the first.
- Check the release's `engines` field against the Node.js version Debian ships before picking a tag.

## 3. The systemd unit

```ini
# /etc/systemd/system/uptime-kuma.service
[Unit]
Description=Uptime Kuma
After=network-online.target
Wants=network-online.target

[Service]
User=kuma
Group=kuma
WorkingDirectory=/opt/uptime-kuma
Environment=DATA_DIR=/var/lib/uptime-kuma/
Environment=UPTIME_KUMA_PORT=3001
ExecStart=/usr/bin/node server/server.js
Restart=on-failure
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now uptime-kuma
```

## Gotcha: `NoNewPrivileges` breaks `ping`

The application's ping monitor calls the system's `ping`, which has two ways to send packets:

1. an unprivileged ICMP socket, allowed only for the groups in `net.ipv4.ping_group_range`;
2. a raw socket, through the `cap_net_raw` file capability on the binary.

`NoNewPrivileges` disables the second. In this container the first was closed as well, so every ping
failed with `socket: Operation not permitted`. The range read `65534 65534`, which looks like a
real group but is how the kernel displays host IDs that don't exist inside the container: nobody was
allowed.

The narrow fix is to allow the service's own group:

```bash
GID=$(getent group kuma | cut -d: -f3)
echo "net.ipv4.ping_group_range = $GID $GID" > /etc/sysctl.d/60-kuma-ping.conf
sysctl -p /etc/sysctl.d/60-kuma-ping.conf
```

The setting belongs to the container's network namespace, so the host is not affected. Dropping
`NoNewPrivileges`, or granting `CAP_NET_RAW` to the whole service, would also work, but both give
away more than the problem needs.

**Test under the same restrictions as the service.** Running `ping` as the service user from a shell
does not apply `NoNewPrivileges`, so it can pass while the service fails:

```bash
systemd-run --wait --collect --unit=ping-test -p User=kuma -p NoNewPrivileges=yes \
  ping -c1 1.1.1.1
journalctl -u ping-test --no-pager -o cat
```

## 4. Prove the restore

[Backups](../proxmox-host/backups-and-restore-test.md) cover every guest automatically. What is left
to prove is that **this service's data** survives the round trip, and a checksum does that, with two
precautions:

- **Stop the service before the checksum and keep it stopped until the backup ends.** It writes to
  the database whenever it runs, so the numbers would differ for no real reason. A clean stop also
  folds SQLite's write-ahead log (`-wal`) back into the main file.
- **Check the restored copy before starting the container**, for the same reason.

```bash
# on the host
pct exec <id> -- systemctl stop uptime-kuma
pct exec <id> -- bash -c 'sha256sum /var/lib/uptime-kuma/kuma.db*'
vzdump <id> --storage hdd-backup --mode snapshot --compress zstd

B=/path/to/vzdump-lxc-<id>-<timestamp>.tar.zst
zstd -t "$B"                                                       # archive is intact
tar --zstd -xOf "$B" ./var/lib/uptime-kuma/kuma.db | sha256sum     # must match

pct stop <id>
pct restore <id> "$B" --storage local-lvm --force                  # replaces the container
pct mount <id>
sha256sum /var/lib/lxc/<id>/rootfs/var/lib/uptime-kuma/kuma.db     # must match
pct unmount <id>
pct start <id>
```

Checking the archive **before** `pct restore --force` matters: that command deletes the current
container, so a bad backup must be found first.

## 5. Measure

After at least an hour of running:

```bash
pct exec <id> -- free -m
pct exec <id> -- ps -eo rss,comm --sort=-rss | head -5
```

Uptime Kuma settled at **157MB** resident with no monitors configured, well inside its 512MB
ceiling. Recording the number for each container is what makes the next "does it fit?" an easy
question.
