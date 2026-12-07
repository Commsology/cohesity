# Run a Cohesity DataProtect cluster on IBM Cloud

A Cohesity cluster on IBM Cloud VPC virtual servers is not supported. This page lists the supported routes, VE sizing, the version map and VPC network limits.

![Routes to run Cohesity on IBM Cloud. The diagram shows: VPC bare metal RHEL KVM, VE; VMware on IBM Cloud VE for ESXi; ROVS cluster VE on OpenShift; VPC virtual server not supported.](images/run-a-cohesity-cluster-on-ibm-cloud.drawio.svg)

[Download the editable diagram](images/run-a-cohesity-cluster-on-ibm-cloud.drawio.svg). Bold labels are the four routes; callout 4 is not supported. Callout 1 is vPC bare metal RHEL KVM, VE. Callout 2 is vMware on IBM Cloud VE for ESXi. Callout 3 is rOVS cluster VE on OpenShift. Callout 4 is vPC virtual server not supported.

## Terms used in this page

- **VSI:** a VPC virtual server instance.
- **Virtual Edition (VE):** a Cohesity cluster that runs as virtual machines.
- **ROBO:** a single-node VE for small sites.
- **Cloud Edition:** a Cohesity cluster built from cloud VMs. It exists for AWS, Azure, GCP and OCI.
- **ROVS:** Red Hat OpenShift Virtualization Service on VPC bare metal.
- **VIP:** a virtual IP address that clients, agents and replication partners connect to. It moves to another node when a node fails.
- **mDNS:** multicast DNS on UDP 5353, which nodes use to find each other.
- **Hardware Universe:** Cohesity's sizing reference.
- **Defender:** IBM Storage Defender. Defender Data Protect is DataProtect under the IBM name.

## The routes

| Option | IBM Cloud substrate | Cohesity package | Supported? |
|---|---|---|---|
| A | VPC bare metal server running RHEL with KVM | Virtual Edition for RHEL. Single-node (ROBO) or three-node clustered. | Yes. Cohesity lists RHEL KVM as a VE hypervisor. |
| B | VMware on IBM Cloud: VCF on Classic, VCF on VPC, or vCenter Server | VE for VMware ESXi. Single-node or clustered. | Yes. |
| B2 | Red Hat OpenShift Virtualization on VPC bare metal (ROVS) | VE for Red Hat OpenShift, new in 7.4.1 | Cohesity qualified VE on OpenShift in 7.4.1. A single-node VE booted and formed a cluster on ROVS. The scope (versions, storage, network) is not published, and multi-node is untested. |
| C | VPC VSI booted from a Cohesity image | None for IBM Cloud. | No. Cloud Edition exists only for AWS, Azure, GCP and OCI. |

Table 1. The ways to run a Cohesity cluster on IBM Cloud.

Option C is unsupported by Cohesity, but it worked in a test with 7.4.1. Cohesity's OCI image, imported as a VPC custom image, booted on a `bx2-16x64` VSI, took its IP address by DHCP, saw its virtio-blk data volumes and formed a single-node cluster through the Cloud Edition API (`kOciCloud`). The `iris_cli` tool refused to create a cluster. Never present this as supported.

This does not change the answer for VPC VSIs. OpenShift Virtualization on VPC needs bare metal workers.

## Evidence that no IBM Cloud image exists

- Cloud Edition is published for AWS, Azure, GCP and OCI only. The "Cloud Platforms" page lists only AWS, Azure and GCP.
- VE runs on a VM on one of these hypervisors: VMware vCenter Server, Microsoft Hyper-V, Nutanix AHV, RHEL KVM, AlmaLinux or OCI Linux KVM. A multi-node VE is not supported on Hyper-V.
- IBM's Defender 2.2.x download page lists packages for ESXi, Hyper-V, AHV, RedHat Linux KVM, Azure, GCP, AWS and physical ISO. It does not mention IBM Cloud or VPC.
- A search of the Cohesity documentation site for "IBM Cloud" returned no results. The same search returned nothing for "KVM", so the result does not prove there is no mention.

## VE sizing

| Hypervisor | Layout | Size | vCPU | RAM (GB) | Capacity (TB) |
|---|---|---|---|---|---|
| ESXi | single or multi-node | SMALL | 12 | 32 | 8 |
| ESXi | single or multi-node | LARGE | 24 | 64 | 16 |
| RHEL KVM | single or multi-node | SMALL | 4 | 32 | 8 |
| RHEL KVM | single or multi-node | MEDIUM | 12 | 32 | 8 |
| RHEL KVM | single or multi-node | LARGE | 24 | 64 | 16 |

Table 2. VE sizes from the Hardware Universe for 7.4.1.

The system disk on every VE is 250 GB from 7.3.1. Before 7.3.1 it was 81 GB. RHEL KVM needs RHEL Server 7.6 or later, with kernel 3.10.0-957 or later.

## Version map

| IBM Storage Defender | Data Protect (Cohesity) |
|---|---|
| 2.2.0 | 7.4.0 |
| 2.2.1 | 7.4.1 |
| 2.0.13 | 7.2.1 |

Table 3. Defender versions and the DataProtect versions they ship.

## Network features that bear on VPC

Cohesity's own requirements are below. [Plan a Cohesity Virtual Edition install on RHEL KVM](plan-a-cohesity-virtual-edition-install-on-rhel-kvm.md) and [Open the ports and plan the network for a Cohesity cluster](open-the-ports-and-plan-the-network-for-a-cohesity-cluster.md) give the detail.

- **Floating VIPs.** VIPs move to another node when a node fails. The open question for VPC is whether a VPC interface can take over an IP without an API call, for example through a gratuitous ARP.
- **mDNS multicast (UDP 5353)** is used node to node and for node discovery when a cluster is built or a node is added. VPC does not generally carry multicast.
- **VLANs** carry tenant isolation and per-VLAN VIPs. A VE guest on a VPC bare metal host needs VLAN-tagged interfaces.
- **Overlay traffic between nodes** uses Flannel VXLAN (UDP 8472, 8473, 8285) and OVN (TCP 6641 to 6644). VPC security groups must allow it.
- Cloud Edition on AWS, Azure and GCP shows that Cohesity can run without layer 2 VIPs when it builds for a specific cloud. That is a Cohesity engineering choice for each cloud, and a customer cannot reproduce it on VPC.
- On VPC bare metal, these questions apply to the network the VE guests see: the host bridge or the OpenShift secondary network. They do not apply to the VPC fabric directly.

## A FortKnox vault on IBM Cloud

A production FortKnox Self-Managed vault must run on physical, Cohesity-qualified hardware. VE is allowed for a proof of concept only. A supported vault cannot be built on IBM Cloud. [Set up a FortKnox Self-Managed vault](set-up-a-fortknox-self-managed-vault.md) gives the rules.

## What is not answered

- Whether Cohesity would support a VE on ROVS. The scope is in the OpenShift setup PDF.
- Whether Cohesity would grant a support exception for VPC VSIs. Only Cohesity product management can say. The Hardware Universe shows exceptions exist for some hardware, for example HPE Alletra.

## Next steps

- [Choose a Cohesity DataProtect cluster edition](choose-a-cohesity-cluster-edition.md) compares the editions.
- [Run Cohesity Virtual Edition on OpenShift](run-cohesity-virtual-edition-on-openshift.md) covers option B2.
- The [Defender set](../defender/index.md) covers the IBM name for the same software.

## Where these come from

- Cohesity Cloud Edition: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Doc/ngce.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Doc/ngce.htm)
- Cohesity Virtual Edition: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Concepts/VirtualEdition.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Concepts/VirtualEdition.htm)
- IBM Storage Defender 2.2.x download information: [https://www.ibm.com/support/pages/download-information-ibm-storage-defender-22x-data-protect](https://www.ibm.com/support/pages/download-information-ibm-storage-defender-22x-data-protect)
- Hardware Universe: [https://docs.cohesity.com/docs/hardware/Matrix/hardware-universe.htm](https://docs.cohesity.com/docs/hardware/Matrix/hardware-universe.htm)
- What's new in 7.4.1: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/WhatsNew741.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/WhatsNew741.htm)
- Manage firewall ports: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Setup/OpenPorts.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Setup/OpenPorts.htm)
- Manage VLANs: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/ManageVLANs.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/ManageVLANs.htm)
