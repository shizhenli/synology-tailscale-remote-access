---
title: "Tailscale Exit Node on Synology: Mobile Data Fails After Enabling Exit Node"
description: "Fix Tailscale exit node on Synology when remote access fails over mobile data. Step-by-step diagnosis for exit node routing and mobile-data path issues."
seo_title: "Tailscale Exit Node Synology: Fix Mobile Data Failure"
seo_description: "Fix Tailscale exit node on Synology when remote access fails over mobile data. Step-by-step diagnosis for exit node routing and mobile-data path issues."
keywords:
  - "tailscale exit node synology"
date: 2026-12-16T11:10:27+08:00
publishDate: 2026-12-16T11:10:27+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

**tailscale exit node synology**. You enabled an exit node on your Synology NAS, but now remote access fails whenever your phone switches to mobile data or routes through that exit node.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## Confirm the exit node is actually advertising and approved

On the Synology, open the Tailscale package and check the exit node status. Run `tailscale status` and look for `exit node` next to the NAS. If it is missing, the NAS is not advertising. Re-enable "Advertise exit node" and approve it in the Tailscale admin console under Machines. If the status shows `offers exit node` but not `exit node`, it is still pending approval.

## Test the mobile-data path separately from the exit node

On your phone, disable Wi-Fi and connect only to mobile data. Open the Tailscale app and confirm the NAS appears online. Then, in the exit node selector, choose "None" and try reaching the NAS share. If that works, the exit node is the failing component. If it still fails, the mobile-data path itself is blocked, often by carrier-grade NAT or an IPv6-only APN.

## Check exit node routing on the NAS

Run `tailscale ip -4` on the NAS and note the address. On the phone, with the exit node selected, run `tailscale ping <NAS-IP>`. A reply confirms the tunnel works; a timeout means the exit node is not forwarding traffic. Verify the NAS firewall allows forwarded traffic and that no local rule drops packets from the Tailscale interface.

## Verification test

With the exit node selected and mobile data on, open the NAS share. If it loads, the fix holds. Then switch the exit node to None and retest to confirm both paths work independently.

## Rollback note

If changes break access, disable the exit node advertisement on the NAS, approve the change in the admin console, and reconnect. This restores the previous direct path while you diagnose further. For guided help, [Ask for help](/#consult).
