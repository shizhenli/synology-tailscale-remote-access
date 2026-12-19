---
title: "Synology Tailscale Connected but NAS Share Unreachable: Fix It"
description: "Diagnose why Tailscale shows connected on your Synology NAS while SMB shares stay unreachable, with triage, log checks, safe repairs, and rollback."
seo_title: "Synology Tailscale Not Connecting: Share Unreachable Fix"
seo_description: "Diagnose why Tailscale shows connected on your Synology NAS while SMB shares stay unreachable, with triage, log checks, safe repairs, and rollback."
keywords:
  - "synology tailscale not connecting"
date: "2026-11-14T19:47:13+08:00"
publishDate: "2026-11-14T19:47:13+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

Tailscale reports the NAS as connected, the peer shows an IP address, and yet the share never opens — the connection attempt hangs or fails with a timeout. In most cases the tunnel itself is fine and the break is local to the NAS: the SMB service is stopped, the Synology firewall drops the Tailscale interface, or the client is resolving the wrong address for the hostname. This guide walks through **synology tailscale not connecting** symptoms in order, from the cheapest check to the ones that require editing config.

## Quick triage: match the symptom to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `tailscale status` shows the NAS online, but `ping 100.x.y.z` fails | Firewall on the NAS dropping the `tailscale0` interface | Control Panel → Security → Firewall, and `sudo iptables -L -n` over SSH |
| Ping succeeds, SMB port 445 times out | SMB service stopped or file service disabled | Control Panel → File Services → SMB, and `sudo synosystemctl status smbd` |
| Works on home Wi-Fi, fails on cellular | Client routing to the LAN IP instead of the Tailscale IP | Confirm the client is using the `100.x` address, not `192.168.x` |
| Hostname fails, IP works | MagicDNS not resolving on the client | `nslookup nas-name.tailnet.ts.net` from the client |
| Connection drops after a DSM or package update | Tailscale package restarted without the firewall rule re-applied | Package Center version, then re-check firewall rules |
| Share opens but is read-only or access denied | SMB permissions, not networking | Shared Folder permissions for the Tailscale user |

## Reproduce the failure from the client side first

Before touching the NAS, confirm exactly where the path breaks. Run these from the remote device, not from a machine on the same LAN.

```bash
# 1. Is the peer visible and what address is assigned?
tailscale status

# 2. Can you reach the NAS over the tunnel at all?
ping -c 3 100.64.0.12

# 3. Is the SMB port open over Tailscale?
nc -vz 100.64.0.12 445

# 4. Does MagicDNS resolve the name?
nslookup nas-name.tailnet.ts.net
```

If step 2 fails, the problem is on the NAS network stack or firewall. If step 2 passes but step 3 fails, SMB is not listening or is bound to the wrong interface. If step 3 passes and the share still will not mount, the issue is authentication or share permissions, not Tailscale.

On the NAS, connect over SSH (Control Panel → Terminal & SNMP → Enable SSH) and check the tunnel and service state:

```bash
# Tailscale interface and address
ip addr show tailscale0

# Tailscale daemon status and recent log
sudo tailscale status
sudo tailscale netcheck

# Is SMB listening on all interfaces?
sudo netstat -tlnp | grep 445

# Firewall rules currently loaded
sudo iptables -L INPUT -n --line-numbers
```

If `netstat` shows `smbd` bound only to the LAN address, Tailscale traffic will never reach it. If `iptables` shows a default DROP with no rule permitting `tailscale0`, that is your culprit. DSM firewall rules are stored in `/etc/synoinfo.conf` and applied at boot; the Tailscale package does not add its own allow rule automatically.

## Confirm the client is not silently using the LAN path

A very common trap: the phone or laptop still has a cached route to the NAS's `192.168.x` address, so the share opens at home and fails on cellular. Disconnect Wi-Fi entirely, enable airplane mode briefly, then reconnect mobile data. Check that the client resolves the NAS to its `100.x` address. If you need a clean test procedure, see [Synology Tailscale Access: Test from Cellular, Not Home Wi-Fi](/guides/synology-tailscale-remote-access/).

If the client is on cellular and the tunnel is up but traffic still fails, the exit node or mobile path may be the issue — [Synology Tailscale Mobile Data: When Exit Node or Cellular Path Fails](/guides/synology-tailscale-remote-access-synology-tailscale-mobile-data-1794652674-1/) covers that case.

## Safe repair steps

Apply fixes one at a time and re-test after each. Do not change firewall and SMB settings in the same pass.

1. **Allow the Tailscale interface through the firewall.** In DSM, open Control Panel → Security → Firewall, edit the active profile, and add a rule permitting all traffic on interface `tailscale0` (or at minimum TCP 445 and 5000–5001 from the `100.64.0.0/10` range). Save and apply.
2. **Confirm SMB is running and bound correctly.** Control Panel → File Services → SMB → Enable SMB service. Over SSH, `sudo synosystemctl restart smbd` and re-check `netstat -tlnp | grep 445`.
3. **Restart the Tailscale package.** Package Center → Tailscale → Stop, then Start. This re-establishes the tunnel and re-applies interface addresses.
4. **Verify MagicDNS on the client.** If the hostname fails but the IP works, flush the client DNS cache and retest. Persistent name failures are covered in [Tailscale DNS Not Resolving: Fix the MagicDNS Name for Your Synology NAS](/guides/synology-tailscale-remote-access-tailscale-dns-not-resolving-1794652334-3/).
5. **Check ACLs if the peer shows as blocked.** A peer that appears in `tailscale status` but cannot pass traffic may be denied by an ACL. See [Synology Tailscale ACL Blocked: Firewall Drops Remote Connection](/guides/synology-tailscale-remote-access-synology-tailscale-acl-blocked-1794652345-6/).

### Verification pass condition

The repair is complete only when all of the following hold from a device on cellular data with Wi-Fi off:

- `tailscale status` lists the NAS as online with a `100.x` address.
- `ping` to that address returns replies.
- `nc -vz <100.x address> 445` reports the port open.
- The share mounts and a file can be listed and opened.

If any step fails, stop and re-check the layer that failed rather than continuing to the next fix.

### Backup and rollback

Before editing firewall rules, export the current profile: Control Panel → Security → Firewall → Export. Save the `.rsc` file off the NAS. If a change breaks LAN access, re-import the exported profile and re-apply. For SMB changes, note the previous settings (Enable SMB, minimum protocol, transport encryption) so you can restore them exactly. If you edited `iptables` manually over SSH, remember those rules do not persist across reboot — a reboot returns the NAS to the DSM-managed state, which is a safe fallback.

## When the problem is bigger than one NAS

If you manage several NAS units, a subnet router, or a mixed LAN, the failure may be in routing rather than a single host. [Tailscale Subnet Router on Synology: When LAN Devices Stay Unreachable](/guides/synology-tailscale-remote-access-tailscale-subnet-router-synology-1794652330-2/) addresses that topology. For environments with multiple sites, VLANs, or strict firewall policies, the [diagnostic kit](/diagnostic-kit/) provides a structured checklist to isolate the failing hop. If you would rather have the configuration reviewed directly, you can [book a consultation](/#consult).

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## FAQ

### Why does Tailscale show connected but my Synology share still times out?

Because "connected" only means the WireGuard tunnel between peers is established. It says nothing about whether the NAS firewall permits traffic on `tailscale0`, whether `smbd` is running, or whether the client is using the Tailscale IP instead of a stale LAN address. Check those three in order.

### Do I need to open port 445 on my router for Tailscale to work?

No. Tailscale traffic travels inside the tunnel and does not require router port forwarding. Opening 445 on the router exposes SMB to the internet and should be avoided. The rule you need is on the NAS firewall, permitting the `tailscale0` interface.

### Why does the share work at home but fail on mobile data?

At home, the client likely reaches the NAS over the LAN using its `192.168.x` address, bypassing Tailscale entirely. On cellular that address is unreachable. Force the client to use the `100.x` Tailscale address or the MagicDNS name, and confirm with `tailscale status` that the peer is online.

### Can a DSM update break Tailscale connectivity?

Yes. DSM updates can reset firewall profiles or restart services in a different order, leaving the Tailscale interface without an allow rule. After an update, re-check Control Panel → Security → Firewall and restart the Tailscale package from Package Center.
