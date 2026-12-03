---
title: "Synology Tailscale Not Connecting: When SMB or DSM Is Unreachable After Tailscale Connects"
description: "Tailscale shows connected but your Synology NAS share or DSM is unreachable? Follow these focused checks to diagnose and restore access."
seo_title: "Synology Tailscale Not Connecting: When SMB or DSM Is Unreachable After Tailscale Connects"
seo_description: "Tailscale shows connected but your Synology NAS share or DSM is unreachable? Follow these focused checks to diagnose and restore access."
keywords:
  - "synology tailscale not connecting"
date: 2026-12-01T11:10:26+08:00
publishDate: 2026-12-01T11:10:26+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're remotely connected through Tailscale, the client says connected, but your Synology NAS share or DSM page won't open. This is a common **synology tailscale not connecting** symptom where the tunnel is up but the service isn't answering.

## Confirm the Tailscale IP and service port

On the remote device, open Tailscale and note the NAS's 100.x.y.z address. Then test the DSM port directly: in a browser, go to https://100.x.y.z:5001 (or http://100.x.y.z:5000). If the page loads, SMB is the issue; if it times out, DSM itself isn't reachable over Tailscale.

Next, check that Tailscale is running on the NAS: open Package Center and confirm the Tailscale package is active. In DSM, go to Control Panel > Network > Network Interface and verify a tailscale0 interface exists with the 100.x address.

## Check firewall and SMB settings

In Control Panel > Security > Firewall, ensure the active profile allows the tailscale0 interface, or temporarily disable the firewall to test. For SMB, open Control Panel > File Services > SMB and confirm SMB is enabled. Then try connecting by IP: \\100.x.y.z\sharename from the remote device.

## Verification test

From the remote device, run ping 100.x.y.z (or use Tailscale ping in the admin console). A reply confirms the tunnel. Then attempt the DSM URL and the SMB path again. If both work, access is restored.

## Rollback and recovery

If changes break local access, re-enable the previous firewall profile or restore the last working SMB configuration. Keep a note of the original settings before editing. If the NAS becomes unreachable entirely, use local network access to revert.

If these steps don't resolve it, [ask for help](/#consult).

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")
