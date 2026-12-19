---
title: "Synology Tailscale ACL Blocked: Why the Firewall Drops the Connection"
description: "Trace a Synology Tailscale ACL block from tailscaled logs and firewall counters, then apply a minimal, reversible repair and verify it from cellular data."
seo_title: "Synology Tailscale ACL Blocked: Firewall Drops Remote Access"
seo_description: "Trace a Synology Tailscale ACL block from tailscaled logs and firewall counters, then apply a minimal, reversible repair and verify it from cellular data."
keywords:
  - "synology tailscale acl blocked"
date: "2026-11-15T19:05:58+08:00"
publishDate: "2026-11-15T19:05:58+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access"
category_slug: "remote-access"
---

A remote client shows the NAS as connected in Tailscale, but every SMB, DSM, or SSH attempt stalls or resets. When the connection dies at the packet level rather than at login, the usual cause is a **synology tailscale acl blocked** condition: the Tailscale ACL policy denies the flow, or the Synology firewall drops the tailscale0 interface before the ACL is even consulted. Both produce the same user-visible symptom, so the first job is to find out which layer is discarding traffic.

## Quick triage: which layer is dropping the packet

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `tailscale ping` succeeds, TCP 445/5001 times out | Synology firewall dropping `tailscale0` | DSM Control Panel > Security > Firewall, interface rules |
| `tailscale ping` fails with "not permitted" or no reply | Tailscale ACL denies the flow | Admin console > Access Controls, policy tester |
| Works on home Wi-Fi, fails on cellular | ACL or firewall rule scoped to a subnet, not the tailnet | Compare source IP in `tailscale status` on both paths |
| Connection drops after a package update | Firewall rule order or interface name changed | `iptables -L -v -n` counters on the NAS |
| Only one user or device is blocked | ACL `src`/`dst` selector mismatch | Policy tester with that exact user and tag |

## Reproduce the failure and read the evidence

Work from the remote client first, then from the NAS over SSH. Keep a note of the exact timestamp so log lines can be matched.

On the client, confirm the peer is reachable at the Tailscale layer:

```bash
tailscale status
tailscale ping <nas-tailscale-ip>
tailscale ping --tcp 445 <nas-tailscale-ip>
```

A plain `tailscale ping` that returns a reply proves the WireGuard tunnel and the ACL both allow ICMP or the ping path. A `--tcp` ping that fails while the plain ping succeeds points at the Synology firewall or at a service not listening. If the plain ping itself returns "not permitted", the ACL is the blocker and the NAS firewall is not involved.

On the NAS, over SSH as an administrator:

```bash
sudo tailscale status
sudo tailscale ping <client-tailscale-ip>
sudo iptables -L INPUT -v -n | head -40
sudo iptables -L ts-input -v -n
sudo journalctl -u tailscaled --since "10 minutes ago" | tail -50
```

Read the packet counters in the `INPUT` chain. A rule with a rising drop counter on `tailscale0` is the Synology firewall. On DSM 7 the firewall is managed by `synofirewall`, and its rules are visible in `/usr/syno/etc/firewall.d/` and through Control Panel > Security > Firewall > Edit Rules. The `ts-input` chain belongs to Tailscale itself; drops there usually mean the local tailnet policy or a `--shields-up` style setting, not DSM.

If the counters are all zero and the client still fails, check whether the service is listening on the Tailscale address rather than only on the LAN address:

```bash
sudo netstat -tlnp | grep -E ':(445|5001|22)\b'
```

A listener bound to `192.168.1.x` only will not answer on `100.x.y.z`, and no ACL change will fix that. That case is covered in [Synology Tailscale Not Connecting: Connected but NAS Share Unreachable](/guides/synology-tailscale-remote-access-synology-tailscale-not-connecting-1794645908-1/).

## Confirm whether the ACL or the firewall is responsible

Open the Tailscale admin console, go to Access Controls, and use the policy tester with the client's user or tag as source and the NAS's tag or IP as destination, port 445 and 5001. The tester reports the matching rule or the implicit deny. If it reports a deny, the fix belongs in the policy file, not on the NAS.

A minimal policy that permits a tagged admin device to reach the NAS on file and DSM ports looks like this:

```json
{
  "tagOwners": { "tag:nas": ["autogroup:admin"] },
  "acls": [
    { "action": "accept", "src": ["tag:admin"], "dst": ["tag:nas:445,5001,22"] }
  ]
}
```

Two mistakes account for most denials. First, a device that carries no tag and no matching user group falls through to the default deny. Second, a rule written for `192.168.1.0/24` does not cover the `100.64.0.0/10` tailnet address, so a client on cellular that reaches the NAS by its Tailscale IP is denied even though the same rule works at home. If LAN devices behind the NAS are also unreachable, the problem is usually the subnet route rather than the ACL; see [Tailscale Subnet Router on Synology: When LAN Devices Stay Unreachable](/guides/synology-tailscale-remote-access-tailscale-subnet-router-synology-1794652330-2/).

## Safe repair, verification, and rollback

Back up before changing anything. Export the ACL policy from the admin console with the download button, and copy the DSM firewall configuration:

```bash
sudo cp -a /usr/syno/etc/firewall.d /root/firewall.d.bak.$(date +%F)
sudo iptables-save | sudo tee /root/iptables.bak.$(date +%F) > /dev/null
```

Repair in this order, changing one layer at a time.

1. Fix the ACL first. Add the missing `src` selector or the missing port, save the policy, and re-run the policy tester. Do not touch the NAS firewall yet.
2. If the ACL already accepts the flow, edit the DSM firewall rule for `tailscale0` in Control Panel > Security > Firewall. Place the allow rule above any broad deny rule, because DSM evaluates rules top to bottom.
3. Restart the Tailscale package only if the interface did not come back after a rule change: `sudo synopkg restart Tailscale`.

Verification pass condition: from a client on cellular data with Wi-Fi disabled, `tailscale ping --tcp 445 <nas-tailscale-ip>` returns a reply, the SMB share mounts, and the `INPUT` chain drop counter for `tailscale0` stays unchanged across three connection attempts. All three must hold; a successful ping alone is not enough.

Rollback: restore the firewall directory and reload, then re-import the previous ACL file in the admin console.

```bash
sudo rm -rf /usr/syno/etc/firewall.d
sudo cp -a /root/firewall.d.bak.<date> /usr/syno/etc/firewall.d
sudo synosystemctl restart pkgctl-firewall
```

If the NAS becomes unreachable after a firewall change, connect from the LAN and repeat the restore. Keep the backup on a share you can reach without Tailscale.

## What to check when the block returns after an update

Package updates can rewrite firewall rules or reorder them, and a policy change in the admin console takes effect on the next map update rather than instantly. If the block reappears after an upgrade, compare the current rule list against your saved `iptables` backup and check whether the `tailscale0` rule moved below a deny. The sequence for that scenario is documented in [Tailscale Synology Connection Timeout After an Update: Diagnose and Recover](/guides/synology-tailscale-remote-access-tailscale-synology-connection-timeout-1794660601-1/).

For environments with multiple subnets, several tagged devices, or a mix of DSM firewall rules and tailnet policy, the interaction is easier to map with the checks in the [diagnostic kit](/diagnostic-kit/). If you would rather have the policy and firewall reviewed against your topology, you can [book a session](/#consult).

![A phone on cellular data opening a Synology share through Tailscale](/images/service-detail-960.webp "Synology Tailscale cellular access test")

## FAQ

### Does a Tailscale ACL block show up in the Synology firewall log?
No. ACL denials happen inside the Tailscale coordination layer and appear in the admin console and in `tailscaled` logs, not in DSM firewall logs. A DSM firewall drop appears in Control Panel > Log Center and as a rising counter in `iptables -L INPUT -v -n`.

### Why does the NAS work on Wi-Fi but fail on cellular data?
The source address changes. On Wi-Fi the client may reach the NAS by its LAN IP, which matches a subnet-based rule; on cellular it uses the `100.x` tailnet address, which the same rule does not cover. Check the policy tester with the tailnet address as destination.

### Can I allow Tailscale traffic without opening the DSM firewall to everything?
Yes. Create a rule scoped to the `tailscale0` interface and the specific ports you need, such as 445, 5001, and 22, and place it above any general deny rule. Interface-scoped rules do not expose the NAS on the LAN.

### I changed the ACL and nothing happened. Why?
Policy changes propagate on the next map update, which can take a short while, and the client must re-fetch it. Run `tailscale status` on the client to confirm the peer list refreshed, then retest. If the tester still shows a deny, the rule syntax or selector is wrong.
