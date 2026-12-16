---
slug: /MEP-17-declarative-switch-api
title: MEP-17
sidebar_position: 17
---

# Declarative Switch API for Every Switch in a Partition

:::important
This MEP assumes the implementation of the metal-apiserver as described by [MEP-4](../MEP4/README.md).
MEP-4 is already in a state where this MEP could be started in parallel.
:::

Currently, the metal-stack API doesn't know of any other switches than the leaf switches, which are essential for machine provisioning in metal-stack as they dynamically reconfigure the port configuration when a machine gets provisioned.
Switches register by calling `/metalstack.infra.v2.SwitchService/Register` when the [metal-core](https://github.com/metal-stack/metal-core) component starts up on the switch.
Their registration payload contains an ID (which is usually the hostname of the switch), a rack and a room identifier, which are provided through an Ansible deployment using [metal-roles](https://github.com/metal-stack/metal-roles/tree/master/partition/roles/metal-core).
Along with this static startup configuration of the metal-core, the metal-core also reports dynamically discovered information like the LLDP neighbors, the actual port status and BGP session state information.

After the switch registration, machines can register through `/metalstack.infra.v2.BootService/Register` as well.
Similarly, this request contains the LLDP neighbors from which the metal-apiserver can figure out the switches connected to the machine.
In addition to that, a `MachineConnection` is saved in the metal-db, which contains information about which switches the machine is connected to.

During runtime, the metal-core polls the switch resource at the API and writes the necessary port configuration and FRR configuration according to the allocation of the machine or some static port configuration coming from the Ansible deployment.
This happens in a defined interval (usually ~15s).

With the current state we see the following room for improvements:

- `Switch` resources should be applied declaratively at the API through deployment by the Admin API.
So, instead of the metal-core creating a switch entity at the API, it queries the already existing API entity.
The query should be in form of a stream connection to the API for the serial number of the switch.
metal-core then tries to reconcile the desired state.
The reconciliation status is reported back into a dedicated status table.
This approach has the following advantages:
  - A switch can be notified immediately when a configuration change takes place.
  - This approach eliminates manual operation on all the switches from operators and simplifies the Ansible deployment on the switch side.
  - We can implement API validations preventing misconfiguration.
  - The replacement / migration logic can be largely simplified (e.g. for migration, instead of registering a new switch, metal-core can just reconcile the existing switch entity).
  - We might even be able to get rid off the brittle `MachineConnection` struct and just calculate it dynamically from the current machine states.
- It would make a lot of sense if not only the leaf switches would be "reconciled" by the metal-core but also the other kinds of switches in the switch plane (e.g. spines, exits, mgmtleaf)
  - Adding all switch types to the API enhances the visibility of the switch states and allows to draw a switch plane topology.
This is great for troubleshooting connectivity issues but also for documentation purposes.
  - We could make IP announcements visible in the API such that it would be possible to detect allocated, but unused IPs.
- As we see the need for more versatile port configurations (which can already be seen in [metal-core PR #212](https://github.com/metal-stack/metal-core/pull/212)), we would like to extend the `Switch` entity to contain static port configurations.
  - Specifically, we would like admins to be able to set the desired port status (up / down) and how metal-core manages the port (statically from the `spec` or dynamically from machine allocations).

## Glossary

The names here describe concepts and can still be adjusted.

- **Role**: the place of a switch in the fabric and its function, e.g. `leaf01`.
In the API a role is the `Switch` entity.
Its ID is free text.
It has nothing to do with the switch type (`leaf`, `spine`), auth roles (`InfraRole`) or machine roles (`machine`, `firewall`).
The API differentiates between the role and the physical device: the operator configures the role, and a device is assigned to it.
A role can exist without a device, e.g. before the hardware is installed.
- **Device**: the physical switch.
It is identified by its serial number.
We assume serials are unique; an empty serial is rejected.
A device doesn't know its role, it only gets a config.
Its hostname is always its serial, so LLDP neighbors are serials too, and the API maps them to roles (also when a machine registers).
The price is that a shell or a log on the switch shows the serial and not the role.
- **Inventory**: what a device reports about itself when it connects: serial, ports, OS and management address.
- **Reset**: metal-core replaces `config_db.json` with one that has only the management interface (`eth0`) and all front panel ports down, empties `frr.conf` and runs `config reload`.
- **Spec**: the intent, written by the operator.
It describes the desired state of a role.
- **Calculated config**: the full config of a role, which the API calculates from the `spec` and the machine allocations.
Nobody writes it directly.
It is versioned and described by a `SwitchConfig` structure.
- **Report**: what a device sends with its heartbeat.
- **State**: the status of a role and its device, derived by the API from the calculated config and the report.

## API

The API owns the whole switch config.
The switch applies it and only reports data.

The following changes in the API would be necessary:

- Admin API Switch CRUD
    - `SwitchServiceCreateRequest`: Allows the admin to declaratively specify a switch entity
        - Contains: switch type, ID, partition, rack specifier, ASN, loopback address, port configuration (port list, breakouts, desired state, up down, network VRF membership, neighbor, ...)
    - `SwitchServiceGetRequest`, `SwitchServiceListRequest`, `SwitchServiceUpdateRequest`, `SwitchServiceDeleteRequest`: Completes the CRUD
        - `Get` and `List` show the derived state.
        - `Delete` needs the role to be unassigned first; `force` only skips the check for connected machines, as today.
    - `SwitchServiceAssignRequest`: assigns a device (by serial) to a role
    - `SwitchServiceUnassignRequest`: releases the device of a role
    - `SwitchServiceListDevicesRequest`: lists the devices (serial, inventory, state) and their role, if any
    - `SwitchServicePortRequest` is not needed anymore (`SwitchServiceUpdateRequest` covers it), but can stay as a shortcut for admins
    - Carry over existing switch connected machines
- Infra API
    - `SwitchReconcile`: metal-core method to open a stream connection to listen for configuration updates.
        - Takes the serial and the inventory of the device.
        - Returns the calculated config on stream open, then pushes further reconfiguration messages on changes.
        - Utilizes the same `ReconnectingStreamRead` logic that metal-bmc and metal-hammer already use.
    - `SwitchServiceHeartbeatRequest` (existing): carries the report of the device

Below, the calls are named by their short name, e.g. `Assign`.
Replacement works with `Unassign` and `Assign`, so `Migrate` and `replace_mode` are not needed anymore, and `Reconcile` replaces `Register`.

## Config from the API Side

If a change (e.g. a machine allocation) doesn't change the calculated config, no new version is stored.
The calculated config also covers what the `sonic-config` Ansible role currently writes, so no Ansible is needed for the switches.
The port and FRR part can follow the config model of [metal-core PR #220](https://github.com/metal-stack/metal-core/pull/220).

The port list is part of the `spec`, so a role has its ports before any device exists (the matching of machines to switch ports via LLDP needs them).
Every port in the `spec` with a static config is a static port (e.g. an uplink), every other one is a machine port.
A machine port is in the PXE network until its machine is installed, then the API moves it to the network of the allocation, and back to PXE when the machine is freed.
Ports that are not in the `spec` or are set down there stay down.
A port can have a `neighbor`: the role on the other end of the cable.
It stays in the `spec` and doesn't go into the calculated config.
The API compares it with the LLDP neighbors the device reports and shows a mismatch (e.g. wrong wiring) as a warning, but doesn't block anything.

The operator calls `Create(role, spec)` before or after the device joins the network.
When the role exists, the operator calls `Assign(role, serial)`.
The device doesn't have to be connected yet.
Only one device per role is allowed, because two devices with the same config would announce the same loopback (and VTEP) address.
`Assign` only works for a role without a device and for a serial without a role, so a typo can't silently change a running device.

Replacement of a device is `Unassign` and then `Assign`.
`Unassign` releases the role at once, and the old device resets as soon as it is connected.
`Assign` sends the same config to the new device.

## Config from the Switch's Side

There are two stages: the initial bootstrap (via ZTP), which is the same for every switch, and the reconciliation loop (via the API).
ZTP is minimal and is only required to install metal-core and establish the connection to the API.
During ZTP the front panel ports may be up (SONiC's in-band ZTP does that), but the switch has no metal-stack config yet, so it can't announce a role's loopback or connect tenant networks.
On a switch without a config saved by metal-core (e.g. a fresh one), metal-core resets the switch before it connects to the API for the first time.

The switch calls `Reconcile(serial, inventory)`, which opens a reconciliation stream from the server.
This also registers the device at the API; roles are only created by the operator.
The API sends the full calculated config with its version when the stream opens, when the device is assigned or unassigned and on every change.
If there is no config for the device, the message is empty (no config, no version), and a device with the config of a role resets itself.

metal-core saves every config it applies to `config_db.json` and `frr.conf`, with all machine ports down.
It stores the version with it, so after a restart or reboot it recognizes its own config.
So after a reboot the switch has its last config, including breakouts, and its static ports (e.g. uplinks) come up like now.
The machine ports come up only with a config from the API, because after a reboot a machine port could still be in the VRF of a tenant that doesn't own the machine anymore.
If the breakouts change, metal-core saves the new config first, runs `config reload` and then applies it.
If the API becomes unreachable at runtime, the switch keeps running with its config.

metal-core keeps the latest config with its version in memory and applies it when it arrives and again on a timer.
An apply changes only what differs, applies what it can and reports the errors with the version.

If a run on the timer finds differences although this version was applied without errors, that is drift.
metal-core reports it to the API with a timestamp (when it was detected), the version and the list of differences.
The list contains ConfigDB entries that are missing, unexpected or different, and the FRR lines to add or delete, as `frr-reload.py --test` prints them.
Only the tables and fields that the calculated config contains are compared; what SONiC adds itself is ignored.
A `config_db.json` that differs from what metal-core saved (e.g. after an operator ran `config save`) is drift as well, and metal-core writes it again.

## Heartbeats and State

Heartbeats are sent on a timer (e.g. every 10 seconds) and on events: a config was applied or failed, or drift was detected.
Every heartbeat has the full report:

- applied config version
- apply errors with the version (what could not be applied), cleared by the next successful apply
- the last drift (timestamp, version and the list of differences), if there was one
- LLDP neighbors, to compare them with the `neighbor` of the ports and for the network topology
- the existing `port_states` and `bgp_port_states`, which are observed link and BGP session states, not config

The heartbeat is keyed by the serial, because it describes a device and not a role.
The API stores the report per device in the dedicated status table and derives the state of a role only from the report of the device assigned to it.
So an unassigned device can't overwrite the state of its old role.
v2 already has such a table (`SwitchStatus`, last sync); currently it is keyed by the switch id, and the heartbeat writes port and BGP states into the switch entity.
In this design the port and BGP states move into the report, so the operator writes only the `spec`, the device writes only its report, and they never write the same record.

The device reports no state.
The API derives it on every read, so no state machine is needed:

| Condition (checked in this order)          | State        |
| :----------------------------------------- | :----------- |
| role without device or device without role | `UNASSIGNED` |
| no heartbeat yet or older than 3 intervals | `STALE`      |
| apply error for the latest version         | `FAILED`     |
| applied = latest version                   | `APPLIED`    |
| otherwise                                  | `PENDING`    |

The state belongs to a role and its device: `Get` and `List` show it for the roles, `ListDevices` for all devices, also the ones without a role.
Next to the state they show the time of the last heartbeat and the last drift.
A device without a role is listed only while its last heartbeat is not older than 3 intervals.

## Config Versions

The device reports the version it applied, and the API compares it with the latest one only for equality.
A counter per object (like Kubernetes generations) doesn't work here: a device that moves from `leaf01` with generation 3 to `leaf02`, also with generation 3, could still report 3, and the API would show `APPLIED`.
The same happens when a role is deleted and created again.
So the version is an opaque id that is never used twice: the id (UUIDv7) of the stored calculated config.
The storage layer of the apiserver already creates these ids.
Changing the `spec` back to an earlier state is a normal change: the API stores the calculated config again with a new version.

## Migration

The apiserver gets the new calls next to the old ones, so switches with the old and the new metal-core can run at the same time.
A database migration keeps every existing `Switch` entity as a role with the same id, and the operator assigns the serial of its device to it before the new metal-core is installed.
The switch resets once when the new metal-core starts.
When all switches use `Reconcile`, the old parts are removed: `Register`, `Migrate`, `replace_mode`, the infra `Get` that metal-core currently polls, the heartbeat `id`, and the `Switch` entity's port and BGP states.

## Switch Types

The switch type is part of the `spec`.
The API needs it to calculate the config, metal-core doesn't need to know it.
Supported switch types are:

- `leaf`
- `spine`
- `exit`
- `mgmtleaf`
- `mgmtspine`

## Network Topology

All switches should periodically report their LLDP neighbors and port states.
This information can be used to quickly identify common network issues, like MTU mismatch or the like.
Ideally, there would be some graphical representation of the network topology containing only the most important information for a quick overview.
It should contain all switches and machines as nodes and all connections as edges of a graph.
Ports, VRFs, and maybe also IPs should be associated with a connection.
The desired topology comes from the `neighbor` of the ports in the `spec`, the observed one from the LLDP neighbors in the report.

Apart from the topology graph, there should be a way to display more detailed information about both ports of a connection, like

- MTU
- speed
- IP
- UP/DOWN status
- VRF
- VLAN
- whether it participates in a BGP session

## BGP Announcements

The metal-core should collect all routes it knows about and send them to the API along with a timestamp.
Reported routes should be stored to a redis database along with the switch that reported them and the timestamp of the last time they were reported.
An expiration threshold should be defined and all expired routes should be cleaned up periodically.
Whenever new routes are reported they get merged into the existing ones by the strategy:

- when new, just add
- when existing, update `last_announced` timestamp

By querying the BGP announcements we can find out whether an allocated IP is still in use.

## Limitations

A device that is moved to another place without any API call is not handled.
It's still assigned to its role, so the API sends it the config of its old place, because the API knows only the serial and not the place.
So a device has to be unassigned before it's moved.
The `neighbor` of the ports shows the move as a wiring mismatch, but only as a warning.

## Open Topics

The following list mentions topics which require more elaboration and must probably be addressed during the implementation of this MEP.
If someone wants to figure this out already, please extend this MEP.

- Because ZTP is the same for every switch, all switches get the same API token (today Ansible creates one per switch).
So anyone with this token can connect with any serial and get the config of its role.
Ideas: DHCP and ZTP generate a token per switch, or the switch already registers in ONIE.
- Figure out what has to go into the port configuration in order to achieve FRR configuration scenarios we have on spines and exit switches
- Check what special scenarios we have for static port configuration (support tenant VRF statically on a specific port, maybe black hole configuration instead of default PXE VRF?)
- Check if we can really drop machine connections: Do we really want to always evaluate the neighbors all the time?
- Elaborate how the port reconfiguration on machine allocation can be orchestrated: The metal-hammer currently sends the `InstallationSucceeded` message to the server, but when the switch gets notified immediately through stream, it might break the network connection prematurely such that the metal-hammer does not receive the response in time causing a crash (machine does not get ready).
Currently the API sets the VRF of the machine ports before the `InstallationSucceeded` call returns (in a task the call waits for), and metal-core picks it up with its next poll.
Should the API send the new config only after the response is out, or with a delay?
- Should an apply be all or nothing, with a rollback? Then one broken machine port would block every later config on both leaves of its rack.
- Is `STALE` needed, or is the time of the last heartbeat enough? Without it, a device that stops reporting keeps its last state (e.g. `APPLIED`).
