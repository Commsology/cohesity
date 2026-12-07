# Find IBM Storage Defender components and licences

Defender bundles Data Protect with older IBM Storage products under one Resource Unit licence. This page lists the components, product numbers and licensing.

![IBM Storage Defender components and licences. The diagram shows: Data Protect (Cohesity DataProtect under the IBM name); IBM Storage Defender licence bundle (Resource Units); Older IBM Storage products in the bundle.](images/defender-portfolio-and-licences.drawio.svg)

[Download the editable diagram](images/defender-portfolio-and-licences.drawio.svg). Bold labels are what the Defender bundle contains. Callout 1 is data Protect (Cohesity DataProtect under the IBM name). Callout 2 is IBM Storage Defender licence bundle (Resource Units). Callout 3 is older IBM Storage products in the bundle.

## Terms used on this page

- **Resource Unit (RU):** IBM's licence unit for Defender. You buy a pool of RUs and spend them on any Defender component.
- **Front-end TB (FETB):** the amount of data in a workload that is protected.
- **Cluster claim:** connecting a Data Protect cluster to the Data Management Service.
- **Passport Advantage:** IBM's route for ordering and downloading licensed software.
- **Copy Data Management (CDM):** the Defender component that orchestrates storage snapshots.

## What the products are

- **IBM Storage** is the business unit. **Defender** is a family of products sold under one licence. **Data Protect** is one product in it. Data Protect is Cohesity DataProtect with an IBM name.
- Data Protect clusters are managed from the **Data Management Service (DMS)**, an IBM-run service at `storage-defender.ibm.com`. DMS is IBM's own instance of Cohesity Helios. A self-hosted version, **DMS Private**, exists for data sovereignty cases only. [Understand the IBM Storage Defender Data Management Service](defender-data-management-service.md) describes both.
- The **Data Resiliency Service (DRS)** is a second IBM-run service. It sits above Data Protect, FlashSystem, Storage Protect and others to add governance, test recovery and threat detection. [Understand the IBM Storage Defender Data Resiliency Service](defender-data-resiliency-service.md) describes it.

## Components

| Component | What it is | Delivered as |
|---|---|---|
| Data Protect | Scale-out backup cluster (Cohesity DataProtect). Physical, virtual (VE), ROBO or Cloud Edition. | Download: Passport Advantage, Fix Central, IBM Entitled Registry |
| Data Protect Replica | Licence SKU for replica clusters. The cluster software guide calls the two roles "Data Protect" and "Replica". | Licence only, same software |
| Data Management Service (DMS) | Service that manages Data Protect clusters and Storage Protect servers | IBM-run service |
| DMS Private | On-premises DMS | Download, by special approval only |
| Data Resiliency Service (DRS) | Service for governance, recovery groups, clean-room testing and threat alerts | IBM-run service plus an on-premises Connection Manager |
| Connection Manager | On-premises agent for DRS | ISO (and OVA in older releases) |
| Defender sensors | Malware sensors on VMs | Agent packages |
| Sentinel | Scans Safeguarded Copy snapshots with CyberSense | Download |
| Copy Data Management (CDM) | Orchestrates storage snapshots | Download |
| Storage Protect Suite, Storage Protect Plus, Fusion Backup and Restore, Storage Archive, Copy Services Manager, Storage Virtualize | Older IBM Storage products included in the RU bundle | Download |

Table 1. Defender components.

IBM Docs also lists Recovery Assurance as a heading in its table of contents. This page does not describe it. REDP-5730-00, an IBM Redpaper, says Defender integrates with QRadar, Guardium, FlashSystem, Storage Scale, Storage Ceph and Storage Fusion.

## Product numbers

| Order route | Product number |
|---|---|
| Passport Advantage (the Defender licence) | 5900-AXW |
| DMS ordered through AAS | 5900-AY6 |

Table 2. Product numbers.

## Licensing in Resource Units

IBM describes Defender licensing as "a cloud-like, utility-based consumption model". Each product converts its own metric into RUs. The metrics include front-end TB, back-end TB and PVU. IBM's conversion page lists which products are in the RU model but gives no numbers. It links each product to its own licence page. For Data Protect and Data Protect Replica it links to DMS "Viewing license usage and entitlements".

DRS has an RU Calculator. You enter your entitled RUs from Passport Advantage Online and each product's usage, and it shows RUs used against RUs entitled.

IBM does not publish how many RUs one FETB of Data Protect costs. A partner blog quotes Storage Protect rates, not Data Protect rates. Ask IBM Storage for the conversion.

### How Data Protect meters its usage

Every Data Protect cluster must be licensed. Each cluster meters its own usage, and DMS adds the usage up. DMS knows two service SKUs: Data Protect and Replica. There are three licensing modes.

| Mode | What leaves the site | Operator task |
|---|---|---|
| Connected ("Manage in DMS SaaS") | All management data. The licence and a daily audit report sync automatically. | None |
| Smart licensing ("Connect to DMS only for licensing") | Licence usage only | None |
| Manual licensing | Nothing, unless you upload it | Every 180 days, download the audit report from the cluster, upload it to DMS, generate a licence file, and load that file on the cluster |

Table 3. Licensing modes.

These deadlines apply:

- Register the cluster within 30 days of creation, or an "Unregistered cluster" notice appears.
- Configure a licence within 180 days of creation.
- A "pending audit report" notice appears 90 days after the last upload.

DRS has its own tiers, on a different metric. [Understand the IBM Storage Defender Data Resiliency Service](defender-data-resiliency-service.md) lists them.

## How Data Protect relates to Cohesity

- IBM uses Cohesity's own documents for Data Protect. IBM's Featured Documents page links the Data Protect 7.0 to 7.4.1 user guides, setup guides, knowledge base and tech guides. They are hosted at `usea-prod-artifacts.storage-defender.ibm.com/cohesity-docs/`. The REST API link goes to `cohesity.com/developers/reference/`. Opening any of these guides redirects to an IBM Security Verify sign-in.
- IBM's lifecycle page says Data Protect "includes third party software" and follows the vendor lifecycle.
- Version numbers are Cohesity's (7.1.2, 7.4.1 and so on). The Defender release number (2.2.1) is IBM's bundle version. [Find IBM Storage Defender downloads and versions](defender-downloads-and-versions.md) maps the two.
- DMS runs on Cohesity Helios code. IBM's example claim token in the DMS User's Guide has the issuer "Helios" and a `helios_url` field that points at a `storage-defender.ibm.com` host. IBM's documents do not use the word "Helios" otherwise.
- IBM Redbooks still call some features by their Cohesity names, for example "Cohesity CloudArchive". SG24-8554-00 refers readers to Cohesity for Instant Mass Restore.

## What Data Protect is, in IBM's words

- A scale-out cluster that runs Cohesity's SpanFS file system, with global variable-length deduplication, inline ZSTD compression, erasure coding, WORM immutability and FIPS-validated encryption at rest.
- Instant mass restore: 200 VMs in about 10 minutes and 2,000 VMs in under an hour, in IBM's testing.
- Archive to IBM Storage Protect S3 container pools, and from there to tape. Only full copies are supported. No extra Storage Protect capacity licence is needed if the customer already has Storage Protect.
- IBM's physical nodes are "IBM Storage Ready Nodes". Other vendors' hardware is on the Third-Party Hardware Support Matrix.

## Where IBM's documents differ

| Topic | IBM says | Elsewhere |
|---|---|---|
| Minimum cluster size | "A minimum of four nodes" to form a cluster. Three nodes are possible, but n+2 redundancy needs four. | Cohesity treats three nodes as a normal VE cluster. IBM states a design rule (tolerate two failed nodes), not a hard limit. |
| VE hypervisors | VE runs on vCenter, Hyper-V or Nutanix AHV (SG24-8554-00). | The 2.2.x download page and Cohesity 7.4.1 add RHEL KVM. The Redbook is older than the KVM images. |
| 7.1.2 as a long-term line | 7.1.2 was LTS but reached end of support on 8 Jun 2026. | The downloads page lists 7.1.2 as the long-term support line. [Check IBM Storage Defender Data Protect support dates](data-protect-support-and-lifecycle.md) has the dates. |

Table 4. Differences between sources.

## What IBM does not state

- How many RUs one FETB of Data Protect or Replica consumes.
- Which cloud hosts DMS. The DRS network requirements list AWS CloudFront and an AWS S3 bucket in us-east-2. This points to AWS for DRS at least, but IBM does not say so.
- What "Recovery Assurance" in the IBM Docs table of contents covers.

## Next steps

- [Find IBM Storage Defender downloads and versions](defender-downloads-and-versions.md)
- [Check IBM Storage Defender Data Protect support dates](data-protect-support-and-lifecycle.md)

## Where these come from

- IBM Docs, IBM Storage Defender: [https://www.ibm.com/docs/en/storage-defender](https://www.ibm.com/docs/en/storage-defender)
- IBM Storage Defender Data Management Service User's Guide: [https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf](https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf)
- IBM Storage Defender Data Resiliency Service User's Guide: [https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_resil_guide.pdf](https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_resil_guide.pdf)
- IBM Redbooks, SG24-8554-00 and REDP-5730-00: [https://www.redbooks.ibm.com/feature/defender](https://www.redbooks.ibm.com/feature/defender)
- IBM support page "Download Information: IBM Storage Defender software components and capabilities" and IBM Featured Documents page, on [https://www.ibm.com/support/pages](https://www.ibm.com/support/pages)
