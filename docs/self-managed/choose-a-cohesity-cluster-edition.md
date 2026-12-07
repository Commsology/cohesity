# Choose a Cohesity DataProtect cluster edition

Compare the Cohesity DataProtect 7.4.1 cluster editions (physical, ROBO, clustered VE and Cloud Edition), where each runs, and the upgrade paths.

![Cohesity DataProtect cluster editions. The diagram shows: Physical edition; ROBO single-node VE; Clustered VE; Cloud Edition AWS, Azure, GCP, OCI.](images/choose-a-cohesity-cluster-edition.drawio.svg)

[Download the editable diagram](images/choose-a-cohesity-cluster-edition.drawio.svg). Bold labels are the editions compared on this page. Callout 1 is physical edition. Callout 2 is rOBO single-node VE. Callout 3 is clustered VE. Callout 4 is cloud Edition AWS, Azure, GCP, OCI.

## Terms used in this page

- **Physical edition:** Cohesity nodes on Cohesity or qualified partner hardware.
- **ROBO or single-node VE:** one virtual machine that forms a one-node cluster, for small or remote sites that replicate back to a central cluster.
- **Clustered VE:** several virtual machines that form one multi-node cluster.
- **Virtual Edition (VE):** a Cohesity cluster that runs as virtual machines on a hypervisor.
- **Cloud Edition:** a cluster built from cloud virtual machines, with bulk data in the cloud's object store.
- **CloudTier:** a feature that moves cold data to an external target while the data stays part of the primary copy.
- **CloudArchive:** a feature that keeps a second copy of backups on an external target.
- **Hardware Universe:** Cohesity's hardware and sizing reference.
- **ROVS:** Red Hat OpenShift Virtualization Service, IBM's managed OpenShift Virtualization on VPC bare metal.

Defender 2.2.1 is DataProtect 7.4.1. VE sizing is in [Run a Cohesity cluster on IBM Cloud](run-a-cohesity-cluster-on-ibm-cloud.md).

## The editions

| Edition | What it is | Where it runs | Notes |
|---|---|---|---|
| Physical | Cohesity nodes on Cohesity or qualified partner hardware. | Customer data centre. | Setup guides per model are PDFs on the Cohesity setup page. |
| Heterogeneous physical | One cluster that mixes node models. | Customer data centre. | Allowed mixes: several Cohesity models; Cohesity models plus one partner's hardware; or one partner's hardware only. |
| ROBO or single-node VE | One VM, one node. | A hypervisor (Table 2). | Upgrading a single-node cluster reboots it, and no jobs run during the reboot. |
| Clustered VE | Several VMs form one multi-node cluster. | A hypervisor (Table 2). Not supported on Hyper-V. | |
| Cloud Edition | A cluster of cloud VMs, with bulk data in the cloud's object store. | AWS, Azure, GCP, OCI. | |

Table 1. The cluster editions.

## Where Virtual Edition may run in 7.4.1

| Hypervisor | Single-node | Multi-node |
|---|---|---|
| VMware | Yes | Yes |
| Microsoft Hyper-V | Yes | No |
| Nutanix AHV | Yes | Yes |
| Red Hat Enterprise Linux (KVM) | Yes | Yes |
| Red Hat OpenShift | Yes | Yes |
| AlmaLinux | Yes | Yes |
| OCI Linux KVM | No | Yes |

Table 2. Hypervisors that Cohesity supports for Virtual Edition.

Red Hat OpenShift is new in 7.4.1. The release notes say VE is qualified on OpenShift, aimed at customers leaving VMware. The setup page lists single-node and clustered setup guides and worksheets for each hypervisor, including OpenShift. The VE concept page does not yet mention OpenShift, and the Hardware Universe had no OpenShift entry, so Cohesity publishes no VE sizing for OpenShift. [Run Cohesity Virtual Edition on OpenShift](run-cohesity-virtual-edition-on-openshift.md) gives what the OpenShift guides say.

## Cloud Edition

- Cloud Edition is published for AWS, Azure, GCP and OCI only.
- AWS sizes use m6i and m6a instances with gp3 volumes for metadata, cache and boot:
  - Entry: 8 vCPU, 32 GB
  - Core: 16 vCPU, 64 GB
  - Archive: 16 vCPU, 64 GB, with larger disks
  - Performance: 32 vCPU, 128 GB
- The primary copy of data is down-tiered to the cloud object store. You cannot unregister the external target that holds it.
- Cloud Edition on AWS does not support CloudTier, CloudArchive with periodic full, or direct migration from legacy Cloud Edition.
- Setup steps are in PDFs, for example `/Setup/PDFs/SetupGuideNGCEAWS.pdf`.
- Cloud Edition is not supported as a FortKnox Self-Managed vault.

## Upgrade paths to 7.4.1

- You can upgrade directly to 7.4.1 from any 7.1.x, 7.2.x, 7.3.x or 7.4 release.
- From 6.8.x, upgrade to 7.1.2_u6 first.
- Rollback is not supported.
- Since 7.2.2 the base OS is RHEL 9 and time sync uses chronyd. Windows time servers (W32Time) are not supported as NTP sources.
- The upgrade page still gives a small VE as 12 vCPU, 32 GB and a 64 GB OS disk, and a large VE as 24 vCPU, 64 GB and a 64 GB OS disk. The Hardware Universe gives a 250 GB system disk from 7.3.1. In the lab, every 7.4.1 node had a 250 GB system disk: the OCI image's qcow2 header gave exactly 250 GiB, and `lsblk` showed `sda` or `vda` at 250G on the VE on a ROVS cluster and on VPC servers. Plan for 250 GB. Cohesity has not corrected the upgrade page.

## What is not answered

- The OpenShift versions, storage classes and network set-ups that are qualified for VE. The answers are in the OpenShift setup-guide PDFs. This matters to ROVS on VPC bare metal.

## Next steps

- [Run a Cohesity cluster on IBM Cloud](run-a-cohesity-cluster-on-ibm-cloud.md) says which editions IBM Cloud can host.
- [Plan a Cohesity Virtual Edition install on RHEL KVM](plan-a-cohesity-virtual-edition-install-on-rhel-kvm.md) covers the KVM route.

## Where these come from

- Cohesity Virtual Edition: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Concepts/VirtualEdition.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Concepts/VirtualEdition.htm)
- Supported Software: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/SupportedVersions.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/SupportedVersions.htm)
- Heterogeneous clusters: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/SupportedHeterogeneousCluster.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/SupportedHeterogeneousCluster.htm)
- Cloud Edition: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Doc/ngce.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Doc/ngce.htm)
- Upgrade notes: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/Upgrade.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/Upgrade.htm)
- Initial cluster setup: [https://docs.cohesity.com/docs/setup/Welcome/InitialClusterSetup.htm](https://docs.cohesity.com/docs/setup/Welcome/InitialClusterSetup.htm)
