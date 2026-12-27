---
slug: /MEP-24-highly-available-firewalls
title: MEP-24
sidebar_position: 24
---

# Highly Available Firewalls

The firewall of a cluster is a single point of failure. If the machine fails, the cluster is disconnected until a replacement is provisioned, which takes minutes. By default, no replacement is triggered at all, because the health timeout of the [firewall-controller-manager](https://github.com/metal-stack/firewall-controller-manager) (FCM) is disabled.

Running a second firewall does not work today: both announce the same routes with the same path length, the two directions of a connection may pass different firewalls, and a stateful firewall drops connections it has only seen one half of.

This proposal covers [releases#263](https://github.com/metal-stack/releases/issues/263):

1. **Active/passive** as first stage. The fabric performs the failover based on the BGP path length (_firewall distance_), without FCM or any other central component.
2. **Active/active** as second stage and opt-in. Each connection belongs to one of two _slots_, each with its own static outgoing IP. Firewalls pass packets of the other slot to their peer.
3. **No connection state synchronization.** Connections survive a failover through the midstream pickup of the Linux connection tracking.
4. **Shorter BGP timers on the firewalls** to detect silent failures within about three seconds. **BFD** can reduce this to about one second and follows as a later, optional step.

All measurements were made in [labs](#appendix-lab-setup) without real switches and need to be confirmed on real hardware. Stage 1 was implemented and tested end-to-end in the mini-lab, see [results](#results-in-the-mini-lab).

## Current State

The FCM already assigns distances ([firewall-controller-manager#24](https://github.com/metal-stack/firewall-controller-manager/pull/24)): `0` for the active firewall, `1` and `2` for standbys, `3` for a new set during a rolling update. They never reach the network, because the remaining work is still open:

| Pull Request | Assessment |
| :--- | :--- |
| [metal-networker#98](https://github.com/metal-stack/metal-networker/pull/98): AS path prepend | Right approach, but the repository is archived. Port to the [os-installer](https://github.com/metal-stack/os-installer). Does not cover connected routes, see [below](#announcing-the-distance). |
| [firewall-controller#191](https://github.com/metal-stack/firewall-controller/pull/191): apply and report the distance | Needed, has to be rebased. The routing was not verified yet. |
| [metal-hammer#145](https://github.com/metal-stack/metal-hammer/pull/145): distance in `InstallerConfig` | Obsolete, the firewall-controller can pass the distance to the os-installer directly. The metal-hammer only needs the new version of the os-installer. |
| [mini-lab#215](https://github.com/metal-stack/mini-lab/pull/215): FCM in the mini-lab | Obsolete, the `gardener` flavor of the mini-lab contains the FCM as part of every shoot. It needs more machines for a pair of firewalls. |
| [gardener-extension-provider-metal#482](https://github.com/metal-stack/gardener-extension-provider-metal/pull/482): FCM version | To be replaced by the final version. |

The [gardener-extension-provider-metal](https://github.com/metal-stack/gardener-extension-provider-metal) (GEPM) also sets the firewall replicas to a fixed `1`.

Two traffic directions have to be distinguished:

- **Incoming** connections to service IPs are filtered, but **not** translated.
- **Outgoing** connections are translated (SNAT), either to an IP that each firewall acquires automatically, or to the static IPs in `egressRules`, which are configured on **every** firewall.

## Failover Behavior

Today, there is no failover, because clusters run a single firewall and the distance never reaches the network. Unless stated otherwise, the results in this section were measured in a [lab](#appendix-lab-setup) with network namespaces and a pair of firewalls on which the distance was already applied.

### Detection

Interruption in 3 runs per case:

| Event | Without shorter timers and health check | With this MEP |
| :--- | :--- | :--- |
| Planned change of the distance | not measurable | not measurable |
| Both links down | 0.2 - 1.2 s | same |
| Kernel hang | 6.4 - 8.1 s (today's BGP timers `2 8`) | 2.2 - 3.0 s with the [timers](#bgp-timers) `1 3`, later 0.9 s with [BFD](#bfd-later-step) |
| Forwarding broken, BGP still running | **not detected** | 4 - 6 s with the [health check](#local-health-check) (mini-lab, 2 runs) |

### Existing Connections

With `nf_conntrack_tcp_loose=1` (kernel default), Linux adopts an established TCP connection from any packet with a plain ACK. The packet passes the complete rule set as a new connection, so the filter is not bypassed. Result for 40 established connections per case, depending on the SNAT configuration:

| Connection | Result after failover |
| :--- | :--- |
| Incoming, client sends first | all survive |
| Outgoing, different IP per firewall (no `egressRules`, stays the default) | all reset. Without the reset rule below, they **hang** if the remote side silently drops unknown packets |
| Outgoing, same IP, SNAT with `random` (`egressRules`, current configuration) | all reset |
| Outgoing, same IP, SNAT without `random` (`egressRules`, with this MEP) | all survive, because the source port is preserved. |

Consequences:

- A hanging connection is worse than a reset one. Where the outgoing IP changes, the firewall itself must reject unknown outgoing packets from the node network (`ip saddr <node network> tcp flags & (syn|rst) == 0 ct state new reject with tcp reset`). In the lab, this turned all hanging connections into resets. Without the restriction to the node network, the rule would also reset incoming connections when a service sends first.
- A firewall that was only unavailable for a short time still has its old connection table. The TCP windows are outdated when it takes over again, so it dropped the packets as invalid and connections were stuck (every run in the mini-lab). With `nf_conntrack_tcp_be_liberal=1`, they survived. The disadvantage is that packets outside of the TCP window are not dropped anymore.
- If the side that did **not** open the connection sends first after the failover, its packets are dropped until the other side sends something. Applications waiting for data, like watches or message queues, should use short TCP keepalive intervals.

**Flows to service IPs** keep their address and port, so the new firewall adopts them with the next ACK of the client, if the ingress rules still allow it. Until then, packets from the service are dropped. This affects watches and pushes, and can also stall a large download if no ACK of the client reaches the new firewall. UDP behaves alike: packets of the client are accepted as a new flow, replies only afterwards. Downloads and UDP were not tested. During a rolling update with this MEP, the new firewall is ready before the traffic moves, so ACKs in flight should let most downloads continue. After a failure, the interruption from the table above comes first.

### Results in the Mini-Lab

A shoot with one worker and two firewalls, managed by the Gardener. One client opened a new connection to a service IP every 50 ms and kept another one open:

| Event | Interruption of new incoming connections | Open incoming connection |
| :--- | :--- | :--- |
| Active firewall frozen, today's timers `2 8` | 6.8, 7.0 and 8.1 s | survives, stalls for up to 13 s |
| Active firewall frozen, timers `1 3` on the firewalls only | 2.2 - 3.0 s (6 runs, 3 of them over only one leaf switch) | survives, stalls for about 3.5 s |
| Active firewall frozen, detected by BFD | 0.85 - 1.0 s (3 runs) | survives, stalls for up to 1.8 s |
| Frozen firewall returns after 10 s | 0.1 s | survives with `nf_conntrack_tcp_be_liberal=1` |
| Rules deleted on the active firewall, restored, failback after one healthy minute | 1 of 1996 and 3 of 2075 connections failed | survives |
| FRR restarted on the active firewall, failback after one healthy minute | 4 of 1996 connections failed | survives |
| Rolling update of both firewalls (4 runs) | 1 to 19 connections failed, one gap of up to 0.95 s | survives |

Open outgoing connections with a shared outgoing IP, from a pod and from the host network of the worker, survived these events with the same source port, with one exception: one of two open connections broke during a rolling update. The cause is not known and it could not be reproduced: with 200 open outgoing connections, none was lost in two rolling updates, a failover by the health check and the failback. New outgoing connections were interrupted for 1.3 s with BFD and up to 3.5 s with the timers `1 3` when the firewall was frozen, and for up to 6 s when its rules were deleted, because the SNAT is missing until the health check reacts.

A broken path behind the leaf switch is not detected by any of the checks: after a crash of `zebra`, one leaf switch silently dropped all packets to the exit switch, although its BGP sessions were up. The standby firewall lost its connection to the API servers, and outgoing connections of pods broke during a failover. The results above were measured after this was repaired. The tests were repeated in a completely new mini-lab without BFD and with two healthy leaf switches. This was a problem of the community version of SONiC and does not depend on this proposal.

One rolling update got stuck, because the leaf switches rejected the routes of the new firewalls. `bgpd` did not know the prefix lists for their ports, although `vtysh` showed them, so reloading FRR did not repair it. The configuration daemon `mgmtd` of FRR 10.3 had crashed on both switches before. The old firewalls kept the traffic, because they are only replaced after the new ones are healthy. The update finished as soon as the prefix lists were added to `bgpd`. This has to be checked on real switches, because it affects every replacement of a firewall.

### Why No State Synchronization

We evaluated `conntrackd`:

- **Active/active**: unsuitable. The state arrives later than the next packet of the handshake. With a server response time below 0.1 ms, 0 of 6 incoming connections were usable. With 1 ms and more, all were usable, but took about one second each.
- **Failover**: works. It additionally saves connections on which the other side sends first and those with SNAT ports that are not preserved (all 40 survived in each case).

The benefit does not justify another daemon to operate, a protected channel between the firewalls, and replicated connections that bypass changed policies. It can be added later for failover if long-lived connections without keepalives or outgoing UDP traffic require it.

## Stage 1: Active/Passive

The active firewall announces the shortest path and attracts all traffic. The standby is completely configured and announces the same routes with a longer path. If the active firewall fails, nothing has to be promoted.

| `egressRules` | Outgoing IP | Change |
| :--- | :--- | :--- |
| not set | automatically acquired, different per firewall | add the reset rule |
| set | shared by both firewalls | remove `random`, announce the IPs with the distance |

`random` was probably introduced to avoid port clashes. The effect of removing it has to be tested, especially for DNS.

### Announcing the Distance

The open pull request extends the path of routes leaked between VRFs. SNAT IPs are connected routes, so both firewalls would still announce a shared IP with the same length. We propose to extend the path where a VRF exports its routes to EVPN:

```text
router bgp 4200003073 vrf vrf104009
 address-family l2vpn evpn
  advertise ipv4 unicast route-map FIREWALL-DISTANCE
!
route-map FIREWALL-DISTANCE permit 10
 set as-path prepend 4200003073 4200003073
```

The ASN is repeated once per distance. In the lab, this worked for the type-5 routes of leaked and connected networks, and the leaf switch never had to delete a route during a change. FRR applies changes of a route map after 5 seconds by default. With `bgp route-map delay-timer 1`, a change took 1.4 instead of 5.4 seconds.

### Assigning the Distance

> A firewall may only get a distance shorter than or equal to that of another firewall if the other one has confirmed a longer distance or its machine was deleted.

The FCM violates this rule today. If the active firewall loses its connection to the API server for more than two minutes but still forwards traffic, the standby gets distance `0` as well, and both are active. Further changes:

- **No automatic failback.** A firewall starts with distance `8` after boot and applies the assigned one when rules and IPs are configured. For this, a second FRR configuration is stored that replaces the regular one before FRR starts. The FCM does not promote the standby if only the health check fails, so the firewall takes the traffic back after it was healthy for one minute.
- **Restart of FRR.** If only FRR restarts, for example because of its watchdog, the boot configuration is active again. The firewall-controller has to notice this and handle it like a reboot. Otherwise, the firewall stays in the background and reports a wrong distance.
- **Rolling update.** Today, the old set is deleted before the new one gets the shortest distance. New order: new set ready, old set to `8`, new set to `0`, delete old set. Each step waits for confirmation, but at most five minutes, such that a broken firewall can still be replaced.
- **Rack spreading.** The FCM sets placement tags ([MEP-12](../MEP12/README.md)), so both firewalls are placed in different racks if possible.

### Local Health Check

The firewall-controller checks in short intervals that the rule set is loaded, forwarding is enabled, the external default route exists and all interfaces are up. After three failures it sets its own distance to `8`. It does not withdraw the routes, so traffic still flows if the check fails on both firewalls.

The firewall-controller does not restore rules that were deleted at runtime, because it only compares files. The firewall remains in the background until the rules are loaded again.

### BGP Timers

The firewalls use the timers `1 3` instead of `2 8` (os-installer). The hold time of a BGP session is the lower one of both sides, so the leaf switches also use 3 seconds without any change to metal-core. In the mini-lab, no session was lost while the CPU of the firewall was fully loaded for 25 seconds. This has to be observed on real switches with many sessions. 3 seconds is the lowest hold time that BGP allows.

Existing sessions keep their timers until they are established again, so the change becomes effective with new firewalls.

### BFD (Later Step)

A pause of three seconds is acceptable for most applications, and open connections survive. BFD reduces it to about one second, but requires `bfdd` on the switches. The community version of SONiC contains `bfdd`, but does **not start** it.

BFD is therefore not part of the first release. It can be enabled per partition later: in the `FIREWALL` peer group of the leaf switches (metal-core, disabled by default) with the FRR defaults of 3 x 300 ms. The firewalls are already prepared (`bfdd` in the firewall image, BFD for the BGP sessions, UDP port 3784 allowed from `fe80::/64`), so they do not have to be replaced for this. BGP is not affected if only one side has enabled BFD. Unnumbered sessions work between FRR 10.4.1 on the firewall and 10.3 on the community version of SONiC, other versions have to be verified.

### Reload of FRR

Every change of the distance reloads FRR. The reload of the `frr.service` restarts `watchfrr`, which announces to systemd that it is stopping. In the firewall image with systemd 259, systemd therefore kills all FRR daemons two minutes **after each reload**, and the firewall loses its routes for some seconds. This is independent of the distance and affects every change of the FRR configuration. The firewall image has to replace the reload by a call of `frr-reload.py`.

### Further Changes

- **Suricata** ignores connections without handshake by default, `stream.midstream` must be enabled.
- **DNS based policies** (`toFQDNs`): the IP sets are only read from the `fqdnstate` ConfigMap at startup. Every firewall has to merge the entries of the others regularly and before writing, so none get lost. Addresses resolved in the last seconds before a failover may be missing until the next reconciliation.

## Stage 2: Active/Active

With the same distance on both firewalls, ECMP distributes connections over both. For **outgoing** connections this is sufficient, as responses are addressed to the distinct IP of one firewall. **Incoming** connections fail: exit and leaf switches choose a firewall independently, so the response may take the other one.

| Option for incoming connections | Assessment |
| :--- | :--- |
| Slots | **Proposed** |
| ECMP only | Works only with a symmetric hash and the same seed and next hop order on all switches (40 of 40). With different seeds, 20 to 24 of 40 connections worked, with reversed next hops none. The [SONiC hash design](https://github.com/sonic-net/SONiC/blob/master/doc/hash/hash-design.md) mentions no symmetric hash. |
| Midstream pickup | Never adopts a SYN-ACK. If it is explicitly allowed, the ACK of the client fails at the first firewall (0 of 8). |
| State synchronization | Too slow, see [above](#why-no-state-synchronization). |
| Stateless filtering of incoming connections | Works without detour (40 of 40) and is the **fallback**. Only checks addresses, ports and flags, so a compromised worker can send arbitrary ACK or UDP packets from open service ports. |
| SNAT to an address of the firewall | Services lose the client IP. |

### Slots

A slot consists of one half of all remote addresses, one static outgoing IP per external network, and an owner. Both firewalls calculate the slot from the remote address, so both directions of a connection belong to the same slot:

```text
chain prerouting_slot {
  type filter hook prerouting priority raw; policy accept;
  iifname "vlan3981"   meta mark set jhash ip daddr mod 2 seed 0x2a offset 1
  iifname "vlan104009" meta mark set jhash ip saddr mod 2 seed 0x2a offset 1
  # only while the peer is alive, 2 is the slot of the peer
  meta mark 2 notrack
}
```

Packets of the own slot are handled as usual. Packets of the other slot are routed to the peer (`ip rule fwmark 2`), which applies the complete rule set:

```text
request:   client ──> exit switch ──> firewall 1 (owner) ──────────────> worker
response:  worker ──> leaf switch ──> firewall 2 ──> firewall 1 (owner) ──> client
```

ECMP still distributes the load, the hash only determines the owner. `symhash` cannot be used, because the kernel calculates it with a random key per host.

The outgoing IP is selected by the slot as well. Both IPs are configured on both firewalls, the owner announces its IP with distance `0`, the peer with `1`. This keeps the outgoing IP stable when the number of firewalls changes. With ECMP only, 19 of 40 outgoing connections were reset when a second firewall joined, with slots none.

### Failover of a Slot

The routes of the failed firewall are withdrawn. The firewall-controller of the remaining one notices the missing route to its peer, removes the rule for passing on packets, and handles both slots. As outgoing IP and port stay the same, connections are adopted in both directions: all 40 incoming and all 40 outgoing connections survived the failure and the return of a firewall. After its return, the firewall takes back its slot.

### Allocation of the IPs

Without `egressRules`, the GEPM allocates two static IPs per external network with SNAT and tags them with the existing egress tag and the slot. They are shown in the `InfrastructureStatus`, are not changed by rolling updates and are released with the cluster. With `egressRules`, at least two IPs are required.

### Limits

- **Takeover depends on the firewall-controller** of the remaining firewall. Until it removes the rule, packets of the failed slot are lost. It must react to route changes from the kernel instead of polling, and check the peer when it starts.
- **Throughput** increases only by about a third, as half of the packets take the detour. One firewall must still be able to carry the full load. Using slots only for incoming connections would avoid the detour for outgoing ones, but reset them when a firewall fails, returns or is replaced.
- **Distribution** is uneven if most traffic comes from one address, for example a proxy.
- **ICMP errors** come from routers and may reach the wrong firewall. This has to be solved for path MTU discovery, for example by using the address in the embedded packet.
- **`toFQDNs`** cannot be used until the firewalls exchange the DNS state directly, as the ConfigMap is too slow.
- **Traffic between external networks** (DMZ) needs a defined remote side.
- **Suricata** must only inspect packets of the own slot.
- The policy route to the peer was not tested with VRFs and EVPN.

## API Changes

```yaml
apiVersion: metal.provider.extensions.gardener.cloud/v1alpha1
kind: InfrastructureConfig
firewall:
  replicas: 2         # new: 1 (default) or 2
  mode: ActiveActive  # new: ActivePassive (default) or ActiveActive
  egressRules:        # optional
    - networkID: internet
      ips: [203.0.113.10, 203.0.113.11]
```

The `FirewallDeployment` gets the field `mode` and the `Firewall` the field `slot`. Cluster API uses the `FirewallDeployment` directly once [MEP-16](../MEP16/README.md) is implemented. The metal-apiserver is not changed.

## Impact on Users

- High availability is opt-in and requires a second machine.
- Clusters with one firewall benefit from shorter interruptions during rolling updates and resets instead of hanging connections.
- Active/active requires two additional public IPv4 addresses per external network. Enabling it changes the outgoing IPs, unless they are provided as `egressRules`.
- Outgoing UDP traffic may get a new mapping after a failover.
- Accepting packets outside of the TCP window (`nf_conntrack_tcp_be_liberal`) applies to all firewalls.
- `replicas: 2` must be rejected for firewall images without support for the distance.

## Roadmap

1. **Distance**: port the pull requests, export route map, assignment and rolling update in the FCM. The os-installer has to be released first, followed by metal-hammer, firewall-controller and metal-images, then FCM and GEPM.
2. **Connections**: reset rule, SNAT without `random`, Suricata, FQDN state.
3. **Detection**: BGP timers and health check.
4. **Release of active/passive**: `replicas` in GEPM, documentation, automated failover test in the mini-lab.
5. **Proof of concept for active/active**: slots with VRFs and EVPN, ICMP errors, duration of the takeover (also with a stopped firewall-controller), throughput, comparison with stateless filtering.
6. **Active/active**: slots in firewall-controller and FCM, IP allocation in GEPM, exchange of the FQDN state.
7. **BFD** (optional, independent of active/active): start of `bfdd` on SONiC, activation per partition in metal-core.

Non-goals are more than two active firewalls and failover between partitions or zones.

## Open Questions

- Should clusters with active/passive get a shared static IP automatically, so that outgoing connections survive?
- Are two additional public IPv4 addresses per cluster and external network acceptable?
- Can `random` be removed for clusters with a high connection rate?
- Do flowtables ([firewall-controller#158](https://github.com/metal-stack/firewall-controller/pull/158)) work with the failover, if this is picked up again?

## Appendix: Lab Setup

- **Mini-lab**: flavor `gardener_ha` with five virtual machines, two leaf switches with the community version of SONiC, Gardener 1.150 and Kubernetes 1.34. All components of stage 1 were built from local branches. A frozen firewall was simulated by pausing its virtual machine. Both switches are in the same rack, so rack spreading was not tested. UDP, IPv6, policies with `toFQDNs` and real network interfaces were not tested either.

- **Connections** (Linux 7.3.9, nftables 1.1.7, conntrackd 1.4.8): client, server and two firewalls in network namespaces, with rules modelled after the firewall-controller. Failures, route changes and rule changes were scripted, so the results exclude the detection time. Unless stated otherwise, the opening side sent first. A connection counts as hanging if nothing was received within 8 to 12 seconds. Only TCP over IPv4 was tested. A returning firewall still had its old connection table.
- **ECMP**: multipath routes with a hash over addresses and ports. Different switches were simulated with different hash seeds. The hash of Linux is symmetric, an asymmetric one was not tested.
- **Routing** (FRR 10.4.1): two routers connected to both firewalls with unnumbered eBGP and `frr defaults datacenter`, without EVPN. The announcement of the distance was tested separately with EVPN, VRFs and VXLAN on one leaf modelled after the metal-core configuration. The value is the longest gap between responses to UDP probes sent every 10 ms.
