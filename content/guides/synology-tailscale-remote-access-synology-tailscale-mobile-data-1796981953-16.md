---
title: "Mobile Data or Exit Node Fails: Diagnose the Synology Tailscale Path"
description: "Fix Synology Tailscale remote access when the phone on mobile data or an exit node cannot reach the NAS. Step-by-step diagnosis and recovery."
seo_title: "Synology Tailscale Mobile Data: Exit Node Path Fails"
seo_description: "Fix Synology Tailscale remote access when the phone on mobile data or an exit node cannot reach the NAS. Step-by-step diagnosis and recovery."
keywords:
  - "synology tailscale mobile data"
date: 2026-12-17T11:10:27+08:00
publishDate: 2026-12-17T11:10:27+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

## Troubleshooting

You are away from home, your phone switches to mobile data, and the Synology NAS behind Tailscale suddenly stops responding even though the app shows connected. This is a path problem, not a login problem, so work through the route in order. First, confirm the phone is actually using the cellular interface: disable Wi-Fi, open Tailscale, and check that the NAS shows as online. If it shows offline only on cellular, the carrier may be blocking the Tailscale endpoint, so try switching between Wi-Fi and mobile data once to compare. Next, open the Tailscale admin console and verify the NAS device is online and that its key has not expired; an expired key drops the tunnel silently. Then check whether an exit node is enabled on the phone. If it is, disable it and retry reaching the NAS share. If access returns, the exit node itself is the failing hop, so re-enable it and confirm the exit node device is online and advertising itself. For the **synology tailscale mobile data** path, also test a direct ping to the NAS Tailscale IP from a terminal app on the phone; a timeout means the tunnel is not carrying traffic, while a reply means the service or share permission is the issue. Verification: with Wi-Fi off and no exit node, open the NAS share and confirm files load; then enable the exit node and repeat. If the second test fails, keep the exit node disabled and use the NAS directly until the exit node is restored. Rollback note: if changes make things worse, disable the exit node and restart Tailscale on both devices to return to the last working state. If the path still fails after these checks, [Ask for help](/#consult).

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")
