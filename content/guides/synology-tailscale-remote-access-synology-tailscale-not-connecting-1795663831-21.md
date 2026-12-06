---
title: "Synology Tailscale Not Connecting: Connected but NAS Share Unreachable"
description: "Tailscale shows connected but your Synology NAS share is unreachable? Follow these practical checks to diagnose SMB/DSM access over Tailscale."
seo_title: "Synology Tailscale Not Connecting: Fix NAS Share Unreachable"
seo_description: "Tailscale shows connected but your Synology NAS share is unreachable? Follow these practical checks to diagnose SMB/DSM access over Tailscale."
keywords:
  - "synology tailscale not connecting"
date: 2026-12-06T09:10:56+08:00
publishDate: 2026-12-06T09:10:56+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're remotely connected through Tailscale, the status says connected, but you still can't open the NAS share or DSM—this guide walks you through a controlled diagnosis.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## Check Tailscale IP and Ping

First, confirm you're using the correct Tailscale IP. On the remote device, open Tailscale and note the NAS's 100.x.y.z address. Then run `ping 100.x.y.z`. If ping fails, the tunnel isn't passing traffic—check that both devices show as connected in the admin console and that no ACL is blocking them. If ping succeeds but SMB fails, move to the next step.

## Verify SMB and DSM Ports

On the remote device, test SMB with `nc -vz 100.x.y.z 445` (or use PowerShell `Test-NetConnection`). For DSM, test port 5001. A refused connection means the service isn't listening on the Tailscale interface. On the NAS, open Control Panel > File Services and confirm SMB is enabled. In Control Panel > Network > Network Interface, ensure the Tailscale interface is present. If ports are filtered, check the Synology firewall: create a rule allowing the Tailscale subnet (100.64.0.0/10) to access SMB/DSM.

## Check Share Permissions and Mount Path

If ports respond but the share won't mount, verify the share exists and your user has permission. On Windows, use `\\100.x.y.z\sharename`; on macOS, `smb://100.x.y.z/sharename`. If DSM loads but SMB doesn't, the issue is share-level, not Tailscale.

## Verification Test

From the remote device, ping the NAS Tailscale IP, then connect to DSM at `https://100.x.y.z:5001`. If DSM loads, Tailscale is working; then mount the SMB share. Success means both DSM and SMB respond over the Tailscale IP.

## Rollback Note

If changes to firewall or SMB break local access, revert the last rule or setting and retest locally before continuing. For persistent **synology tailscale not connecting** symptoms after these checks, [ask for help](/#consult).
