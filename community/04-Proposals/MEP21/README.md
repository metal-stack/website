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

### **1. New Entity: `Peering`**

A new `peering` resource will be introduced in `metal-api` and `metalctl`:

```yaml
apiVersion: metal-stack.io/v1
kind: Peering
metadata:
  name: privnet1-to-storage
spec:
  network1: privnet1-id
  network2: storage-id
```

### **2. CLI Commands**

```bash
# Create a peering between two private networks
metalctl network peering create --network1 privnet1 --network2 privnet2

# Create a peering between a private and shared network
metalctl network peering create --network1 privnet1 --network2 storage
```

### **3. Implementation in `metal-core`**

- **VRF Route Exchange**: Configure route exchange between VRFs on the leaf switches.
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
- **BGP peering with external networks**, such as enterprise networks or ISPs. This requires configuration of the exit switches and filters for the routes of the remote side.
- **Auto-peering** of all private networks of a project with the label `auto-peer: "true"`. Networks of a project are often separated on purpose.

## **Impact**

### **Positive**

- **Performance**: Reduces latency for east-west traffic.
- **Flexibility**: Enables new deployment models (e.g., storage access independent of the firewall).

### **Negative**

- **Complexity**: Adds new configuration options.
- **Security Risks**: Misconfigurations could expose networks.
- **Operational Overhead**: Requires monitoring for route leaks.

## **Implementation Plan**

1. **Phase 1**: Add `Peering` entity to `metal-api` and `metalctl`.
2. **Phase 2**: Implement VRF route exchange in `metal-core`.

## **Conclusion**

This MEP enables **secure, flexible network peering** in `metal-stack`, addressing key use cases while maintaining security boundaries.
