---
title: "Tailscale Subnet Router on Synology: Fix LAN Devices Not Exposed"
description: "Remote client can't reach LAN devices through your Synology subnet router? Follow these checks to diagnose and restore LAN exposure with Tailscale."
seo_title: "Tailscale Subnet Router on Synology: Fix LAN Devices Not Exposed"
seo_description: "Remote client can't reach LAN devices through your Synology subnet router? Follow these checks to diagnose and restore LAN exposure with Tailscale."
keywords:
  - "tailscale subnet router synology"
date: 2026-12-02T09:10:34+08:00
publishDate: 2026-12-02T09:10:34+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You've set up your Synology NAS as a Tailscale subnet router, but a remote client still can't reach LAN devices behind it. This usually means the subnet route isn't being advertised, accepted, or allowed through the NAS firewall. Let's walk through a controlled diagnosis.

## Check the advertised subnet

On the Synology, open the Tailscale package and confirm the subnet router is enabled with the correct LAN CIDR (for example, 192.168.1.0/24). If the status shows "Subnet routes not advertised," the route isn't being sent. Re-enable the subnet router and ensure the CIDR matches your actual LAN. Then, in the Tailscale admin console, go to the NAS machine and verify the subnet route is approved. If it shows "Awaiting approval," click approve. An unapproved route will never expose the LAN.

## Verify client-side acceptance

On the remote client, run `tailscale status` and check that the subnet route appears. If it's missing, run `tailscale up --accept-routes` (or enable "Use Tailscale subnets" in the client app). Without this, the client ignores the advertised route.

## Check the Synology firewall

If the route is approved and accepted but devices still don't respond, the NAS firewall may be blocking forwarded traffic. In Control Panel > Security > Firewall, ensure the Tailscale interface (tailscale0) is allowed, and that LAN-to-LAN forwarding isn't restricted. Temporarily disable the firewall to test; if access works, add a rule allowing traffic from the Tailscale subnet.

## Verification test

From the remote client, ping a LAN device by IP (e.g., `ping 192.168.1.50`). If it replies, the subnet router is working. If not, run `tailscale ping <NAS-Tailscale-IP>` to confirm the tunnel itself is up.

## Rollback note

If changes break NAS access, re-enable the previous firewall rules and re-approve only the original subnet. For persistent issues, [ask for help](/#consult) before making further changes. Restoring the expected **tailscale subnet router synology** behavior means the route is advertised, approved, and accepted.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")
