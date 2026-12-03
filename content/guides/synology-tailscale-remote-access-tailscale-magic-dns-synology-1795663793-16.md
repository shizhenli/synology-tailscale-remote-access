---
title: "Tailscale MagicDNS Name Fails to Resolve on Synology: A Step-by-Step Diagnosis"
description: "Troubleshoot why your Synology NAS Tailscale MagicDNS name does not resolve on a remote client. Follow these checks to restore access."
seo_title: "Tailscale MagicDNS Name Fails to Resolve on Synology: A Step-by-Step Diagnosis"
seo_description: "Troubleshoot why your Synology NAS Tailscale MagicDNS name does not resolve on a remote client. Follow these checks to restore access."
keywords:
  - "tailscale magic dns synology"
date: 2026-12-03T11:10:32+08:00
publishDate: 2026-12-03T11:10:32+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You are trying to reach your Synology NAS remotely via Tailscale, but the MagicDNS name fails to resolve on your client, leaving you stuck before you can even begin a controlled diagnosis.

## Check Tailscale DNS Settings on the Client

On the remote device, open the Tailscale client and confirm that MagicDNS is enabled. In the admin console, go to DNS and verify that MagicDNS is toggled on. If it is off, enable it and wait a minute. Next, check the nameserver list: it should include the Tailscale DNS IP (usually 100.100.100.100). If your client uses a custom DNS server, MagicDNS may be bypassed. Temporarily set DNS to automatic or add the Tailscale nameserver manually. Then run `tailscale status` and look for your NAS name in the peer list. If the name appears but does not resolve, proceed.

## Verify Synology Tailscale Identity

On the NAS, open the Tailscale package and confirm the device name matches what you expect. If the name contains spaces or special characters, MagicDNS may fail; rename it to a simple lowercase string. Also ensure the NAS is logged into the same tailnet as the client. A mismatch here is a common cause of resolution failure.

## Test Resolution Directly

From the remote client, run `nslookup your-nas-name` or `ping your-nas-name`. If it returns the 100.x.y.z address, resolution works. If it times out or returns a public DNS error, the client is not using MagicDNS. Try `tailscale ping your-nas-name` to see if the peer is reachable by IP.

## Rollback and Recovery

If changes break connectivity, revert DNS settings to their previous state and restart the Tailscale service on both devices. For persistent issues with **tailscale magic dns synology**, [ask for help](/#consult) to get a targeted review.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")
