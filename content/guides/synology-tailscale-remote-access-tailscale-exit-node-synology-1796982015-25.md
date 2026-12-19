---
title: "Tailscale Exit Node on Synology: Mobile Data Path Fails Before Diagnosis"
description: "Troubleshoot why Tailscale exit node or mobile data access to your Synology NAS fails before you can diagnose it. Step-by-step checks and verification."
seo_title: "Tailscale Exit Node Synology: Fix Mobile Data Path Failure"
seo_description: "Troubleshoot why Tailscale exit node or mobile data access to your Synology NAS fails before you can diagnose it. Step-by-step checks and verification."
keywords:
  - "tailscale exit node synology"
date: 2026-12-19T09:11:13+08:00
publishDate: 2026-12-19T09:11:13+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're trying to reach your Synology NAS remotely, but when your phone switches to mobile data or you enable an exit node, the connection fails before you can even start diagnosing the problem.

## Check the exit node advertisement and approval

On the Synology, open Tailscale and confirm the exit node option is enabled. Then, in the Tailscale admin console, go to the Machines page and verify the NAS shows as an exit node and is approved. If it shows "Needs approval," click approve. If the NAS is not listed as an exit node, the phone cannot route traffic through it.

## Verify the phone's exit node selection

On the phone, open Tailscale and check that the exit node is set to your Synology NAS, not "None." If it is set correctly but mobile data still fails, toggle the exit node off and on again. A stale selection can persist after network changes.

## Test the mobile-data path directly

Disable Wi-Fi on the phone, keep mobile data on, and open a browser to the NAS's Tailscale IP (100.x.x.x). If it loads, the exit node path is the problem; if it fails, mobile data routing is blocked. Next, enable the exit node and repeat. Record which step fails.

## Rollback and recovery

If changes make things worse, disable the exit node on the phone and revert any recent firewall or ACL edits on the NAS. Restart Tailscale on both devices to clear stale state.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

For a controlled diagnosis of this **tailscale exit node synology** failure, [Ask for help](/#consult) with your step results.
