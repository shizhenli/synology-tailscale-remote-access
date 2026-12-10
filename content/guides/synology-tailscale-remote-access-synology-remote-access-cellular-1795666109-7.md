---
title: "Synology Remote Access Cellular: Tailscale Connected but NAS Share Unreachable"
description: "Troubleshoot Synology remote access over cellular when Tailscale shows connected but SMB or DSM is unreachable. Step-by-step checks and verification."
seo_title: "Synology Remote Access Cellular: Fix Tailscale Connected but NAS Share Unreachable"
seo_description: "Troubleshoot Synology remote access over cellular when Tailscale shows connected but SMB or DSM is unreachable. Step-by-step checks and verification."
keywords:
  - "synology remote access cellular"
date: 2026-12-10T11:06:17+08:00
publishDate: 2026-12-10T11:06:17+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're on cellular, Tailscale says connected, but the NAS share or DSM won't open—let's diagnose that specific gap without changing everything at once.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## Confirm what "connected" means

On the remote device, open Tailscale and note the NAS's Tailscale IP (100.x.x.x). Then test reachability: on Windows, run `ping 100.x.x.x`; on macOS/Linux, `ping -c 4 100.x.x.x`; on mobile, use a network utility app. If ping fails, Tailscale is up but the path to the NAS is blocked. If ping succeeds but SMB/DSM fails, the issue is service-level, not connectivity.

## Check the NAS Tailscale interface and services

Log into DSM locally or via an existing working session. In Tailscale on the NAS, verify the device is online and note its IP. In Control Panel > File Services, confirm SMB is enabled. In Control Panel > Terminal & SNMP, ensure SSH is on only if you need it for testing. Then test from the NAS itself: `smbclient -L localhost -U yourusername` (or use File Station to confirm shares exist). If SMB is off, enable it and retry.

## Rule out firewall and subnet conflicts

In Control Panel > Security > Firewall, check whether a rule blocks the Tailscale interface (100.x.x.x range). Temporarily disable the firewall, test, then re-enable and add an allow rule for the Tailscale subnet. Also confirm the NAS and remote device aren't on overlapping subnets (e.g., both 192.168.1.0/24), which breaks routing.

## Verification test

From the remote device on cellular, open `\\100.x.x.x\sharename` (Windows) or `smb://100.x.x.x/sharename` (macOS), and open `http://100.x.x.x:5000` for DSM. Success means both load. If only one works, focus on that service's settings.

## Rollback and recovery

If a firewall change or SMB toggle makes things worse, revert the last change immediately and re-test ping. Keep a local admin session open before editing firewall rules. For guided diagnosis of your **synology remote access cellular** setup, [ask for help](/#consult).
