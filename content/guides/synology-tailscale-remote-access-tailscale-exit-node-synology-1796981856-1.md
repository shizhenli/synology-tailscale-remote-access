---
title: "Tailscale Exit Node on Synology: Why Mobile Data or Exit Node Fails and How to Diagnose It"
description: "Troubleshoot Tailscale exit node on Synology when remote access fails over mobile data or exit node. Step-by-step checks, verification test, and rollback."
seo_title: "Tailscale Exit Node Synology: Fix Mobile Data or Exit Node Failure"
seo_description: "Troubleshoot Tailscale exit node on Synology when remote access fails over mobile data or exit node. Step-by-step checks, verification test, and rollback."
keywords:
  - "tailscale exit node synology"
date: 2026-12-13T11:10:24+08:00
publishDate: 2026-12-13T11:10:24+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You set up your Synology NAS as a Tailscale exit node, but when your phone switches to mobile data or routes through the exit node, remote access to the NAS fails and you are stuck before completing a controlled diagnosis.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## Check the Exit Node Advertisement and Approval

On the NAS, open Tailscale and confirm the exit node option is enabled and the device shows as an exit node in the admin console. In the Tailscale admin console, go to the Machines page and verify the NAS has the exit node badge and is approved. If it shows as unapproved, approve it. If the badge is missing, re-enable the exit node setting on the NAS and restart Tailscale.

## Verify Mobile Data Path and Exit Node Routing

On your phone, disconnect Wi-Fi and use mobile data only. Open the Tailscale app and check if the NAS appears online. Then enable the exit node on the phone and test access to the NAS share or web interface. If the NAS is reachable without the exit node but fails with it enabled, the issue is exit node routing. If it fails even without the exit node on mobile data, check the phone's cellular APN or carrier restrictions.

## Run a Verification Test

From the phone on mobile data, ping the NAS Tailscale IP (100.x.x.x). A successful ping confirms basic connectivity. Then try accessing a shared folder or the DSM login page. If ping works but services fail, check Synology firewall rules for Tailscale interface. If ping fails, review the **tailscale exit node synology** configuration for subnet conflicts or ACL blocks.

## Rollback and Recovery

If changes cause loss of access, disable the exit node on the NAS and restart Tailscale to restore direct connectivity. Revert any firewall or ACL changes made during diagnosis. For persistent issues, [Ask for help](/#consult) to get guided support without further disruption.
