---
title: "Tailscale Subnet Router on Synology: Why LAN Devices Stay Hidden and How to Fix It"
description: "Remote client can't reach LAN devices through your Synology subnet router? Follow these checks to diagnose and restore exposure."
seo_title: "Tailscale Subnet Router Synology: Fix LAN Devices Not Exposed"
seo_description: "Remote client can't reach LAN devices through your Synology subnet router? Follow these checks to diagnose and restore exposure."
keywords:
  - "tailscale subnet router synology"
date: 2026-12-12T09:15:57+08:00
publishDate: 2026-12-12T09:15:57+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You've set up your Synology NAS as a Tailscale subnet router, but a remote client still can't reach LAN devices—so you're stuck at the step where the subnet router should expose the LAN.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## Check the advertised subnet

On the Synology, open the Tailscale package or SSH and run `tailscale status`. Look for the line showing your NAS as a subnet router. If it doesn't list your LAN CIDR (e.g., `192.168.1.0/24`), the route isn't being advertised. Re-run the subnet router command with the correct CIDR: `tailscale up --advertise-routes=192.168.1.0/24`. Then restart the Tailscale service.

## Approve the route in the admin console

Even if advertised, the route must be approved. Go to the Tailscale admin console, find your Synology device, and check under Subnet routes. If the route is greyed out or shows "pending," click approve. Without this, the **tailscale subnet router synology** setup will not expose the LAN to any client.

## Verify client-side routing

On the remote client, run `tailscale status` and confirm the NAS appears with the subnet route. Then test connectivity: `ping 192.168.1.50` (replace with a LAN device IP). If ping fails, check that the Synology's firewall allows forwarded traffic and that IP forwarding is enabled (`sysctl net.ipv4.ip_forward` should return 1).

## Verification test

From the remote client, try accessing a LAN device's web interface or share. If it loads, the subnet router is working. If not, repeat the checks above.

## Rollback note

If changes cause instability, revert by running `tailscale up --advertise-routes=` (empty) to stop advertising, then re-approve as needed. For persistent issues, [ask for help](/#consult).
