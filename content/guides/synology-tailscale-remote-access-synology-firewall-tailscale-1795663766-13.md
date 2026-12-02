---
title: "Synology Firewall Tailscale: When the Firewall Drops a Working Tailscale Connection"
description: "Tailscale shows connected but the Synology firewall drops remote access. Follow these checks to confirm the block, fix the rule, and verify recovery."
seo_title: "Synology Firewall Tailscale: Fix Firewall Drops Remote Connection"
seo_description: "Tailscale shows connected but the Synology firewall drops remote access. Follow these checks to confirm the block, fix the rule, and verify recovery."
keywords:
  - "synology firewall tailscale"
date: 2026-12-02T11:10:08+08:00
publishDate: 2026-12-02T11:10:08+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You are remotely connected through Tailscale, Tailscale shows up, but the Synology firewall silently drops the connection before you can finish a controlled diagnosis.

## Confirm the firewall is the cause

Open Control Panel > Security > Firewall. Check whether the enabled profile applies to the interface Tailscale uses (usually the tailscale0 interface or the assigned Tailscale IP range). If the profile is active but has no allow rule for Tailscale traffic, the default deny is dropping packets. Exact result: the firewall log shows drops from the Tailscale source IP to the NAS service port (5000/5001, SMB 445, or SSH 22). If the log is empty, the block may be elsewhere; stop here and recheck Tailscale status first.

## Add a scoped allow rule

Create a rule above the deny rule that permits the Tailscale source range to the specific service port you need. Keep it narrow: source = your Tailscale subnet or device IP, destination = NAS, port = the service you are testing. Apply and save. Do not open all ports to all sources.

## Verification test

From the remote Tailscale device, run a quick connection test to the NAS service port (for example, `nc -vz <nas-tailscale-ip> 5001` or open the DSM URL). Exact result: the port responds and DSM loads. Then check the firewall log again; new drops from that source should stop.

## Rollback note

If the connection still fails after the allow rule, disable the firewall profile temporarily to confirm whether the firewall is truly responsible, then re-enable it and restore the previous rule order. Keep a local console or SSH session open before changing rules so you are not locked out.

If the **synology firewall tailscale** rule looks correct but traffic is still dropped, the rule order or interface binding is likely wrong.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

[Ask for help](/#consult) with your firewall log excerpt and Tailscale status output.
