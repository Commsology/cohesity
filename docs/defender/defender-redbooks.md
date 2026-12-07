# Find IBM Redbooks about IBM Storage Defender Data Protect

Five IBM Redbooks and Redpapers cover parts of Storage Defender. This page lists them, what each covers, and what each says about Data Protect and IBM Cloud.

![IBM Redbooks about Defender Data Protect. The diagram shows: SG24-8554 DMS and Data Protect; REDP-5730 Database protection; REDP-5744 Data Resiliency Service; SG24-8599 Sentinel with CyberSense; REDP-5737 Safeguarded Snapshots.](images/defender-redbooks.drawio.svg)

[Download the editable diagram](images/defender-redbooks.drawio.svg). Bold labels are the five publications this page lists. Callout 1 is sG24-8554 DMS and Data Protect. Callout 2 is rEDP-5730 Database protection. Callout 3 is rEDP-5744 Data Resiliency Service. Callout 4 is sG24-8599 Sentinel with CyberSense. Callout 5 is rEDP-5737 Safeguarded Snapshots.

## Terms used on this page

- **Redbook and Redpaper:** IBM technical publications. A Redpaper is shorter.
- **Data Protection Resource:** IBM's name for a Data Protect cluster as it works under the Data Management Service.
- **CloudArchive:** the Data Protect feature that archives backups to an external object store.
- **Ready Node:** an IBM-supplied physical node for a Data Protect cluster.
- **Universal Data Adapter and Remote Adapter:** Data Protect routes for protecting databases that the cluster has no native integration for.
- **Sentinel:** the Defender component that scans snapshots with CyberSense.

## The publications at a glance

| Number | Title | Date | Data Protect version covered | Relevance to Data Protect on IBM Cloud |
|---|---|---|---|---|
| SG24-8554-00 | IBM Storage Defender: IBM Data Management Service and IBM Data Protect | First edition, March 2025 | Not stated. The screen captures are 7.1.x-era. | High: architecture, deployment options, claiming, COS as an archive target |
| REDP-5730-00 | IBM Storage Defender: Database Protection and Rapid Recovery | First edition, April 2025 | 7.1.1 and 7.1.2 | Medium: portfolio overview and database workflows |
| REDP-5744-02 | IBM Storage Defender Data Resiliency Service | Third edition, June 2026. The second edition was August 2025. | "7.1.1 and 7.1.2", DRS 2.0.13. The edition notice was not updated; the content is current. | Medium: DRS architecture and Connection Manager sizing |
| SG24-8599-00 | IBM Storage Defender: Cyber Resiliency and Scanning with IBM Storage Sentinel powered by Index Engines CyberSense | Draft for review, June 2026 | Not stated | Low: Sentinel on FlashSystem snapshots. Data Protect appears only as "backup anomaly detection". |
| REDP-5737-00 | Data Resiliency Designs: A Deep Dive into IBM Storage Safeguarded Snapshots | September 2024 | Not applicable (Storage Virtualize 8.7) | Low: FlashSystem only |

Table 1. Redbooks and Redpapers on Defender.

Two more items appear on the Redbooks pages. REDP-5759, IBM Storage Protect for Cloud: Safeguarding Critical SaaS Environments, covers SaaS backup with Storage Protect for Cloud, not Data Protect. A publication titled "IBM Storage Defender: Protecting OpenShift Containers and Virtual Machines" is marked "coming soon" and has no number yet. It may matter once published.

No Redbook or Redpaper covers Defender or Data Protect on IBM Cloud, whether VPC, VMware on IBM Cloud or PowerVS. None covers the COS Cyber Vault Deployable Architecture. The words "IBM Cloud" appear in these books only in trademark lists, and in "IBM Cloud Object Storage" used on premises.

## SG24-8554-00: IBM Data Management Service and IBM Data Protect

The authors include C. Burns, P. Gerrard, J. C. Jimenez, J. Tedjai and C. Vollmar.

It covers:

- Chapters 1 and 2: the Defender and DMS overview, and the DMS dashboard tour.
- Chapter 3: Data Protect architecture, deployment types, Ready Nodes, and claiming.
- Chapters 4 and 5: VMware protection, replication, CloudArchive to IBM COS, and rapid VM, file, disk and instant-volume restore.
- Chapter 6: Data Protect archiving to an IBM Storage Protect S3 bucket, and from there to tape.

Its key points are:

- DMS is "cloud-based and licensed as a SaaS subscription". Data Protect clusters work under it as scalable "Data Protection Resources" (section 3.1, Figure 3-1).
- A minimum of four nodes is needed for a physical cluster with n+2 redundancy. Three nodes are possible (section 3.1.1). A minimal Ready Node cluster is four nodes in 8U (section 3.6). Cohesity's own minimum is three.
- VE runs on vCenter, Hyper-V or AHV. A multi-node VE runs on vCenter (section 3.3). The book does not mention KVM, which IBM added later.
- A cluster can run "out in the public cloud" by using VE (section 3.3). No cloud is named.
- Figure 3-2 compares virtual and physical options by front-end TB (FETB). It is a useful sizing picture.
- IBM Professional Services or a Business Partner usually installs physical nodes (section 3.5).
- COS as a CloudArchive target (section 4.7.1): register an S3-compatible external target with the COS Accessor IP, bucket, access key and secret, and AWS Signature v4. The format is "Incremental with Periodic Full". The example is an on-premises COS Accessor at a private IP, not IBM Cloud's public COS service.
- CloudArchive Direct streams data to the object store without keeping a local copy on the cluster. Only the metadata and index stay on the cluster (section 4.7).
- Archive to Storage Protect tape is full copies only, and is meant for weekly or monthly archives (section 6.1).

## REDP-5730-00: Database Protection and Rapid Recovery

It applies to Data Protect 7.1.1 and 7.1.2.

It covers:

- Chapter 1: the Defender, Data Protect and DMS overview, and the database protection options: native integration, Remote Adapter, Universal Data Adapter, SmartTarget (NFS or SMB target), log backup in the policy, MegaFile and Minion, tape through Storage Protect S3, and CloudArchive.
- Chapters 2 to 6: step-by-step protection for SQL Server, Oracle (Oracle adapter and Remote Adapter), Active Directory, Exchange on-premises and PostgreSQL.

Its key points are:

- The IBM platforms in the workload list (section 1.2) are AIX (physical), IBM Db2, SAP Db2 and IBM Storage Scale. Power is not mentioned by name, beyond AIX.
- Instant mass restore: 200 VMs in about 10 minutes and 2,000 VMs in under an hour (section 1.2).
- CloudArchive targets named: AWS, Azure, GCP, Oracle, and "S3-compatible" or NFS (section 1.4.8). IBM Cloud is not named.
- Tape archive through Storage Protect S3 needs no extra Storage Protect capacity licence, and supports full copies only (section 1.4.7).
- DMS features: quorum (two-person integrity), Security Advisor, simulations and reports (section 1.3).

## REDP-5744-02: Data Resiliency Service

The summary of changes calls this "April 2026, Third Edition", while the cover says June 2026.

It covers DRS architecture (chapter 2), governance (chapter 3), recovery groups and applications (chapter 4), sensors (chapter 5), clean rooms and test recovery (chapter 6), daily administration and the RU Calculator (chapter 7), and planning (chapter 8).

Its key points are:

- DRS is a service "managed by IBM" plus the on-premises Connection Manager. Only telemetry leaves the site (section 2.1.1).
- The Connection Manager comes as an OVA (for vCenter) or an ISO (for bare metal), for an "on-premises data center or cloud instance" (section 2.2). The current DRS user guide lists ISO only.
- IBM suggests one Connection Manager per site, pod or zone, with sources registered to the Connection Manager in the same location (section 2.2).
- Data Protect workloads that DRS can group: VMware VMs, Oracle, SAP HANA, AD domain controllers and Db2 (section 2.2.1).
- Connection Manager minimum: 4 cores (x86-64-v3), 16 GB RAM, 256 GB disk. Add standalone sensor control nodes at more than 3,000 to 5,000 sensors (section 8.1).
- Clean-room isolation: in a cloud, use separate cloud accounts; also separate networks, a DMZ and separate identities (section 8.4). This is the only cloud-related design advice in any of these books.
- Diagrams worth seeing: Figure 2-1 (DRS high-level overview), Figure 2-7 (recovery location with FlashSystem and Data Protect), Figure 2-8 (sensor architecture) and Figure 8-2 (clean-room schema).

## SG24-8599-00: Sentinel powered by CyberSense

It covers Sentinel on FlashSystem Safeguarded Copy, with SAP HANA, VMware, Epic on AIX and Oracle use cases. Data Protect appears only in the detection list, as "Backup Anomaly Detection" that finds the last good immutable backup. It has nothing on IBM Cloud.

## REDP-5737-00: Safeguarded Snapshots

This is FlashSystem and Storage Virtualize 8.7 content. It has nothing on Data Protect or IBM Cloud.

## What the books do not state

- When "Protecting OpenShift Containers and Virtual Machines" will be published, and whether it will cover Data Protect VE on OpenShift or only protecting OpenShift workloads.
- Any use of COS object lock with Data Protect. The COS example in SG24-8554 has no immutability.

## Next steps

- [Understand the IBM Storage Defender Data Management Service](defender-data-management-service.md)
- [Understand the IBM Storage Defender Data Resiliency Service](defender-data-resiliency-service.md)

## Where these come from

- IBM Redbooks feature page for Defender: [https://www.redbooks.ibm.com/feature/defender](https://www.redbooks.ibm.com/feature/defender)
- SG24-8554-00: [https://www.redbooks.ibm.com/redbooks/pdfs/sg248554.pdf](https://www.redbooks.ibm.com/redbooks/pdfs/sg248554.pdf)
- REDP-5730-00: [https://www.redbooks.ibm.com/redpapers/pdfs/redp5730.pdf](https://www.redbooks.ibm.com/redpapers/pdfs/redp5730.pdf)
- REDP-5744-02: [https://www.redbooks.ibm.com/redpapers/pdfs/redp5744.pdf](https://www.redbooks.ibm.com/redpapers/pdfs/redp5744.pdf)
- SG24-8599-00 (draft): [https://www.redbooks.ibm.com/redpieces/pdfs/sg248599.pdf](https://www.redbooks.ibm.com/redpieces/pdfs/sg248599.pdf)
- REDP-5737-00: [https://www.redbooks.ibm.com/redpapers/pdfs/redp5737.pdf](https://www.redbooks.ibm.com/redpapers/pdfs/redp5737.pdf)
