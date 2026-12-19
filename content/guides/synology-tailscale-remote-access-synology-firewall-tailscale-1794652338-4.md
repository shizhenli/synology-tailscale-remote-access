---
title: "Synology Firewall Blocking Tailscale: Restore Remote Access Fast"
description: "Trace which Synology firewall rule drops Tailscale traffic, apply a minimal safe fix, and verify remote access from cellular data before you roll back."
seo_title: "Synology Firewall Blocking Tailscale: Diagnose and Restore Access"
seo_description: "Trace which Synology firewall rule drops Tailscale traffic, apply a minimal safe fix, and verify remote access from cellular data before you roll back."
keywords:
  - "synology firewall tailscale"
date: "2026-11-14T19:47:13+08:00"
publishDate: "2026-11-14T19:47:13+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

Tailscale shows connected on your phone, but the Synology share, DSM login page, or SMB mount never opens. The most common root cause is not Tailscale itself: it is the Synology firewall on DSM, where a deny rule, a missing allow for the `tailscale0` interface, or a default-deny policy silently drops the tunnel traffic before it reaches DSM services. This guide walks through **synology firewall tailscale** diagnosis in the order that isolates the fault fastest, then applies a minimal, reversible rule change.

## Quick triage: match the symptom to the likely cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Tailscale app shows connected, but DSM web UI and shares time out | Firewall default-deny policy with no allow rule for `tailscale0` | Control Panel > Security > Firewall, check enabled profile and interface rules |
| Works on home Wi-Fi, fails on cellular data | Firewall rule scoped to LAN subnet only, or CGNAT path blocked | Compare a cellular test against the same request on Wi-Fi |
| Ping to the NAS Tailscale IP (100.x.y.z) succeeds, TCP 5001/445 fails | ICMP allowed, service ports denied on the tailscale interface | Test with `nc` or `Test-NetConnection` against specific ports |
| Connection drops after a DSM or package update | Firewall profile reset or new interface not added to the allow list | Check firewall rules and Tailscale package status after the update |
| Only some LAN devices unreachable through the NAS | Subnet routing or ACL issue, not the host firewall | Confirm advertised routes and Tailscale ACLs before editing firewall rules |

## Confirm the firewall is actually the blocker

Before changing rules, prove the drop is happening on the Synology host and not on the client, the network path, or Tailscale ACLs. Work from the NAS outward.

1. On the NAS, open **Control Panel > Security > Firewall**. Note whether the firewall is enabled and which profile is active (there may be separate profiles per interface).
2. Open the rule list for the profile that covers `tailscale0`. Look for a deny-all rule above any allow rule, and for allow rules that list only `LAN` or a specific subnet rather than the Tailscale interface.
3. From a remote client on cellular data, test the Tailscale IP directly rather than the MagicDNS name, so DNS is excluded:

```bash
# Replace with your NAS Tailscale IP and service ports
tailscale status
ping -c 3 100.x.y.z
nc -vz 100.x.y.z 5001   # DSM HTTPS
nc -vz 100.x.y.z 445    # SMB
nc -vz 100.x.y.z 22     # SSH, if enabled
```

If `ping` succeeds but every TCP port times out, the host firewall is the prime suspect. If `ping` also fails, check Tailscale connectivity and ACLs first using [Synology Tailscale ACL Blocked: Firewall Drops Remote Connection](/guides/synology-tailscale-remote-access-synology-tailscale-acl-blocked-1794652345-6/).

4. On the NAS, inspect the firewall state and logs over SSH. DSM stores firewall configuration under `/etc/synoinfo.conf` and related firewall files; the packet filter rules can be listed directly:

```bash
sudo iptables -S | grep -i tailscale
sudo iptables -L INPUT -v -n --line-numbers
sudo tail -n 100 /var/log/messages | grep -i -E 'firewall|drop|tailscale'
```

A rule chain that ends in `DROP` or `REJECT` with no matching `ACCEPT` for `tailscale0` confirms the diagnosis. Also check **Control Panel > Security > Firewall > Edit Rules** for the ordering, since DSM evaluates rules top to bottom.

## Apply a minimal, reversible repair

Keep the change as small as possible: allow the Tailscale interface to reach only the services you need, rather than disabling the firewall entirely.

1. Back up the current firewall configuration first. In DSM, go to **Control Panel > Security > Firewall > Edit Rules**, export or screenshot the active profile, and copy the config files over SSH:

```bash
sudo cp /etc/synoinfo.conf /etc/synoinfo.conf.bak.$(date +%F)
sudo iptables-save | sudo tee /root/iptables-backup-$(date +%F).rules > /dev/null
```

2. In **Control Panel > Security > Firewall**, create an allow rule for the Tailscale interface. Set the interface to `tailscale0`, source to the Tailscale subnet `100.64.0.0/10` (or your specific tailnet range), destination to the NAS, and ports to the services you use (5001, 445, 22). Place this rule above any deny-all rule.
3. Save and apply. DSM reloads the firewall without a reboot.
4. Re-run the port tests from the cellular client. If ports open but the share still fails, move to name resolution checks with [Fix Tailscale MagicDNS Name Not Resolving for Your Synology NAS](/guides/synology-tailscale-remote-access-tailscale-magic-dns-synology-1794660661-11/).

**Verification pass condition:** from a device on cellular data (Wi-Fi off), `nc -vz` succeeds on the DSM port and the share or DSM login page loads within a few seconds. Repeat the test twice to rule out a cached connection.

**Rollback:** if access breaks or you need to revert, restore the backup and reload:

```bash
sudo cp /etc/synoinfo.conf.bak.YYYY-MM-DD /etc/synoinfo.conf
sudo iptables-restore < /root/iptables-backup-YYYY-MM-DD.rules
```

Then re-check **Control Panel > Security > Firewall** to confirm the profile matches the pre-change state.

## When the firewall is not the whole story

If the firewall rules look correct and ports still time out, the fault may be in the Tailscale path itself. A cellular-only failure often points to exit node or CGNAT behavior; see [Synology Tailscale Mobile Data: When Exit Node or Cellular Path Fails](/guides/synology-tailscale-remote-access-synology-tailscale-mobile-data-1794652674-1/). If the NAS was recently updated, compare against [Tailscale Synology Connection Timeout After an Update: Diagnose and Recover](/guides/synology-tailscale-remote-access-tailscale-synology-connection-timeout-1794660601-1/). For environments with multiple subnets, VLANs, or layered firewalls, the [diagnostic kit](/diagnostic-kit/) provides a structured capture process. If you want a second set of eyes on a stubborn setup, you can [request a consultation](/#consult).

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## FAQ

### Why does Tailscale connect but the Synology firewall still blocks the share?
Tailscale establishes the tunnel at the network layer, but DSM's firewall evaluates each packet against its own rules. A default-deny policy or a rule scoped to the LAN interface will drop traffic arriving on `tailscale0` even though the tunnel is up.

### Do I need to open ports on my router as well as the Synology firewall?
No. Tailscale uses outbound connections and NAT traversal, so router port forwarding is not required. The Synology host firewall is the layer that must allow the `tailscale0` interface.

### Will adding a firewall allow rule for Tailscale expose my NAS to the internet?
Only if you also allow the WAN interface. Scope the rule to `tailscale0` and the `100.64.0.0/10` range so only devices in your tailnet can reach the listed ports.

### How do I confirm the fix from a remote network?
Turn off Wi-Fi on a phone, connect over cellular data, and test the NAS Tailscale IP on the DSM port. A successful login or share mount from that path confirms the firewall rule is working.
