---
slug: docker-in-lxc-three-wrong-assumptions
title: "Docker in an LXC: Three Assumptions That Didn't Survive Testing"
authors: [joao1barbosa]
tags: [homelab, proxmox, docker, lxc, security]
image: /img/og-docker-in-lxc.png
---

My design document had a line I was proud of. It said that one setting in Docker's
configuration was "the real control" keeping every development port private.

It wasn't. A quick test with `nc`, from another machine, proved it.

<!-- truncate -->

## The setup

I wanted the heavy part of my development environment off my laptop: local Supabase
stacks, which run as a handful of Docker containers each. The homelab had room for a
dedicated guest, with one firm rule: **nothing reachable except SSH**. The databases
and APIs would only be used through SSH tunnels.

I chose an unprivileged LXC container instead of a VM. The memory limit of an LXC is a
ceiling rather than a reservation, so the guest can grow to 8 GB when I need it and
give everything back when I don't.

Docker inside an unprivileged LXC has a reputation for being fragile. On Proxmox VE 9
with Docker 29, that part just worked. What broke were three things I had assumed and
never written down as assumptions.

## 1. "The container has network, so it has DNS"

The guest could ping any IP address and couldn't resolve a single name.

An LXC container inherits its DNS resolver from the host when you don't set one. My host
runs Tailscale, which points the system resolver at its own address, `100.100.100.100`.
That address only answers machines on the tailnet, and the container isn't one of them.

The fix is a single flag when creating the container, `--nameserver`. It is now part of
the recipe for every container I create, because nothing in the error points at the host.

## 2. "Docker's data lives in /var/lib/docker"

Images and development databases can be rebuilt, so they have no business in a nightly
backup. I gave `/var/lib/docker` its own volume, marked it as excluded, and moved on.

Then I ran the restore test: back up the guest, destroy it, restore it. Everything came
back, **including the Docker images**. The images I had excluded.

A successful restore was the bug report. With the containerd image store, which my Docker
29 install uses, images live in `/var/lib/containerd`. My exclusion covered 252 KB. The
99 MB of images sat on the root disk, on their way into every backup.

With only a couple of small test images, the difference was a 408 MB archive against a 354 MB one. With
real stacks, it would have been gigabytes every night, and I would have found out when the
disk filled up.

## 3. "The firewall blocks it"

This is the one from the design document. I had two layers:

- **`"ip": "127.0.0.1"` in Docker's `daemon.json`**, so published ports would only listen
  on the loopback address;
- **an nftables firewall** that dropped everything arriving at the guest except SSH.

Both looked right. Both had a hole.

The first is only a *default*. It applies when a port is published without an address, and
the Supabase CLI explicitly asks for `0.0.0.0`. An explicit request beats a default.

The second one is subtler. Docker publishes ports by rewriting the packet's destination,
and it does that **before** the `input` chain, where my rules were. After the rewrite, the
packet is addressed to a container, so the kernel forwards it. It never passes through
`input` at all:

```
packet → prerouting (Docker rewrites the destination) → forward → container
                                                      ↘ input: never sees it
```

I published a test port on `0.0.0.0` and tried it from my laptop. Open.

The fix was to move the same rules to the `prerouting` hook, with a priority that puts
them ahead of Docker's. Same test, same port: closed. Same result with a real Supabase
stack running.

## What actually caught them

None of the three showed up in a review of the configuration. Each file, read on its own,
said what I meant. They showed up because each layer had a test that could **fail**:

- resolve a name, not just ping an IP;
- destroy the guest and look at what comes back, not just check that the backup job is
  green;
- probe the port from *another machine*, with something really listening on it.

The last detail matters. Probing a closed port with nothing behind it would have passed
with a completely broken firewall.

I went back to the design document and wrote down that its premise was wrong, next to the
evidence. I kept the original sentence there. It's a useful reminder that "the real
control" is whichever one you have tried to get past.

And the guest itself? It idles at 64 MB of memory, and a trimmed stack of eight containers
takes 662 MB. The ceiling I had worried about was never close.

Which of your firewall rules have you actually tried to get past from the outside?
