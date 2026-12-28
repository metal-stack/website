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

- **No cross-project peering** (security boundary), except with shared networks whose owner allows it.
- **No transitive peering** (peering must be explicitly configured).
- **No peering across partitions** (see MEP-19).
- **No overlapping prefixes** between networks that are peered with the same network. Since [MEP-4](../MEP4/README.md), private networks of different projects may overlap. They cannot be peered with the same shared network then, because its VRF would contain the same prefix twice.

## **Design**

### **1. New Fields on the Network**

No new entity is required. A peering with a shared network needs the **consent of both sides**, which is expressed by one field on each network:

```yaml
# Shared network: the owner allows direct access for selected projects
id: storage
type: child-shared
partition: fra-a
project: 7a1c1f0e-3a55-4f0c-9d5b-2f6f0f3e8a11
allowed_peering_projects:   # new, empty by default
  - 0f89286d-0429-4209-a8a9-8612befbff97
---
# Private network of a cluster: opts in to direct access
id: privnet1
type: child
partition: fra-a
project: 0f89286d-0429-4209-a8a9-8612befbff97
peered_networks:            # new, empty by default
  - storage
```

| Shared network allows the project | Private network opts in | Result |
| :--- | :--- | :--- |
| no | no | access only through the firewall, as today |
| yes | no | access only through the firewall, as today |
| no | yes | rejected by the metal-apiserver |
| yes | yes | direct access |

- **The owner of the shared network decides who gets direct access.** Only users who may edit networks in the project of the shared network can change `allowed_peering_projects`. The type `child-shared` alone is not sufficient, because it only permits the use through a firewall.
- **The cluster decides whether it uses it.** Only users who may edit networks in the project of the cluster can change `peered_networks`. The permission of the owner alone changes nothing.
- **Both sides can end the peering at any time.** If the owner withdraws the permission, the routes are removed. The entry in `peered_networks` remains without effect, and the API shows that the peering is not active.
- **Private networks of the same project** have the same owner, so it is sufficient to configure `peered_networks` on one of them.
- Both networks must be in the same partition. Routes are always exchanged in both directions.
- A network cannot be deleted while others are peered with it.

With Gardener, the user opts in per cluster in the `InfrastructureConfig`, and the gardener-extension-provider-metal sets `peered_networks` on the private network of the cluster.

Labels would be possible as well, but a wrong value would be ignored silently. Because peering bypasses the firewall, it should be validated by the API.

### **2. CLI Commands**

```bash
# Allow a project to access a shared network directly (owner of the shared network)
metalctl network update storage --allowed-peering-projects 0f89286d-0429-4209-a8a9-8612befbff97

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
- Machines in the shared network can also open connections to the nodes of the cluster, because routes cannot restrict the direction. The cluster accepts this by opting in.
- Peering is an explicit decision of both sides. Without it, all traffic to other networks passes the firewall as today.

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

1. **Phase 1**: Add the fields `peered_networks` and `allowed_peering_projects` to the metal-apiserver and `metalctl`.
2. **Phase 2**: Implement VRF route exchange in `metal-core`.

## **Alternatives**

- **Separate `Peering` entity**: only useful if a peering has properties or a lifecycle of its own, for example BGP parameters or a workflow in which projects request access and the owner approves it. Neither is part of this proposal. The consent of both sides does not need it.
