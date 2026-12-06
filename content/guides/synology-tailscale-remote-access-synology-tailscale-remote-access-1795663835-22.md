---
title: "Synology Tailscale Connected but NAS Share Unreachable: Diagnose SMB and DSM Access"
description: "Tailscale shows connected but your Synology NAS share or DSM is unreachable? Follow these checks to isolate the SMB or DSM failure and restore access."
seo_title: "Synology Tailscale Remote Access: Fix Connected but NAS Share Unreachable"
seo_description: "Tailscale shows connected but your Synology NAS share or DSM is unreachable? Follow these checks to isolate the SMB or DSM failure and restore access."
keywords:
  - "synology tailscale remote access"
date: 2026-12-06T11:10:22+08:00
publishDate: 2026-12-06T11:10:22+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You are on a remote device, Tailscale reports connected, but opening the NAS share or DSM in a browser just hangs or refuses the connection.

## Confirm the NAS is actually reachable over Tailscale

On the remote device, open a terminal and ping the NAS Tailscale IP (usually 100.x.x.x). If ping replies, the tunnel is fine and the problem is above the network layer. If ping fails, check that Tailscale is running on the NAS in Package Center and that the device shows online in the admin console. A NAS that sleeps or has Tailscale stopped will look connected on your side but drop traffic.

## Test the specific service port

SMB uses TCP 445 and DSM uses TCP 5000 or 5001. From the remote device run a port check against the Tailscale IP, for example `nc -vz 100.x.x.x 445`. A refused or timed-out result means the service is not listening or is blocked. On the NAS, open Control Panel, File Services, and confirm SMB is enabled. Then check Control Panel, Security, Firewall: the active profile must allow the Tailscale interface or the 100.64.0.0/10 range. A firewall rule that only permits the LAN subnet is the most common cause of this exact symptom.

## Verification test

Reconnect from the remote device using the Tailscale IP directly, not the hostname: `\\100.x.x.x\share` on Windows or `smb://100.x.x.x/share` on macOS. If this works but the hostname does not, DNS resolution is the remaining issue. If neither works, revisit the firewall and SMB checks above.

## Rollback note

If a firewall or SMB change makes things worse, disable the modified rule or re-enable the previous profile, then restart the Tailscale package on the NAS to clear stale sessions. Keep a LAN connection available so you can always regain DSM access.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

For a controlled diagnosis of your **synology tailscale remote access** setup, [ask for help](/#consult).
