---
title: "Tailscale Exit Node on Synology: Mobile Data Works, Exit Node Doesn't"
description: "Diagnose why a Synology Tailscale exit node fails on mobile data: check advertisement, IP forwarding, firewall rules, and roll back safely."
seo_title: "Tailscale Exit Node Synology: Fix Exit Node That Won't Route Traffic"
seo_description: "Diagnose why a Synology Tailscale exit node fails on mobile data: check advertisement, IP forwarding, firewall rules, and roll back safely."
keywords:
  - "tailscale exit node synology"
date: "2026-11-15T19:05:58+08:00"
publishDate: "2026-11-15T19:05:58+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

When you enable a **tailscale exit node synology** setup, phones on cellular data often connect to the tailnet but still browse through their carrier path. The most common root cause is that the exit node is advertised in the admin console but not actually forwarding traffic on the NAS, usually because IP forwarding is disabled or the Synology firewall drops the forwarded packets. This guide walks through confirming the failure, isolating the layer, and repairing it without breaking remote access to your shares.

## Quick triage: which layer is failing

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Phone shows exit node selected but public IP is still the carrier's | Exit node not advertising or not approved in the tailnet | `tailscale status` on the NAS and the exit node toggle in the admin console |
| Exit node appears in the client list but traffic stalls | IPv4 forwarding disabled on the NAS | `sysctl net.ipv4.ip_forward` over SSH |
| Some sites load, others time out through the exit node | Synology firewall dropping forwarded or DNS traffic | Firewall rules for the Tailscale interface and UDP 41641 |
| Exit node works on Wi-Fi but not on cellular | Carrier blocking or client-side route preference | Test the same phone on a different cellular network |
| NAS shares unreachable after enabling exit node | Exit node route overriding local subnet route | `tailscale status` and the client's `--exit-node` setting |

## Confirm the failure before changing anything

Start by reproducing the problem in a controlled way. On the phone, disconnect Wi-Fi, enable cellular data, and confirm the exit node is selected in the Tailscale app. Then check the public IP the phone reports. If it matches your home or office WAN IP, the exit node is working. If it matches the carrier's IP, traffic is not being routed through the NAS.

On the NAS, open Control Panel > Terminal & SNMP and enable SSH if it is not already on. Connect and run:

```bash
ssh admin@192.168.1.50
sudo tailscale status
sudo tailscale ip -4
sysctl net.ipv4.ip_forward
sysctl net.ipv6.conf.all.forwarding
```

The `tailscale status` output should list the NAS as an exit node and show the phone as a peer. If the NAS is not listed as an exit node, the advertisement never reached the tailnet. If `net.ipv4.ip_forward` returns `0`, the kernel is not forwarding packets and the exit node cannot work regardless of what the admin console shows.

Check the Tailscale service log for advertisement errors:

```bash
sudo tailscale debug prefs | grep -i exit
sudo journalctl -u tailscaled --no-pager | tail -n 50
```

On DSM 7 the package logs are also available under `/var/log/messages` and the package's own log directory. Look for lines mentioning `exit node`, `forwarding`, or `netfilter`.

## Isolate the layer

Work through the layers in order so you do not change three things at once.

1. **Advertisement layer.** In the Tailscale admin console, open the NAS machine and confirm the exit node toggle is on and approved. If the NAS is not advertising, re-run `sudo tailscale up --advertise-exit-node` and approve it in the console.
2. **Forwarding layer.** If `net.ipv4.ip_forward` is `0`, enable it and persist it. On DSM, add `net.ipv4.ip_forward=1` to `/etc/sysctl.conf` or use a scheduled task that runs `sysctl -w net.ipv4.ip_forward=1` at boot. Reboot and confirm the value survives.
3. **Firewall layer.** Open Control Panel > Security > Firewall. The Tailscale interface (`tailscale0`) must be allowed to forward traffic, and UDP 41641 must be reachable for direct connections. If you have custom rules, check that they do not drop forwarded packets. A firewall that blocks the Tailscale interface will let the client connect but silently drop exit node traffic, which matches the symptom of a connected phone with no routed traffic.
4. **Client layer.** On the phone, toggle the exit node off and on, then force-quit the Tailscale app. Some clients cache the previous route until the tunnel is re-established.
5. **Carrier layer.** If the exit node works on Wi-Fi but not on cellular, test a different carrier or a different phone. Some carriers block or throttle certain UDP traffic, which affects direct connections but not the exit node route itself.

If the NAS shares become unreachable after you enable the exit node, the exit node route is likely overriding the local subnet route. Check the client's route table and confirm the exit node is not set to `--exit-node-allow-lan-access=false` when you need local access. This is a common source of confusion when the same phone needs both the exit node and a local NAS share.

## Safe repair and verification

Make changes one at a time and verify after each.

**Backup first.** Before editing firewall rules or sysctl settings, export the current state:

```bash
sudo cp /etc/sysctl.conf /etc/sysctl.conf.bak
sudo iptables-save > /tmp/iptables-before.rules
sudo tailscale debug prefs > /tmp/tailscale-prefs-before.json
```

On DSM, also note the current firewall profile in Control Panel > Security > Firewall so you can restore it from the GUI if needed.

**Repair sequence.**

1. Enable IPv4 forwarding and persist it.
2. Re-advertise the exit node and approve it in the admin console.
3. Add or adjust firewall rules to allow the Tailscale interface and UDP 41641.
4. Restart the Tailscale package from Package Center or with `sudo synopkg restart Tailscale`.
5. Re-test from the phone on cellular data.

**Verification pass condition.** The repair is complete when all of the following are true:

- `sysctl net.ipv4.ip_forward` returns `1` after a reboot.
- `tailscale status` on the NAS shows the exit node advertised and the phone as a peer.
- The phone on cellular data reports a public IP matching your WAN IP when the exit node is selected.
- NAS shares remain reachable when the exit node is off, and the exit node route does not break local access when it is on.

If any of these fail, revert the last change and re-check the layer you just modified.

**Rollback.** Restore the saved files and firewall profile:

```bash
sudo cp /etc/sysctl.conf.bak /etc/sysctl.conf
sudo iptables-restore < /tmp/iptables-before.rules
sudo synopkg restart Tailscale
```

Then re-approve or disable the exit node in the admin console as needed.

## FAQ

### Why does my Synology exit node work on Wi-Fi but not on cellular data?

Wi-Fi and cellular use different client paths. On Wi-Fi the phone may already be on the same LAN as the NAS, so traffic reaches it directly and the exit node is not exercised. On cellular, the phone must route through the tailnet, which exposes forwarding and firewall problems that Wi-Fi hides. Test on cellular with Wi-Fi off to confirm.

### Do I need to enable IP forwarding on Synology for a Tailscale exit node?

Yes. An exit node forwards packets between the Tailscale interface and the NAS's default route. If `net.ipv4.ip_forward` is `0`, the kernel drops those packets and the client connects but gets no routed traffic. Enable it and persist it across reboots.

### Why does the exit node show as connected but websites time out?

This usually means the Tailscale tunnel is up but forwarded packets are being dropped by the Synology firewall or by a missing route. Check the firewall rules for the Tailscale interface, confirm UDP 41641 is allowed, and verify the NAS has a working default gateway. A firewall that blocks forwarded traffic produces exactly this symptom.

### Can I use the exit node and still reach my NAS shares?

Yes, but the client must allow LAN access. If the exit node is set to block local network access, shares on the same subnet become unreachable. Toggle the LAN access option in the Tailscale client or adjust the exit node settings so local routes are preserved.

## When to escalate

If you have confirmed advertisement, forwarding, firewall rules, and client settings and the exit node still fails, the problem may be in the tailnet ACLs or in a complex network topology. Review the [Synology Tailscale ACL blocked guide](/guides/synology-tailscale-remote-access-synology-tailscale-acl-blocked-1794652345-6/) for policy-level drops, and the [Synology firewall blocking Tailscale guide](/guides/synology-tailscale-remote-access-synology-firewall-tailscale-1794652338-4/) for rule ordering issues. For multi-site setups or unusual carrier behavior, the [diagnostic kit](/diagnostic-kit/) provides a structured capture process. If you need help interpreting the results, you can [request a consultation](/#consult).

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

For related symptoms, see the [mobile data and exit node guide](/guides/synology-tailscale-remote-access-synology-tailscale-mobile-data-1794652674-1/) and the [connected but NAS share unreachable guide](/guides/synology-tailscale-remote-access-synology-tailscale-not-connecting-1794645908-1/).
