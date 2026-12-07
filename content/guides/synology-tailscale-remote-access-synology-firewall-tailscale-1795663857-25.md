---
title: "Synology Firewall Drops Tailscale Traffic: Confirm the Block and Restore Remote Access"
description: "Tailscale shows connected but the Synology firewall drops remote access? Follow these checks to confirm the block, test safely, and restore your connection."
seo_title: "Synology Firewall Tailscale: Fix Dropped Remote Connections"
seo_description: "Tailscale shows connected but the Synology firewall drops remote access? Follow these checks to confirm the block, test safely, and restore your connection."
keywords:
  - "synology firewall tailscale"
date: 2026-12-07T09:11:02+08:00
publishDate: 2026-12-07T09:11:02+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're connected to Tailscale, but the Synology firewall is silently dropping your remote session, and you need to confirm the block before changing anything.

## Confirm the firewall is the cause

First, verify Tailscale itself is healthy. In the Synology Tailscale package, check that the status is Running and the NAS shows as Connected. Then open Control Panel > Security > Firewall and note which profile is active. If the profile is restrictive, Tailscale traffic on the tailscale0 interface may not be allowed.

Next, test from another Tailscale device: run `tailscale ping <nas-tailscale-ip>`. If pings succeed but TCP services (DSM, SMB, SSH) time out, the tunnel is up and the firewall is the likely blocker. To confirm, temporarily disable the firewall for 60 seconds and retry the service. If it works with the firewall off, you've isolated the **synology firewall tailscale** conflict.

## Apply a targeted rule

Re-enable the firewall immediately. Create an allow rule for the tailscale0 interface, or for the Tailscale CGNAT range 100.64.0.0/10, limited to the ports you actually use (for example 5000-5001 for DSM or 445 for SMB). Place it above any deny rules, then save and apply.

## Verification test

From the remote device, reconnect and open DSM or your share. Then run `tailscale ping` again and confirm TCP access succeeds while the firewall remains enabled. If it fails, recheck rule order and interface selection.

## Rollback note

If remote access breaks after the change, disable the new rule, re-enable the previous profile, and confirm local LAN access still works before retrying.

Still stuck?

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

[Ask for help](/#consult).
