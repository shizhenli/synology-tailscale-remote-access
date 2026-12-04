---
title: "Mobile Data and Exit Node Failures on Synology Tailscale: A Step-by-Step Diagnosis"
description: "Troubleshoot Synology Tailscale mobile data failures when using an exit node or cellular connection. Step-by-step checks to restore remote NAS access."
seo_title: "Synology Tailscale Mobile Data: Fix Exit Node and Cellular Access Failures"
seo_description: "Troubleshoot Synology Tailscale mobile data failures when using an exit node or cellular connection. Step-by-step checks to restore remote NAS access."
keywords:
  - "synology tailscale mobile data"
date: 2026-12-04T09:10:51+08:00
publishDate: 2026-12-04T09:10:51+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're trying to reach your Synology NAS over Tailscale, but the moment you switch to mobile data or enable an exit node, the connection drops and you're stuck without a clear diagnosis. Let's walk through this methodically.

## Verify the Tailscale tunnel on mobile data

First, disable Wi-Fi on your phone and confirm Tailscale shows connected. Open the Tailscale app and check the status of your NAS node. If it shows offline or relayed, tap the node and note the connection type. A direct connection is ideal; a relay (DERP) still works but may be slower. If the node is offline, the issue is upstream, not your mobile path.

## Check exit node routing and DNS

If you're using an exit node, confirm it's approved in the Tailscale admin console under Machines. On the phone, ensure the exit node is selected and that "Use Tailscale DNS" is enabled. A common failure is DNS resolution breaking when the exit node changes your resolver. Test by pinging the NAS by its Tailscale IP (100.x.x.x) rather than hostname. If the IP responds but the hostname doesn't, DNS is the culprit.

## Run a controlled verification test

From the phone, open a browser and navigate to the NAS's Tailscale IP on port 5000 (DSM) or 5001 (HTTPS). If DSM loads, the tunnel is healthy and the problem is limited to a specific service or share. If it times out, toggle the exit node off and retry. This isolates whether the exit node or the mobile-data path itself is failing.

## Rollback and recovery

If changes to exit node or DNS settings made things worse, revert them in the Tailscale admin console and restart the Tailscale package on the NAS via Package Center. This restores the previous working state.

If the **synology tailscale mobile data** path still fails after these checks, the issue may involve carrier-grade NAT or ACL rules.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

[Ask for help](/#consult) for a targeted review.
