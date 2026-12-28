---
slug: /MEP-19-zone-redundant-clusters
title: MEP-19
sidebar_position: 19
---

# Zone-Redundant Clusters

**A cluster with nodes in several partitions keeps running when any one partition fails completely.**

This is the property that this proposal adds to metal-stack. The other partitions continue without interruption, because they do not need anything from the failed one:

1. **Placement:** a cluster gets nodes, a private network, a firewall and storage in every partition it uses.
2. **Interconnect:** the private networks of the cluster are connected directly, while the partitions remain separate EVPN fabrics. Dedicated gateways connect them with SRv6.
3. **No shared parts:** the internet uplink, the firewall and the storage of a partition are never used by another one.

In this proposal, a zone is a partition. metal-stack has no separate entity for zones or regions, and none is introduced.

## Current State

Private networks end at the border of a partition. Partitions are only connected through external networks, so a cluster cannot span them:

- The [gardener-extension-provider-metal](https://github.com/metal-stack/gardener-extension-provider-metal) (GEPM) places a cluster in exactly one `partitionID` and rejects worker groups with `zones`.
- [Rack spreading](../MEP12/README.md) distributes machines within a partition. A [metro setup](/docs/multi-zone-setups) stretches a partition over several data centers. In both cases, the partition remains one failure domain: a single BGP or EVPN failure can take down everything.

Users who need more availability have to run one cluster per partition and distribute their applications themselves.

## Requirements

| Requirement | Fulfilled if |
| :--- | :--- |
| Partitions are separate failure domains | no EVPN session, route reflector or VXLAN tunnel spans two partitions |
| Nodes reach each other privately | nodes in different partitions communicate without NAT and without passing a firewall |
| Partitions do not depend on each other | after switching off a partition, the nodes in the others still reach the internet, their storage and each other |

### Non-Goals

- The loss of a single firewall without interruption (MEP-24) and access to other networks without a firewall ([MEP-21](https://github.com/metal-stack/website/pull/242)). Both concern a single partition, see [below](#relation-to-mep-21-and-mep-24).
- Design of the storage and replication of data between partitions.
- Clusters across regions. The partitions of a cluster are expected to have a low latency to each other.

## Design

![a cluster in three partitions](zone-redundant-cluster.svg)

The example shows a cluster in three partitions. Three are recommended, because replicated applications such as databases need a majority: if one of three partitions fails, two of three members are left.

### Placement

- The cluster has one private network per partition. Their prefixes must be disjunct, which is already ensured within a project ([MEP-4](../MEP4/README.md)).
- Gardener or Cluster API decide how many nodes are created in which partition. metal-stack does not spread machines over partitions by itself.
- Every node carries its partition in the label `topology.kubernetes.io/zone`, so that Kubernetes can spread pods and bind volumes to a partition.

### Interconnect

Each partition gets a pair of gateways, which are Linux servers of the provider and shared by all clusters. For the fabric, a gateway is an ordinary VTEP with one VRF per connected network. Between the partitions, the traffic is transported with SRv6 over plain IPv6. VNIs, route targets and ASNs remain local to the partition.

Private networks are connected if they carry the same label, for example `open-dci.io/stitch: <cluster-id>`. GEPM sets it for the networks of a cluster. The `dci-controller` reads the labeled networks from the metal-apiserver and configures the gateways. Only networks of the same project can be connected.

Only the prefixes of the private networks are exchanged. **The default route and service IPs are not**, so internet traffic always uses the firewall of its own partition. This is required because firewalls are stateful and have to see both directions of a connection.

This is implemented as a prototype in [open-dci](https://github.com/mwindower/open-dci) and tested in a virtual lab with three partitions, two tenants, IPv4, IPv6 and redundant gateways. The [alternatives](#alternatives) explain why it was chosen.

### Firewalls

**Every partition with nodes of the cluster has its own firewall.** A cluster in three partitions has three of them, which is one server more than an active/passive pair in a single partition. A second firewall per partition is possible with MEP-24, but not required: the redundancy comes from the other partitions.

- `replicas` counts **per partition** and defaults to `1`.
- Each partition has its own `FirewallDeployment`. All of them use the same firewall rules.
- Each firewall has its own outgoing IP. Static ones (`egressRules`) are configured per partition. Remote sides with an allowlist have to add all of them.
- Rolling updates and automatic replacements happen in **one partition at a time**. Otherwise, a lost connection to the seed could make all firewalls appear broken and replace them at once.

### Incoming Traffic

A service IP must be reachable in more than one partition to survive the loss of one. There are two options:

- The IP belongs to an external network that is available in all partitions, and each partition announces it through its own firewall.
- Each partition has its own service IP, and DNS or an external load balancer distributes the clients.

### Storage

Volumes are bound to their partition and storage traffic never crosses the interconnect. **A pod with a volume cannot move to another partition.** Stateful applications therefore need a replica in each partition and have to replicate their data themselves.

## Failure Behavior

The table describes the expected behavior. Only the failure of a gateway was measured, in the virtual lab.

| Failure | Partition concerned | Other partitions |
| :--- | :--- | :--- |
| Entire partition | down | not affected. Connections to the failed partition break, stateless pods are created again if there is enough capacity |
| Only the firewall | no access to internet, service IPs and storage until it is replaced. Nodes that reach the API server through the firewall become `NotReady` | same as above |
| One gateway | interruption of the traffic to other partitions for 0.3 s (link down) to about 1 s (hanging), TCP connections survive | same |
| Partition loses the interconnect | keeps internet and storage, but not the connection to the others. Its members of replicated applications lose the majority | keep the majority |
| Interconnect fails everywhere | all partitions are isolated from each other, replicated applications have no majority | same |

Consequences:

- The interconnect needs redundant paths, because its complete failure concerns all partitions.
- The remaining partitions need enough spare capacity for the pods of the failed one.
- Broken firewalls must be replaced automatically. Today, this is disabled by default (`firewallHealthTimeout`).

### Control Plane

The API server and etcd of the cluster must survive the loss of a partition as well. Otherwise, running pods continue, but failed ones are not replaced and services are not updated. With Gardener, this requires a seed that is itself distributed over several zones and a shoot with the failure tolerance type `zone`. The seed can run outside of metal-stack or, later, on a cluster as described here.

## API Changes

Example for a shoot in three partitions:

```yaml
spec:
  provider:
    infrastructureConfig:
      apiVersion: metal.provider.extensions.gardener.cloud/v1alpha1
      kind: InfrastructureConfig
      partitions:              # new, replaces partitionID
        - id: fra-a
          egressRules:         # optional, per partition
            - networkID: internet
              ips: [203.0.113.10]
        - id: fra-b
        - id: fra-c
      firewall:
        replicas: 1            # per partition, introduced by MEP-24
    workers:
      - name: default
        minimum: 3
        maximum: 6
        zones: [fra-a, fra-b, fra-c]   # rejected today
```

Shoots with `partitionID` remain valid and behave as today. Moving an existing shoot to several partitions is not part of the first version.

| Component | Change |
| :--- | :--- |
| GEPM | private network, `FirewallDeployment` and machines per partition, label for the interconnect, worker `zones`, more than one node CIDR, storage configuration per partition |
| firewall-controller-manager | updates and replacements in one partition at a time. The selector of each `FirewallDeployment` has to contain the partition, today it only contains the cluster ID |
| [metal-ccm](https://github.com/metal-stack/metal-ccm) | several partitions per cluster, today it is configured with one |
| Partition deployment | gateways with open-dci, `dci-controller`, static configuration on the exit switches |
| metal-apiserver, metal-core | none |

Cluster API can use the same building blocks, based on [MEP-16](../MEP16/README.md).

## Security

- Traffic between the partitions of a cluster passes **no firewall**, just as traffic between nodes in the same partition today. It can be restricted with network policies.
- Projects are separated on the gateways by one VRF per network, route targets and lists of allowed prefixes. The route target is derived from the project and the label.
- Everyone who may edit the networks of a project can connect them, but not networks of other projects.
- SRv6 packets must only be accepted from other gateways. The exit switches and gateways have to filter them at the border of the partition.
- The traffic between partitions is not encrypted by the gateways. If it leaves the premises of the provider, the transport has to be encrypted.

## Relation to MEP-21 and MEP-24

This proposal depends on neither of them, but can be combined with both.

| | Scope | Answers |
| :--- | :--- | :--- |
| **MEP-19** | networks of one cluster across partitions | the loss of a partition |
| MEP-21 | different networks within one partition | unnecessary detours through the firewall |
| MEP-24 | two firewalls within one partition | the loss of a firewall |

- **MEP-21** is a useful addition: with direct access, pods keep their storage if only the firewall of their partition fails. It does not replace the firewall per partition, which is still needed for internet access and service IPs.
- **MEP-24** is mainly intended for clusters in a single partition. In combination, it avoids that the failure of a firewall concerns the whole partition, at the cost of one more server per partition.

## Roadmap

1. **Interconnect:** measure the throughput of the gateways and the number of networks per pair on real hardware. This is the condition for using them in production.
2. **Placement:** several partitions per shoot in GEPM and metal-ccm.
3. **Firewalls:** one `FirewallDeployment` per partition, coordinated updates and replacements.
4. **Test:** switch off a partition while applications are running in all three, and compare with the [expected behavior](#failure-behavior).

## Open Questions

- **Pod network:** the gateways only exchange the prefixes of the private networks. Clusters with native routing would also have to exchange pod prefixes. The simpler option is an overlay network of the CNI between the nodes, which needs no change to the gateways, but reduces the MTU.
- **Node CIDRs:** can Gardener and all of its extensions handle several node CIDRs per shoot?
- **MTU:** SRv6 adds 48 bytes to each packet. Which MTU is required on the interconnect and the gateways?
- **Fallback for a failed firewall:** a partition could temporarily use the firewall of another one through the interconnect, without additional servers. Is this worth the complexity as a later step?
- **Label or peering:** the label keeps this proposal independent. MEP-21 proposes a validated field on the network instead. Should both use the same mechanism in the long term?
- **Distance:** which latency between partitions is acceptable, for example for etcd?

## Alternatives

### Interconnect

- **Multi-site DCI of Broadcom Enterprise SONiC:** the exit switches connect the EVPN fabrics. No additional servers are needed, but it requires a commercial license, and a network must have the same VNI in all partitions, which contradicts today's allocation in the metal-apiserver.
- **Transit VRF on the switches:** metal-core exchanges routes between the VRF of the tenant and a DCI VRF, and the exit switches connect it with plain BGP. No additional servers are needed. With one VRF for all projects, isolation only depends on route filters and prefixes must not overlap between projects. With one VRF per connected network, each of them adds a VRF and BGP sessions to every exit switch. It was only tested with a single tenant and IPv4. It remains the fallback if gateways are not acceptable and only few networks are connected.
- **SRv6 on the exit switches or tenant firewalls:** only few switch chips support it. On the firewalls, tenants would control a part of the provider's transport network.

### One Pair of Firewalls for All Partitions

- **Pair in one partition, recreated elsewhere after a failure:** needs one server less. If its partition fails, all others lose internet access, service IPs and storage for minutes. This violates the main property.
- **Active and standby firewall in different partitions:** the interruption is shorter, but still concerns all partitions. Internet and storage traffic crosses the interconnect all the time, and the failover has to work across separate fabrics.
