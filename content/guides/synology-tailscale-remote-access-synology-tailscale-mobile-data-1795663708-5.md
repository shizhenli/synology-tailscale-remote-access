---
title: "Synology Tailscale Mobile Data: When the Exit Node or Cellular Path Fails"
description: "Troubleshoot Synology Tailscale mobile data failures: verify exit node routing, cellular path, and DNS so remote access works again."
seo_title: "Synology Tailscale Mobile Data: Fix Exit Node or Cellular Path Failure"
seo_description: "Troubleshoot Synology Tailscale mobile data failures: verify exit node routing, cellular path, and DNS so remote access works again."
keywords:
  - "synology tailscale mobile data"
date: 2026-11-29T11:08:31+08:00
publishDate: 2026-11-29T11:08:31+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're trying to reach your Synology NAS over Tailscale, but the moment your phone switches to mobile data or you enable an exit node, the connection drops. This is a common **synology tailscale mobile data** failure, and it usually comes down to routing or DNS, not the NAS itself.

## Check the exit node and mobile path

Start on the phone. Open Tailscale and confirm the exit node is actually selected and shows as online. If it is listed but not active, toggle it off and on, then wait ten seconds. Next, check the NAS entry: it should show a direct or relayed connection, not "offline." If the NAS is offline only on cellular, the problem is the phone's path, not the NAS.

On the NAS, open Tailscale and confirm the exit node advertisement is enabled if you rely on it. Then test DNS: from the phone browser, open the NAS by its MagicDNS name. If the name fails but the 100.x address works, DNS is the culprit. If both fail, routing is.

## Verification test

Disable the exit node, switch the phone to mobile data, and open a NAS share. If it loads, the exit node is misrouting traffic. Re-enable the exit node and repeat. If it fails only with the exit node on, keep the exit node disabled until you correct its allowed IPs or DNS settings.

## Rollback and recovery

If changes make things worse, revert the exit node selection and restart Tailscale on both devices. Your previous working state returns once the exit node is deselected.

If the cellular path still fails after these checks,

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

[Ask for help](/#consult) with your Tailscale status output and NAS logs.
