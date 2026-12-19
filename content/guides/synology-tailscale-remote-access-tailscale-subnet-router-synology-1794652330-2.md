---
title: "Tailscale Subnet Router on Synology: LAN Devices Still Unreachable"
description: "Diagnose why a Synology Tailscale subnet router advertises your LAN but remote clients still cannot reach devices, with checks, repairs, and rollback."
seo_title: "Tailscale Subnet Router Synology: Fix Unreachable LAN Devices"
seo_description: "Diagnose why a Synology Tailscale subnet router advertises your LAN but remote clients still cannot reach devices, with checks, repairs, and rollback."
keywords:
  - "tailscale subnet router synology"
date: "2026-11-14T19:47:13+08:00"
publishDate: "2026-11-14T19:47:13+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

A remote client connects to Tailscale, the Synology NAS answers on its own Tailscale address, but other LAN devices such as printers, cameras, or a second server stay unreachable. The most common root cause is that the subnet route is advertised but not approved, or the NAS is not forwarding traffic between its Tailscale interface and the LAN interface.

This guide treats **tailscale subnet router synology** as a routing problem first and an access-control problem second. Work through the checks in order; each one rules out a layer before you change configuration.

## Quick triage: match the symptom to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `tailscale status` shows the NAS online, LAN IP times out | Route advertised but not approved in the admin console | Tailscale admin console > Machines > NAS > Subnet routes |
| Route shows approved, ping to LAN IP fails | IP forwarding disabled on the NAS | `sudo sysctl net.ipv4.ip_forward` over SSH |
| Some LAN hosts work, others do not | Host firewall on the target device, or wrong subnet mask | Test from the NAS itself with `ping` and `nc` |
| Works on Wi-Fi, fails on cellular | Client-side path or exit node conflict | Disable exit node on the client, retest |
| Route disappears after reboot or package update | Advertisement not persistent, or service not restarted | Check the startup task and `tailscaled` service state |
| DNS names fail but raw IPs work | MagicDNS or split DNS not covering the LAN domain | Resolve the name from the client with `nslookup` |

## Confirm what the NAS is actually advertising

Start on the NAS over SSH. Enable SSH in DSM under Control Panel > Terminal & SNMP if it is off, then connect and inspect the Tailscale state.

```bash
# Show this node's status, including advertised routes
sudo tailscale status

# Show the full preference set, including AdvertiseRoutes
sudo tailscale debug prefs | grep -i route

# Confirm the Tailscale interface and its address
ip -4 addr show tailscale0
```

In `tailscale status`, the NAS should list itself as online and show the subnet you intend to expose, for example `192.168.1.0/24`. If the route is missing from the preference output, the advertisement was never applied or was lost on restart. Re-apply it explicitly:

```bash
sudo tailscale set --advertise-routes=192.168.1.0/24
```

Use the subnet that matches your actual LAN interface, not the Tailscale address range. Advertising a `/24` when the LAN is a `/23` leaves half the hosts unreachable, which is a frequent cause of "some devices work, some do not."

## Approve the route and check ACLs

Advertising is only half the handshake. The route must be approved in the Tailscale admin console under Machines > your NAS > Edit route settings. Until it is approved, clients receive no route and traffic to LAN addresses goes nowhere.

If the route is approved and clients still fail, check whether an ACL restricts access to the subnet. A policy that only permits the NAS's own Tailscale IP will block forwarded LAN traffic. Confirm the client's Tailscale IP is allowed to reach the subnet range, then retest. If you suspect policy is the blocker, the walkthrough in [Synology Tailscale ACL Blocked: Firewall Drops Remote Connection](/guides/synology-tailscale-remote-access-synology-tailscale-acl-blocked-1794652345-6/) covers reading the drop behavior in detail.

## Verify IP forwarding on the NAS

A subnet router forwards packets between interfaces. If the kernel is not forwarding IPv4, the route is approved but packets die at the NAS.

```bash
# Should return 1
sudo sysctl net.ipv4.ip_forward

# Enable now
sudo sysctl -w net.ipv4.ip_forward=1

# Make it persistent across reboots
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-tailscale.conf
sudo sysctl --system
```

On DSM, also confirm the change survives a reboot, since some updates reset sysctl handling. After enabling forwarding, retest from the remote client before touching anything else.

## Test from the NAS outward, then from the client inward

Isolate whether the problem is the NAS or the target host. From the NAS, ping and probe the LAN device directly:

```bash
ping -c 3 192.168.1.50
nc -vz 192.168.1.50 445
```

If the NAS cannot reach the device, the issue is local to the LAN or the target's firewall, not Tailscale. If the NAS can reach it, move to the client and check the route table and path:

```bash
# Client side: confirm the subnet route points at the NAS
tailscale status
ip route | grep 192.168.1

# Test reachability
tailscale ping 192.168.1.50
ping -c 3 192.168.1.50
```

`tailscale ping` succeeding while a normal ping fails usually points to a target-side firewall or a client OS blocking the forwarded path. If the client is on cellular, rule out an exit node conflict first; the behavior is described in [Synology Tailscale Mobile Data: When Exit Node or Cellular Path Fails](/guides/synology-tailscale-remote-access-synology-tailscale-mobile-data-1794652674-1/).

## Safe repair sequence

Apply changes one at a time and retest after each, so you know which change fixed the problem.

1. Confirm the advertised subnet matches the real LAN interface and mask.
2. Approve the route in the admin console.
3. Enable and persist IPv4 forwarding.
4. Confirm the NAS firewall permits forwarded traffic from the Tailscale interface to the LAN. DSM's firewall can drop forwarded packets even when the route is valid; the checks in [Synology Firewall Blocking Tailscale: Diagnose and Restore Remote Access](/guides/synology-tailscale-remote-access-synology-firewall-tailscale-1794652338-4/) apply here.
5. Restart the Tailscale service and re-verify.

```bash
sudo synopkg restart Tailscale
sudo tailscale status
```

### Verification pass condition

The repair is complete when a remote client on a different network can reach a LAN host by IP and by name, `tailscale ping` to that host succeeds, and the route remains approved after a NAS reboot. If any of those fail, do not proceed to further changes; return to the triage table.

### Backup and rollback

Before editing, capture the current state so you can revert cleanly:

```bash
sudo tailscale debug prefs > ~/tailscale-prefs-backup.json
sudo cp /etc/sysctl.d/99-tailscale.conf ~/99-tailscale.conf.bak 2>/dev/null
```

To roll back, restore the preference file with `sudo tailscale set` using the previous route values, remove the sysctl file if you added it, and restart the service. Keep the admin console route approval unchanged unless you intentionally want to withdraw the subnet.

## FAQ

### Why does the NAS respond but other LAN devices do not?

The NAS answers on its own Tailscale address, which does not require forwarding. Other devices depend on an approved subnet route plus IP forwarding on the NAS. Check those two items first.

### Do I need to advertise the route again after every DSM update?

Sometimes. Package and DSM updates can restart services or reset sysctl handling. Re-check `tailscale debug prefs` and `net.ipv4.ip_forward` after any update, and confirm the route is still approved.

### Can a client reach the subnet by IP but not by hostname?

Yes. That points to DNS rather than routing. Confirm MagicDNS and split DNS cover the LAN domain; the steps in [Fix Tailscale MagicDNS Name Not Resolving for Your Synology NAS](/guides/synology-tailscale-remote-access-tailscale-magic-dns-synology-1794660661-11/) address name resolution separately from routing.

### Should I advertise the whole LAN or single hosts?

Advertise the narrowest subnet that covers the devices you need. A smaller range reduces exposure and makes it easier to spot mask mismatches that leave hosts unreachable.

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

For environments with multiple subnets, VLANs, or layered firewalls, the checks in the [diagnostic kit](/diagnostic-kit/) help map the path before you change routing. If you would rather have the configuration reviewed directly, you can [book a consultation](/#consult).
