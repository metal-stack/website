---
slug: /release-notes/untagged-d4b1f0b9dfe322e692e1
title: untagged-d4b1f0b9dfe322e692e1
sidebar_position: 1
---
# metal-stack v1.5.0
See original release note at [https://github.com/metal-stack/releases/releases/tag/untagged-d4b1f0b9dfe322e692e1](https://github.com/metal-stack/releases/releases/tag/untagged-d4b1f0b9dfe322e692e1)
## General
* [Gardener v1.150](https://github.com/gardener/gardener/releases/v1.150.0)
## Required Actions
* The minimal image of `metal-deployment-base` was renamed to `metal-deployment-base-minimal`. The tag now is identical to the full deployment base image and semver conform. Please migrate to the new name for `v0.10.0` of metal-deployment-base if you used `-minimal`. (metal-stack/metal-deployment-base#54)
* The metal-deployment-base image now ships with Ansible 15 and Helm 4 and all our roles were adapted to work with the new version. The newly introduced "broken conditionals" from Ansible are currently ignored and will show up as warnings during playbook execution. Please work on resolving these warnings as in some point in time we'll enable this check. 

   For more information see:
   - https://docs.ansible.com/projects/ansible/latest/porting_guides/porting_guide_12.html
   - https://docs.ansible.com/projects/ansible/latest/porting_guides/porting_guide_13.html
   - https://docs.ansible.com/projects/ansible/latest/porting_guides/porting_guide_14.html
   - https://docs.ansible.com/projects/ansible/latest/porting_guides/porting_guide_15.html
   
  (metal-stack/metal-deployment-base#54)

* Be aware that the Istio images from `gcr.io` will be removed on 16th December 2026. In order to maintain the installation,. please add an overwrite to an alternative registry source for this Istio image. You can look up one solution in the mini-lab. (metal-stack/mini-lab#345)
## Breaking Changes
* The latest metal-images requires at least gardener `v1.144.0`. (https://github.com/gardener/gardener/releases/tag/v1.144.0) (metal-stack/metal-images#446)
## Noteworthy
* Enabling the audit extension for a hibernated shoot no longer blocks the shoot reconciliation. (metal-stack/gardener-extension-audit#92)
* NodePublishVolume no longer mounts a volume again when its target is already mounted, so a kubelet restart doesn't leave pods stuck in Terminating. On nodes that already have stacked mounts from earlier releases, the next unpublish of each volume removes all of them. (metal-stack/csi-driver-lvm#169)
* The audit extension now uses fluentbit 5.1.5. (metal-stack/gardener-extension-audit#94)
* The cluster-api-provider-metal-stack has been upgraded to use cluster-api: v1.14. (metal-stack/cluster-api-provider-metal-stack#154)
## Component Releases
### ansible-common v0.11.1
* feat: add role to push oci images to ansible hosts (metal-stack/ansible-common#55) @l0wl3vel
* feat: add entrypoint argument to systemd-docker-service (metal-stack/ansible-common#56) @l0wl3vel
* Adjustments for Ansible 15. (metal-stack/ansible-common#57) @Gerrit91
* feat: harden systemd-docker-service inputs (metal-stack/ansible-common#59) @l0wl3vel
### helm-charts v0.7.19
* Fix machine resurrection cronjob (metal-stack/helm-charts#193) @majst01
* fix: crash on auditing disabled #184 (metal-stack/helm-charts#194) @vknabel
* Set metal-apiserver bmc superuserpassword (metal-stack/helm-charts#195) @majst01
### metal-apiserver v0.21.0
* Convert machine register into task (metal-stack/metal-apiserver#370) @majst01
* Convert InstallationSucceed to tasks (metal-stack/metal-apiserver#368) @majst01
* Update valkey for test and go dependencies (metal-stack/metal-apiserver#367) @majst01
* Fix NIC VRF override by heartbeat (metal-stack/metal-apiserver#376) @iljarotar
* Machine register must be possible even if allocated. (metal-stack/metal-apiserver#374) @Gerrit91
* Fix queue wait goroutine leak and expose goroutine profile (metal-stack/metal-apiserver#377) @majst01
* Replace gorilla mux with stdlib mux (metal-stack/metal-apiserver#369) @majst01
* Use cached servicepermission (metal-stack/metal-apiserver#378) @majst01
* Do not panic in installation succeeded task for freed machines (metal-stack/metal-apiserver#382) @majst01
* Improve lookup times for entities with references. (metal-stack/metal-apiserver#366) @Gerrit91, @iljarotar
* Fix bgp filter for old, existing machines. (metal-stack/metal-apiserver#385) @Gerrit91
* Mitigation of `Wait` go routine leaks (metal-stack/metal-apiserver#396) @Gerrit91
* Support count and since parameters on task list. (metal-stack/metal-apiserver#395) @majst01
* Move machine repo BMC and decommission logic into own files. (metal-stack/metal-apiserver#394) @Gerrit91
* Fix asynq list task bug. (metal-stack/metal-apiserver#393) @Gerrit91
* Fix ASN release bug. (metal-stack/metal-apiserver#392) @Gerrit91
* Improve asynq timeouts and retry loops. (metal-stack/metal-apiserver#387) @Gerrit91
* Add network issues (metal-stack/metal-apiserver#373) @majst01
* Remove duplicate initialization of datastore in test (metal-stack/metal-apiserver#372) @iljarotar
* Update dependencies (metal-stack/metal-apiserver#399) @majst01
* Wrap machine creation into transactional asynq task. (metal-stack/metal-apiserver#386) @Gerrit91
* Fix SizeImageConstraint Try (metal-stack/metal-apiserver#398) @majst01
### metal-roles v0.45.0
* feat: wire up selectors for ingress netpols in gardener-provider-metal (metal-stack/metal-roles#784) @l0wl3vel
* Provide isolated-clusters argspecs. (metal-stack/metal-roles#782) @Gerrit91
* fix: crash on auditing disabled (metal-stack/metal-roles#788) @vknabel
* Adaptions for Ansible 15. (metal-stack/metal-roles#783) @Gerrit91
* Use boolean jinja2 template overrides (metal-stack/metal-roles#710) @GeertJohan
* Set metal-apiserver bmc superuserpassword (metal-stack/metal-roles#794) @majst01
* Add `ClientTrafficPolicy` deployment for metal-apiserver. (metal-stack/metal-roles#795) @Gerrit91
### gardener-extension-provider-metal v0.30.1
* fix: remove hard coded ports from helm chart network policy (metal-stack/gardener-extension-provider-metal#547) @l0wl3vel
* fix: remove port limitation on egress ports for ingress netpol (metal-stack/gardener-extension-provider-metal#546) @l0wl3vel
* Update examples. (metal-stack/gardener-extension-provider-metal#545) @Gerrit91
* Raise metallb speaker limits slightly. (metal-stack/gardener-extension-provider-metal#549) @Gerrit91
### api v0.12.0
* Reduce allocations on getpermissions (metal-stack/api#214) @majst01

* Add network issues (metal-stack/api#213) @majst01
* Add code deadline exceeded connect error to errorutil. (metal-stack/api#217) @Gerrit91
* Task List Options (metal-stack/api#219) @majst01
### gardener-extension-audit v0.8.0
* skip webhook if shoot is hibernated and extension object is missing (metal-stack/gardener-extension-audit#92) @MichaelEischer
* Bump fluentbit version to 5.1.5 (metal-stack/gardener-extension-audit#94) @MichaelEischer
### metal-hammer v0.18.1
* Do not report installation succeeded if installation failed (metal-stack/metal-hammer#208) @majst01
* support LLDP chassis type local (metal-stack/metal-hammer#201) @l0wl3vel
* Use actions-common push action. (metal-stack/metal-hammer#200) @Gerrit91
* Only modify bios of known boards (metal-stack/metal-hammer#212) @majst01
* Fix secureboot detection for ancient boards (metal-stack/metal-hammer#213) @majst01
### go-ipam v1.17.0
* Add ListIPs (metal-stack/go-ipam#208) @majst01
* Use actions-common. (metal-stack/go-ipam#206) @Gerrit91
### cli v0.4.0
* Network issues (metal-stack/cli#81) @majst01
* Size Reservations (metal-stack/cli#80) @majst01
* Consider `--project` flag during completion. (metal-stack/cli#82) @Gerrit91
* Add option to specify a CA for the metal-apiserver endpoint (metal-stack/cli#79) @pormirza
* Support METALCTLV2_ env prefix and keep METAL_STACK_ as fallback (metal-stack/cli#84) @pormirza
* More command aliases. (metal-stack/cli#86) @Gerrit91
* Support paging for admin task list (metal-stack/cli#85) @majst01
* Switch connected machines (metal-stack/cli#78) @Gerrit91
### metal-deployment-base v0.10.0
* Ansible 15 and Helm 4. (metal-stack/metal-deployment-base#54) @Gerrit91
### metal-bmc v0.10.0
* Support more Board types and Component Chassis type (metal-stack/metal-bmc#104) @majst01
### tenant-apiserver v0.5.0
* Speed up participation queries with indexes and prepared statements (metal-stack/tenant-apiserver#15) @majst01
### masterdata-api v0.15.0
* Remove migrations as they only must happen in the tenant-apiserver (metal-stack/masterdata-api#140) @majst01
### cluster-api-provider-metal-stack v0.9.0
* Cluster-API v1.14 for CAPMS (metal-stack/cluster-api-provider-metal-stack#154) @simcod, @AnnaSchreiner, @Gerrit91
* Use actions-common. (metal-stack/cluster-api-provider-metal-stack#153) @Gerrit91
* chore: dependabot submodule updates for mini-lab (metal-stack/cluster-api-provider-metal-stack#144) @ma-hartma, @vknabel
* fix: calico-lab template support for cluster-api v1.11 (metal-stack/cluster-api-provider-metal-stack#141) @ma-hartma, @vknabel
* fix: golangci-lint errors by providing constants and ignore tests (metal-stack/cluster-api-provider-metal-stack#143) @ma-hartma
* chore: introduce kamaji smoke tests and remove patches (metal-stack/cluster-api-provider-metal-stack#134) @ma-hartma
* test(e2e): more graceful deletion of namespaces (metal-stack/cluster-api-provider-metal-stack#135) @vknabel
* feat: introduce kamaji flavor (metal-stack/cluster-api-provider-metal-stack#130) @ma-hartma, @mac641, Marcel Arndt, @vknabel
### gardener-extension-csi-driver-lvm v0.2.0
* Bump to g/g v1.150. (metal-stack/gardener-extension-csi-driver-lvm#29) @Gerrit91
* Update README and actions. (metal-stack/gardener-extension-csi-driver-lvm#28) @Gerrit91
### mini-lab v0.8.0
* Provide istio overwrite. (metal-stack/mini-lab#345) @Gerrit91
* fix: always run ci cleanup step (metal-stack/mini-lab#343) @l0wl3vel
* Run with Ansible 15 and Helm 4. (metal-stack/mini-lab#339) @Gerrit91
* Raise g/g K8s version. (metal-stack/mini-lab#337) @Gerrit91
* V2 static data + next release fixes (metal-stack/mini-lab#336) @Gerrit91
* chore: improve launch stability (metal-stack/mini-lab#321) @ma-hartma
* Remove stray backtick (metal-stack/mini-lab#335) @Sven-Ric
* Update metal-metrics-exporter and minor refactorings. (metal-stack/mini-lab#334) @Gerrit91
* Replace minio with rustfs. (metal-stack/mini-lab#333) @Gerrit91
* Download OCI release vector for resolving deployment base image version. (metal-stack/mini-lab#317) @Gerrit91
* Remove docker socket mounts (metal-stack/mini-lab#330) @Gerrit91
* Remove nginx ingress controller. (metal-stack/mini-lab#332) @Gerrit91
* Migrate more services to Gateway API (metal-stack/mini-lab#331) @Gerrit91
* Do not require ingress-controller for Gardener setup. (metal-stack/mini-lab#325) @Gerrit91
* feat: first draft of image cache sync (metal-stack/mini-lab#318) @vknabel
# Merged Pull Requests
This is a list of pull requests that were merged since the last release. The list does not contain pull requests from release-vector-repositories.

The fact that these pull requests were merged does not necessarily imply that they have already become part of this metal-stack release.

* Bump releases to version v1.4.0 (metal-stack/website#379) @metal-robot[bot]
* Update kernel versions for Debian to 6.12.118+deb13 and Ubuntu to v6.18.64 (metal-stack/metal-images#468) @mwennrich
* Reserve MEP-22 and MEP-23 (metal-stack/website#381) @GeertJohan
* Backports v1.4.1 (metal-stack/releases#338) @Gerrit91
* Bump releases to version v1.4.1 (metal-stack/website#383) @metal-robot[bot]
* Update node-exporter and tailscale (metal-stack/metal-images#470) @majst01
* Fix stray outputs field. (metal-stack/actions-common#32) @Gerrit91
* Update zitadel charts (metal-stack/releases#340) @majst01
* Update headscale to 0.29.8 (metal-stack/releases#339) @majst01
* Update firewall kernel to 6.18.66 (metal-stack/metal-images#471) @majst01
* Updates (metal-stack/metal-robot#117) @Gerrit91
* Allow passing target to build-push-action. (metal-stack/actions-common#31) @Gerrit91
* fix: truncate nftables comments to the allowed maximum length (metal-stack/firewall-controller#237) @mwennrich
* Update typos (metal-stack/actions-common#33) @majst01
* metal-stack release v1.4.2 (metal-stack/releases#341) @Gerrit91
* Bump releases to version v1.4.2 (metal-stack/website#385) @metal-robot[bot]
* fix: restrict DNS conntrack zone 3 to intercepted DNS queries (metal-stack/os-installer#11) @mwennrich
* fix: restrict DNS conntrack zone 3 to intercepted DNS queries (metal-stack/firewall-controller#233) @mwennrich
*  update containerd to 2.3.x (metal-stack/metal-images#446) @mwennrich
* Add metallb-health-sidecar docker image to release vector. (metal-stack/releases#342) @mwennrich
* fix: use cryptographically secure PRNG for HMAC salt generation (metal-stack/metal-python#169) @crage555
* Only do bios modifications on known boards (metal-stack/go-hal#101) @majst01
* New Supermicro server support added (metal-stack/website#387) @majst01
* Fix secureboot detection for ancient boards (metal-stack/go-hal#103) @majst01
* chore: update dependencies (metal-stack/metallb-health-sidecar#6) @mwennrich
* chore: update kernels (metal-stack/metal-images#474) @mwennrich
* Next release (metal-stack/releases#337) @metal-robot[bot]