---
title: "Tailscale Subnet Router on Synology: Why LAN Devices Stay Hidden and How to Expose Them"
description: "Remote client can't reach LAN devices through your Synology subnet router? Follow these checks to diagnose and restore LAN exposure with Tailscale."
seo_title: "Fix Tailscale Subnet Router Synology: LAN Not Exposed"
seo_description: "Remote client can't reach LAN devices through your Synology subnet router? Follow these checks to diagnose and restore LAN exposure with Tailscale."
keywords:
  - "tailscale subnet router synology"
date: 2026-12-18T11:10:26+08:00
publishDate: 2026-12-18T11:10:26+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You've set up your Synology NAS as a Tailscale subnet router, but a remote client still can't reach devices on your LAN—here's how to diagnose why the LAN isn't being exposed.

## Check the subnet router advertisement

On the Synology, open the Tailscale package and confirm the subnet route is actually advertised. Look for the command or setting that shows `--advertise-routes=192.168.1.0/24` (replace with your LAN subnet). If the route isn't listed, the router isn't advertising anything, so remote clients have no path. Re-enable the subnet router option and save.

## Approve the route in the admin console

Advertising alone isn't enough. In the Tailscale admin console, go to the Machines page, find your Synology, and check under Subnet routes. If the route shows as pending or unapproved, click to approve it. Without approval, the route is ignored—this is the most common reason the LAN stays hidden.

## Verify client-side routing

On the remote client, run `tailscale status` and look for the Synology's subnet route in the output. Then test reachability with `ping 192.168.1.50` (a known LAN device). If ping fails but the route is approved, check that the Synology's firewall allows forwarded traffic from the Tailscale interface to the LAN.

## Verification test

From the remote client, try accessing a LAN device by IP (e.g., `http://192.168.1.50`). Success means the subnet router is exposing the LAN correctly. If it still fails, confirm the client isn't using an exit node that overrides local routing.

## Rollback note

If changes break connectivity, disable the subnet route advertisement on the Synology and re-approve only after confirming the LAN subnet is correct. For guided diagnosis, [Ask for help](/#consult).

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

Restoring LAN exposure with your **tailscale subnet router synology** setup usually comes down to one unapproved route or a missing advertisement.
