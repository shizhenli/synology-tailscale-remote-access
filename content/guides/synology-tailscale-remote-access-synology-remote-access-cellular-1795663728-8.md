---
title: "Synology Remote Access Cellular: Tailscale Connects but SMB or DSM Is Unreachable"
description: "Tailscale shows connected on your phone, but the Synology NAS share or DSM won't open over cellular. Follow these checks to isolate the block and restore access."
seo_title: "Synology Remote Access Cellular: Fix Tailscale Connected but NAS Share Unreachable"
seo_description: "Tailscale shows connected on your phone, but the Synology NAS share or DSM won't open over cellular. Follow these checks to isolate the block and restore access."
keywords:
  - "synology remote access cellular"
date: 2026-12-01T09:10:40+08:00
publishDate: 2026-12-01T09:10:40+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

## Troubleshooting

You're on cellular, Tailscale says connected, but the Synology NAS share or DSM page won't open. First, confirm you're testing the right address. In Tailscale, open the NAS device and note its 100.x.y.z IP. In your file browser or DSM, use that exact IP, not a QuickConnect ID or old LAN address. If DSM loads but SMB doesn't, the issue is service-specific; if neither loads, it's routing or firewall.

Next, check the NAS firewall. In DSM, open Control Panel > Security > Firewall. If enabled, ensure there's a rule allowing the Tailscale interface (often tailscale0) or the 100.64.0.0/10 range on the ports you need: 5000/5001 for DSM, 445 for SMB. A missing rule will let Tailscale connect while silently dropping traffic.

Then verify Tailscale on the NAS is running and not just installed. In Package Center, confirm the Tailscale package is running. In Tailscale admin, the NAS should show as connected with a recent last-seen time. If it's stale, restart the package.

Run a simple verification test: from the remote device, ping the NAS Tailscale IP. If ping fails, the tunnel or firewall is blocking. If ping succeeds but SMB fails, test port 445 with a port checker or try DSM on 5001. This tells you whether the block is network-wide or service-specific.

If you changed firewall rules and lost access, disable the firewall temporarily via DSM or local console, then re-add a correct allow rule. For **synology remote access cellular** setups, keep the Tailscale rule above any deny rules. If these steps don't isolate it,

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

[Ask for help](/#consult).
