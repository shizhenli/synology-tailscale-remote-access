---
title: "MagicDNS Name Fails to Resolve on Remote Client: Synology Tailscale Fix"
description: "When your Synology NAS Tailscale name won't resolve on a remote client, follow these checks to diagnose MagicDNS and restore access."
seo_title: "Tailscale MagicDNS Synology: Fix Name Resolution on Remote Client"
seo_description: "When your Synology NAS Tailscale name won't resolve on a remote client, follow these checks to diagnose MagicDNS and restore access."
keywords:
  - "tailscale magic dns synology"
date: 2026-12-14T09:11:08+08:00
publishDate: 2026-12-14T09:11:08+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're trying to reach your Synology NAS remotely through Tailscale, but the MagicDNS name fails to resolve on the client, and you're stuck before you can diagnose further.

## Confirm the client is using Tailscale DNS

On the remote client, open a terminal and run `tailscale status`. Look for the line showing your NAS and its MagicDNS name. If the NAS appears but the name doesn't resolve, check whether the client is set to use Tailscale DNS. On Windows, run `tailscale dns status`; on macOS or Linux, `tailscale dns status` works similarly. If it reports that DNS is not configured, enable it with `tailscale up --accept-dns=true`. Then test resolution again with `nslookup your-nas-name` or `ping your-nas-name`. A successful reply confirms DNS is working.

## Check the NAS Tailscale DNS settings

On the Synology NAS, open the Tailscale package and verify that MagicDNS is enabled in the admin console under DNS. If the NAS has a custom DNS server set in Synology's network settings, it can override Tailscale's resolver. Temporarily set the NAS to use Tailscale's DNS or leave DNS automatic, then restart the Tailscale package. This is a common cause of a broken **tailscale magic dns synology** setup.

## Verify with a direct IP test

Ping the NAS by its Tailscale IP (100.x.x.x). If that works but the name doesn't, the issue is DNS-only. If neither works, check the Tailscale connection status first.

## Rollback note

If changes to DNS settings break local network access, revert to your previous DNS configuration and restart the Tailscale service.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

If the name still won't resolve after these steps, [Ask for help](/#consult) with your `tailscale dns status` output.
