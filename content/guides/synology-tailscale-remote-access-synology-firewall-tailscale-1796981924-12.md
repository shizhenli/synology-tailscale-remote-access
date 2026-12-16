---
title: "Synology Firewall Tailscale: Fix the Drop Before Diagnosis"
description: "Tailscale is up but the Synology firewall drops your remote connection. Follow these checks to confirm the block and restore access safely."
seo_title: "Synology Firewall Tailscale: Restore Remote Access When Traffic Is Dropped"
seo_description: "Tailscale is up but the Synology firewall drops your remote connection. Follow these checks to confirm the block and restore access safely."
keywords:
  - "synology firewall tailscale"
date: 2026-12-16T09:11:08+08:00
publishDate: 2026-12-16T09:11:08+08:00
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

You're connected to Tailscale, but the Synology firewall is dropping your remote session, and you're stuck before you can run a controlled diagnosis.

## Confirm the firewall is the cause

First, verify Tailscale itself is healthy. On the NAS, open Tailscale and confirm the status shows connected and the NAS has a 100.x address. From your remote device, run `tailscale ping <nas-tailscale-ip>`. If replies come back, the tunnel is fine and the block is local to the NAS firewall.

Next, check the firewall rules. In DSM, go to Control Panel > Security > Firewall. Open the active profile and look for rules covering the `tailscale0` interface or the 100.64.0.0/10 range. If no allow rule exists, or a deny rule sits above it, that is your block. A correctly ordered allow rule for the Tailscale interface should appear before any broad deny.

## Apply a minimal fix

Add an allow rule for the tailscale0 interface, or for the 100.64.0.0/10 source range, and place it above deny rules. Save and apply the profile. This is the specific **synology firewall tailscale** interaction that most often causes a working tunnel to appear dead.

## Verification test

From the remote device, run `tailscale ping <nas-tailscale-ip>` again, then try opening DSM or a shared folder. Success means the ping replies and the DSM login page or share loads. If ping works but DSM still fails, the block is port-specific, so allow TCP 5001 (or your DSM port) from the Tailscale range.

## Rollback note

If access breaks further, disable the firewall profile temporarily to confirm the rule change was the cause, then re-enable it and adjust rule order rather than deleting rules. Keep a local console session open while editing.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

If the rule still won't behave, [Ask for help](/#consult).
