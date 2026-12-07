# Check how IBM Storage Defender Data Protect uses IBM Cloud

IBM documents one use of IBM Cloud with Data Protect: an on-premises cluster that archives to Object Storage. This page lists what IBM states and what it omits.

![An on-premises Data Protect cluster archives over S3 to an IBM Cloud Object Storage bucket that acts as a vault. Key Protect holds your own encryption keys for the bucket.](images/data-protect-on-ibm-cloud.drawio.svg)

The diagram shows the only IBM Cloud use that IBM's Defender documents describe. [Download the editable diagram](images/data-protect-on-ibm-cloud.drawio.svg).

## Terms used on this page

- **IBM Cloud Object Storage (COS):** IBM Cloud's object storage service. Data Protect uses it as an external target, a place to archive backups.
- **Object lock:** a COS feature that makes objects impossible to change or delete until a retention period ends.
- **Cyber vault:** an immutable COS bucket, with object lock on, that holds archived backups.
- **Deployable Architecture (DA):** an IBM Terraform module that creates a set of IBM Cloud resources together.
- **Virtual Edition (VE):** Data Protect delivered as a virtual machine image.
- **Connection Manager:** the on-premises agent for the Data Resiliency Service.
- **Context-based restrictions (CBR):** IBM Cloud rules that limit where requests to a resource can come from.

## The short answer

IBM's Defender documents never describe running Data Protect on IBM Cloud. They are silent on VPC, VMware on IBM Cloud, PowerVS and Red Hat OpenShift on IBM Cloud as places to host a cluster, a DMS Private instance, a Connection Manager or a clean room. The one IBM Cloud touchpoint that IBM documents is COS as an external target, including a "cyber vault" Deployable Architecture.

The documents compared are the DMS and DRS user guides, five Redbooks and Redpapers, IBM support pages and IBM announcements. [Find IBM Storage Defender downloads and versions](defender-downloads-and-versions.md) lists the images IBM ships.

## Topic by topic

| Topic | What IBM says | IBM is silent on |
|---|---|---|
| Cluster on VPC virtual servers | Nothing. DMS deploys Cloud Edition only to AWS, Azure and GCP. There is no IBM Cloud image. | Everything |
| Cluster on VPC bare metal | The 2.2.x download page offers a VE for "Red Hat Linux KVM", cluster and single node. It does not name a host. | Whether IBM supports KVM on a VPC bare metal server |
| Cluster on VMware on IBM Cloud | Nothing IBM Cloud-specific. VE on ESXi is standard. | Whether IBM treats VCF on Classic or VPC as a normal vSphere host |
| Cluster "in the public cloud" | VE can run "out in the public cloud". No cloud is named. | Which clouds |
| VE on OpenShift or ROVS | No IBM mention. The third-party software matrix has no VE platform list. Its OpenShift rows are for protecting OpenShift, not hosting a cluster. | Everything. Cohesity 7.4.1 qualifies VE on OpenShift, and IBM ships no image for it. |
| Protecting OpenShift and OpenShift Virtualization | Supported as a workload. KubeVirt: OpenShift 4.17 to 4.18 from 7.2.2_u2, 4.19 from 7.2.2_u1, 4.20 to 4.21 from 7.3.2_p1, 4.22 from 7.4_p2. Kubernetes (OpenShift) up to 4.22 from 7.4.0. | ROKS on IBM Cloud specifically |
| Protecting Power | "Linux PowerPC" agents are ticked for every version from 7.1.2 to 7.4.1. AIX 7.1 TL3 SP0 and later, 7.2 and 7.3 are supported. Linux on Z from 7.3.1. IBM i is not listed. | PowerVS by name, and IBM i |
| COS as an external target | Listed. The service URL format is `s3.private.<region>-<site>.cloud-object-storage.appdomain.cloud`, over HTTPS, with Signature v4 preferred (v2 also works). It is a Standard-tier target. | Object lock, storage classes, and whether to use the "IBM Cloud" or the generic S3 type |
| COS in the software matrix | IBM COS is ticked for 7.2.2 to 7.4.1 and crossed for 7.1.2, 7.2.0 and 7.2.1. The table heading says "for data protection". | Whether the table means COS as a backup target or COS as a protected source |
| COS as a CloudArchive target, worked example | An on-premises COS Accessor at a private IP, "Incremental with Periodic Full". | IBM Cloud public COS; object lock |
| COS Cyber Vault | An IBM announcement says COS object lock makes objects impossible to change or delete. It lists CBR by IP, VPN, VPC or geography, and Key Protect for your own keys. | Where the cluster runs, and which Data Protect versions are supported |
| COS Cyber Vault Deployable Architecture | It creates COS (vault, logs and metrics buckets), Key Protect, Cloud Logs, CBR, and endpoint-type limits (public, private, direct). Object lock is off by default. When turned on, the default retention is 1 year. | How to register the bucket in Data Protect |
| DMS service and IBM Cloud | Not stated. The host is `usea-prod.storage-defender.ibm.com`. | Hosting cloud and regions |
| DRS service and IBM Cloud | Not stated. The outbound list includes AWS CloudFront and an AWS S3 bucket in us-east-2. | Hosting cloud and regions |
| Connection Manager on IBM Cloud | An ISO for VMware (hardware v19 or later), Hyper-V or bare metal, with 4 cores (x86-64-v3), 16 GB and 256 GB. REDP-5744 says "on-premises data center or cloud instance". | IBM Cloud by name. A VPC virtual server is neither VMware nor Hyper-V. Bare metal or VMware on IBM Cloud would fit the stated forms. |
| Clean room on IBM Cloud | Clean-room recovery is for VMware VMs through vCenter only. In a cloud, isolate the clean room with separate cloud accounts. | Whether a VCF on IBM Cloud vCenter is supported as a clean room |
| Multitenancy for a service provider | DMS "Organizations" lets a service provider run tenants across many clusters. Clusters must be 6.6.0c or later. | Any IBM Cloud service-provider model |
| Storage Virtualize for Public Cloud | Part of the Defender bundle, installed from IBM Marketplace on IBM Cloud, AWS or Azure. It has its own RU conversion line for IBM Cloud. | How it relates to Data Protect. It does not. |

Table 1. What IBM's documents say about IBM Cloud, by topic.

## What was run in the lab

- A Data Protect 7.2.1 VE (Defender 2.0.13) ran as an OVA on VMware in IBM Cloud. The cluster used IBM Cloud private DNS and the IBM Cloud NTP server `servertime.service.softlayer.com`. It was claimed into DMS at `usea-prod.storage-defender.ibm.com`. A second cluster ran on premises.
- Moving the 22 GB OVA into IBM Cloud with Aspera through COS took more than two days and several restarts, because tokens expired.
- A COS cyber vault demo used the Deployable Architecture with an immutable bucket in us-east.

IBM does not document these runs. They show only that the steps worked.

## Where IBM's documents conflict with each other or with Cohesity

1. **Bucket-level object lock and Cohesity's own lock.** The Deployable Architecture turns on COS object lock with a default retention of 1 year when you enable it. Cohesity says incremental-forever archives must not go to a target with a default lock period, and advises against default retention in general. IBM's announcement and the DA say nothing about this. A vault with incremental-forever archive may fail. Periodic-full archive is the safer assumption until tested.
2. **The COS storage type in Data Protect.** Cohesity's "IBM Cloud" storage type does not support archive object lock. The generic S3 type does. IBM's external-targets page gives only the endpoint and signature.
3. **The software matrix crosses out COS for 7.1.2 to 7.2.1,** but SG24-8554 (7.1.x era) documents COS archive working. The matrix column may mean "qualified"; IBM does not say. COS worked as a generic S3 target before 7.2.2 in the Redbook's example.
4. **The endpoint format is `s3.private...`.** That endpoint is reachable only from the IBM Cloud private network. A cluster in a customer data centre needs Direct Link, or a public or direct endpoint. The DA can restrict to any of the three. IBM's page shows only the private one.

## What this means

- The only IBM-documented way to use IBM Cloud with Defender is on-premises Data Protect, plus COS as an off-site archive or vault.
- Hosting the cluster on IBM Cloud rests on Cohesity's generic VE support (ESXi, or KVM on bare metal) and on the VMware run in the lab section. IBM Storage has not published anything for it.

## What IBM does not state

- Whether a Data Protect VE is supported on VMware on IBM Cloud (VCF on Classic or VPC), and on KVM on VPC bare metal. It worked in practice on 7.2.1, but no IBM statement exists.
- Whether IBM will ship a VE image for OpenShift, so that ROVS becomes a supported host.
- Whether PowerVS is supported for the AIX and Linux PowerPC agents, and the latency and routing to a cluster over Transit Gateway.
- For the COS Cyber Vault, which storage type and archive format to use, and whether bucket object lock conflicts with incremental-forever archive.
- Where DMS and DRS are hosted, and whether an EU region exists.
- Whether DMS Private can run on IBM Cloud, for example on ROKS.

## Next steps

- [Find IBM Storage Defender downloads and versions](defender-downloads-and-versions.md)
- [Check IBM Storage Defender Data Protect support dates](data-protect-support-and-lifecycle.md)

## Where these come from

- IBM announcement, Enhancing cyber resilience with IBM Cloud Object Storage and IBM Storage Defender Data Protect: [https://www.ibm.com/new/announcements/enhancing-cyber-resilience-with-ibm-cloud-object-storage-and-ibm-storage-defender-data-protect](https://www.ibm.com/new/announcements/enhancing-cyber-resilience-with-ibm-cloud-object-storage-and-ibm-storage-defender-data-protect)
- COS Storage Defender Deployable Architecture, terraform-ibm-modules: [https://github.com/terraform-ibm-modules/terraform-ibm-cos-storage-defender](https://github.com/terraform-ibm-modules/terraform-ibm-cos-storage-defender)
- IBM Storage Defender Data Management Service User's Guide: [https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf](https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf)
- IBM Redbooks SG24-8554-00: [https://www.redbooks.ibm.com/redbooks/pdfs/sg248554.pdf](https://www.redbooks.ibm.com/redbooks/pdfs/sg248554.pdf) and REDP-5744-02: [https://www.redbooks.ibm.com/redpapers/pdfs/redp5744.pdf](https://www.redbooks.ibm.com/redpapers/pdfs/redp5744.pdf)
- IBM support pages "Supported external targets" and the Third-party software support matrix, on [https://www.ibm.com/support/pages](https://www.ibm.com/support/pages)
