---
title: "MagicDNS Name Fails to Resolve on Synology: Fix the NAS Hostname"
description: "Diagnose why your Synology NAS hostname fails to resolve over Tailscale MagicDNS, then repair DNS settings and verify with a clean lookup."
seo_title: "MagicDNS Name Not Resolving on Synology: Repair the NAS Hostname"
seo_description: "Diagnose why your Synology NAS hostname fails to resolve over Tailscale MagicDNS, then repair DNS settings and verify with a clean lookup."
keywords:
  - "tailscale magic dns synology"
date: "2026-11-17T10:08:16+08:00"
publishDate: "2026-11-17T10:08:16+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

A Synology NAS that answers to its Tailscale IP but not to its MagicDNS name is almost always a DNS resolution problem on the client side, not a broken tunnel. The tailnet is up, the NAS is online, and `ping 100.x.y.z` works, but `ping nas` or `ssh nas` returns "Name or service not known." The most common root cause is that the client device is not using the tailnet DNS resolver, so **tailscale magic dns synology** lookups never reach the nameserver that knows the hostname.

## Quick triage: match the symptom to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `ping nas` fails, `ping 100.x.y.z` succeeds | Client not using tailnet DNS resolver | `tailscale status` and `scutil --dns` (macOS) or `resolvectl status` (Linux) |
| Works on Wi-Fi, fails on cellular | Cellular path bypasses or overrides DNS | Compare `tailscale dns status` on both networks |
| Name resolves to a stale or wrong IP | Duplicate hostname or old device record | `tailscale status` for two devices with the same name |
| Resolves on one device, not another | Per-device DNS override or local hosts file | Check `/etc/hosts` and client DNS settings |
| `nslookup nas 100.100.100.100` works, plain `nslookup nas` fails | System resolver not pointed at Tailscale | Inspect OS DNS configuration |

## Confirm the failure before changing anything

Start on the client device that cannot resolve the name. Confirm the tunnel is healthy and note the NAS's tailnet address and MagicDNS name.

```bash
tailscale status
tailscale ip -4
```

In the `tailscale status` output, find the Synology entry. It should show a `100.x.y.z` address and a hostname such as `nas` or `nas.tailnet-name.ts.net`. If the entry is missing entirely, the problem is connectivity, not DNS, and you should work through [Fix Synology Tailscale Not Connecting: Connected but NAS Share Unreachable](/guides/synology-tailscale-remote-access-synology-tailscale-not-connecting-1794645908-1/) first.

Next, test resolution against the Tailscale resolver directly. Tailscale serves MagicDNS on `100.100.100.100`.

```bash
# Linux / macOS / Windows (WSL or PowerShell with nslookup)
nslookup nas 100.100.100.100
nslookup nas.tailnet-name.ts.net 100.100.100.100
```

If the direct query returns the correct `100.x.y.z` address but a plain `nslookup nas` fails, the tailnet DNS is fine and your operating system is not sending queries to it. That narrows the repair to client DNS configuration.

On the Synology side, confirm the package is running and the hostname is what you expect. Open **Package Center**, check that Tailscale shows **Running**, then open the Tailscale package and read the machine name. You can also check from SSH on the NAS:

```bash
sudo tailscale status
sudo tailscale dns status
```

If `tailscale dns status` reports that MagicDNS is disabled for the tailnet, enable it in the Tailscale admin console under **DNS**. MagicDNS must be on for any hostname lookup to work.

## Repair the client DNS path

The fix depends on the operating system, but the principle is the same: the client must accept the DNS settings pushed by Tailscale.

On macOS, open the Tailscale menu bar app and confirm **Use Tailscale DNS settings** is enabled. Then verify with `scutil --dns` and look for a resolver entry pointing at `100.100.100.100`. If a VPN client or a manual DNS entry is overriding it, remove the override.

On Linux with systemd-resolved, check the per-interface DNS:

```bash
resolvectl status tailscale0
```

You should see `100.100.100.100` listed as a DNS server for the `tailscale0` interface. If it is missing, run `sudo tailscale up --accept-dns=true` and recheck.

On Windows, open the Tailscale tray icon, go to **Preferences**, and confirm **Use Tailscale DNS** is checked. Then run `ipconfig /all` and verify the Tailscale adapter lists `100.100.100.100` as its DNS server.

If the NAS hostname collides with another device on the tailnet, rename one of them in the admin console under **Machines**. Duplicate names cause inconsistent resolution and are easy to miss.

## Verification pass condition

After the repair, run a clean lookup from the client with no cached entries:

```bash
# Flush caches, then resolve
sudo resolvectl flush-caches   # Linux
sudo dscacheutil -flushcache   # macOS
nslookup nas
ping -c 3 nas
```

The repair is complete when the plain lookup returns the NAS's `100.x.y.z` address and the ping succeeds. If the direct query to `100.100.100.100` works but the plain lookup still fails, the client DNS override was not fully removed; revisit the OS-specific step above.

## Backup and rollback

Before editing DNS settings, record the current state so you can restore it. On Linux, save the output of `resolvectl status` and `cat /etc/resolv.conf`. On macOS, save `scutil --dns`. On Windows, save `ipconfig /all`. If you change Tailscale preferences, note the previous values from `tailscale debug prefs`. To roll back, restore the saved DNS configuration and run `sudo tailscale up --accept-dns=false` to return to the prior behavior. On the Synology, avoid uninstalling the package unless necessary; a package reinstall resets the machine registration and requires re-authentication.

## When the problem is not DNS

If MagicDNS resolves correctly but shares remain unreachable, the issue is likely firewall or ACL related. Review [Synology Firewall Blocking Tailscale: Diagnose and Restore Remote Access](/guides/synology-tailscale-remote-access-synology-firewall-tailscale-1794652338-4/) and [Synology Tailscale ACL Blocked: Firewall Drops Remote Connection](/guides/synology-tailscale-remote-access-synology-tailscale-acl-blocked-1794652345-6/). For cellular-specific failures, see [Synology Tailscale Mobile Data: When Exit Node or Cellular Path Fails](/guides/synology-tailscale-remote-access-synology-tailscale-mobile-data-1794652674-1/).

For environments with multiple subnets, exit nodes, or split DNS, the [diagnostic kit](/diagnostic-kit/) provides a structured check sequence. If you need hands-on help untangling a complex setup, you can [request a consultation](/#consult).

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## FAQ

### Why does my Synology MagicDNS name resolve on Wi-Fi but not on cellular?

Cellular networks often push their own DNS servers, and some carriers block or override custom resolvers. Confirm the client is using Tailscale DNS on the cellular connection by checking `tailscale dns status` while on mobile data. If the resolver is correct but lookups still fail, the carrier path may be interfering; test with a direct query to `100.100.100.100` to isolate it.

### Can I use the short hostname or must I use the full `.ts.net` name?

Both should work when MagicDNS is enabled. The short name relies on the tailnet search domain being applied by the client. If the short name fails but the full `nas.tailnet-name.ts.net` name works, the search domain is not being pushed to that client, which usually points to a DNS override on the device.

### Why does `nslookup nas 100.100.100.100` work but plain `nslookup nas` fail?

This means the tailnet resolver knows the name but your operating system is not sending queries to it. Check for a manual DNS entry, a VPN client, or a local hosts file entry that takes precedence. Remove the override and confirm the Tailscale interface is listed as a DNS source.

### Does renaming the NAS in DSM break MagicDNS?

Renaming the device in DSM can change the hostname Tailscale registers. After a rename, run `sudo tailscale status` on the NAS and check the admin console under **Machines** to confirm the new name. If the old name persists, re-authenticate the device so the registration updates.
