---
title: "MagicDNS Name Still Fails to Resolve on Remote Client: Diagnose Synology Tailscale"
description: "Troubleshoot why your Synology NAS Tailscale MagicDNS name fails to resolve on a remote client. Step-by-step checks for DNS settings, tailnet status, and verification."
seo_title: "Fix MagicDNS Name Resolution for Synology Tailscale Remote Access"
seo_description: "Troubleshoot why your Synology NAS Tailscale MagicDNS name fails to resolve on a remote client. Step-by-step checks for DNS settings, tailnet status, and verification."
keywords:
  - "tailscale magic dns synology"
date: 2026-12-19T11:10:23+08:00
publishDate: 2026-12-19T11:10:23+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're remotely connected to your Synology NAS via Tailscale, but the MagicDNS name won't resolve on your client. This guide walks you through a controlled diagnosis to restore resolution.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## Check Tailscale Status and MagicDNS Settings

On the remote client, open a terminal and run `tailscale status`. Verify your NAS appears with its MagicDNS name (e.g., `nas.tailnet-name.ts.net`). If the NAS is missing or shows as offline, the issue is connectivity, not DNS. Next, run `tailscale dns status` to confirm MagicDNS is enabled and the NAS's name is listed. If MagicDNS is disabled, enable it in the Tailscale admin console under DNS settings. On the Synology, ensure the Tailscale package is running and the NAS has a stable connection.

## Verify DNS Resolution on the Client

Use `nslookup nas.tailnet-name.ts.net` or `dig nas.tailnet-name.ts.net` to test resolution. If it returns the correct Tailscale IP (100.x.x.x), DNS is working. If it fails, check the client's DNS settings: Tailscale should be set to manage DNS. On Windows, run `ipconfig /all` and confirm Tailscale's DNS suffix appears. On macOS or Linux, check `/etc/resolv.conf` for the Tailscale DNS entry. If missing, restart the Tailscale service.

## Confirm Synology Tailscale Configuration

On the Synology, open the Tailscale package and verify the device name matches the expected MagicDNS name. If you recently renamed the NAS, the old name may persist in DNS caches. Flush DNS on the client (`ipconfig /flushdns` on Windows, `sudo dscacheutil -flushcache` on macOS) and retry. Also, ensure the NAS's Tailscale version is up to date.

## Verification Test

After adjustments, run `ping nas.tailnet-name.ts.net` from the client. A successful ping confirms resolution. Then try accessing a shared folder via the MagicDNS name.

## Rollback and Recovery

If changes worsen access, revert DNS settings to automatic and restart Tailscale on both devices. For persistent issues with **tailscale magic dns synology**, consult the support page: [Ask for help](/#consult).
