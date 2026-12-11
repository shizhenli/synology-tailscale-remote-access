---
title: "Synology Tailscale Not Connecting: SMB Share Unreachable After Tailscale Shows Connected"
description: "Tailscale shows connected but your Synology NAS SMB share is unreachable? Follow these step-by-step checks to diagnose and restore access."
seo_title: "Synology Tailscale Not Connecting: Fix SMB Share Unreachable"
seo_description: "Tailscale shows connected but your Synology NAS SMB share is unreachable? Follow these step-by-step checks to diagnose and restore access."
keywords:
  - "synology tailscale not connecting"
date: 2026-12-11T09:11:06+08:00
publishDate: 2026-12-11T09:11:06+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're remotely connected to your Synology NAS via Tailscale, but when you try to open an SMB share or DSM, it's unreachable even though Tailscale says connected. This is a common **synology tailscale not connecting** symptom that usually points to a service or firewall issue on the NAS itself.

## Check Tailscale IP and Ping

First, confirm the NAS's Tailscale IP address from the Tailscale admin console or by running `tailscale ip -4` on the NAS via SSH. From your remote device, ping that IP. If ping succeeds, the tunnel is up; if it fails, Tailscale connectivity is broken—restart the Tailscale package on the NAS and recheck.

## Verify SMB and DSM Services

If ping works but SMB is unreachable, ensure SMB is enabled: go to Control Panel > File Services > SMB and confirm the service is running. Also check that DSM is accessible on its default port (5000/5001). Try connecting to `\\<Tailscale-IP>` from your remote device. If DSM loads but SMB doesn't, the issue is SMB-specific.

## Inspect Synology Firewall Rules

A common culprit is the Synology firewall blocking Tailscale traffic. Go to Control Panel > Security > Firewall and check if a rule is dropping packets from the Tailscale interface (usually `tailscale0`). Temporarily disable the firewall and test again. If access returns, add an allow rule for the Tailscale subnet (100.64.0.0/10) on ports 445 (SMB) and 5000-5001 (DSM).

## Verification Test

After adjustments, from your remote device, open File Explorer and enter `\\<Tailscale-IP>\sharename`. You should see the share contents. Also try logging into DSM via `http://<Tailscale-IP>:5000`. Both should work without delay.

## Rollback Note

If disabling the firewall or changing rules causes other issues, re-enable the previous firewall configuration. Keep a backup of rules before editing.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

If these steps don't resolve it, [ask for help](/#consult) for a guided diagnosis.
