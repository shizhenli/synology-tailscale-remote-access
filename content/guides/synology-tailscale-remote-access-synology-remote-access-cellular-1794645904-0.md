---
title: "Synology Remote Access Cellular: Tailscale Up, Share Won't Open"
description: "Diagnose why Synology remote access over cellular shows Tailscale connected but shares fail, with triage table, SMB tests, firewall checks, and rollback steps."
seo_title: "Synology Remote Access Cellular: Tailscale Up, Share Unreachable"
seo_description: "Diagnose why Synology remote access over cellular shows Tailscale connected but shares fail, with triage table, SMB tests, firewall checks, and rollback steps."
keywords:
  - "synology remote access cellular"
date: "2026-11-14T19:47:13+08:00"
publishDate: "2026-11-14T19:47:13+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

When you test **synology remote access cellular** and Tailscale reports the phone as connected, but the NAS share still will not open, the most common cause is that the traffic is leaving the phone through the wrong path or is being dropped before it reaches SMB. Tailscale can show a healthy peer while the actual file session fails on port 445, on DNS resolution, or on a firewall rule that only applies to the cellular interface.

The goal here is to separate a Tailscale tunnel problem from a NAS service problem, then repair only the layer that is actually broken.

## Quick triage: match the signal to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Tailscale app shows connected, share times out | SMB port 445 blocked or SMB service stopped | `smbstatus` on the NAS and a TCP test to port 445 |
| Works on home Wi-Fi, fails only on cellular | Phone routing or exit node sending traffic the wrong way | Tailscale exit node setting and `tailscale status` on the phone |
| Name resolves on Wi-Fi, fails on cellular | MagicDNS or DNS fallback not applied on the mobile network | `nslookup` of the NAS MagicDNS name from the phone |
| Ping to the Tailscale IP works, share does not | Firewall allows ICMP but blocks SMB | DSM firewall rules for the Tailscale interface |
| Connection drops after a DSM or package update | Tailscale package or tunnel interface not restarted cleanly | Package status and `tailscale status` on the NAS |
| Only some shares fail | Share-level permissions or ACL, not the tunnel | DSM shared folder permissions for the test account |

## Reproduce the failure in a controlled way

Before changing anything, confirm the failure is repeatable and note which layer fails. Turn off Wi-Fi on the phone so only cellular data is active, then run the checks below in order.

On the phone, open the Tailscale app and confirm the NAS peer is listed as connected. Note the NAS Tailscale IP address (the `100.x.y.z` address), not the LAN address.

On the NAS, connect over SSH and check the tunnel and the SMB service:

```bash
# Confirm Tailscale is up and the peer is visible
tailscale status

# Confirm the tunnel interface and address
tailscale ip -4
ip addr show tailscale0

# Confirm SMB is running and listening on 445
sudo synosystemctl status smbd
sudo netstat -tlnp | grep -E ':445|:139'

# Check recent SMB and firewall activity
sudo tail -n 50 /var/log/samba/log.smbd
sudo tail -n 50 /var/log/messages
```

On the phone, test the path in two steps. First test reachability to the Tailscale IP, then test the SMB port specifically. A ping success with an SMB failure points at the firewall or the SMB service, not the tunnel.

If you are testing from a terminal app on the phone, use a TCP probe against port 445. If you are using a file manager, try connecting by the raw Tailscale IP instead of the hostname to remove DNS from the equation.

If the raw IP works but the hostname fails, the problem is name resolution. See [Fix Tailscale MagicDNS Name Not Resolving for Your Synology NAS](/guides/synology-tailscale-remote-access-tailscale-magic-dns-synology-1794660661-11/).

If the raw IP also fails, continue with the firewall and routing checks below.

## Check the cellular path and exit node behavior

Cellular networks often route traffic differently from home Wi-Fi, and an exit node can quietly send NAS traffic out to the internet instead of through the tunnel. On the phone, open the Tailscale app and check whether an exit node is selected. If one is active, disable it and retest the share. An exit node is useful for general browsing but can break access to a specific NAS peer.

On the NAS, confirm the peer is not being advertised or routed in a way that conflicts with the phone's cellular route:

```bash
# Show advertised routes and exit node status
tailscale status --json | grep -E 'AdvertiseRoutes|ExitNode'

# Check the routing table for the Tailscale interface
ip route show table all | grep tailscale
```

If the NAS is acting as a subnet router or exit node, the phone may be sending traffic through it that should go directly. Review [Tailscale Subnet Router on Synology: When LAN Devices Stay Unreachable](/guides/synology-tailscale-remote-access-tailscale-subnet-router-synology-1794652330-2/) and [Tailscale Exit Node on Synology: When Mobile Data or Exit Node Fails](/guides/synology-tailscale-remote-access-tailscale-exit-node-synology-1794652341-5/) before changing routes.

## Repair the firewall and SMB layer safely

If the tunnel is healthy and the port test fails, the most likely culprit is the DSM firewall. Open Control Panel > Security > Firewall and check the rules that apply to the Tailscale interface. You need an allow rule for TCP 445 from the Tailscale subnet, and the rule must be on the correct interface profile. A rule that only allows the LAN interface will not help over cellular.

If you are unsure which rule is dropping traffic, review [Synology Firewall Blocking Tailscale: Diagnose and Restore Remote Access](/guides/synology-tailscale-remote-access-synology-firewall-tailscale-1794652338-4/) and [Synology Tailscale ACL Blocked: Firewall Drops Remote Connection](/guides/synology-tailscale-remote-access-synology-tailscale-acl-blocked-1794652345-6/) for the exact rule order and ACL interaction.

Before editing firewall rules, export the current configuration. In DSM, go to Control Panel > Security > Firewall and use the export option, or back up the rule file over SSH:

```bash
sudo cp /etc/synoinfo.conf /etc/synoinfo.conf.bak
sudo cp /usr/syno/etc/firewall/*.json /usr/syno/etc/firewall/backup/ 2>/dev/null || true
```

Make one change at a time: add the allow rule for TCP 445 from the Tailscale subnet, apply it, and retest from the phone on cellular. Do not disable the firewall entirely as a test unless you restore it immediately afterward.

If the firewall is correct, confirm the SMB service is enabled and the share permissions allow the account you are using. In DSM, go to Control Panel > File Services > SMB and confirm the service is enabled. Then check Control Panel > Shared Folder and verify the test account has read or read/write access to the specific share.

## Verification pass condition

The repair is complete only when all of these are true from the phone on cellular data with Wi-Fi off:

1. The Tailscale app shows the NAS peer connected.
2. A TCP probe to the NAS Tailscale IP on port 445 succeeds.
3. The share opens by raw Tailscale IP and by hostname.
4. A file can be listed and a small test file can be read without timeout.

If any step fails, return to the triage table and recheck that layer rather than changing multiple settings at once.

## Rollback procedure

If a firewall or routing change makes things worse, restore the backup you took before editing. Re-import the firewall configuration in Control Panel > Security > Firewall, or restore the backed-up files over SSH and restart the firewall service:

```bash
sudo cp /usr/syno/etc/firewall/backup/*.json /usr/syno/etc/firewall/
sudo synosystemctl restart firewall
```

Then confirm the NAS is reachable from the LAN again before retesting cellular access. If the Tailscale package itself was updated and the tunnel will not come back, review [Tailscale Synology Connection Timeout After an Update: Diagnose and Recover](/guides/synology-tailscale-remote-access-tailscale-synology-connection-timeout-1794660601-1/) for the package restart sequence.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## FAQ

### Why does Tailscale show connected but the Synology share still times out on cellular?

Tailscale connected only means the tunnel between the phone and the NAS peer is up. It does not mean SMB traffic is allowed through the DSM firewall or that the SMB service is running. Test port 445 directly to separate the tunnel from the file service.

### Why does the share work on home Wi-Fi but fail on cellular data?

On Wi-Fi the phone may reach the NAS over the LAN address, bypassing Tailscale entirely. On cellular only the Tailscale path is available, so firewall rules, exit node settings, and DNS behavior that were never exercised on Wi-Fi now matter.

### Should I disable the exit node to fix cellular access?

If an exit node is selected on the phone, disable it and retest. An exit node can route NAS traffic out to the internet instead of through the tunnel, which produces exactly this symptom. Re-enable it only after confirming direct access works.

### Can a DSM update break cellular access even if Tailscale is connected?

Yes. A DSM or package update can restart the firewall or the SMB service and leave a rule or service in a different state. Check the SMB service status and the firewall rules for the Tailscale interface after any update.

For environments with multiple subnets, exit nodes, or layered firewalls, the [diagnostic kit](/diagnostic-kit/) provides a structured check sequence. If you need help interpreting the results, you can [request a consultation](/#consult).
