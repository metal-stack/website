---
slug: /MEP-20-machine-provisioning-v2
title: MEP-20
sidebar_position: 20
---

# Machine Provisioning V2

:::info
This document is work in progress.
This MEP depends on MEP-4.
:::

When we started with metal-stack, we decided to go full layer-3 for the dataplane for workloads.
But the inventorisation and installation process of machines is done in a layer-2 segment with a traditional DHCP/TFTP/PXE approach.
The benefit of this approach is that it does not require manual configuration steps on any of the components in the datacenter.
New servers just need to be turned on, get the metal-hammer booted via DHCP/TFTP/PXE, register at the API, and are ready to use.

But there are downsides with this approach, too.
Most notably:

- Two different network topologies (L2 and L3) in the dataplane often cause issues on the switches when changing between these two configurations, especially on SONiC and the SWSS daemon
  - The switch port of a machine must be reconfigured between a member of the PXE VLAN and a routed port, once a machine changes from registered to installed and back
- The DHCP server and pixiecore run either in the management network of a partition or directly on the leaf switches
  - Ideally, the entire machine provisioning cycle would use the production infrastructure, while only the BMC and management access uses the management infrastructure
  - Running boot services on the switches adds load and attack surface to devices that should only forward traffic
- Part of the traffic for machine provisioning runs over the management infrastructure, e.g. OS image pulls, which is undesirable as it may cause bottlenecks and impact service availability of metal-stack
- All unprovisioned machines attached to a leaf share one layer-2 segment, so a misbehaving machine can interfere with its neighbors (rogue DHCP server, ARP spoofing)

We were searching for a solution which keeps the convenient "no-touch" experience of PXE, but runs entirely within layer-3 on the production infrastructure.

## Requirements

The following requirements must be fulfilled by the proposed solution:

- Clear separation of management and production infrastructure
  - Machine provisioning traffic, including DHCP, boot files, OS images, DNS, and NTP, uses the production infrastructure only
- Same "no-touch" experience for new servers: no BMC credentials or BMC reconfiguration required before the first boot
- No DHCP server or other boot services running on the switches
- Configurability of the metal-hammer version per partition in real time
- Cache of metal-images accessible from the metal-hammer inside a partition
- Preserve all existing discovery, hardware detection, and provisioning logic of the metal-hammer
- Unprovisioned machines are isolated from each other and from the switch, and can only reach the boot services and the metal-apiserver
  - This must also hold when a machine reclaim goes wrong and a machine boots a tenant operating system while connected to the boot network
- Existing partitions can be migrated without reinstalling allocated machines
- No IPv6 requirement for initial revision

### Non-Goals

- Booting from ISO images or HTTP-boot configured through the BMC (see [Alternatives Considered](#alternatives-considered))
- IPv6 for the boot network
  - It may be added later, see [IPv6 Boot Network](#ipv6-boot-network)
- Long-term support for both provisioning mechanisms within a single partition
  - Both mechanisms only coexist on different leaves during a migration

## High Level Architecture

The proposal keeps PXE, but replaces the layer-2 PXE VLAN with a dedicated layer-3 boot VRF:

- Every leaf has an EVPN L3VNI VRF called `VrfBoot`
- While a machine is not allocated, its switch port is a routed port in `VrfBoot` with its own `/30` network
  - The machine is alone on its link and every packet it sends is routed and filtered by the leaf
- The leaf runs a VRF-aware DHCP relay ([go-dhcp-relay](https://github.com/metal-stack/go-dhcp-relay)), which forwards DHCP requests via unicast to the DHCP server and to pixiecore on the bootstrap servers
- Bootstrap servers are connected to `VrfBoot` and run the DHCP server (Kea), pixiecore, DNS, NTP, and the metal-image-cache-sync
- The exit switches route `VrfBoot` towards the metal-stack control plane using NAT44

```text
  machine NIC ──/30──▶ leaf EthernetN   routed port in VrfBoot, boot ACL bound
                       │  go-dhcp-relay (giaddr = port IP)
                       │  L3VNI (transit VLAN without member ports)
                       ▼
                 VrfBoot across the fabric
                 ├── bootstrap-1, bootstrap-2   Kea, pixiecore, DNS, NTP, metal-image-cache-sync
                 │                              announce anycast service IPs via BGP
                 └── exit switches ── NAT44 ──▶ metal-apiserver (control plane)
```

When a machine is allocated, metal-core moves the port from `VrfBoot` into the tenant VRF.
The port stays a routed port in every state. It never becomes a VLAN member.
This removes the switch between layer-2 and layer-3 port configurations described above.

### Boot Sequence

1. The machine is powered on and its firmware starts PXE on a production interface
2. The firmware sends a DHCP DISCOVER broadcast
    - The leaf traps it to the CPU, where go-dhcp-relay receives it on the port's interface in `VrfBoot`
3. go-dhcp-relay sets `giaddr` to the IP address of that port and forwards the request via unicast to the anycast addresses of the DHCP service and of the PXE service
4. Kea selects the subnet by `giaddr`, which always contains exactly one client address, and replies with the address, default gateway, and DNS and NTP servers
5. pixiecore answers as ProxyDHCP server, as it does today: it does not assign addresses, but provides the boot server and boot file for the client architecture
    - Both replies are sent to `giaddr` and forwarded by go-dhcp-relay to the client
6. The firmware loads iPXE via TFTP from pixiecore
    - iPXE requests DHCP again, and pixiecore provides the boot script containing the metal-kernel, metal-hammer, and command line configured for the partition in the metal-apiserver
7. The metal-hammer boots, registers at the metal-apiserver through the NAT44 of the exit switches, pulls images from the metal-image-cache-sync on the bootstrap servers, and continues as before

From this point onwards, the machine provisioning sequence remains as is.

### Addressing

Every partition has a boot super-network, and every leaf gets a boot prefix from it.
The address of each machine-facing port is computed from the port name, so no IP address management in the metal-apiserver is required:

- The leaf boot prefix is part of the metal-core configuration and replaces the current PXE VLAN CIDR (`METAL_CORE_CIDR`)
- Port `Ethernet<N>` gets the `/30` at offset `4 * N` within the leaf boot prefix
  - The leaf uses the first host address, the machine the second
- The leaf boot prefix must be large enough for all ports of the switch, e.g. a `/22` for port numbers up to 255
- Using a `/10` prefix for the boot super-network with 4.194.304 Addresses split into `/30` segments per machine would allows for 524.288 machines with 4096 switches

`/30` networks are used instead of `/31` because not all PXE firmware is known to support a `/31` netmask.

Example with the leaf boot prefix `10.254.4.0/22`:

| Port       | Network           | Leaf           | Machine        |
|------------|-------------------|----------------|----------------|
| Ethernet0  | `10.254.4.0/30`   | `10.254.4.1`   | `10.254.4.2`   |
| Ethernet1  | `10.254.4.4/30`   | `10.254.4.5`   | `10.254.4.6`   |
| Ethernet47 | `10.254.4.188/30` | `10.254.4.189` | `10.254.4.190` |

The Kea configuration is generated from the same rule for all leaf boot prefixes of the partition.

Every machine has production interfaces connected to two leaves.
Each interface gets a different `/30`, so the machine can PXE boot over either of them.

### Bootstrap Servers

Bootstrap servers are provided and operated by the partition operator.
They are not managed by metal-stack, because they are required to provision machines in the first place.

- A partition must have at least two bootstrap servers
- Each bootstrap server is connected to two leaves via routed ports in `VrfBoot`
  - These ports are configured statically and must be excluded from the machine port handling of metal-core
- Bootstrap servers announce the anycast IP addresses of their services to the leaves via BGP in `VrfBoot`
  - Unlike machines, bootstrap servers are trusted to speak BGP
- Bootstrap servers reach the metal-apiserver through the NAT44 of the exit switches and authenticate with their own credentials, like pixiecore does today

The following services run on every bootstrap server:

| Service                | Purpose                                                                     |
|------------------------|-----------------------------------------------------------------------------|
| Kea DHCPv4             | Addresses, gateway, DNS and NTP servers                                     |
| pixiecore              | ProxyDHCP; iPXE binaries via TFTP; boot script, kernel and initrd via HTTP  |
| DNS                    | Name resolution for the metal-hammer                                        |
| NTP                    | Time synchronization for the metal-hammer                                   |
| metal-image-cache-sync | Pre-synchronized OS images for the metal-hammer                             |

Kea instances run independently with identical configuration and without the Kea HA hook.
Every subnet contains exactly one client address, so every instance gives the same answer to a client and no lease state needs to be shared.
Any remaining bootstrap server can serve any port of the partition.

pixiecore is stateless and runs next to Kea on every bootstrap server, as it does on the leaves today.
It already supports relayed requests and sends its replies to `giaddr`.
As server identifier and boot server it uses the address of the interface a request arrived on, so follow-up requests of a PXE client, e.g. on UDP port 4011 and via TFTP, go to the unicast address of the bootstrap server that answered.

OS images are synchronized in advance by the metal-image-cache-sync, as today.
All synchronization and boot traffic uses the production infrastructure.

### Exit Switches

The exit switches are members of `VrfBoot` and provide NAT44 from the boot supernet and the bootstrap servers towards the metal-apiserver and the upstream image sources.
No other routes are leaked into `VrfBoot`.

## Security

A machine connected to `VrfBoot` is untrusted.
This includes machines whose reclaim went wrong and which boot a tenant operating system instead of the metal-hammer.

### Isolation Between Machines

Every machine is alone on its `/30` link.
A rogue DHCP server can only answer the machine itself, ARP spoofing has no target, and any traffic towards another machine is routed by the leaf and dropped by the boot ACL.
No switch features like DHCP snooping, dynamic ARP inspection, or port isolation are required.

### Boot ACL

While a port is in `VrfBoot`, metal-core binds the following ACLs to it:

1. Permit DHCP towards the leaf (UDP destination port 67)
2. Permit traffic towards the anycast IP addresses of the bootstrap services and the unicast addresses of the bootstrap servers
    - The unicast addresses are required because pixiecore identifies itself with them
    - This permits any destination port, because TFTP data is exchanged on ephemeral ports
3. Permit traffic towards the metal-apiserver endpoints
4. Deny everything else

The rule set is static per partition and can be generated by `sonic-configdb-utils`, similar to the existing `CTRLPLANE` tables

### Isolation From the Switch

The VRF alone does not protect the services running on the leaf itself.
SONiC sets `net.ipv4.udp_l3mdev_accept`, `tcp_l3mdev_accept`, and `raw_l3mdev_accept` to `1`, so sockets in the default VRF which are not bound to a device also receive traffic arriving in any other VRF.
In a test on SONiC 202211, pixiecore running on the leaf in the default VRF answered the DHCP requests of a machine connected to `VrfBoot`.

These sysctls are required by other SONiC components and cannot be changed.
This requires that:

- The leaf must drop all traffic arriving in `VrfBoot` and addressed to the switch itself, except DHCP towards the relay
  - This is done with control plane rules (`iptables` `INPUT` chain) in addition to the boot ACL
- go-dhcp-relay binds explicitly to `VrfBoot`

### Control Plane Policing

DHCP requests are trapped to the CPU of the leaf.
In the default SONiC CoPP configuration the DHCP trap shares a policer of 100 packets per second with LLDP and UDLD.
As metal-stack relies on LLDP to detect machine connections, a group of boot-looping machines must not be able to starve LLDP.
This makes a separate CoPP trap group for DHCP with its own policer mandatory.

In SONiC, the DHCP trap is only installed while the `dhcp_relay` feature is enabled.
If go-dhcp-relay replaces the SONiC DHCP relay container, the trap must be marked as `always_enabled`.

### Failed Reclaims

If a machine does not report a PXE boot event within a configurable timeout after a reclaim, metal-core shuts down its switch port and the metal-apiserver raises an alert.
The machine is not kept in `VrfBoot` while running an unknown operating system.

The metal-apiserver and the bootstrap services must not use the source IP address as identity, as all requests from `VrfBoot` arrive through NAT44.
The services on the bootstrap servers should be rate limited per source.

## Switch Port Lifecycle

| State             | Port configuration                                                                             |
|-------------------|------------------------------------------------------------------------------------------------|
| Unallocated / PXE | `INTERFACE\|EthernetN` with `vrf_name: VrfBoot` and the computed `/30` address, boot ACL bound |
| Allocated         | `vrf_name` set to the tenant VRF with `ipv6_use_link_local_only: enable`, as today             |
| Failed reclaim    | Port admin down                                                                                |

When a machine is allocated, the address is removed and the boot ACL is unbound before the port changes its VRF.

The SONiC CLI does this implicitly, but metal-core writes the CONFIG_DB directly and must order these changes itself.

## Migration

The provisioning mechanism is configured per leaf, so a partition can be migrated one leaf at a time:

1. Deploy the bootstrap servers and configure `VrfBoot` and NAT44 on the exit switches
2. Per leaf, switch metal-core to the boot VRF mode and remove the DHCP server, pixiecore, and the PXE VLAN
    - Allocated machines are not affected
    - Machines waiting in the metal-hammer lose their address and must be power cycled to boot again
3. Once all leaves are migrated, remove the old DHCP and pixiecore deployments

## Implementation

### Prerequisites

- [x] An EVPN L3VNI VRF works with a transit VLAN without member ports
  - Verified on Edgecore SONiC 202211 (Broadcom): existing tenant VRFs use this setup with routed machine ports
- [x] DHCP broadcasts of a PXE client on a routed port in a non-default VRF are trapped to the CPU and visible on the port's interface
  - Verified on Edgecore SONiC 202211 (Broadcom) with the default CoPP configuration
- [x] go-dhcp-relay can relay DHCP requests from within a VRF (experimental implementation)
- [ ] DHCP trapping on routed VRF ports on all other supported platforms (e.g. Mellanox Spectrum, Dell Enterprise SONiC, AsterNOS)
- [ ] go-dhcp-relay determines the ingress port of each request and sets `giaddr` accordingly
- [ ] Control plane rules drop traffic from `VrfBoot` towards the switch; verify whether the `INPUT` chain sees the VRF device or the member port as input interface
- [ ] PXE firmware of supported servers accepts a `/30` network with the gateway in option 3
- [ ] Independent Kea instances behave correctly when a client sends a DHCP REQUEST naming another server identifier, and when a client rebinds after a bootstrap server failure

## Necessary Changes on Existing Components

### metal-core

- Configure machine ports of unallocated machines as routed ports in `VrfBoot` with the computed `/30` address instead of adding them to the PXE VLAN
- Bind and unbind the boot ACL
- Order address removal and VRF changes when a machine is allocated or freed
- Exclude statically configured ports, e.g. of bootstrap servers, from machine port handling
- Shut down ports after failed reclaims

### sonic-configdb-utils

- Configure `VrfBoot` with its L3VNI
- Provide the static boot ACL table
- Configure a dedicated CoPP trap group for DHCP
- Configure the control plane rules dropping traffic from `VrfBoot` towards the switch

### go-dhcp-relay

- Run on every leaf, bound to `VrfBoot`
- Set `giaddr` to the address of the ingress port and forward requests to the anycast IP addresses of the DHCP service and of the PXE service
- Forward the replies of both services to the client

### pixiecore

- Runs on the bootstrap servers instead of the switches or management servers
  - No functional changes are required, as relayed requests are already supported

### metal-apiserver

- Store the boot supernet and the anycast IP addresses of the bootstrap services per partition
- Detect failed reclaims and request the port shutdown

### metal-roles

- Roles for the bootstrap servers: Kea, pixiecore, DNS, NTP, metal-image-cache-sync, and BGP
- `VrfBoot` and NAT44 on the exit switches
- Remove the DHCP server and pixiecore from the leaves

## Alternatives Considered

### Boot From ISO With IPv6 SLAAC

The first version of this proposal booted iPXE from an ISO image mounted through the BMC or via HTTP-boot configured through Redfish.
Machines acquired an IPv6 address via SLAAC in a boot VRF with a `/64` network per port and fetched their boot configuration from a new `metal-boot` service.

![Logical View](./layer-3-logical.drawio.svg)

![Sequence Diagram](./layer-3-sequence.drawio.svg)

This approach was rejected:

- It breaks the "no-touch" requirement
  - Mounting an ISO image or configuring HTTP-boot requires BMC credentials, but new servers only have factory credentials, which are currently set by the metal-hammer after the first PXE boot
  - Solving this would require the unfinished MEP-15
- The boot path depends on the management network and the BMC again, as metal-bmc pushes the ISO image via Redfish
- Virtual media and HTTP-boot behave differently between server vendors, e.g. media being ejected on reset or session timeouts
- It requires IPv6 throughout the metal-hammer, metal-apiserver, and image cache, which cannot be expected from all adopters
  - Therefore both provisioning mechanisms would have had to be maintained in parallel

The per-port boot network of this proposal was kept.

### Shared VLAN in the Boot VRF

Keeping the PXE VLAN on each leaf, but moving its VLAN interface into `VrfBoot`, would require fewer changes to metal-core.
However, all unprovisioned machines on a leaf would stay in one layer-2 segment and could attack each other with rogue DHCP servers or ARP spoofing.
Preventing this requires port isolation groups or ACLs on bridged traffic, whose support differs between ASICs and SONiC distributions, and SONiC has no dynamic ARP inspection.

### IPv6 Boot Network

With IPv6 global unicast addresses in `VrfBoot`, the NAT44 on the exit switches would no longer be required.
However, PXE over IPv6 retrieves its boot file URL via DHCPv6 (option 59), so a DHCP relay is needed anyway and SLAAC alone does not simplify the boot process.
IPv6 may be added in a future iteration once the IPv4 boot VRF is established.
