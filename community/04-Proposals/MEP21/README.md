---
slug: /MEP-21-network-peering-within-a-partition
title: MEP-21
sidebar_position: 21
---

# Network Peering Within a Partition

## Summary

This proposal allows machines in a private network to reach another network of the same partition directly, without passing a firewall. The main use case is direct access to storage. External networks, such as the internet, can be peered in the same way.

A peering needs the consent of both sides, which is expressed with one label on each network:

1. The owner of a network **marks it as eligible** for peering.
2. The private network of the consumer **lists the networks** it wants to be peered with.

The network entity gets no new fields, and no new entity is introduced.

_Peering_ means that two networks exchange their routes, similar to the VPC peering of cloud providers. It does not refer to BGP sessions with external networks.

This proposal covers **different networks within one partition**. Connecting the private networks of a cluster across partitions is covered by MEP-19 (Zone-Redundant Clusters), a second firewall within a partition by MEP-24 (Active/Passive Firewalls).

## Current State

Every private network has its own VRF. Other networks are only reachable through a firewall that is connected to both. There is no direct routing between VRFs on the switches. [Shared networks](../MEP5/README.md) reduce the path to a single firewall, but do not avoid it.

## Motivation

1. **Direct access to storage** (main use case)
   - The throughput is not limited by the firewall, and storage traffic does not load it.
   - Pods keep their storage if the firewall fails. This is also useful for clusters in several partitions (MEP-19), which have a single firewall per partition by default.
2. **Direct access to external networks**
   - Machines with public addresses can use the internet without a firewall, for example IPv6 nodes or services that filter the traffic themselves.
   - The same applies to other external networks, for example the network of a data center.
3. **Communication between clusters** of the same project without a firewall.

## Design

### Labels

```yaml
# Shared storage network: marked as eligible by its owner
id: storage
type: child-shared
partition: fra-a
project: 7a1c1f0e-3a55-4f0c-9d5b-2f6f0f3e8a11
labels:
  network.metal-stack.io/peering-allowed: "true"
---
# Internet: marked as eligible by the operator
id: internet
type: external
nat_type: ipv4-masq
labels:
  network.metal-stack.io/peering-allowed: "true"
---
# Private network of a cluster: lists the networks to peer with
id: privnet1
type: child
partition: fra-a
project: 0f89286d-0429-4209-a8a9-8612befbff97
labels:
  network.metal-stack.io/peer-with: "storage;internet"
```

Networks are separated by a semicolon, because `metalctl` already uses the comma to separate labels. The value of a label is limited to 256 characters, which is sufficient for six networks with a UUID as ID.

```bash
metalctl network allocate --name privnet1 --partition fra-a --project 0f89286d-0429-4209-a8a9-8612befbff97 \
  --labels "network.metal-stack.io/peer-with=storage;internet"
```

### Consent of Both Sides

| Network is eligible | Private network lists it | Result |
| :--- | :--- | :--- |
| no | no | access only through a firewall, as today |
| yes | no | access only through a firewall, as today |
| no | yes | access only through a firewall, as today |
| yes | yes | peering, direct access |

Who can set the label of an eligible network, and who can peer with it, depends on its type:

| Type | Marked by | Can be peered by |
| :--- | :--- | :--- |
| `child-shared`, e.g. storage | users who may edit networks in the project of the shared network | private networks of all projects |
| `external`, e.g. internet | the operator | private networks of all projects, or only of its own project if the network belongs to one |
| `child` | users who may edit networks in the project | private networks of the same project |

- **The mark applies to every project that may use the network.** There is no list of allowed projects. An owner who wants to give access to selected projects only must not mark the network, or has to restrict the access in the connected service.
- **The consumer decides for itself.** The mark alone changes nothing for existing private networks.
- **Both sides can end the peering at any time** by removing their label. If the owner removes the mark, the peerings of all consumers end.
- Other network types (`underlay`, `super`, `super-namespaced`) cannot be peered.

With Gardener, the user lists the networks in the `InfrastructureConfig`, and the gardener-extension-provider-metal sets the label on the private network of the cluster.

### Evaluation of the Labels

The metal-apiserver evaluates the labels when it generates the configuration of the switches. An entry is ignored if

- the network does not exist, is not marked or must not be used by the project,
- the network belongs to another partition, or
- its prefixes overlap with those of the private network.

If an entry is ignored, the traffic takes the path through the firewall as today. So, a mistake never opens direct access. Because labels are not validated when they are set, ignored entries have to be visible to the user, see [Open Questions](#open-questions).

**Overlapping consumers:** since [MEP-4](../MEP4/README.md), private networks of different projects may have the same prefixes. Only one of them can be peered with the same network, because its VRF would contain the prefix twice. The network that was created first is peered, the other one is ignored.

### Routing

metal-core exchanges the routes between the two VRFs on the leaf switches. The VRF of the peered network has to be configured on every leaf switch with machines of the private network.

The routes are only exchanged on the leaf switches with machines of the private network. These switches announce the routes of their own machines in the VRF of the peered network through EVPN, so the switches of the peered network need no change.

The imported routes must not be announced again in the VRF of the private network. Otherwise, every one of these leaf switches would attract the traffic of the others.

The storage and the machines of a private network may be connected to different leaf switches. The switch chip then routes from the VRF of the sender into the VXLAN tunnel of the other network. This works with the tested hardware, see [Tests](#appendix-tests).

| Direction | Exchanged routes |
| :--- | :--- |
| Peered network to private network | its prefixes. For external networks, also its destination prefixes, for example the default route of the internet |
| Private network to peered network | its prefixes and the IPs that the project has allocated in the peered network |

- **No transitive peering:** only routes that belong to one of the two networks are exchanged, never routes that were learned from a third one. Two private networks that are peered with the same storage network still do not reach each other.
- **No address translation:** switches do not translate addresses. If the external network has the NAT type `ipv4-masq`, private IPv4 prefixes are not exchanged. IPv6 prefixes are only exchanged with the internet if they are globally routable.

### Peering with the Internet

Switches do not translate addresses. Therefore, **every machine** in a private network that peers with the internet needs

- an IP that was allocated in the external network, which is already possible when a machine is created, or
- a globally routable IPv6 address from the prefix of its private network.

A firewall is then not needed for the internet. **Mixed networks are not supported:** the default route no longer points to the firewall, so machines without a public address lose their internet access. They belong in a separate private network with a firewall.

A machine with a private and a public address uses the private one as source by default, and its connections to the internet fail. The os-installer has to configure that the public address is used, except for destinations in the private network and in peered networks. This also applies to the traffic of pods.

### Peering and Firewall

A private network can use both, for example a peering with the storage network and a firewall for the internet. For each peered network, **the direct path has to be preferred in both directions**. If the two directions of a connection use different paths, the stateful firewall drops the packets.

- A peering with the internet provides a default route. It therefore replaces the firewall for all destinations without a more specific route, and service IPs should not be announced through the firewall anymore.
- Open connections are reset when a peering is added or removed. New connections work.

## Security

Peered traffic does not pass a firewall. **None of its rules apply, and the traffic does not appear in its logs.**

- **Storage:** every project can peer with an eligible network. The storage system has to authenticate its clients and separate the tenants itself. It must not rely on the network or on source IPs.
- **Internet:** machines are exposed without any filtering in the network. Every open port of a machine with a public address is reachable, including SSH and the kubelet. They have to be protected on the machine itself, before the network is listed in the label.
- **Both directions are open:** machines in the peered network can also open connections to the private network, because routes cannot restrict the direction.
- **Permissions:** everyone who may edit a private network can bypass its firewall. If this is not acceptable, the operator must not mark external networks.

## Required Changes

| Component | Change |
| :--- | :--- |
| metal-apiserver | evaluate the labels, provide the peered VRFs and their prefixes to metal-core. The network entity remains unchanged, but the switch configuration for metal-core has to be extended |
| metal-core | route exchange between VRFs, VRFs of peered networks on the leaf switches |
| os-installer | public source address on machines with an IP from an external network |
| gardener-extension-provider-metal | list of peered networks in the `InfrastructureConfig`, sets the label. For peering with the internet, workers also have to be allocated in the external network |
| metalctl | none, labels are already supported |

Existing networks have none of the labels, so nothing changes for them.

### Prerequisite: Reliable Creation and Deletion of VRFs

A peering adds the VRF of the peered network to leaf switches that did not need it before, and removes it again. VRFs are therefore created and deleted more often. The tests showed problems that also occur **without peering** and have to be solved first:

- **Leftovers:** after networks were deleted, VRFs, VLANs and interface entries remained on the switches. A new network with the same VNI was then only connected through one of the two leaf switches. The interface entries are addressed by the drafts [metal-core#244](https://github.com/metal-stack/metal-core/pull/244) and [metal-core#248](https://github.com/metal-stack/metal-core/pull/248).
- **Crash of `orchagent`:** on one leaf switch, the process crashed while the VRFs of deleted networks were removed. SONiC restarted its services, and the switch was not available for about seven minutes.
- **FRR 10.3, part of SONiC 202505:** when a VRF is created or deleted, zebra can assign the VNI of another network to the wrong VLAN interface. That network loses its connections through EVPN until the BGP container is restarted. The first created VXLAN interface is affected, so an unused VXLAN mapping that is created before all others avoids the problem. FRR 9.0.1 does not contain the faulty lookup. The problem is known ([FRR#23028](https://github.com/FRRouting/frr/issues/23028)) and fixed on the master branch ([FRR#23878](https://github.com/FRRouting/frr/pull/23878)), but the fix has not been backported to FRR 10.3 yet.

## Roadmap

1. **Prerequisite:** creation and deletion of VRFs work reliably.
2. **Storage:** labels, evaluation and route exchange for `child-shared` and `child` networks.
3. **External networks:** destination prefixes, NAT type, the default route and the source address on the machines.
4. **Gardener:** support in the gardener-extension-provider-metal.

BGP sessions with external peers, such as the network of an enterprise or an ISP, are not part of this proposal. These are still configured by the operator on the exit switches.

## Open Questions

- How does a user see that an entry of the label was ignored? Without a new field, the options are an event, a log message or the rejection of invalid values when the label is set.
- Do other switch models than the tested one route from one VRF into the VXLAN tunnel of another one?
- FRR 10.3, which is part of SONiC 202505, uses a wrong router MAC after peering if a node has a different MAC in each VRF. The firewalls use the same MAC for all VRFs by configuration. This has to be checked on real firewalls and switches.
- How many peered networks and routes can the leaf switches handle, in particular with networks that are used by many projects?

## Alternatives

- **New fields on the network** instead of labels: they could be validated by the API, but require a change of the network entity. Labels are sufficient, because invalid entries are ignored and have no effect.
- **List of allowed projects** on the eligible network: gives the owner more control, but has to be maintained for each project.
- **Separate `Peering` entity**: only useful if a peering has properties or a lifecycle of its own.

## Appendix: Tests

### Routing with FRR

The route exchange was tested in a virtual lab with FRR 9.0.1, 10.3.1 and 10.4.1, two racks, spine and exit switches, a firewall and two clusters of different projects:

- Machines reach the storage directly in both directions, also without a firewall. The direct path is used even if the firewall is connected to the storage network as well.
- Clusters that peer with the same storage do not reach each other.
- The storage remains reachable without interruption if the firewall or one leaf switch loses its links.
- Machines with a public address reach the internet directly and are reachable from it. For outgoing connections, the public address had to be selected explicitly.

### Virtual SONiC

With two virtual leaf switches (SONiC 202505, FRR 10.3), SONiC accepts the configuration and the routes contain the VNI and router MAC of the peered network, down to the ASIC database. Adding and removing the peering repeatedly and restarting the BGP container worked, with the workaround for FRR described above.

### Switch Hardware

Two machines in different private networks were tested on two leaf switches (Accton AS4625-54T with a Broadcom chip, Edgecore SONiC 202211, FRR 9.0.1). The machines are connected with 1 Gbit/s per link:

| Path | Sending | Receiving |
| :--- | :--- | :--- |
| Both machines use both links | 1.00 Gbit/s | 0.99 Gbit/s |
| Only through the VXLAN tunnel between the leaf switches | 1.00 Gbit/s | 0.97 Gbit/s |
| Both machines on the same leaf switch | 1.00 Gbit/s | 0.99 Gbit/s |

- The switch chip forwards the packets, the CPU of the switch does not see them.
- Without peering, the machines do not reach each other.
- If a machine loses one link, the longest interruption is 0.8 seconds and open connections survive.

**Not tested:** IPv6, pod traffic, overlapping prefixes, nodes that hang instead of losing their links, and many peerings. With SONiC and on the hardware, the peering was configured by hand and not by metal-core. The peering with the internet was only tested with FRR, and a firewall next to the peering not on the hardware.
