---
title: "Tailscale DNS Not Resolving on Synology: Fix the NAS Name Lookup"
description: "Diagnose why Tailscale DNS not resolving keeps your Synology NAS name unreachable, then repair MagicDNS settings and verify the lookup from cellular data."
seo_title: "Tailscale DNS Not Resolving on Synology: MagicDNS Name Lookup Fix"
seo_description: "Diagnose why Tailscale DNS not resolving keeps your Synology NAS name unreachable, then repair MagicDNS settings and verify the lookup from cellular data."
keywords:
  - "tailscale dns not resolving"
date: "2026-11-14T19:47:13+08:00"
publishDate: "2026-11-14T19:47:13+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

When **tailscale dns not resolving** is the symptom, the NAS itself is usually fine: the client is asking for a MagicDNS name and getting no answer because the Tailscale DNS setting on that device is off, the NAS is not advertising the name, or a local DNS server is winning the race. The fix is almost always a configuration check on the client and the Synology host, not a reinstall.

## Quick triage: which DNS failure are you looking at

Start by separating a name lookup failure from a routing or firewall failure. If `ping nas-name` fails but `ping 100.x.y.z` succeeds, DNS is the problem. If both fail, go to the connection guide instead.

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `ping nas` returns "Name or service not known" but the 100.x address responds | MagicDNS disabled on the client or NAS | `tailscale status` and the Tailscale app DNS toggle |
| Name resolves on the NAS itself, fails on a phone or laptop | Client-side DNS override or "Use Tailscale DNS" off | Client DNS settings and any manual `/etc/hosts` entry |
| Name resolves to a stale or wrong 100.x address | Old device entry, duplicate machine name, or expired key | `tailscale status` list and the admin console machine list |
| Name resolves only on home Wi-Fi, not cellular | Split DNS or local resolver intercepting queries | Test on cellular with Wi-Fi off, then compare resolvers |
| `nslookup nas 100.100.100.100` times out | Tailscale DNS proxy not reachable on the client | `tailscale netcheck` and the local firewall |

## Confirm the failure before changing anything

Run the checks from the device that cannot resolve the name, not from the NAS. On Windows, macOS, and Linux the Tailscale CLI gives the same core output.

```bash
# 1. Is Tailscale up and is the NAS listed with an address?
tailscale status

# 2. Does the short MagicDNS name resolve at all?
ping -c 3 synology-nas

# 3. Ask the Tailscale DNS proxy directly (100.100.100.100)
nslookup synology-nas 100.100.100.100

# 4. Compare with the raw tailnet address from step 1
ping -c 3 100.101.102.103

# 5. Check which resolver the OS is actually using
scutil --dns        # macOS
resolvectl status   # Linux
ipconfig /all       # Windows
```

On Synology DSM, open **Control Panel > Network > General** and confirm the hostname. MagicDNS publishes the machine name shown in `tailscale status`, which may differ from the DSM hostname if the device was renamed after joining. Also check **Control Panel > Network > Network Interface** for a manually set DNS server; a static DNS entry can bypass the Tailscale resolver entirely.

If the name resolves to an address that is not in `tailscale status`, the tailnet has a stale machine record. Remove the old entry in the admin console under **Machines**, then re-authenticate the NAS with `sudo tailscale up --reset`.

## Repair steps that are safe to run

Work in this order and stop as soon as the lookup succeeds.

1. **Enable MagicDNS on the tailnet.** In the admin console, open **DNS** and confirm MagicDNS is on. If it is off, turn it on and save.
2. **Enable Tailscale DNS on the client.** In the Tailscale app, open the DNS section and turn on **Use Tailscale DNS**. On Linux, this is handled by `tailscale up --accept-dns=true`.
3. **Re-announce the NAS name.** On the Synology, run `sudo tailscale up --hostname=synology-nas --accept-dns=true`. Use a lowercase name with no spaces or underscores.
4. **Clear stale resolver state.** Flush the client cache: `sudo dscacheutil -flushcache` on macOS, `sudo resolvectl flush-caches` on Linux, `ipconfig /flushdns` on Windows.
5. **Remove conflicting overrides.** Delete any manual `/etc/hosts` or Windows hosts entry for the NAS name, and disable split DNS for the domain if you added one by mistake.

If the NAS is reachable by address but the name still fails, the problem may be in the tailnet policy rather than DNS. Check the ACL guide on [Synology Tailscale ACL blocked](/guides/synology-tailscale-remote-access-synology-tailscale-acl-blocked-1794652345-6/) before changing DNS again.

## Verification pass condition

The repair is complete only when all three checks pass from a device on cellular data with Wi-Fi off:

- `nslookup synology-nas 100.100.100.100` returns the same 100.x address shown in `tailscale status`.
- `ping synology-nas` succeeds with no packet loss.
- The Synology share or DSM login page opens by name, not just by IP.

If the name resolves but the share still will not open, move to [Fix Synology Tailscale Not Connecting](/guides/synology-tailscale-remote-access-synology-tailscale-not-connecting-1794645908-1/). If only LAN devices fail, see [Tailscale Subnet Router on Synology](/guides/synology-tailscale-remote-access-tailscale-subnet-router-synology-1794652330-2/).

## Backup and rollback

Before editing DNS settings, record the current state so you can return to it:

```bash
# Save current Tailscale state on the NAS
sudo tailscale status > ~/tailscale-status-backup.txt
sudo tailscale debug prefs > ~/tailscale-prefs-backup.json

# Save the DSM DNS configuration
sudo cp /etc/resolv.conf ~/resolv.conf.backup
```

To roll back, restore the DNS server in **Control Panel > Network > General**, then run `sudo tailscale up --reset` to clear the hostname and DNS flags you added. If the client cannot resolve anything after a change, turn off **Use Tailscale DNS** temporarily to restore normal internet DNS, then reapply the settings one at a time.

## FAQ

### Why does the NAS name resolve on my laptop but not on my phone?

DNS settings are per device. The phone likely has **Use Tailscale DNS** disabled or is using a private DNS setting that bypasses the Tailscale resolver. Check the Tailscale app DNS section and any Android Private DNS or iOS DNS profile.

### Can I use the DSM hostname instead of the MagicDNS name?

Only if your local network resolves it. MagicDNS publishes the Tailscale machine name, so use the name shown in `tailscale status`. If you need the DSM hostname to work remotely, add a DNS alias in the admin console rather than relying on local resolution.

### Why does the name resolve to an old 100.x address?

The tailnet still has a stale machine record, usually after a reinstall or key expiry. Remove the old machine in the admin console, re-authenticate the NAS, and flush the client DNS cache.

### Does disabling MagicDNS break subnet routes?

No. Subnet routes use IP addresses and do not depend on MagicDNS. Disabling it only affects name resolution, so LAN devices reached by IP will still work.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

For environments with multiple subnets, split DNS zones, or several NAS units, the [diagnostic kit](/diagnostic-kit/) walks through the resolver chain in order. If you would rather have the DNS and ACL configuration reviewed directly, you can [book a session](/#consult).
