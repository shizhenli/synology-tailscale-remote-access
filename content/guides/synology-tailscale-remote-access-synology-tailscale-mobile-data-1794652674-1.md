---
title: "Synology Tailscale Mobile Data: Exit Node Fails on Cellular"
description: "Diagnose why Synology Tailscale works on Wi-Fi but fails on mobile data, isolate exit node and cellular path faults, and roll back safely."
seo_title: "Synology Tailscale Mobile Data: Fix Exit Node and Cellular Path"
seo_description: "Diagnose why Synology Tailscale works on Wi-Fi but fails on mobile data, isolate exit node and cellular path faults, and roll back safely."
keywords:
  - "synology tailscale mobile data"
date: "2026-11-15T19:05:58+08:00"
publishDate: "2026-11-15T19:05:58+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

When a phone on cellular data can open the Tailscale client and see the NAS as connected, but the Synology share, DSM page, or SMB mount never loads, the fault is usually path selection rather than the NAS itself. **synology tailscale mobile data** failures most often come from an exit node or subnet route that the phone accepts on Wi-Fi but cannot use over the carrier network, or from a carrier NAT that blocks the direct path Tailscale needs.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## Quick triage before you change anything

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Works on home Wi-Fi, times out on 4G/5G | Exit node or subnet route advertised only on the LAN | `tailscale status` on the phone and NAS; look for `exit node` and relay state |
| Tailscale shows connected, DSM never loads | Carrier NAT blocking direct connection; traffic stuck on DERP relay | `tailscale ping <nas-name>` from the phone |
| NAS reachable by IP but not by MagicDNS name | DNS resolution path differs on cellular | `nslookup <nas-name>` on the phone |
| SMB/WebDAV fails while DSM web works | Port or firewall rule scoped to LAN interface only | DSM Control Panel > Security > Firewall |
| Everything fails only after a package update | Tailscale package or route table not reloaded | Package Center version and `tailscale status` on the NAS |

## Reproduce the failure on purpose

Before touching settings, confirm the failure is reproducible and note exactly where it stops. Turn off Wi-Fi on the phone, enable cellular data, and disable any VPN other than Tailscale. Then run these checks in order.

On the phone (Tailscale app or a terminal app with the CLI):

```bash
# Confirm the phone sees the NAS and which path it uses
tailscale status
tailscale ping synology-nas

# Check whether an exit node is selected
tailscale status --json | grep -i exit

# Resolve the MagicDNS name
tailscale ip -4 synology-nas
nslookup synology-nas
```

On the Synology NAS over SSH:

```bash
# Confirm the NAS is up and advertising what you expect
sudo tailscale status
sudo tailscale ip -4

# Check whether an exit node or subnet route is being advertised
sudo tailscale debug prefs | grep -i -E "exit|route"

# Watch connection attempts while the phone retries
sudo tailscale ping <phone-tailscale-ip>
```

If `tailscale ping` succeeds but DSM still will not load, the tunnel is fine and the problem is above it: DNS, firewall, or the service port. If `tailscale ping` fails or reports only a DERP relay with high latency, the cellular path is the issue. If the phone reports an exit node that you did not intend to use, that is the most common cause of a working Wi-Fi setup breaking on cellular.

## Isolate exit node and route problems

An exit node routes all phone traffic through the NAS. On Wi-Fi that is usually harmless; on cellular it can break access to the NAS share itself if the exit node's own routes conflict, or if the carrier blocks the return path. Open the Tailscale app on the phone, go to the exit node selector, and set it to None. Retry the DSM login. If it now works, the exit node configuration is the fault, not the NAS.

On the NAS, check whether it is advertising itself as an exit node or subnet router when it should not be:

```bash
sudo tailscale up --advertise-exit-node=false
```

If you do need an exit node, keep it on a separate device and confirm the NAS is not also acting as one. For subnet routing, verify the advertised routes match your actual LAN and that the phone is not forced through a route it cannot reach over cellular. The [subnet router guide](/guides/synology-tailscale-remote-access-tailscale-subnet-router-synology-1794652330-2/) covers route advertisement in detail, and the [exit node guide](/guides/synology-tailscale-remote-access-tailscale-exit-node-synology-1794652341-5/) covers the mobile-data failure pattern specifically.

## Check DNS and MagicDNS on cellular

Carrier DNS often behaves differently from home router DNS. If the NAS resolves by IP but not by name on cellular, test with the Tailscale-assigned IP first. If the IP works, the problem is name resolution. Confirm MagicDNS is enabled in the Tailscale admin console and that the phone is using Tailscale DNS. On the NAS, check that the hostname matches what the phone expects:

```bash
sudo tailscale status --json | grep -i dnsname
```

If the name resolves to a stale address, restart the Tailscale service on the NAS and re-check. The [MagicDNS troubleshooting guide](/guides/synology-tailscale-remote-access-tailscale-magic-dns-synology-1794660661-11/) walks through the resolution path when the name fails only on cellular.

## Verify firewall and service ports

If the tunnel is healthy and DNS is correct, the remaining suspect is the Synology firewall. A rule that allows DSM or SMB only from the LAN subnet will block traffic arriving over the Tailscale interface. In DSM, open Control Panel > Security > Firewall and check that the Tailscale interface (usually `tailscale0`) is permitted for the ports you use: 5000/5001 for DSM, 445 for SMB, 5005/5006 for WebDAV if applicable. Confirm the rule order, since a deny rule above an allow rule wins. The [firewall guide](/guides/synology-tailscale-remote-access-synology-firewall-tailscale-1794652338-4/) shows how to test rule order without locking yourself out.

## Safe repair and rollback

Make changes one at a time and record the previous state so you can revert.

1. Back up the current Tailscale preferences on the NAS: `sudo tailscale debug prefs > ~/tailscale-prefs-backup.json`.
2. Note the current firewall rules by exporting them from DSM, or screenshot the rule list.
3. Disable the exit node on the phone first, then retest.
4. If the NAS was advertising an exit node or subnet route unintentionally, turn it off with `sudo tailscale up --advertise-exit-node=false` and restart the service.
5. If a firewall change is required, add a single allow rule for the Tailscale interface and test before adding more.

Verification pass condition: with Wi-Fi off and cellular data on, the phone can open DSM at the NAS Tailscale IP, `tailscale ping` returns a direct or low-latency response, and the MagicDNS name resolves to the same IP. If all three pass, the repair is complete.

Rollback: restore the saved preferences with `sudo tailscale up --reset` followed by re-applying the backup values, or re-import the firewall export. If a change made things worse, revert it before trying the next fix. For environments with multiple subnets, ACLs, or a mix of exit nodes, the [diagnostic kit](/diagnostic-kit/) provides a structured check sequence. If you need help interpreting the output, you can [request a consultation](/#consult).

## FAQ

### Why does Tailscale work on Wi-Fi but not on mobile data?

Because the phone and NAS can reach each other directly on the LAN, but over cellular they depend on NAT traversal or a DERP relay. An exit node or subnet route that only makes sense on the LAN will break the cellular path. Disable the exit node on the phone and retest before changing anything on the NAS.

### Does an exit node on the Synology NAS break access to the NAS itself?

It can. When the phone routes all traffic through the NAS as an exit node, return traffic and route conflicts can prevent the phone from reaching the NAS share. Set the exit node to None on the phone and confirm the NAS is not advertising itself as an exit node unless you intend it to.

### How do I tell whether cellular traffic is using a relay?

Run `tailscale ping <nas-name>` from the phone. A direct connection reports a direct path; a relayed connection reports DERP and usually higher latency. Relay-only behavior on cellular often points to carrier NAT, which is a network condition rather than a NAS misconfiguration.

### What should I check after a Tailscale package update on the NAS?

Confirm the package version in Package Center, then run `sudo tailscale status` over SSH to verify the NAS is still connected and advertising the expected routes. If the connection times out only after an update, the [post-update recovery guide](/guides/synology-tailscale-remote-access-tailscale-synology-connection-timeout-1794660601-1/) covers the restart and re-authentication steps.
