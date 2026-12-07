# Host Helios and Gaia yourself with Cohesity Self-Managed

Run Helios Self-Managed 2.0.0 and Gaia Self-Managed 1.4.0 on your own infrastructure: what they are, what they need and which clusters they support.

![Helios and Gaia hosted by you. The diagram shows: Helios Self-Managed 2.0.0; Supported clusters; Gaia Self-Managed 1.4.0.](images/host-helios-and-gaia-yourself.drawio.svg)

[Download the editable diagram](images/host-helios-and-gaia-yourself.drawio.svg). Bold labels are what you host and what it supports. Callout 1 is Helios Self-Managed 2.0.0. Callout 2 is supported clusters. Callout 3 is gaia Self-Managed 1.4.0.

## Terms used in this page

- **Helios:** Cohesity's multi-cluster manager. Helios Self-Managed is Helios hosted by the customer instead of by Cohesity.
- **Gaia:** Cohesity's AI search and question answering over backup data. It uses retrieval-augmented generation.
- **Gaia AI Engine:** the part of Gaia that runs on OpenShift or Kubernetes with GPUs.
- **Virtual Edition (VE):** a Cohesity deployment that runs as virtual machines.
- **Object backup:** one object backed up once. One VM backed up every 4 hours is 6 object backups per day.
- **Quorum:** approval by more than one administrator before a critical action.
- **FortKnox Self-Managed:** an on-premises vault cluster.
- **SmartFiles S3 view:** an S3 endpoint served by a DataProtect cluster.

## What Helios Self-Managed is

- It is Helios, hosted by the customer. It gives fleet management, reporting, global search, alerts, and anomaly and threat detection.
- It suits dark sites, strict regulation, or sites that cannot reach Cohesity's SaaS.
- Managing self-managed clusters through it needs no extra licence.
- Supported cluster versions are 7.2.2 or later, 7.3, 7.3.1, 7.3.2 and 7.4. The overview does not list 7.4.1.

## Deployment options

| | Virtual Edition | Physical appliance |
|---|---|---|
| Platform | VMware ESXi 8.0 or later only | HPE DL325 Gen11, HPE DL380 Gen11, Cisco UCS C220 M8, CX8305H (end of sale) |
| Nodes | 4, 5 or 6 VMs | 4 minimum, all the same model; CX8305H needs 6 |
| Per node | 16 vCPU, 64 GB RAM, 2 TB data disk, 480 GB boot disk | Cluster total of at least 150 physical cores and 1 TB RAM |
| Storage | Local SSD datastore. FC SAN is allowed if write latency is 1.4 ms or less and read latency is 2 ms or less. | Local |
| Fault tolerance | 4 VMs: none. 5 or 6 VMs: survives loss of 1 node. | Survives loss of 1 node |
| Scale (object backups per day) | 4 or 5 VMs: 100,000 with 6 months retention. 6 VMs: 250,000. | 1,000,000 with 1 year retention |
| Add-ons | 5 VMs: Gaia. 6 VMs: Gaia, Data Security, or both. | None listed |
| Scaling | Scale out only. You cannot remove nodes to scale down. | None listed |

Table 1. Helios Self-Managed deployment options.

Helios runs as Kubernetes pods with two copies of all data. It survives one full node failure or two SSD failures in one node. The overview says physical four-node clusters survive one node failure, while the VE table says a 4-VM deployment has no fault tolerance. The docs do not explain the difference.

## What is new in 2.0.0

- An upgrade path from 1.3.0 to 2.0.0.
- Five- and six-VM VE sizes, with fault tolerance.
- The Advanced Data Security add-on, which brings Rapid Threat Hunt. It scans backups for known-bad file hashes and works in dark sites.
- Helios's own backup to S3 now requires certificate checks. Existing S3 backup settings need the CA certificate added.
- Disk replacement on physical nodes.
- Configuration backup for more source types.
- A redesigned UI, quorum warnings, and download of files flagged by anti-ransomware.

## Network

- Clusters reach the appliance on TCP 30005.
- Nodes find each other with mDNS (UDP 5353) and use VXLAN on UDP 8472 and 8473.
- The appliance uses the same support-channel hosts as a cluster.

See [Open the ports and plan the network for a Cohesity cluster](open-the-ports-and-plan-the-network-for-a-cohesity-cluster.md).

## Helios in a FortKnox Self-Managed vault

Helios Self-Managed is optional for a vault. You need it only for quorum approvals. Cohesity recommends a dedicated instance inside the vault network ([Set up a FortKnox Self-Managed vault](set-up-a-fortknox-self-managed-vault.md)).

## What Gaia Self-Managed is

- Gaia answers questions over backup data. The self-managed version keeps the data on premises.
- It has three parts: the Gaia service, installed as an add-on to Helios Self-Managed; DataProtect clusters, which are the data source; and the Gaia AI Engine.

### Hardware

- The AI Engine needs at least 256 vCPU (128 cores with SMT), 4 GPUs, 256 GB RAM and 15.36 TB of local storage. SAN is not supported.
- Qualified GPUs are L40S, H100, H200 and RTX PRO 6000.
- Qualified servers are HPE DL385 Gen11, HPE DL380a Gen12, Cisco UCS C240 M8 and Fujitsu PRIMERGY RX2540 M8.

### Software

- Supported Kubernetes platforms are OpenShift 4.15 or later (the platform Cohesity [recommends](https://docs.cohesity.com/docs/insights/data-insights/gaia-self-managed/software-requirements.htm)), ROSA or ARO 4.19 or later, and EKS, AKS or NVIDIA DGX Kubernetes 1.29 or later.
- It needs the LVM Storage operator, MetalLB 0.15.2 or later, the NVIDIA GPU operator and a Quay or Harbor registry.
- It needs an S3 endpoint. Cohesity suggests a SmartFiles S3 view, on TCP 3000.
- It needs a RHEL 9.4 jump host with 500 GB free, because the package is about 90 GB compressed.
- It needs one floating IP for the load balancer, not DNS round-robin, and a /21 for Kubernetes.
- Gaia 1.4.0 pairs with Helios Self-Managed 1.3.0 plus a patch, and with DataProtect 7.2.2_u2, 7.3, 7.3.1-p1 or 7.3.2.

## What is not answered

- Whether Helios Self-Managed 2.0.0 supports DataProtect 7.4.1 clusters. The overview lists up to 7.4.
- Whether Gaia 1.4.0 runs on Helios Self-Managed 2.0.0. The matrix lists only 1.3.0, but the 2.0.0 sizing table offers Gaia as an add-on on 5 or more VMs.
- Whether Gaia supports DataProtect 7.4.x. The matrix stops at 7.3.2.
- Whether the AI Engine could run on IBM Cloud Red Hat OpenShift (ROKS) with GPU bare metal. ROKS is not in Cohesity's list, and MetalLB and the LVM operator are not standard on ROKS.

## Next steps

- [Isolate tenants on a Cohesity cluster](isolate-tenants-on-a-cohesity-cluster.md) covers Helios multitenancy.
- [Understand self-managed Cohesity DataProtect](understand-self-managed-cohesity-dataprotect.md) maps all the offerings.

## Where these come from

- Helios Self-Managed overview: [https://docs.cohesity.com/docs/helios/2.0.0/self-managed/overview.htm](https://docs.cohesity.com/docs/helios/2.0.0/self-managed/overview.htm)
- Appliance overview: [https://docs.cohesity.com/docs/helios/2.0.0/self-managed/appliance/overview.htm](https://docs.cohesity.com/docs/helios/2.0.0/self-managed/appliance/overview.htm)
- Fault tolerance: [https://docs.cohesity.com/docs/helios/2.0.0/self-managed/fault-tolerance.htm](https://docs.cohesity.com/docs/helios/2.0.0/self-managed/fault-tolerance.htm)
- What's new: [https://docs.cohesity.com/docs/helios/2.0.0/self-managed/whats-new.htm](https://docs.cohesity.com/docs/helios/2.0.0/self-managed/whats-new.htm)
- Firewall ports: [https://docs.cohesity.com/docs/helios/2.0.0/self-managed/appliance/firewall-ports.htm](https://docs.cohesity.com/docs/helios/2.0.0/self-managed/appliance/firewall-ports.htm)
- Gaia Self-Managed overview: [https://docs.cohesity.com/docs/insights/data-insights/gaia-self-managed/overview.htm](https://docs.cohesity.com/docs/insights/data-insights/gaia-self-managed/overview.htm)
- Gaia hardware requirements: [https://docs.cohesity.com/docs/insights/data-insights/gaia-self-managed/hardware-requirements.htm](https://docs.cohesity.com/docs/insights/data-insights/gaia-self-managed/hardware-requirements.htm)
- Gaia software requirements: [https://docs.cohesity.com/docs/insights/data-insights/gaia-self-managed/software-requirements.htm](https://docs.cohesity.com/docs/insights/data-insights/gaia-self-managed/software-requirements.htm)
