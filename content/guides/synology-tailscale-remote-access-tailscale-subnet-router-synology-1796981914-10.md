---
title: "Tailscale Subnet Router on Synology: Why LAN Devices Stay Unreachable"
description: "Troubleshoot why a remote client cannot reach LAN devices through a Synology Tailscale subnet router. Step-by-step checks, verification, and rollback."
seo_title: "Fix Tailscale Subnet Router Synology LAN Exposure Issue"
seo_description: "Troubleshoot why a remote client cannot reach LAN devices through a Synology Tailscale subnet router. Step-by-step checks, verification, and rollback."
keywords:
  - "tailscale subnet router synology"
date: 2026-12-15T11:10:25+08:00
publishDate: 2026-12-15T11:10:25+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You are remotely connected to your Synology NAS via Tailscale, but when you try to reach other devices on the same LAN, they are unreachable—even though you configured the NAS as a subnet router.

## Check the subnet router advertisement

On the Synology, open Tailscale and confirm that the subnet router is enabled and advertising the correct LAN subnet (for example, 192.168.1.0/24). If the subnet is missing or incorrect, the remote client has no route. After enabling, approve the subnet route in the Tailscale admin console under the NAS machine's route settings. Without approval, the route is not active.

## Verify client routing and firewall

On the remote client, run `tailscale status` and look for the NAS. Then run `tailscale ip route` to confirm the LAN subnet appears. If it does not, the client is not receiving the route—check that the client is connected to the same tailnet and that no ACL blocks the subnet. On the Synology, ensure the firewall allows forwarded traffic from the Tailscale interface to the LAN. A common mistake is blocking forwarded packets even though Tailscale itself is allowed.

## Test reachability

From the remote client, ping a LAN device by IP (e.g., `ping 192.168.1.50`). If ping fails, try `traceroute` to see where packets stop. A successful ping confirms the subnet router is working; if it fails, revisit the advertisement and firewall checks. This controlled diagnosis tells you whether the issue is routing or filtering.

## Rollback and recovery

If changes make things worse, disable the subnet router on the NAS, remove the approved route in the admin console, and restart Tailscale on both devices. Then re-enable step by step. For persistent issues, [Ask for help](/#consult) before making further changes.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

Remember: a **tailscale subnet router synology** setup only works when the route is both advertised and approved, and the Synology firewall permits forwarded traffic.
