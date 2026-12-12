---
title: "Tailscale DNS Not Resolving: Fix the MagicDNS Name for Your Synology NAS (Remote Client Side)"
description: "Troubleshoot Tailscale DNS not resolving on a remote client when the Synology NAS MagicDNS name fails to resolve. Step-by-step checks, verification, and rollback."
seo_title: "Tailscale DNS Not Resolving: Fix MagicDNS for Synology NAS"
seo_description: "Troubleshoot Tailscale DNS not resolving on a remote client when the Synology NAS MagicDNS name fails to resolve. Step-by-step checks, verification, and rollback."
keywords:
  - "tailscale dns not resolving"
date: 2026-12-12T11:15:32+08:00
publishDate: 2026-12-12T11:15:32+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're away from home, Tailscale shows connected, but typing your Synology NAS's MagicDNS name in a browser or file manager fails with "server not found." This is a **tailscale dns not resolving** issue on the remote client, not necessarily a NAS problem.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## Confirm the client is using Tailscale DNS

On the remote device, open a terminal and run `tailscale status`. You should see your NAS listed with a 100.x address and the MagicDNS name in the form `nas-name.tailnet-name.ts.net`. If the name is missing, MagicDNS is disabled for the tailnet or the client is logged into a different tailnet. Next, run `tailscale dns status` (or check the Tailscale app's DNS settings). The output should show MagicDNS enabled and a resolver address like 100.100.100.100. If it shows your local router's DNS instead, the client is bypassing Tailscale DNS.

## Test resolution directly

Run `nslookup nas-name.tailnet-name.ts.net` (or `dig`). If it returns the 100.x address, DNS works and the problem is elsewhere (firewall or service). If it times out or returns NXDOMAIN, proceed. Try `nslookup nas-name.tailnet-name.ts.net 100.100.100.100` to force the Tailscale resolver. A successful answer here means the system resolver is misconfigured; a failure means the NAS is not advertising the name or is offline in the tailnet.

## Check the NAS side

On the Synology, open Tailscale and confirm MagicDNS is enabled and the machine name matches what you're typing. Rename if it contains spaces or underscores. Ensure the NAS shows as online in `tailscale status` from the client.

## Verification

After correcting DNS settings, restart the Tailscale client on the remote device, then repeat `nslookup`. You should get the 100.x address and be able to open `http://nas-name.tailnet-name.ts.net:5000`.

## Rollback

If changes break local DNS, disable MagicDNS override in the client and re-enable your original DNS settings. If the issue persists, [ask for help](/#consult).
