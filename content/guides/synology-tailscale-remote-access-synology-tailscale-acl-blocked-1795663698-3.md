---
title: "Synology Tailscale ACL Blocked: Why the Firewall Drops Your Remote Connection"
description: "Tailscale is connected but the Synology firewall drops your remote session. Follow these steps to diagnose and restore access when a synology tailscale acl blocked rule is interfering."
seo_title: "Synology Tailscale ACL Blocked: Fix Firewall Dropping Remote Access"
seo_description: "Tailscale is connected but the Synology firewall drops your remote session. Follow these steps to diagnose and restore access when a synology tailscale acl blocked rule is interfering."
keywords:
  - "synology tailscale acl blocked"
date: 2026-11-28T22:23:42+08:00
lastmod: 2026-11-29T21:23:59+08:00
publishDate: 2026-11-28T22:23:42+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You are remotely connected to your Synology NAS through Tailscale, but the connection fails or is silently dropped before you can reach shares or DSM. Treat the Tailscale policy and the Synology firewall as two separate filters, and identify the actual source of the remote request before changing either.

## Identify the real source and destination

On the **remote client**, run `tailscale status` and note its own Tailscale address (`100.x.y.z`). That client address is the source that the NAS firewall sees. The NAS's Tailscale address is the **destination**, not the source. Do not put the NAS address in the source field of the firewall rule.

Check the tailnet policy in the Tailscale admin console: the remote client must be allowed to reach the NAS on the service port (for example 5000/5001 for DSM). If the policy does not permit that client-to-NAS path, fix the policy before touching the Synology firewall.

## Check the NAS firewall rule

Open Control Panel > Security > Firewall and select the profile applied to the Tailscale interface. Verify that an allow rule matches the **remote client's Tailscale address** (or the appropriate tailnet range) and the DSM/service port, and that the rule order places it before a broader deny. Do not disable the entire firewall as a diagnostic shortcut; that removes protection and does not prove which rule or source is wrong. Use the firewall log or a temporary, narrowly scoped test rule instead.

## Verification test

From the remote client, run `tailscale ping <nas-tailscale-ip>` to confirm the tunnel, then test the actual service port rather than only ICMP. On Windows, `Test-NetConnection <nas-tailscale-ip> -Port 5000`; on macOS/Linux, `nc -vz <nas-tailscale-ip> 5000`. If the TCP port opens and DSM loads, the path is working. If it fails, record the client's Tailscale IP, NAS IP, port, tailnet policy rule, and firewall rule/log entry; do not change multiple layers at once.

## Rollback Note

If you changed rule order and lost LAN access, restore the saved firewall configuration from Control Panel > Security > Firewall > Restore. Keep a backup before editing. Remove any temporary test rule after the check.

If a **synology tailscale acl blocked** condition persists after these checks, include the remote client's Tailscale IP, NAS IP, tested port, policy rule, and firewall log in your request.

Official references: [Tailscale Synology integration](https://tailscale.com/docs/integrations/synology) and [Tailscale access control](https://tailscale.com/docs/features/access-control).

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

[Ask for help](/#consult) with your rule list and Tailscale IPs.
