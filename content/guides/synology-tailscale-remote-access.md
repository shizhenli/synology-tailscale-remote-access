---
title: "Synology Tailscale Not Working on Cellular? Diagnose the Path"
description: "Trace why Synology Tailscale fails on cellular data but works at home: check the mobile path, NAS firewall, DNS, and roll back safely."
seo_title: "Synology Tailscale Not Working on Cellular: Path Diagnosis"
seo_description: "Trace why Synology Tailscale fails on cellular data but works at home: check the mobile path, NAS firewall, DNS, and roll back safely."
keywords:
  - "synology tailscale not working"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

If **synology tailscale not working** only shows up when you leave the house, the NAS is usually fine and the cellular path is the problem. The most common root cause is that the phone is still resolving or routing to the NAS's LAN address instead of the Tailscale address, so the connection never leaves the carrier network. The second most common is a NAS firewall rule that accepts LAN traffic but drops the Tailscale interface.

## Quick triage before you change anything

Work through this table with the phone on cellular data and Wi-Fi switched off. Do not test from home Wi-Fi; it hides the fault.

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Tailscale app shows connected, but the share times out | Phone resolving the LAN IP or MagicDNS stale | `tailscale status` on the NAS and the phone's DNS settings |
| Tailscale app shows connected, ping to the 100.x address fails | NAS firewall dropping the `tailscale0` interface | DSM Control Panel > Security > Firewall rules |
| Works on cellular for one app, fails for SMB or DSM web | Port-specific firewall rule or ACL | Tailscale admin console ACLs and DSM firewall port list |
| Works briefly after reconnect, then drops | Exit node or subnet route conflict on the phone | Phone Tailscale exit node setting |
| MagicDNS name fails, 100.x IP works | DNS resolution on the phone or NAS | `tailscale dns status` and phone DNS profile |
| Nothing works after a package update | Tailscale package state or tunnel restart | DSM Package Center version and `tailscale status` |

## Reproduce the failure from cellular, not Wi-Fi

Turn off Wi-Fi on the phone and confirm you are on carrier data. Open the Tailscale app and check that the NAS appears online with a 100.x address. Then test in layers so you know which layer fails.

First, ping the Tailscale address from the phone's Tailscale app or a terminal app. Second, open the NAS by its 100.x address in a browser on port 5001. Third, open the share by name. If ping works but the share does not, the tunnel is healthy and the problem is DNS, firewall ports, or SMB configuration.

On the NAS, SSH in and inspect the tunnel state:

```bash
# Confirm the Tailscale interface and peer list
sudo tailscale status

# Check the assigned Tailscale address and routes
ip addr show tailscale0
ip route show table all | grep tailscale

# Confirm the service is running under DSM
sudo systemctl status tailscaled --no-pager

# Watch firewall drops while you retry from the phone
sudo tail -f /var/log/messages | grep -i -E 'drop|deny|tailscale'
```

If `tailscale status` shows the phone as a peer but traffic never arrives, the NAS firewall is the usual suspect. Open DSM Control Panel > Security > Firewall and check whether the active profile allows the `tailscale0` interface. A rule that permits the LAN subnet but not the Tailscale interface will pass every home test and fail every cellular test.

If the tunnel is up and the firewall allows it, check name resolution. On the NAS run `tailscale dns status` and confirm MagicDNS is enabled for the tailnet. On the phone, confirm the Tailscale DNS profile is active and that no manual DNS server overrides it. A stale cached name is common after the NAS IP or hostname changes.

## Repair steps with a verification pass condition

Make one change at a time and retest from cellular after each.

1. Restart the Tailscale package in DSM Package Center, then re-run `sudo tailscale status` on the NAS. This clears most post-update tunnel faults.
2. Add or correct the firewall rule so the `tailscale0` interface is permitted for the ports you use: 5000 and 5001 for DSM, 445 for SMB, 22 for SSH if needed. Keep the rule scoped to the Tailscale interface, not all interfaces.
3. If you rely on MagicDNS, confirm the tailnet DNS settings and re-enable the DNS profile on the phone. Test the 100.x address first, then the name.
4. If the phone is set to use an exit node, turn it off and retest. An exit node on a phone can send NAS-bound traffic down the wrong path.
5. If you use a subnet router on the NAS, confirm the advertised routes with `sudo tailscale status --json | grep -i route` and check that the phone accepts them.

Verification pass condition: with Wi-Fi off, the phone pings the NAS 100.x address, opens DSM on port 5001, and mounts or browses the share by name, all within one session and without reconnecting Tailscale. If any one of those fails, you have not finished.

## Back up and roll back before you edit

Before changing firewall rules or DNS, export the current state so you can return to it.

```bash
# Back up DSM firewall configuration and Tailscale state
sudo tar czf /volume1/backup/firewall-$(date +%F).tgz /etc/synofirewall 2>/dev/null
sudo cp /var/packages/Tailscale/etc/tailscaled.state /volume1/backup/tailscaled.state.$(date +%F)
```

To roll back, restore the firewall archive from DSM Control Panel > Security > Firewall > Import, or restore the saved `tailscaled.state` file and restart the package. If a package update caused the fault, downgrade through Package Center's version list and confirm the tunnel returns before reapplying the update.

If the failure survives these steps, the problem is likely in the ACL or the mobile path itself. See [Synology Tailscale ACL Blocked: Firewall Drops Remote Connection](/guides/synology-tailscale-remote-access-synology-tailscale-acl-blocked-1794652345-6/) and [Synology Tailscale Mobile Data: When Exit Node or Cellular Path Fails](/guides/synology-tailscale-remote-access-synology-tailscale-mobile-data-1794652674-1/) for those branches. For DNS-specific faults, use [Tailscale DNS Not Resolving: Fix the MagicDNS Name for Your Synology NAS](/guides/synology-tailscale-remote-access-tailscale-dns-not-resolving-1794652334-3/).

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## FAQ

### Why does Tailscale work on home Wi-Fi but fail on cellular?

On Wi-Fi the phone can reach the NAS by its LAN address, so Tailscale is never actually exercised. On cellular only the 100.x Tailscale address or a working MagicDNS name can reach the NAS. If the phone still resolves the LAN address, or the NAS firewall drops the `tailscale0` interface, cellular fails while Wi-Fi passes.

### Tailscale says connected on my phone but the Synology share still times out. What now?

Connected only means the tunnel is up. Test the 100.x address directly with ping and a browser on port 5001. If ping works and the share does not, check the NAS firewall ports for SMB and DSM, then check the tailnet ACLs. If ping fails, the NAS firewall or the tunnel route is the fault.

### Did a Synology Tailscale package update break my remote access?

It can. Updates sometimes restart `tailscaled` without restoring the interface or firewall binding. Restart the package, confirm `sudo tailscale status` shows the peer list, and recheck the firewall rule for `tailscale0`. If it still fails, downgrade the package and retest before updating again.

### Do I need an exit node or subnet router to reach the NAS on cellular?

No. A direct Tailscale connection to the NAS does not need an exit node. An exit node on the phone can actually misroute NAS traffic. A subnet router is only needed to reach other LAN devices behind the NAS, not the NAS itself.

## When to escalate

If you have confirmed the tunnel, firewall, DNS, and ACLs and cellular still fails, the carrier path or a complex multi-subnet setup is likely involved. Run the checks in the [diagnostic kit](/diagnostic-kit/) to capture the state before opening a session, or [book a consult](/#consult) if you want a second set of eyes on the configuration.
