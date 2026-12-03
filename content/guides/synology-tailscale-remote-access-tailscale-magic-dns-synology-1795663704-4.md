---
title: "Fix MagicDNS Name Not Resolving for Synology NAS on Tailscale"
description: "Troubleshoot why your Synology NAS Tailscale name fails to resolve on a remote client. Step-by-step checks for MagicDNS, DNS settings, and verification."
seo_title: "Fix MagicDNS Name Not Resolving for Synology NAS on Tailscale"
seo_description: "Troubleshoot why your Synology NAS Tailscale name fails to resolve on a remote client. Step-by-step checks for MagicDNS, DNS settings, and verification."
keywords:
  - "tailscale magic dns synology"
date: 2026-11-29T09:08:28+08:00
publishDate: 2026-11-29T09:08:28+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're remotely accessing your Synology NAS via Tailscale, but the MagicDNS name doesn't resolve on your client, leaving you stuck before diagnosis.

## Check Tailscale Status and MagicDNS

On the remote client, open a terminal and run `tailscale status`. Look for your NAS's Tailscale IP and hostname. If the status shows the NAS as online but the name isn't listed, MagicDNS may be disabled. Next, run `tailscale dns status` (or check the admin console under DNS). Ensure MagicDNS is enabled and that your NAS appears in the DNS list. If it's missing, enable MagicDNS and try again.

## Verify DNS Resolution on the Client

Use `nslookup your-nas-name` or `ping your-nas-name`. If it fails, try `nslookup your-nas-name 100.100.100.100` (Tailscale's DNS server). If that works, your client isn't using Tailscale DNS. Check your OS DNS settings: on Linux, ensure `systemd-resolved` is configured; on Windows, verify Tailscale's DNS adapter is active. For a deeper look at **tailscale magic dns synology** behavior, confirm the NAS's Tailscale version is up to date.

## Test with Tailscale IP

Ping the NAS's Tailscale IP directly. If that succeeds but the name fails, the issue is DNS, not connectivity. If both fail, check the NAS's Tailscale status and firewall.

## Rollback and Recovery

If changes cause further issues, revert DNS settings to automatic (DHCP) and restart Tailscale on both devices. Re-enable MagicDNS only after confirming basic connectivity.

## Verification

After adjustments, run `nslookup your-nas-name` again. A successful response with the NAS's Tailscale IP confirms resolution. Then try accessing a share via the name.

If the problem persists, [ask for help](/#consult) for guided diagnosis.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")
