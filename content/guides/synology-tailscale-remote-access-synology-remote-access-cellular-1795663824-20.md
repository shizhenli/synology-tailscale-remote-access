---
title: "Cellular Remote Access to Synology: When Tailscale Connects but SMB/DSM Won't Load"
description: "Fix Synology remote access over cellular when Tailscale shows connected but SMB or DSM is unreachable. Step-by-step checks for subnet, firewall, and service binding."
seo_title: "Synology Remote Access Cellular: Tailscale Connected but NAS Share Unreachable"
seo_description: "Fix Synology remote access over cellular when Tailscale shows connected but SMB or DSM is unreachable. Step-by-step checks for subnet, firewall, and service binding."
keywords:
  - "synology remote access cellular"
date: 2026-12-05T11:10:13+08:00
publishDate: 2026-12-05T11:10:13+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're on cellular data, Tailscale says connected, but the Synology NAS share or DSM login page won't load.

## Confirm the Tailscale IP and service port

Open Tailscale on your phone or laptop and note the NAS's 100.x.y.z address. In a browser, try http://100.x.y.z:5000 (DSM) and smb://100.x.y.z (SMB). If DSM loads but SMB fails, the issue is SMB service, not Tailscale. If neither loads, continue.

## Check the NAS firewall for the Tailscale interface

In DSM, go to Control Panel > Security > Firewall. Ensure the active profile allows the tailscale0 interface or the 100.64.0.0/10 range on ports 5000/5001 and 445. A common mistake is allowing only the LAN subnet. If you see drops logged for 100.x addresses, add a rule allowing that source.

## Verify SMB is bound to all interfaces

Control Panel > File Services > SMB > Advanced. Confirm the minimum SMB protocol is SMB2 and that the service is enabled. Then check Control Panel > Network > Network Interface to confirm tailscale0 is up. If SMB is bound only to the LAN IP, remote clients on cellular will fail.

## Test with a direct ping and port probe

From the remote device, run ping 100.x.y.z. If it replies, Tailscale routing works. Then use a port checker or `nc -vz 100.x.y.z 445`. A refused connection means the service isn't listening; a timeout means firewall or routing.

## Rollback note

If a firewall change breaks local access, disable the rule or switch the firewall profile to Allow All temporarily, then re-enable rules one by one.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

For persistent **synology remote access cellular** issues, [ask for help](/#consult).
