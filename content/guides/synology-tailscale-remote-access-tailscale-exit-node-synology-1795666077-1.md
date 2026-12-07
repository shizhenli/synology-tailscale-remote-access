---
title: "Tailscale Exit Node on Synology: Mobile Data Still Fails?"
description: "Troubleshoot a Synology NAS Tailscale exit node that fails on mobile data. Check routing, firewall, and DNS, then verify with a simple test."
seo_title: "Fix Tailscale Exit Node on Synology When Mobile Data Fails"
seo_description: "Troubleshoot a Synology NAS Tailscale exit node that fails on mobile data. Check routing, firewall, and DNS, then verify with a simple test."
keywords:
  - "tailscale exit node synology"
date: 2026-12-07T11:10:22+08:00
publishDate: 2026-12-07T11:10:22+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're away from home, your phone is on mobile data, and you've selected your Synology NAS as the exit node in Tailscale, but remote access still fails. Let's walk through this step by step.

## Check the Exit Node Status

On the NAS, open the Tailscale package and confirm the exit node is advertised and approved. In the admin console, go to the machine's page and verify "Use as exit node" is enabled and shows as approved. If it's not approved, approve it now.

## Verify Mobile Data Routing

On your phone, open the Tailscale app and ensure the exit node is selected. Toggle it off and on again. Then, in your phone's browser, visit a site that shows your public IP. If the IP matches your home connection, the exit node is routing traffic. If it still shows your mobile carrier's IP, the exit node isn't being used.

## Check Synology Firewall and Forwarding

On the NAS, go to Control Panel > Security > Firewall. Ensure Tailscale's interface (usually tailscale0) is allowed. Also, confirm IP forwarding is enabled: open a terminal and run `sysctl net.ipv4.ip_forward`. It should return 1. If it returns 0, enable it by editing `/etc/sysctl.conf` and adding `net.ipv4.ip_forward=1`, then reboot.

## Test DNS and Connectivity

With the exit node active, try pinging a known IP like 8.8.8.8 from your phone. If that works but domain names fail, DNS is the issue. Set a custom DNS in Tailscale admin or on the phone. This is a common snag with **tailscale exit node synology** setups.

## Verification Test

Disconnect Wi-Fi, keep mobile data on, and with the exit node selected, try to reach your NAS's Tailscale IP. If it loads, the path works. If not, repeat the checks above.

## Rollback and Recovery

If changes cause problems, revert firewall rules or disable the exit node in the Tailscale admin console. You can always re-enable it later.

Still stuck?

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

[Ask for help](/#consult) and we'll diagnose further.
