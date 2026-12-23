---
id: cloudflare-tunnel-access
title: Publishing a Service with Cloudflare Tunnel and Access
sidebar_label: Tunnel + Access
sidebar_position: 4
description: Put one internal service on the internet with no open ports and a login in front of it — cloudflared in its own container, not running as root, with the access policy created before the public hostname.
---

# Publishing a Service with Cloudflare Tunnel and Access

The goal: one service reachable from the internet, for a short list of people, with **no port open on
the router**. It also works behind CGNAT, where opening a port isn't even possible.

```
browser → Cloudflare (TLS + login) ⇐ outbound tunnel ⇐ cloudflared container → application container
```

- **Cloudflare Tunnel**: `cloudflared` connects *out* to Cloudflare, and requests come back through
  that connection.
- **Cloudflare Access**: a login at Cloudflare's edge. Whoever isn't on the list never sends a request
  to the house.

`cloudflared` gets its **own container**. It is the one piece that faces the internet, so it holds
nothing else: 256MB of memory is plenty (it uses about 38MB).

## The order is the security

A tunnel hostname is public the moment its DNS record exists. If the login comes later, the
application is open in between, which is especially bad for software whose first visitor creates the
admin account. So:

1. access policy and application;
2. tunnel and service, with no hostname yet;
3. [firewall in both containers](./guest-firewall-nftables.md);
4. **last**, the DNS record.

## 1. Access first

In the Zero Trust dashboard, under **Access controls**:

- **Policies**: a policy with action *Allow* and an *Include* rule of type **Emails**, listing full
  addresses. *Emails ending in* a public provider's domain would let in everyone who uses it.
- **Applications**: a self-hosted application for `app.example.com`, with **no path**, so it covers the
  whole site, and that policy attached.

A one-time PIN by e-mail is enough as a login method, with no identity provider to set up. Access
denies by default, so there is no blocking rule to write.

## 2. The tunnel

Install `cloudflared` from Cloudflare's apt repository, so it is updated together with the system.
Then:

```bash
cloudflared tunnel login          # authorizes this machine for one domain
cloudflared tunnel create <name>
```

This leaves two files, with very different powers:

| File | What it can do |
|---|---|
| `cert.pem` | create tunnels and DNS records in the domain |
| `<uuid>.json` | run this one tunnel |

Only the second one stays in the container.

## 3. A service that doesn't run as root

`cloudflared service install` is convenient, but the systemd unit it writes has no `User=`, so it runs
as **root**, and it adds a self-update timer. A dedicated user and a short unit replace it:

```bash
useradd --system --no-create-home --home-dir /nonexistent --shell /usr/sbin/nologin cloudflared
install -d -o root -g cloudflared -m 750 /etc/cloudflared
install -o root -g cloudflared -m 640 ~/.cloudflared/<uuid>.json /etc/cloudflared/
rm ~/.cloudflared/<uuid>.json
```

The files belong to root and are readable by the group: the service can read its configuration, not
change it.

```yaml
# /etc/cloudflared/config.yml  (root:cloudflared, mode 640)
tunnel: <uuid>
credentials-file: /etc/cloudflared/<uuid>.json

ingress:
  - hostname: app.example.com
    service: http://<app-ip>:<app-port>
  - service: http_status:404      # anything else is refused; keep it last
```

```ini
# /etc/systemd/system/cloudflared.service
[Unit]
Description=Cloudflare Tunnel
After=network-online.target
Wants=network-online.target

[Service]
Type=notify
User=cloudflared
Group=cloudflared
ExecStart=/usr/bin/cloudflared --no-autoupdate --config /etc/cloudflared/config.yml tunnel run
Restart=on-failure
RestartSec=5s
TimeoutStartSec=30
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
cloudflared tunnel --config /etc/cloudflared/config.yml ingress validate
systemctl daemon-reload && systemctl enable --now cloudflared
ps -o user,cmd -C cloudflared         # the user column must not say root
cloudflared tunnel info <name>        # lists the active connections
```

`config.yml` holds no secret, so it can be versioned: publishing a hostname becomes a reviewed change.

## 4. Publish, then check at once

```bash
cloudflared tunnel route dns <name> app.example.com
curl -sI https://app.example.com | grep -iE '^(HTTP|location)'
```

The answer must be a redirect to `<team>.cloudflareaccess.com`. If the application itself answers,
stop the service and fix the policy before anything else. Check a few inner paths too (`/api`, the
websocket path, the setup page), then log in with an address that is **not** on the list and confirm
that no code arrives.

Finally, remove the powerful credential:

```bash
rm ~/.cloudflared/cert.pem
```

Do it **before the next backup**, or it will live on inside the archive. `cloudflared tunnel info`
stops working without it; from then on the dashboard and `journalctl -u cloudflared` show the state.

## No wildcard records

A `*.example.com` record pointing at a tunnel makes every name resolve, including ones nobody meant to
publish. One record per service means that nothing is reachable by accident.
