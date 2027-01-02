---
slug: /MEP-24-active-passive-firewalls
title: MEP-24
sidebar_position: 24
---

# Active/Passive Firewalls

The firewall of a cluster is a single point of failure. If the machine fails, the cluster is disconnected until a replacement is provisioned, which takes minutes. By default, no replacement is triggered at all, because the health timeout of the [firewall-controller-manager](https://github.com/metal-stack/firewall-controller-manager) (FCM) is disabled.

Running a second firewall does not work today: both announce the same routes with the same path length, the two directions of a connection may pass different firewalls, and a stateful firewall drops connections it has only seen one half of.

This proposal adds a second firewall in standby, see [releases#263](https://github.com/metal-stack/releases/issues/263):

1. **Failover by the fabric.** One firewall carries all traffic, the other one is ready to take over. The switches choose the firewall based on the BGP path length (_firewall distance_), without FCM or any other central component.
2. **No connection state synchronization.** Connections survive a failover through the midstream pickup of the Linux connection tracking. Outgoing connections only survive if static [outgoing IPs](#outgoing-ip) are configured with `egressRules`, otherwise they are reset.
3. **Shorter BGP timers on the firewalls** to detect silent failures within about three seconds.

Distributing the traffic over several active firewalls is not part of this proposal.

The proposal was implemented and tested with `egressRules` in the [mini-lab and on real hardware](#appendix-tests).

## Current State

The FCM already assigns distances ([firewall-controller-manager#24](https://github.com/metal-stack/firewall-controller-manager/pull/24)): `0` for the active firewall, `1` and `2` for standbys, `3` for a new set during a rolling update. They never reach the network, because the remaining work was not finished:

| Pull Request | Assessment |
| :--- | :--- |
| [metal-networker#98](https://github.com/metal-stack/metal-networker/pull/98): AS path prepend | Right approach, but the repository is archived. Port to the [os-installer](https://github.com/metal-stack/os-installer). Does not cover connected routes, see [below](#announcing-the-distance). |
| [firewall-controller#191](https://github.com/metal-stack/firewall-controller/pull/191): apply and report the distance | Needed, has to be rebased. The routing was not verified yet. |
| [metal-hammer#145](https://github.com/metal-stack/metal-hammer/pull/145): distance in `InstallerConfig` | Obsolete, the firewall-controller can pass the distance to the os-installer directly. The metal-hammer only needs the new version of the os-installer. |
| [mini-lab#215](https://github.com/metal-stack/mini-lab/pull/215): FCM in the mini-lab | Obsolete, the `gardener` flavor of the mini-lab contains the FCM as part of every shoot. It needs more machines for a pair of firewalls. |
| [gardener-extension-provider-metal#482](https://github.com/metal-stack/gardener-extension-provider-metal/pull/482): FCM version | To be replaced by the final version. |

The [gardener-extension-provider-metal](https://github.com/metal-stack/gardener-extension-provider-metal) (GEPM) also sets the firewall replicas to a fixed `1`.

Three kinds of traffic have to be distinguished:

- **Incoming** connections to service IPs are filtered, but **not** translated.
- **Outgoing** connections of the cluster are translated (SNAT), either to the ephemeral IP that each firewall acquires automatically, or to the static IPs in `egressRules`, which are configured on **every** firewall.
- **Connections of the firewall itself**, mainly from the firewall-controller to the API server, always need an IP that belongs to this firewall only, see [below](#outgoing-ip).

## Failover Behavior

Today, there is no failover, because clusters run a single firewall and the distance never reaches the network. The following results were measured in [labs](#appendix-tests) and in the demo rack of metal-stack, which has real servers and SONiC switches.

### Detection

| Event | Without shorter timers and health check (lab) | With this MEP (lab) | With this MEP (demo rack) |
| :--- | :--- | :--- | :--- |
| Planned change of the distance | not measurable | not measurable | - |
| Power off | - | - | 0.3 s |
| One link down | - | - | 1.3 s |
| Both links down | 0.2 - 1.2 s | same | 0.9 s |
| Kernel hang or crash | 6.4 - 8.1 s (today's BGP timers `2 8`) | 2.2 - 3.0 s with the [timers](#bgp-timers) `1 3` | 3.2 s |
| Forwarding broken, BGP still running | **not detected** | 4 - 6 s with the [health check](#local-health-check) | 4.2 s |
| Restart of FRR | - | - | 0.25 s |
| Rolling update of both firewalls | - | up to 0.95 s for new connections | up to 1.0 s for new connections |

### Existing Connections

With `nf_conntrack_tcp_loose=1` (kernel default), Linux adopts an established TCP connection from any packet with a plain ACK. The packet passes the complete rule set as a new connection, so the filter is not bypassed:

| Connection | Result after failover |
| :--- | :--- |
| Incoming, client sends first | all survive |
| Outgoing, different IP per firewall (no `egressRules`, stays the default) | all reset. Without the reset rule below, they **hang** if the remote side silently drops unknown packets |
| Outgoing, same IP, SNAT with `random` (`egressRules`, current configuration) | all reset |
| Outgoing, same IP, SNAT without `random` (`egressRules` and two firewalls, with this MEP) | all survive, because the source port is preserved. Pods need a [change on the workers](#connections-of-pods). |

Consequences:

- A hanging connection is worse than a reset one. Where the outgoing IP changes, the firewall itself must reject unknown outgoing packets from the node network (`ip saddr <node network> tcp flags & (syn|rst) == 0 ct state new reject with tcp reset`).
- A firewall that was only unavailable for a short time still has its old connection table. The TCP windows are outdated when it takes over again, so it drops the packets as invalid. With `nf_conntrack_tcp_be_liberal=1`, the connections survive, but packets outside of the TCP window are not dropped anymore.
- If the side that did **not** open the connection sends first after the failover, its packets are dropped until the other side sends something. Applications waiting for data, like watches or message queues, should use short TCP keepalive intervals.

#### Connections of Pods

Open outgoing connections of **pods** need one more change, on the workers. A worker uses both of its ports equally, as long as both leaf switches announce the same path length. When the traffic moves to another firewall, one leaf switch learns the new path a moment earlier, or announces a longer path permanently. The worker then only uses one port. Calico masquerades the connections of pods on the worker, and Linux drops masqueraded connections when their interface changes. Connections of pods with `hostNetwork` and incoming connections are not affected.

In the mini-lab, this happened in a **planned** rolling update of a pair with `egressRules`: of 200 connections from 8 pods, all 125 that used the affected port were lost. In the demo rack, it occurred after a failed link and a power off.

The path length is not relevant for a worker, because both leaf switches reach the active firewall. With `bgp bestpath as-path ignore` in the FRR configuration of the workers, the route did not change anymore, and none of the 200 connections was lost in a rolling update and a failover. This is implemented in [os-installer#22](https://github.com/metal-stack/os-installer/pull/22), independent of this proposal, because clusters with one firewall are affected as well: if their firewall loses one of its two links, connections of pods are lost today. Existing workers only get the change when they are replaced. If a link or a leaf switch fails, the connections that used it are still lost.

This also applies to connections to service IPs, for example watches or large downloads: the new firewall adopts them with the next ACK of the client. UDP behaves alike, but was not tested.

### Why No State Synchronization

We evaluated `conntrackd`. It works and additionally saves connections on which the other side sends first and those with SNAT ports that are not preserved. This does not justify another daemon to operate, a protected channel between the firewalls, and replicated connections that bypass changed policies. It can be added later if required.

## Design

The active firewall announces the shortest path and attracts all traffic. The standby is completely configured and announces the same routes with a longer path. If the active firewall fails, nothing has to be promoted.

### Outgoing IP

| `egressRules` | Outgoing IP | Open outgoing connections after a failover | Change |
| :--- | :--- | :--- | :--- |
| not set | ephemeral, different per firewall | are reset | add the reset rule |
| set | static, shared by both firewalls | survive, for pods with a [change on the workers](#connections-of-pods) | remove `random` with two firewalls, announce the IPs with the distance |

This is also how firewalls get their IPs today. `egressRules` only support IPv4. IPv6 is not translated anymore: the os-installer masqueraded it until now, and announces the node networks to the external networks instead. So, open outgoing IPv6 connections also survive without `egressRules`. No static IP is allocated automatically. Clusters that need stable outgoing connections or a fixed outgoing IP, for example for an allowlist, should configure `egressRules`.

The outgoing IP of the cluster (SNAT address) must not be confused with the firewall's own IP:

| | SNAT address | Own IP of the firewall |
| :--- | :--- | :--- |
| Used by | connections of the cluster | connections of the firewall itself: firewall-controller to the API server, updates of the Suricata rules, VPN |
| Without `egressRules` | the own IP of the active firewall | ephemeral, acquired by each firewall |
| With `egressRules` | static, the same on both firewalls | ephemeral, acquired by each firewall |
| Responses arrive at | the active firewall | always this firewall, also in standby |

The standby has to reach the API server as well, to report its state and to receive a new distance. With a shared IP as its only address, the responses would arrive at the active firewall. So, a shared SNAT address can only be used **in addition** to the own IP, never instead of it. This is already the case today, because each firewall acquires an ephemeral IP regardless of `egressRules`.

With `egressRules`, both IPs are configured on the same interface, and Linux uses the one that was added first for the connections of the firewall. This is the own IP, because it is configured at boot. It has to be checked that the order cannot change at runtime.

`random` was introduced because of [firewall-controller#180](https://github.com/metal-stack/firewall-controller/issues/180): without it, the firewall keeps the source port that the node has chosen. If many nodes open many connections to the same backend, they reuse the same port too early, and the backend or a firewall in between drops the new connection. It was added to the base rules in [metal-networker#107](https://github.com/metal-stack-attic/metal-networker/pull/107) and to `egressRules` in [firewall-controller#182](https://github.com/metal-stack/firewall-controller/pull/182).

Therefore, `random` is only removed for `egressRules` of clusters with two firewalls. For this, the FCM passes the number of replicas to the firewall-controller. Clusters with a single firewall keep `random`, so their open outgoing connections are still reset during a rolling update. The base rules keep it as well, because their connections cannot survive a failover anyway. With two firewalls, the problem can occur again. This has to be tested with many nodes and connections to one backend, and with DNS.

Several IPs in an egress rule help against this, if the rule is changed for two firewalls:

- Today, the IP is chosen by a hash of the destination IP and the source port. Without `random`, nodes that use the same port for the same backend would also get the same IP, so further IPs would not provide more ports. The IP of the node has to be part of the hash.
- nftables uses a different random seed on every firewall. The standby would choose another IP for the same connection, and the connection would be lost. Both firewalls have to use the same fixed seed.

This only works for TCP. With several IPs, the rule does not match UDP, which is already the case today.

### Announcing the Distance

The open pull request extends the path of routes leaked between VRFs. SNAT IPs are connected routes, so both firewalls would still announce a shared IP with the same length. We propose to extend the path where a VRF exports its routes to EVPN:

```text
router bgp 4200003073 vrf vrf104009
 address-family l2vpn evpn
  advertise ipv4 unicast route-map FIREWALL-DISTANCE
!
route-map FIREWALL-DISTANCE permit 10
 set as-path prepend 4200003073 4200003073 4200003073 4200003073 4200003073
```

The example shows a standby with distance `1`. The ASN is repeated five times per distance, see [below](#distance-step). The leaf switches never have to delete a route during a change. With `bgp route-map delay-timer 1`, FRR applies a change after one second instead of five.

### Distance Step

One additional hop per distance is only sufficient if both firewalls are in the same rack. Otherwise, a leaf switch next to the standby prefers the standby although its path was extended, and the two directions of a connection use different firewalls.

The worst case is a server and its destination, for example another firewall, that are both in the rack of the standby. The path through the active firewall crosses the fabric twice, the path through the standby stays in the rack. These are the AS paths on the leaf switch of this rack:

| Location of the firewalls | Path through the active firewall | Path through the standby |
| :--- | :--- | :--- |
| Different racks | `spine leaf1 ACTIVE leaf1 spine leaf2 destination` (7) | `STANDBY leaf2 destination` (3) |
| Different pods with super-spines | `spine2 super spine1 leaf1 ACTIVE leaf1 spine1 super spine2 leaf3 destination` (11) | `STANDBY leaf3 destination` (3) |

With 4 or 8 additional hops, both paths have the same length and the standby can still be chosen. So, 5 or 9 are required. For example, with 8 hops between two pods, the active firewall drops the response because it does not know the connection:

```text
request:  server > leaf3 > STANDBY > leaf3 > destination
response: destination > leaf3 > spine2 > super > spine1 > leaf1 > ACTIVE (dropped)
```

With 9 hops, both directions use the active firewall:

```text
request:  server > leaf3 > spine2 > super > spine1 > leaf1 > ACTIVE > leaf1 > spine1 > super > spine2 > leaf3 > destination
response: the same way back
```

The [measured](#appendix-tests) minimum depends on the location of the two firewalls:

| Topology | Same rack | Different racks | Different pods |
| :--- | :--- | :--- | :--- |
| Leaf switches directly connected to the exit switches | 1 | 5 | - |
| Spine | 1 | 5 | - |
| Super-spine | 1 | 5 | 9 |

Therefore, the number of hops per distance is configurable for each partition as `firewallDistanceStep` (`1` to `9`, default `5`). Only partitions in which the firewalls of a cluster can be placed in different pods need `9`. The FCM still assigns the distances `0` to `4` and `8`, and the firewall-controller multiplies them with the step.

The longest distance `8` is an exception. It is always 45 hops, because it is already used at boot, when the step is not known yet. The os-installer only uses it for the first boot. The firewall-controller writes the boot configuration for all later starts of FRR, because older versions do not support distances. They would keep the longest distance after a start of FRR until the next reconciliation. This is longer than all other distances, which are at most 4 x 9 = 36 hops.

### Assigning the Distance

> A firewall may only get a distance shorter than or equal to that of another firewall if the other one has confirmed a longer distance or its machine was deleted.

The FCM violates this rule today. If the active firewall loses its connection to the API server for more than two minutes but still forwards traffic, the standby gets distance `0` as well, and both are active. Further changes:

- **No automatic failback.** A firewall starts with distance `8` after boot and applies the assigned one when rules and IPs are configured. For this, a second FRR configuration is stored that replaces the regular one before FRR starts. The FCM does not promote the standby if only the health check fails, so the firewall takes the traffic back after it was healthy for one minute.
- **Restart of FRR.** If only FRR restarts, for example because of its watchdog, the boot configuration is active again. The firewall-controller has to notice this and handle it like a reboot. Otherwise, the firewall stays in the background and reports a wrong distance.
- **Rolling update.** Today, the old set is deleted before the new one gets the shortest distance. New order: new set ready, old set to `8`, new set to `0`, delete old set. Each step waits for confirmation, but at most five minutes, such that a broken firewall can still be replaced. If an old firewall does not confirm the distance, or does not support distances at all, it is deleted before the new set gets `0`.
- **Rack spreading.** The FCM sets placement tags ([MEP-12](../MEP12/README.md)), so both firewalls are placed in different racks if possible.

### Local Health Check

The firewall-controller checks in short intervals that the rule set is loaded, forwarding is enabled, the external default route exists and all interfaces are up. After three failures it sets its own distance to `8`. It does not withdraw the routes, so traffic still flows if the check fails on both firewalls.

The firewall-controller does not restore rules that were deleted at runtime, because it only compares files. The firewall remains in the background until the rules are loaded again.

### BGP Timers

The firewalls use the timers `1 3` instead of `2 8` (os-installer). The hold time of a BGP session is the lower one of both sides, so the leaf switches also use 3 seconds without any change to metal-core. This has to be observed on real switches with many sessions. 3 seconds is the lowest hold time that BGP allows. A pause of this length is acceptable for most applications, and open connections survive.

Existing sessions keep their timers until they are established again, so the change becomes effective with new firewalls.

### Further Changes

- **Reload of FRR**: every change of the distance reloads FRR. In the current firewall image, this stops FRR two minutes later. Fixed by [metal-images#482](https://github.com/metal-stack/metal-images/pull/482).
- **Suricata** ignores connections without handshake by default, `stream.midstream` must be enabled.
- **DNS based policies** (`toFQDNs`): the IP sets are only read from the `fqdnstate` ConfigMap at startup. Every firewall has to merge the entries of the others regularly and before writing, so none get lost. Addresses resolved in the last seconds before a failover may be missing until the next reconciliation.

## API Changes

```yaml
apiVersion: metal.provider.extensions.gardener.cloud/v1alpha1
kind: InfrastructureConfig
firewall:
  replicas: 2   # new: 1 (default) or 2
  egressRules:  # optional, shared by both firewalls
    - networkID: internet
      ips: [203.0.113.10]
```

`replicas` counts per partition. A cluster has only one partition today. If it is distributed over several partitions in the future (MEP-19, Zone-Redundant Clusters), each of them has its own firewalls with independent distances.

The operator configures the [distance step](#distance-step) in the `CloudProfile`:

```yaml
apiVersion: metal.provider.extensions.gardener.cloud/v1alpha1
kind: CloudProfileConfig
metalControlPlanes:
  prod:
    partitions:
      partition-a:
        firewallDistanceStep: 5   # new: 1 to 9, default 5
```

GEPM passes the step to the `FirewallDeployment`, from where the FCM hands it over to the firewall-controller. A changed step can be applied to running firewalls: the active firewall keeps distance `0`, and only the path of the standby changes.

The `FirewallDeployment` already has the field `replicas`. Cluster API uses the `FirewallDeployment` directly once [MEP-16](../MEP16/README.md) is implemented. The metal-apiserver is not changed.

## Migration of Existing Clusters

Existing clusters keep a single firewall until `replicas: 2` is set. The firewalls must be replaced once before, because a part of the changes is only applied at the installation: the boot configuration with the longest distance, the fixed reload of FRR and the Suricata option.

### Operator: Prepare the Platform

1. Provide a build of the current firewall image that contains the fixed reload of FRR ([metal-images#482](https://github.com/metal-stack/metal-images/issues/482)). Until then, every changed FRR configuration interrupts the traffic of a firewall for 7 to 11 s, two minutes after the reload.
2. Update the metal-hammer in all partitions, the FCM and GEPM. Free machines that already wait for an allocation keep the old metal-hammer until they are rebooted.
3. Add the new firewall image to the `CloudProfile`, and set `firewallDistanceStep` if the default does not fit the partition.
4. Add the new firewall-controller as `preview`. Clusters with the version `auto` only use `supported` versions. Otherwise, they would get it at once on their old image. The changed FRR configuration is then reloaded, and the old image restarts FRR two minutes later, which interrupts the traffic for a few seconds.
5. Classify the version as `supported` when the clusters have the new image. If the short interruption is acceptable, this can be done earlier.

### User: Add a Standby

1. **Update the firewall image and the firewall-controller**, still with one firewall. This is a regular rolling update. The old firewall does not support distances, so it is deleted before the new one becomes active. The interruption is as long as today, and open outgoing connections are lost.
2. **Set `replicas: 2`.** The FCM adds a standby with distance `1` to the existing set, the active firewall keeps distance `0`. No interruption is expected.

Both steps can also be done at once, the FCM then creates a new set with two firewalls. Separate steps are easier to observe and to revert.

- Each firewall needs a free machine and an ephemeral IP per external network. Rolling updates of a pair temporarily need two further machines instead of one.
- Without `egressRules`, a failover changes the outgoing IP of the cluster. Allowlists have to contain static IPs from `egressRules`, because the ephemeral IPs change with every replacement.
- The new firewall-controller does not masquerade IPv6 anymore. This takes effect with its update, even if the firewall is not replaced, and breaks open outgoing IPv6 connections once. In clusters with IPv6, the node addresses become visible outside and have to be routed there. Allowlists with the IPv6 address of the firewall do not match anymore. Nodes with unique local addresses lose their outgoing IPv6 connectivity.
- With `egressRules`, connections that were opened before the second step still have a random source port. They do not survive a later failover.

### Safeguards

- GEPM rejects `replicas: 2` if the firewall-controller version does not support distances.
- The FCM does not add a standby to a firewall that does not support distances. It is added as soon as the firewall-controller was updated.
- The **firewall image** is not checked, because its version does not tell which changes it contains. If only the firewall-controller was updated, a pair works, but a firewall could attract traffic too early after a reboot, and every change of the distance restarts FRR.

### Going Back

With `replicas: 1`, the FCM deletes the standby and the active firewall keeps the traffic. The firewall-controller must not be downgraded as long as there are two firewalls, which GEPM also rejects.

### Test Results

The migration was tested in the mini-lab, starting with a cluster that used the released versions of all components. Probes opened 20 new incoming connections per second, and 100 incoming and 200 outgoing connections stayed open. The cluster had static IPs in its `egressRules`. The outgoing connections came from a pod with `hostNetwork`, see [above](#connections-of-pods) for other pods.

| Step | Longest interruption | Open incoming connections | Open outgoing connections |
| :--- | :--- | :--- | :--- |
| Update of the platform | 0.8 s | no loss (1 connection) | no loss |
| Firewall image and firewall-controller, still one firewall | 0.4 s, 1.2 s outgoing | no loss | all lost, as expected |
| `replicas: 2` | none | no loss (1 connection) | no loss |
| Failover, active firewall frozen | 3.6 s | no loss | no loss |
| Rolling update of the pair | 0.8 s, 1.2 s outgoing | no loss | no loss |
| Back to `replicas: 1` | none | no loss (1 connection) | no loss |
| Back to the released image and firewall-controller | 14 s, because of the old image | no loss | all lost, as expected |

GEPM rejected two firewalls with the released firewall-controller, a downgrade with two firewalls and more than two firewalls.

## Impact on Users

- High availability is opt-in and requires a second machine, which acquires one more ephemeral IP per external network.
- Open outgoing connections only survive a failover or a rolling update with two firewalls and `egressRules`. Those of pods additionally need a [change on the workers](#connections-of-pods).
- Clusters with one firewall benefit from shorter interruptions during rolling updates and resets instead of hanging connections.
- Outgoing UDP traffic may get a new mapping after a failover.
- IPv6 is not masqueraded anymore, which affects all firewalls.
- Accepting packets outside of the TCP window (`nf_conntrack_tcp_be_liberal`) applies to all firewalls.
- Existing clusters have to replace their firewall once before they can use a standby, see [above](#migration-of-existing-clusters).

## Roadmap

1. **Distance**: port the pull requests, export route map, distance step, assignment and rolling update in the FCM. The os-installer and the FCM have to be released first, because the firewall-controller uses the distance step from the API of the FCM. They are followed by metal-hammer, firewall-controller and metal-images, then GEPM.
2. **Connections**: reset rule, SNAT without `random` and with the same hash for two firewalls, path length on the workers, Suricata, FQDN state.
3. **Detection**: BGP timers and health check.
4. **Release**: `replicas` in GEPM, documentation, automated failover and migration test in the mini-lab.

Non-goals are more than one active firewall and failover between partitions or zones. The loss of a whole partition is covered by MEP-19.

## Open Questions

- Is the early reuse of source ports a problem for clusters with two firewalls, `egressRules` and a high connection rate?
- Do flowtables ([firewall-controller#158](https://github.com/metal-stack/firewall-controller/pull/158)) work with the failover, if this is picked up again?

## Appendix: Tests

- **Mini-lab**: a shoot with two firewalls and two virtual leaf switches (community version of SONiC). The active firewall was frozen, its rules were deleted, FRR was restarted, and both firewalls were replaced by rolling updates. Open incoming connections survived in all cases. None of 200 open outgoing connections was lost in two rolling updates and a failover by the health check, but one broke in an earlier update. It was a connection of a pod, see [above](#connections-of-pods). With two IPs in the egress rule, the 200 connections were spread evenly and survived a failover and a rolling update as well. The steps of the [migration](#test-results) were tested in the same lab.
- **Demo rack**: a shoot with two firewalls on real servers, connected to two SONiC leaf switches and a spine, with 50 open connections per direction and 50 new connections per second. Both firewalls were in the same rack with one hop per distance. The boot configuration with the longest distance is essential: without it in the metal-hammer, a rolling update stalled the traffic for 27 s. With it, all 150 open connections survived. The failovers were repeated with 5 hops, set by hand: 0.4 s after a power off, 2.8 s after a kernel crash, 0.8 s with one and 1.5 s with both links down, 4.8 s after the rules were deleted and 0.6 s after a restart of FRR. So, the larger step does not slow down the failover noticeably.
- **Network namespaces**: detection times and the behavior of 40 established TCP connections per case.
- **Distance step**: the three topologies were built in network namespaces with FRR on all nodes. Connections between servers in all racks, the internet and other firewalls were checked with 0 to 10 additional hops, also with one failed link of the active firewall. All values from the minimum on worked. The value for different racks was confirmed on real SONiC switches with a spine, where up to 4 hops failed and 5 worked. Different pods and leaf switches directly connected to the exit switches were not tested on real switches.
- **IPv6**: a machine and a firewall with a dual-stack network in the mini-lab. Outgoing IPv6 connections arrived with the address of the machine, IPv4 was still masqueraded. Incoming IPv6 connections were not tested.
- **Not tested**: many BGP sessions per leaf switch, failover times with a step of 9, placement of the firewalls in different racks by the FCM, UDP, IPv6 with two firewalls and `toFQDNs`.

**To be observed:** in the mini-lab, one rolling update got stuck, because `bgpd` on the leaf switches did not know the prefix lists for the new firewalls after a crash of `mgmtd` (FRR 10.3). The old firewalls kept the traffic. This did not occur in the demo rack. It is independent of the proposal, but affects every replacement of a firewall.
