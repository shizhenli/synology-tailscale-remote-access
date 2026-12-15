---
title: "Synology Remote Access Cellular: Tailscale Connects but SMB/DSM Unreachable"
description: "Fix Tailscale showing connected but Synology SMB or DSM unreachable over cellular. Step-by-step diagnosis for remote access."
seo_title: "Synology Remote Access Cellular: Tailscale Connects but SMB/DSM Unreachable"
seo_description: "Fix Tailscale showing connected but Synology SMB or DSM unreachable over cellular. Step-by-step diagnosis for remote access."
keywords:
  - "synology remote access cellular"
date: 2026-12-15T09:11:04+08:00
publishDate: 2026-12-15T09:11:04+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You are on cellular, Tailscale says connected, but the Synology share or DSM page will not open. This is a common **synology remote access cellular** symptom, and it usually comes down to one of three things: the wrong address, a blocked port, or a service that is not listening.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## Check the address you are using

First, confirm you are typing the Tailscale IP (100.x.x.x) or the MagicDNS name, not the NAS LAN IP (192.168.x.x). On cellular, the LAN IP will never work. If you are using the MagicDNS name, try the 100.x IP directly to rule out DNS. If the IP works but the name does not, the issue is name resolution, not connectivity.

## Confirm the service is listening

From the remote device, open a terminal and run: `nc -vz 100.x.x.x 5000` (DSM) or `nc -vz 100.x.x.x 445` (SMB). A successful result shows 'succeeded' or 'open'. A timeout means the NAS firewall or Tailscale ACL is dropping the port. Check DSM Control Panel > Security > Firewall and ensure the Tailscale interface is allowed. Also verify SMB is enabled in Control Panel > File Services.

## Verification test

On the NAS, run `tailscale status` and confirm the remote device appears. Then from the remote device, ping the NAS Tailscale IP. If ping works but ports time out, the problem is port-level filtering. If ping fails, the tunnel itself is down despite the 'connected' label.

## Rollback and recovery

If you changed firewall rules, re-enable the previous rule set before testing again. If you toggled Tailscale off and on, wait 30 seconds for the tunnel to re-establish. Should the share remain unreachable after these checks, [Ask for help](/#consult) with your `tailscale status` output and the exact port test result.
