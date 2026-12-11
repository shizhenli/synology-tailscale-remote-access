---
title: "Tailscale Connected but Synology NAS Share Unreachable: Diagnose the SMB/DSM Block"
description: "Tailscale shows connected but your Synology NAS share is unreachable? Follow these practical checks to diagnose SMB/DSM access over Tailscale and restore your remote connection."
seo_title: "Tailscale Connected but Synology NAS Share Unreachable: Diagnose the SMB/DSM Block"
seo_description: "Tailscale shows connected but your Synology NAS share is unreachable? Follow these practical checks to diagnose SMB/DSM access over Tailscale and restore your remote connection."
keywords:
  - "synology tailscale remote access"
date: 2026-12-11T11:09:30+08:00
publishDate: 2026-12-11T11:09:30+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're remotely connected through Tailscale, the status says connected, but you still can't open your Synology NAS share or DSM—this guide helps you pinpoint why.

## Check Tailscale IP and Ping

First, confirm you're using the correct Tailscale IP. On the remote device, open Tailscale and note the NAS's 100.x.y.z address. Then ping that IP. If ping fails, Tailscale isn't passing traffic—check that both devices show as connected in the admin console. If ping succeeds but SMB still fails, move to the next check.

## Verify SMB and DSM Ports

On the NAS, ensure SMB is enabled: Control Panel > File Services > SMB. Confirm the remote device uses the Tailscale IP, not the LAN IP. Test SMB access with `smbclient -L //100.x.y.z -U youruser` (or map the drive). For DSM, browse to `http://100.x.y.z:5000`. If the connection times out, the NAS firewall may be blocking the Tailscale interface. In Control Panel > Security > Firewall, allow the Tailscale subnet or temporarily disable the firewall to test. This is a common snag in **synology tailscale remote access** setups.

## Verification Test

After adjusting firewall rules, retry the SMB mount and DSM login. A successful mount or DSM page load confirms the fix. If it still fails, check Tailscale ACLs in the admin console to ensure your user has access to the NAS.

## Rollback Note

If disabling the firewall resolved access, re-enable it and add a specific allow rule for the Tailscale interface (typically 100.64.0.0/10) rather than leaving it off. If changes worsen connectivity, revert to the previous firewall profile.

Still stuck?

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

[Ask for help](/#consult).
