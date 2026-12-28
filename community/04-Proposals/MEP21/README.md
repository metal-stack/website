---
slug: /MEP-21-network-peering-within-a-partition
title: MEP-21
sidebar_position: 21
---

# Network Peering Within a Partition

## **Summary**

This MEP proposes a **Network Peering** feature for `metal-stack` to enable direct routing between a private network and another network of the same partition without traversing a firewall. The main use case is direct access to storage.

This proposal connects **different networks within one partition**. Connecting the private networks of a cluster across partitions is covered by MEP-19 (Zone-Redundant Clusters), a second firewall within a partition by MEP-24 (Active/Passive Firewalls).

## **Motivation**

Private networks in `metal-stack` are isolated in **VRFs (Virtual Routing and Forwarding)**, ensuring multi-tenancy and security. Access to other networks is controlled by firewalls, which may introduce unnecessary overhead in certain scenarios:

1. **Direct Storage Access** (main use case)
    - Storage traffic does not load the firewall anymore, so the throughput is not limited by it.
    - Pods keep their storage if the firewall fails. This is also useful for clusters in several partitions (MEP-19), which have a single firewall per partition by default.
    - [Shared networks](../MEP5/README.md) already reduce the path to one firewall. With this feature, the firewall traversal is eliminated completely.
2. **Cluster-to-Cluster Communication**
    - Enable direct routing between private networks (e.g., Kubernetes clusters) of a project without firewall intervention.

Peering with external networks is not part of the first version, see [Later](#later).

### **Current Limitations**

- All inter-network traffic must pass through a firewall.
- No native support for direct VRF-to-VRF routing.

## **Proposal**

Introduce a **Network Peering** mechanism that allows controlled routing between:

- Private networks within the **same project**.
- Private networks and **shared private networks**.

### **Constraints**

- **No cross-project peering** (security boundary).
- **No transitive peering** (peering must be explicitly configured).
- **No peering across partitions** (see MEP-19).
- **No overlapping prefixes** between networks that are peered with the same network. Since [MEP-4](../MEP4/README.md), private networks of different projects may overlap. They cannot be peered with the same shared network then, because its VRF would contain the same prefix twice.

## **Design**

### **1. New Field: `peered_networks`**

No new entity is required. A private network (type `child`) gets an additional field with the networks it is peered with:

```yaml
id: privnet1
type: child
partition: fra-a
project: 0f89286d-0429-4209-a8a9-8612befbff97
peered_networks:   # new
  - storage
```

- It is sufficient to configure the peering on one of the two networks. The routes are exchanged in both directions.
- The metal-apiserver only accepts networks of the same partition that either belong to the same project or have the type `child-shared`. Shared networks can already be used by other projects today, so no additional approval is needed.
- Everyone who may edit the private network can configure its peerings.
- A peering ends when the entry or the private network is removed. A network cannot be deleted while others are peered with it.

A label would be possible as well, but a wrong value would be ignored silently. Because peering bypasses the firewall, it should be validated by the API.

### **2. CLI Commands**

```bash
# Create a private network that is peered with a shared network
metalctl network allocate --name privnet1 --partition fra-a --peered-networks storage

# Change the peerings of an existing network
metalctl network update privnet1 --peered-networks storage,privnet2
```

### **3. Implementation in `metal-core`**

- **VRF Route Exchange**: Configure route exchange between VRFs on the leaf switches. The metal-apiserver has to provide the peered VRFs and their prefixes together with the configuration of the switch ports.
- **Security Policies**: Ensure no cross-project leaks.

### **4. Security**

Peered traffic does not pass the firewall, so **none of its rules apply** and the traffic does not appear in its logs. The consequences are:

- The storage system has to authenticate its clients itself and must separate the tenants. It must not rely on the network or on source IPs only.
- Only the prefixes of the two peered networks are exchanged. A project must not reach the private network of another project through a shared network.
- Traffic between two peered clusters can only be restricted on the machines, for example with network policies.
- Peering is an explicit decision. Without it, all traffic to other networks passes the firewall as today.

## **Later**

These extensions raise separate security questions and are not part of the first version:

- **Internet access without a firewall**, for example for IPv6 nodes. The machines would be exposed without any filtering in the network.
- **BGP peering with external networks**, such as enterprise networks or ISPs. This requires parameters per peering, for which a separate entity can be introduced then, configuration of the exit switches and filters for the routes of the remote side.
- **Auto-peering** of all private networks of a project with the label `auto-peer: "true"`. Networks of a project are often separated on purpose.

## **Impact**

### **Positive**

- **Performance**: Reduces latency for east-west traffic.
- **Flexibility**: Enables new deployment models (e.g., storage access independent of the firewall).

### **Negative**

- **Complexity**: Adds a new configuration option.
- **Security Risks**: Misconfigurations could expose networks.
- **Operational Overhead**: Requires monitoring for route leaks.

## **Implementation Plan**

1. **Phase 1**: Add the field `peered_networks` to the metal-apiserver and `metalctl`.
2. **Phase 2**: Implement VRF route exchange in `metal-core`.

## **Alternatives**

- **Separate `Peering` entity**: only useful if a peering has properties or a lifecycle of its own, for example BGP parameters or an approval by a second project. Neither is part of this proposal.
