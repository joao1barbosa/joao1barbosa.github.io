---
id: guest-firewall-nftables
title: Filtering What a Container Can Reach
sidebar_label: Guest Firewall
sidebar_position: 3
description: Inbound rules protect a service; outbound rules protect everything else from it. An nftables ruleset for containers that face the internet, and a way to test it that checks both directions.
---

# Filtering What a Container Can Reach

Most firewall guides answer "who can reach my service?". For a container that takes traffic from the
internet there is a second question, and it matters more once something goes wrong: **if this service
is compromised, what can it reach?**

On a home network the default answer is "everything": other computers, the router's admin page, the
hypervisor's web UI. Getting from one machine to the next is called **lateral movement**, and inbound
rules on the service do nothing against it.

So each exposed container filters both directions:

| Direction | Policy |
|---|---|
| In | drop, except the one client that needs the one port |
| Out | the internet and the few internal addresses it depends on; **no other private address** |

## The ruleset

An application that only the tunnel container may reach:

```
#!/usr/sbin/nft -f
flush ruleset

define PRIVATE = { 10.0.0.0/8, 100.64.0.0/10, 169.254.0.0/16, 172.16.0.0/12, 192.168.0.0/16, 224.0.0.0/4 }

table inet filter {
  chain input {
    type filter hook input priority 0; policy drop;
    iifname "lo" accept
    ct state established,related accept
    ct state invalid drop
    ip saddr <tunnel-ip> tcp dport <app-port> accept
    icmp type echo-request accept
  }
  chain output {
    type filter hook output priority 0; policy accept;
    oifname "lo" accept
    ct state established,related accept
    ip daddr <dns-ip> udp dport 53 accept
    ip daddr <dns-ip> tcp dport 53 accept
    ip daddr $PRIVATE counter drop
    meta nfproto ipv6 counter drop
  }
}
```

- **Order matters**: the exceptions come first, then every private range is dropped. What is left is
  the public internet.
- **`established,related`** comes before the drop, so replies to the allowed client still get out,
  even though that client has a private address.
- **IPv6 is dropped on purpose.** These containers only use IPv4, and filtering one protocol while
  leaving the other open is an easy hole to miss.
- **`counter`** shows whether anything is trying: `nft list ruleset` prints the packets dropped.
- `100.64.0.0/10` covers Tailscale addresses.

`flush ruleset` is fine here because nothing else in the container manages rules. **Do not use it in a
guest that runs Docker**: see [Docker in LXC](./docker-in-unprivileged-lxc.md).

```bash
nft -c -f /etc/nftables.conf && echo "syntax ok"
systemctl enable nftables && systemctl restart nftables
```

The way back in, if a rule goes wrong, is `pct enter <id>` on the host. It doesn't use the network.

## Test both directions

A rule that blocks too much and a rule that blocks nothing both look fine until tested. This checks
what must be open **and** what must be closed, from the host:

```bash
t() {
  pct exec $1 -- timeout 3 bash -c "echo > /dev/tcp/$2/$3" 2>/dev/null \
    && echo "$1 -> $2:$3 open" || echo "$1 -> $2:$3 blocked"
}
t <tunnel-id> <app-ip> <app-port>    # open
t <tunnel-id> 1.1.1.1 443            # open
t <tunnel-id> <router-ip> 80         # blocked
t <tunnel-id> <host-ip> 8006         # blocked: the Proxmox web UI
```

`/dev/tcp` is a bash feature, so there is nothing to install in the container.

## What this does not cover

The rules live **inside** the container, so whoever becomes root there can remove them. Two things
follow:

- The service must not run as root, so that a bug in it isn't enough.
- For stronger isolation, enforcement moves **out** of the guest: a separate bridge for the exposed
  containers, with the host routing and filtering between it and the home network. The guest rules
  then become the second layer instead of the only one.
