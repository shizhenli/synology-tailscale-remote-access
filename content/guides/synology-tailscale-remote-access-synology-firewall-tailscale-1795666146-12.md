---
title: "Synology Firewall Tailscale: Why Remote Connections Drop and How to Diagnose"
description: "Tailscale shows connected but the Synology firewall drops remote access. Follow these checks to diagnose and restore the expected firewall behavior."
seo_title: "Synology Firewall Tailscale: Why Remote Connections Drop and How to Diagnose"
seo_description: "Tailscale shows connected but the Synology firewall drops remote access. Follow these checks to diagnose and restore the expected firewall behavior."
keywords:
  - "synology firewall tailscale"
date: 2026-12-13T09:11:02+08:00
publishDate: 2026-12-13T09:11:02+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're connected to Tailscale, but the Synology firewall is silently dropping your remote connection before you can finish a controlled diagnosis.

## Confirm the firewall is the cause

Open Control Panel > Security > Firewall. Check whether the active profile is enabled. Then look at the rule list for your Tailscale interface (usually tailscale0 or tun0). If there is no allow rule for that interface, or a deny rule sits above it, the firewall is dropping the traffic. Exact result: the connection fails only when the firewall is on, and succeeds when you temporarily disable it. That confirms the firewall, not Tailscale, is blocking you.

## Check interface and rule order

In the firewall rule list, verify that a permit rule for the Tailscale interface appears above any general deny rule. If your rules are interface-based, make sure the Tailscale interface is selected, not just the LAN. A common mistake is allowing only the physical LAN interface while Tailscale traffic arrives on a separate virtual interface. If the rule exists but is below a deny-all entry, move it up and apply.

## Verification test

From a remote device on your tailnet, try to reach the NAS management port or a shared folder. If the connection now succeeds with the firewall enabled, the rule is working. If it still fails, temporarily disable the firewall, retest, and re-enable it. A success with the firewall off but failure with it on points back to rule order or interface selection.

## Rollback note

Before changing rules, export or screenshot the current firewall configuration. If remote access breaks further, restore the previous rule set and re-enable the firewall. Do not leave the firewall disabled as a permanent fix.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

If the **synology firewall tailscale** behavior still blocks traffic after these checks, [ask for help](/#consult) with your rule order and interface names.
