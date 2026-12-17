---
title: "Synology Tailscale ACL Blocked: Why the Firewall Drops Remote Traffic"
description: "Tailscale shows connected but the Synology firewall drops remote traffic. Diagnose the ACL block, run a verification test, and recover safely."
seo_title: "Synology Tailscale ACL Blocked: Firewall Drops Remote Traffic"
seo_description: "Tailscale shows connected but the Synology firewall drops remote traffic. Diagnose the ACL block, run a verification test, and recover safely."
keywords:
  - "synology tailscale acl blocked"
date: 2026-12-17T09:11:04+08:00
publishDate: 2026-12-17T09:11:04+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You are remotely connected through Tailscale, the status says connected, yet the Synology firewall silently drops your session—leaving you stuck at the firewall blocks tailscale traffic step with no clear diagnosis.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## Confirm the drop is firewall-side
Open Control Panel > Security > Firewall. Select the active profile and check whether the tailscale0 interface is allowed. If the profile only permits LAN subnets, Tailscale traffic is dropped even though the tunnel is up. Also open Log Center and filter firewall events for the NAS Tailscale address (100.x.y.z). A repeating deny entry for that address confirms the block; no entry means the problem is elsewhere.

## Check the ACL rule order
In the firewall rule list, rules are evaluated top to bottom. A deny-all rule placed above the Tailscale allow rule will block the connection. Move the Tailscale allow rule above any broad deny rule, then apply. This is the most common cause of a **synology tailscale acl blocked** condition.

## Verification test
From the remote device, run `tailscale ping <nas-tailscale-ip>` to confirm the tunnel, then attempt to open DSM or a shared folder. If the firewall log stops showing denies and the page loads, the rule order fix worked. If denies continue, recheck the interface name and profile assignment.

## Rollback note
Before editing, export the firewall configuration. If remote access breaks after your change, restore the previous profile from a local LAN connection so you are not locked out.

If the deny entries persist after reordering, [Ask for help](/#consult) with your firewall log excerpt and ACL order.
