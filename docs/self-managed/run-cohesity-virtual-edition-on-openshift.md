# Run Cohesity Virtual Edition on Red Hat OpenShift

What Cohesity's OpenShift guides require to run a 7.4.1 Virtual Edition as OpenShift Virtualization VMs, and what a single-node build on ROVS showed.

![Cohesity Virtual Edition on OpenShift. The diagram shows: ROVS cluster OpenShift Virtualization; Virtual Edition VM 7.4.1 image import; Network for VE nodes.](images/run-cohesity-virtual-edition-on-openshift.drawio.svg)

[Download the editable diagram](images/run-cohesity-virtual-edition-on-openshift.drawio.svg). Bold labels are what the guides require. Callout 1 is rOVS cluster OpenShift Virtualization. Callout 2 is virtual Edition VM 7.4.1 image import. Callout 3 is network for VE nodes.

## Terms used in this page

- **Virtual Edition (VE):** a Cohesity cluster that runs as virtual machines. On OpenShift the cluster reports its hardware as "Virtual ROBO".
- **OpenShift Virtualization and KubeVirt:** the virtual machine layer of OpenShift.
- **ROVS:** Red Hat OpenShift Virtualization Service on IBM Cloud, on VPC bare metal.
- **DataVolume:** a KubeVirt object that imports a disk image into a volume. The boot disk is a DataVolume.
- **PVC:** a persistent volume claim.
- **`virtctl`:** the KubeVirt command line. `virtctl image-upload` uploads a local image into a DataVolume.
- **ReadWriteOnce (RWO) and ReadWriteMany (RWX):** volume access modes. KubeVirt live migration needs RWX.
- **Localnet and CUDN:** a localnet network attaches VM interfaces to a physical network. A ClusterUserDefinedNetwork (CUDN) defines one for selected namespaces.
- **NAD:** a NetworkAttachmentDefinition, the object a VM interface refers to for a secondary network.
- **VNI and VLAN attachment:** the VPC objects that give a bare metal worker a VLAN interface with its own MAC and IP.
- **VIP:** a virtual IP address that moves between nodes. **mDNS:** multicast DNS on UDP 5353, used for node discovery.
- **NNCP and NMState:** the operator objects that configure host networking.

## What the guides cover

Four Cohesity PDFs describe this: the Setup Guide for Virtual Edition for OpenShift (single-node, 140 pages), the Setup Guide for Clustered Virtual Edition for OpenShift (142 pages), and the worksheets for each (7.4.1). Pages 1 to 12 of both guides hold everything specific to OpenShift. The rest is the generic cluster setup and firewall material shared with other VE guides. The two guides are almost word for word the same up to page 12. The OpenShift VE content is in these PDFs, not in the HTML docs. A citation such as "SN guide p7" is the single-node guide, page 7, and "MN guide" is the multi-node guide.

The guides give a short procedure and one example VM. They say nothing about CPU model, machine type, firmware (BIOS or UEFI), volume mode, live migration, node placement, SCCs or MAC addresses. Where a table says "Not stated", the guide is silent and the example relies on OpenShift defaults.

## Status and requirements

| Item | Finding | Source |
|---|---|---|
| Supported? | Yes, single-node and multi-node. | Supported Software; SN guide p4; MN guide p4 |
| What it is | A Cohesity cluster run as OpenShift Virtualization VMs. | SN guide p4, p13 |
| OpenShift versions | 4.14 and later, with no upper limit given. The 4.17 to 4.22 range in [Protect OpenShift clusters and VMs with Cohesity](protect-openshift-clusters-and-vms-with-cohesity.md) is for protecting VMs, not hosting a VE. | SN guide p4 |
| Operators | Only "OpenShift cluster with Virtualization enabled". No NMState, ODF or other operator is named. | SN guide p5 |
| Tools | `oc` and `virtctl` on the machine that talks to the cluster API. | SN guide p5 |
| Permissions | Not stated beyond `oc login`. No SCC, privileged pod, host path or host network is asked for. The VM runs as an ordinary VM in a namespace the guide calls `cohesity-ve`. | SN guide p6 |
| Warning | Single-node: replicate to another cluster or use fault-tolerant storage, and do not use it for long-term data. Multi-node: do not run at replication factor 1. | SN guide p4, p10; MN guide p4, p10 |

Table 1. Status and requirements.

## Image and import

| Item | Finding | Source |
|---|---|---|
| Image | "the Cohesity Virtual Edition qcow2 image". No file name and no download entry are given. | SN guide p7, p10; SN worksheet p1 |
| Import, CLI | `virtctl image-upload dv` creates a DataVolume from the local qcow2, with a size, a storage class and access mode ReadWriteOnce. That DataVolume is the boot disk. The multi-node guide adds `--force-bind`. | SN guide p7; MN guide p7 |
| Import, web console | Virtualization, Storage, DataVolumes, Create, then upload the qcow2. | SN guide p10 |
| Reuse | One upload per image serves one or more VE VMs. | SN guide p7 |
| First login | Through `virtctl console`, or the console tab, with the image's default credentials. Then `ip address` to find the IP, and SSH in. | SN guide p9, p11, p12 |

Table 2. Image and import.

The Cohesity downloads page has no OpenShift image ([Download Cohesity DataProtect images for IBM Cloud](download-cohesity-dataprotect-images.md)). A single-node VE on ROVS booted from the Virtual Robo KVM qcow2, which is also the Defender 2.2.1 file. Its virtual size is exactly 250 GiB, the guide's boot disk size, and the cluster reported `kVirtualRobo`. For multi-node, the likely image is the Cluster VE KVM qcow2, which is an inference that Cohesity has not confirmed.

The multi-node example points every node at the same boot DataVolume. A ReadWriteOnce volume cannot be the boot disk of several running VMs, so in practice each node needs its own clone of the uploaded DataVolume.

## VM specification

| Item | Value | Source |
|---|---|---|
| vCPU | 12, one core per vCPU. The example sets only `cpu.cores`. | SN guide p6, p9 |
| Memory | 32 GB minimum | SN guide p6 |
| CPU model, machine type, firmware | Not stated. The example sets none, so OpenShift's defaults apply. | SN guide p9 |
| Disks | Three: boot (the DataVolume), metadata PVC and data PVC. More metadata and data disks may be added. | SN guide p7 to p9 |
| Boot disk | 250 GB | SN guide p7 |
| Metadata disk | 150 GB minimum each | SN guide p7 |
| Data disk | 512 GB minimum each | SN guide p7 |
| Ratio | Metadata smaller than data, and data at most 16 times metadata. Breaking this gives informational alerts only. | SN guide p7 |
| Units | "GB" and "TB" in the guide mean GiB and TiB. | SN guide p6 |
| Disk bus | `scsi` on all three disks, not virtio-blk. | SN guide p9 |
| Volume mode | Not stated. The storage class's default applies. | SN guide p7, p8 |
| Access mode | ReadWriteOnce for the DataVolume and both PVCs. | SN guide p7, p8, p10 |
| Storage class | Any class from `oc get storageclass` that supports ReadWriteOnce and has room. ODF, Ceph RBD and cloud block are not named. | SN guide p6, p10, p11 |
| Live migration, node placement, anti-affinity | Not mentioned. | None |
| NIC model | Not stated. The example uses a `bridge` binding and no model, so the default (virtio) applies. | SN guide p9 |

Table 3. VM specification.

KubeVirt live migration needs shared ReadWriteMany disks. The guide asks for ReadWriteOnce, so a VE built as the guide says cannot live-migrate. On ODF RBD in Block mode RWX is possible, which is a change from the guide.

## Networking

| Item | Finding | Source |
|---|---|---|
| Single-node example | One NIC on the pod network, with a `bridge` binding. | SN guide p9 |
| Secondary network in the single-node guide | Step 6 says it is for multi-node deployments. The web-console steps still ask for a Multus network "backed by Localnet or equivalent" that is routable between nodes. | SN guide p8, p10 |
| Multi-node example | One NIC on a Multus secondary network (`multus.networkName: cohesity-ve-network`), and no pod network NIC. | MN guide p9 |
| Network objects | A ClusterUserDefinedNetwork with Localnet, plus a NetworkAttachmentDefinition. Only the file names are given, not their contents. | SN guide p8; MN guide p8 |
| NNCP and NMState | Not mentioned. The guide assumes the localnet mapping already exists. | SN guide p8 |
| Network requirement | Persistent IP addresses, and layer 2 and layer 3 reachability between all VE nodes. | SN guide p8 |
| Data and secondary networks | The data (primary) network carries everything. An optional secondary network (static IP only) can carry management or replication. If a secondary network is set, it becomes the default gateway. | SN guide p4, p5; SN worksheet p2, p3 |
| IP assignment | DHCP or static for the data network. | SN worksheet p2 |
| Single-node cluster create | `iris_cli cluster create` with one node IP and metadata fault tolerance 0. No VIP. | SN guide p12 |
| Multi-node cluster create | `iris_cli cluster virtual-robo-create` with node IPs, node IDs and VIPs. | MN guide p12, p28 |
| VIPs | They take incoming traffic and fail over to another node if one goes down. Nodes use their own IPs for outgoing and node-to-node traffic. | SN guide p34 |
| One subnet | All node IPs and VIPs must be on the same subnet. | MN worksheet p3 |
| mDNS | UDP 5353 multicast between nodes, "used for node discovery". | SN guide p41, p43, p114 |
| MAC handling | Not mentioned. | None |
| Promiscuous mode | The worksheets repeat the VMware text about promiscuous mode on ESXi vSwitches, which does not apply to OpenShift. The guide also has a section for building a cluster with promiscuous mode disabled. | SN worksheet p3, p4; SN guide p24, p25 |

Table 4. Networking.

The single-node example gives the VE a pod IP. That IP is private to the cluster and changes when the VM restarts, yet the cluster is created with it fixed. Sources outside OpenShift cannot reach it without a Service for every port. KubeVirt also refuses to live-migrate a VM with a `bridge` binding on the pod network. The localnet secondary network, as in the multi-node guide, is the usable design, even for one node (inference).

A ClusterUserDefinedNetwork creates its own NetworkAttachmentDefinition in each selected namespace, so the separate NAD file may be a leftover or meant for clusters without user-defined networks (inference).

## Multi-node specifics

| Item | Finding | Source |
|---|---|---|
| Node count | 3 to 24 nodes | MN worksheet p3 |
| One VM per node | Create one VM per Cohesity node, each with its own boot, metadata and data disks. PVC names must be unique per node. | MN guide p7 to p9 |
| Anti-affinity | Not mentioned. Two Cohesity nodes could land on the same worker. | None |
| Fault tolerance | One node failure needs at least 3 nodes. Two failures need at least 5. Not available on single-node. | SN guide p17 |
| Image upload | Adds `--force-bind`. | MN guide p7 |

Table 5. Multi-node specifics.

## What works on ROVS

The single-node rows were built on a ROVS cluster (OpenShift 4.21, ODF, bare metal workers) with DataProtect 7.4.1 and the Virtual Robo KVM qcow2. The multi-node rows are untested.

| Guide asks for | On ROVS | Verdict |
|---|---|---|
| OpenShift 4.14 or later with Virtualization | ROVS runs 4.21 with the IBM add-on. | Works |
| `virtctl image-upload` | Needs the CDI upload proxy route to be reachable from where you run it. A private-only cluster may block it. The fallback is a DataVolume that pulls the qcow2 over HTTP, for example from COS. The HTTP route worked with a presigned COS URL on the `s3.direct` endpoint: 45 GB in 9 minutes. CDI's HEAD request gets 403 and it falls back to a scratch download, which is harmless. | Check first |
| Any RWO storage class | ODF (RBD and CephFS) or File Storage for VPC. There is no VPC Block class. The guide does not need VPC Block. | Works |
| SCSI disk bus | Supported by KubeVirt. | Works |
| Localnet network | A namespace-scoped localnet NAD (`physicalNetworkName: vpc-vlans`, `vlanID`), a VNI attached with `ibmcloud ks vni attach baremetal --worker`, and the VNI's MAC on the VM interface gave a real VPC IP by DHCP. It was reachable from a VPN by ping and HTTPS. No cluster-scoped object was needed. You cannot apply your own NNCP on ROVS, but the guide does not ask for one. | Works |
| Network policy | A NetworkPolicy has no effect on a localnet interface, and MultiNetworkPolicy is not served. A security group on the VNI filtered traffic, and it is the only filter. | Works, filter at VPC |
| Live migration | The guide uses RWO disks, so the VM refused it with `DisksNotLiveMigratable`. ROVS live migration is also same-zone only. | Not with the guide's design |
| Multi-node VIP failover | A VIP must move between VMs on different workers. VPC delivers only to IPs it has bound to an interface. A floating VLAN interface with IP spoofing lets a VM send from the VIP, but VPC must also route replies to it. | Likely blocker, untested |
| mDNS multicast | VPC does not carry multicast between servers. `virtual-robo-create` takes node IDs and IPs, so discovery may not be needed. | Likely blocker, untested |
| All nodes on one subnet | One VPC VLAN and subnet, reached from every worker in one zone. | Works in one zone |

Table 6. How the guide's requirements fit ROVS.

What the single-node build showed:

- With the guide's example, the VM got machine type `pc-q35-rhel9.6.0`, BIOS firmware and CPU `host-model`. Storage was ODF RBD, Block mode, RWO.
- `iris_cli cluster virtual-robo-create` works for one node. It asks two y/n questions, each answered with a single key press. The guide's `cluster create ... metadata-fault-tolerance=0` was not tried.
- Password SSH as `cohesity` stops working when the services start, before any cluster exists. Use `virtctl console`, and set `stty rows` and `cols` there before running `iris_cli`.

A VE on ROVS installs nothing into OpenShift's Velero, so [the OADP conflict](protect-openshift-clusters-and-vms-with-cohesity.md) does not apply to it.

## What is not answered

- Which download entry is "the Cohesity Virtual Edition qcow2 image": Virtual Robo KVM, Cluster VE KVM or OCI. Ask Cohesity.
- Whether Cohesity supports a VE with ReadWriteMany disks so that it can live-migrate.
- Which firmware and machine type the image expects. The example sets none, and a single-node VE booted with BIOS.
- Whether the VE's localnet interface must use the MAC that VPC gave the VLAN interface, as it must on bare metal KVM.
- How a VIP would move between VE VMs on VPC, and whether cluster creation needs mDNS when node IDs are given.
- Whether `virtctl image-upload` can reach the CDI upload proxy on a private-only ROVS cluster.

## Next steps

- [Protect OpenShift clusters and VMs with Cohesity](protect-openshift-clusters-and-vms-with-cohesity.md) covers protecting workloads on a cluster.
- [Run a Cohesity cluster on IBM Cloud](run-a-cohesity-cluster-on-ibm-cloud.md) compares this route with the others.
- The [foundation set](../foundation/index.md) builds an OpenShift Virtualization cluster.

## Where these come from

- Cohesity setup guides and worksheets for each hypervisor, including OpenShift: [https://docs.cohesity.com/docs/setup/Welcome/InitialClusterSetup.htm](https://docs.cohesity.com/docs/setup/Welcome/InitialClusterSetup.htm)
- Supported Software: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/SupportedVersions.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/SupportedVersions.htm)
- Cohesity Virtual Edition: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Concepts/VirtualEdition.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Concepts/VirtualEdition.htm)
