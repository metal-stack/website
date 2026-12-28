---
slug: /MEP-21-network-peering-within-a-partition
title: MEP-21
sidebar_position: 21
---

# Network Peering Within a Partition

## Summary

This proposal allows machines in a private network to reach another network of the same partition directly, without passing a firewall. The main use case is direct access to storage. External networks, such as the internet, can be connected in the same way.

A direct connection needs the consent of both sides, which is expressed with one label on each network:

1. The owner of a network **marks it as eligible** for direct connections.
2. The private network of the consumer **lists the networks** it wants to be connected with.

The network entity gets no new fields, and no new entity is introduced.

This proposal connects **different networks within one partition**. Connecting the private networks of a cluster across partitions is covered by MEP-19 (Zone-Redundant Clusters), a second firewall within a partition by MEP-24 (Active/Passive Firewalls).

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
  network.metal-stack.io/direct-connection-allowed: "true"
---
# Internet: marked as eligible by the operator
id: internet
type: external
nat_type: ipv4-masq
labels:
  network.metal-stack.io/direct-connection-allowed: "true"
---
# Private network of a cluster: lists the networks to connect with
id: privnet1
type: child
partition: fra-a
project: 0f89286d-0429-4209-a8a9-8612befbff97
labels:
  network.metal-stack.io/direct-connections: "storage;internet"
```

Networks are separated by a semicolon, because `metalctl` already uses the comma to separate labels. The value of a label is limited to 256 characters, which is sufficient for six networks with a UUID as ID.

```bash
metalctl network allocate --name privnet1 --partition fra-a --project 0f89286d-0429-4209-a8a9-8612befbff97 \
  --labels "network.metal-stack.io/direct-connections=storage;internet"
```

### Consent of Both Sides

| Network is eligible | Private network lists it | Result |
| :--- | :--- | :--- |
| no | no | access only through a firewall, as today |
| yes | no | access only through a firewall, as today |
| no | yes | access only through a firewall, as today |
| yes | yes | direct connection |

Who can set the label of an eligible network, and who can connect to it, depends on its type:

| Type | Marked by | Can be connected by |
| :--- | :--- | :--- |
| `child-shared`, e.g. storage | users who may edit networks in the project of the shared network | private networks of all projects |
| `external`, e.g. internet | the operator | private networks of all projects, or only of its own project if the network belongs to one |
| `child` | users who may edit networks in the project | private networks of the same project |

- **The mark applies to every project that may use the network.** There is no list of allowed projects. An owner who wants to give access to selected projects only must not mark the network, or has to restrict the access in the connected service.
- **The consumer decides for itself.** The mark alone changes nothing for existing private networks.
- **Both sides can end the connection at any time** by removing their label. If the owner removes the mark, the connections of all consumers end.
- Other network types (`underlay`, `super`, `super-namespaced`) cannot be connected.

With Gardener, the user lists the networks in the `InfrastructureConfig`, and the gardener-extension-provider-metal sets the label on the private network of the cluster.

### Evaluation of the Labels

The metal-apiserver evaluates the labels when it generates the configuration of the switches. An entry is ignored if

- the network does not exist, is not marked or must not be used by the project,
- the network belongs to another partition, or
- its prefixes overlap with those of the private network.

If an entry is ignored, the traffic takes the path through the firewall as today. So, a mistake never opens a connection. Because labels are not validated when they are set, ignored entries have to be visible to the user, see [Open Questions](#open-questions).

**Overlapping consumers:** since [MEP-4](../MEP4/README.md), private networks of different projects may have the same prefixes. Only one of them can be connected with the same network, because its VRF would contain the prefix twice. The network that was created first is connected, the other one is ignored.

### Routing

metal-core exchanges the routes between the two VRFs on the leaf switches. The VRF of the connected network has to be configured on every leaf switch with machines of the private network.

| Direction | Exchanged routes |
| :--- | :--- |
| Connected network to private network | its prefixes. For external networks, also its destination prefixes, for example the default route of the internet |
| Private network to connected network | its prefixes and the IPs that the project has allocated in the connected network |

- **No transitive connections:** only routes that belong to one of the two networks are exchanged, never routes that were learned from a third one. Two private networks do not reach each other because both are connected with the same storage.
- **No address translation:** switches do not translate addresses. If the external network has the NAT type `ipv4-masq`, private IPv4 prefixes are not exchanged. IPv6 prefixes are only exchanged with the internet if they are globally routable.

### Direct Connection to the Internet

Because of the missing address translation, a machine can only use the internet directly with

- a globally routable IPv6 address from the prefix of its private network, or
- an IP that was allocated in the external network and is announced by the machine.

Machines that only have a private IPv4 address still need a firewall for the internet.

### Direct Connection and Firewall

A private network can use both, for example a direct connection to the storage and a firewall for the internet. For each connected network, **the direct path has to be preferred in both directions**. If the two directions of a connection use different paths, the stateful firewall drops the packets.

- The firewall should not be connected to a network that is connected directly.
- A direct connection to the internet provides a default route. It therefore replaces the firewall for all destinations without a more specific route, and service IPs should not be announced through the firewall anymore.
- Existing connections break when the path changes.

## Security

Direct traffic does not pass a firewall. **None of its rules apply, and the traffic does not appear in its logs.**

- **Storage:** every project can connect to an eligible network. The storage system has to authenticate its clients and separate the tenants itself. It must not rely on the network or on source IPs.
- **Internet:** machines are exposed without any filtering in the network. Every open port of a machine with a public address is reachable, including SSH and the kubelet. They have to be protected on the machine itself, before the network is listed in the label.
- **Both directions are open:** machines in the connected network can also open connections to the private network, because routes cannot restrict the direction.
- **Permissions:** everyone who may edit a private network can bypass its firewall. If this is not acceptable, the operator must not mark external networks.

## Required Changes

| Component | Change |
| :--- | :--- |
| metal-apiserver | evaluate the labels, provide the connected VRFs and their prefixes to metal-core. The network entity remains unchanged, but the switch configuration for metal-core has to be extended |
| metal-core | route exchange between VRFs, VRFs of connected networks on the leaf switches |
| gardener-extension-provider-metal | list of connected networks in the `InfrastructureConfig`, sets the label |
| metalctl | none, labels are already supported |

Existing networks have none of the labels, so nothing changes for them.

## Roadmap

1. **Storage:** labels, evaluation and route exchange for `child-shared` and `child` networks.
2. **External networks:** destination prefixes, NAT type and the default route.
3. **Gardener:** support in the gardener-extension-provider-metal.

BGP sessions with external peers, such as the network of an enterprise or an ISP, are not part of this proposal. These are still configured by the operator on the exit switches.

## Open Questions

- How does a user see that an entry of the label was ignored? Without a new field, the options are an event, a log message or the rejection of invalid values when the label is set.
- Does the direct path always win over the path through a firewall that is connected to the same network? This has to be verified in a lab, for both directions.
- How many connected networks and routes can the leaf switches handle, in particular with networks that are used by many projects?

## Alternatives

- **New fields on the network** instead of labels: they could be validated by the API, but require a change of the network entity. Labels are sufficient, because invalid entries are ignored and have no effect.
- **List of allowed projects** on the eligible network: gives the owner more control, but has to be maintained for each project.
- **Separate `Peering` entity**: only useful if a connection has properties or a lifecycle of its own.
