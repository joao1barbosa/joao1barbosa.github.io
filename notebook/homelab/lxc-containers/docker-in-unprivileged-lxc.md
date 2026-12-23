---
id: docker-in-unprivileged-lxc
title: Docker in an Unprivileged LXC
sidebar_label: Docker in LXC
sidebar_position: 2
description: Running Docker inside an unprivileged LXC on Proxmox VE 9 — the features it needs, how to keep images out of the nightly backup, and why the firewall has to sit in prerouting, ahead of Docker's DNAT.
---

# Docker in an Unprivileged LXC

Services in this lab are [installed natively](./native-service-in-lxc.md) by default. Docker is the
exception, for tools that require it. Here that is a **development guest** that runs local Supabase
stacks, which the Supabase CLI starts as Docker containers.

An LXC instead of a VM because its memory limit is a **ceiling**: the guest may use up to 8GB, and
takes only what it needs.

Verified with Proxmox VE 9.3 and Docker 29.

## The container

```bash
pct create <id> local:vztmpl/<debian-13-template>.tar.zst --hostname devbox \
  --unprivileged 1 --features nesting=1,keyctl=1 \
  --cores 4 --cpuunits 50 --memory 8192 --swap 1024 \
  --rootfs local-lvm:16 \
  --mp0 local-lvm:32,mp=/var/lib/docker,backup=0 \
  --net0 name=eth0,bridge=vmbr0,ip=<guest-ip>/24,gw=<gateway> \
  --nameserver <dns-ip> --timezone host --onboot 1
```

- **`nesting=1,keyctl=1`** are what Docker needs in an unprivileged container.
- **`cpuunits 50`** gives the guest half the default weight, so under contention the other services
  win.
- **`mp0` with `backup=0`** keeps Docker's data on its own volume, outside the nightly backup.
  Images and development databases can be rebuilt.

Install Docker from its own apt repository, then check the storage driver:

```bash
docker info | grep -iE 'storage driver|cgroup'
```

It should say `overlayfs`. If it says `vfs`, stop: every layer becomes a full copy and the disk fills
up quickly.

## Images don't live in `/var/lib/docker`

With the containerd image store, which this Docker 29 install uses, images and layers are kept in
**`/var/lib/containerd`**. The volume above covers only `/var/lib/docker`, so the images land on the
root disk and go into every backup.

Point containerd at the excluded volume:

```bash
systemctl stop docker docker.socket containerd
sed -i '1i root = "/var/lib/docker/containerd"' /etc/containerd/config.toml
mv /var/lib/containerd /var/lib/docker/containerd
systemctl start containerd docker
```

Check it with `du -sh /var/lib/containerd /var/lib/docker` before trusting any backup exclusion.

## Published ports skip the `input` firewall

Docker publishes ports with **DNAT**, in the `prerouting` hook. By the time a packet would be
filtered, its destination is already the container's address, so it goes through `forward` and never
reaches `input`:

```
packet → prerouting (Docker rewrites the destination) → forward → container
                                                      ↘ input: never sees it
```

| Published port, tested from another machine | Filter on `input` | Filter on `prerouting` |
|---|---|---|
| `-p 0.0.0.0:18080:80` | **open** | closed |

Setting `"ip": "127.0.0.1"` in `daemon.json` helps, but it is only the **default** address. A tool
that asks for `0.0.0.0` explicitly, as the Supabase CLI does, overrides it.

The control that holds is a chain on `prerouting` that runs before Docker's (priority `-100`):

```
#!/usr/sbin/nft -f
table inet guest
delete table inet guest

table inet guest {
  chain prerouting {
    type filter hook prerouting priority -150; policy accept;
    iifname != "eth0" accept
    ct state established,related accept
    ct state invalid drop
    meta l4proto ipv6-icmp accept
    ip saddr <lan>/24 tcp dport 22 accept
    ip saddr <lan>/24 icmp type echo-request accept
    drop
  }
}
```

- It manages **only its own table**. The usual `flush ruleset` at the top would delete Docker's rules.
- For the same reason, apply changes with `systemctl reload nftables`, never `restart`: stopping the
  unit flushes everything.
- `systemctl enable --now` may do nothing: if the unit already ran at boot, `start` is a no-op.
  `reload` loads the file.

Only SSH gets in. The stacks are reached through tunnels, so nothing changes for the client:

```bash
ssh -L 54321:127.0.0.1:54321 devbox
```

Verify **from another machine**, with a container really publishing the port:

```bash
nc -z -w2 <guest-ip> 18080 && echo open || echo closed
```

## What it costs

| State | Memory in use |
|---|---|
| Guest idle, Docker running | 64MB |
| One trimmed Supabase stack (8 containers) | 662MB |
