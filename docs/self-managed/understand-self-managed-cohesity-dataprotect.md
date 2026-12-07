# Understand self-managed Cohesity DataProtect on IBM Cloud

Map the self-managed Cohesity offerings, from the DataProtect cluster to FortKnox, Helios and Gaia, and how each one relates to IBM.

![Self-managed Cohesity offerings. The diagram shows: Gaia Self-Managed; Helios Self-Managed; DataProtect cluster; FortKnox Self-Managed vault.](images/understand-self-managed-cohesity-dataprotect.drawio.svg)

[Download the editable diagram](images/understand-self-managed-cohesity-dataprotect.drawio.svg). Bold labels are the self-managed offerings this page maps. Callout 1 is gaia Self-Managed. Callout 2 is Helios Self-Managed. Callout 3 is dataProtect cluster. Callout 4 is fortKnox Self-Managed vault.

## Terms used in this page

- **Self-managed:** the customer, or IBM as a service provider, runs the Cohesity software on its own infrastructure. The alternative is Cohesity's SaaS, where Cohesity runs the control plane and storage.
- **IBM Cloud Backup and Recovery (BaaS):** the IBM-managed SaaS model, with Cohesity underneath.
- **IBM Storage Defender Data Protect:** the self-managed model sold by IBM. It is the same software as DataProtect.
- **DataProtect cluster:** the backup and storage cluster. It holds backups, runs protection jobs, replicates and archives.
- **Virtual Edition (VE) and Cloud Edition:** a cluster on a hypervisor, and a cluster built from cloud VMs.
- **Organization:** Cohesity's name for a tenant on a multitenant cluster.
- **Hybrid Extender and Data Source Connector:** small VMs in a tenant's network that reach tenant sources when IP ranges overlap or are not routable.
- **Helios:** Cohesity's multi-cluster manager. Helios Self-Managed is hosted by the customer.
- **SmartFiles:** a file and object service (NFS, SMB, S3) on a DataProtect cluster.
- **FortKnox Self-Managed:** a second cluster turned into an isolated, immutable vault.
- **Gaia:** AI search and question answering over backup data.
- **External target:** object storage, NAS or tape used for archive or tiering.
- **COS:** IBM Cloud Object Storage.

This page applies to DataProtect 7.4.1 (IBM Storage Defender 2.2.1), Helios Self-Managed 2.0.0 and Gaia Self-Managed 1.4.0.

## The offerings

| Offering | What it is | Runs on | Use it when | IBM equivalent or use |
|---|---|---|---|---|
| DataProtect cluster | The backup and storage cluster. | Physical nodes, Virtual Edition, or Cloud Edition in AWS, Azure, GCP or OCI ([Choose a Cohesity DataProtect cluster edition](choose-a-cohesity-cluster-edition.md)). | You need backups stored in your own data centre or cloud account. | Defender Data Protect is this product with an IBM name. |
| Organizations (multitenancy) | One cluster serves many isolated tenants. | Any DataProtect cluster. | You are a service provider, or you must isolate business units. | The model a service provider such as IBM would use to run shared clusters ([Isolate tenants on a Cohesity cluster](isolate-tenants-on-a-cohesity-cluster.md)). |
| Hybrid Extender and Data Source Connector | Small VMs in the tenant's network. | A VM in the tenant network. | Tenants have overlapping or private IP ranges. | IBM Cloud Backup and Recovery uses Data Source Connectors, and Hybrid Extender on VMware Dedicated. From 7.4, self-managed clusters can use connectors too. |
| Helios Self-Managed | A multi-cluster manager that you host yourself. | VMware VE (4 to 6 VMs) or 4 or more qualified physical nodes. | Dark sites, regulation, or no outbound path to Cohesity's SaaS Helios. | IBM runs its own instance for Defender (DMS). See [Host Helios and Gaia yourself with Cohesity Self-Managed](host-helios-and-gaia-yourself.md). |
| SmartFiles | A file and object service (NFS, SMB, S3) on the cluster. | Any DataProtect cluster. | A backup target for other products, file shares, an S3 target or an immutable archive. | No IBM-specific use found in the docs. |
| FortKnox Self-Managed | A second cluster that pulls data from the primary in set time windows. | Physical nodes only for production. VE only for a proof of concept. | A cyber vault on your own premises. | Overlaps with the COS Cyber Vault deployable architecture ([Set up a FortKnox Self-Managed vault](set-up-a-fortknox-self-managed-vault.md)). |
| Gaia Self-Managed | AI search and question answering over backup data. | An add-on to Helios Self-Managed, plus a GPU OpenShift or Kubernetes cluster. | AI over backups where the data must stay on premises. | None known. |
| External targets | Object storage, NAS or tape for archive or tiering. | Registered from the cluster. | Long-term retention, an off-site copy or extra capacity. | IBM COS is a listed S3-compatible target ([Archive Cohesity backups to IBM Cloud Object Storage](archive-cohesity-backups-to-ibm-cloud-object-storage.md)). |

Table 1. The self-managed offerings.

## How self-managed relates to Helios SaaS

- A self-managed cluster can be managed from Cohesity's SaaS Helios, from Helios Self-Managed, or from neither.
- A cluster talks to SaaS Helios over TCP 443 to `helios.cohesity.com` and `helios-data.cohesity.com`. It talks to Helios Self-Managed on TCP 30005.
- Defender clusters are claimed into IBM's own Helios, not Cohesity's SaaS Helios.
- A FortKnox Self-Managed vault must not be registered with Cohesity's SaaS Helios.

## What is not answered

- Cohesity's docs call the self-managed product both "DataProtect (Self-Managed)" and "Cohesity Data Cloud (Self-managed)". They appear to be the same.
- The 7.4.1 HTML docs have no concept page for the Hybrid Extender. It appears only in port tables, multitenancy pages and supportability matrices.

## Next steps

- [Run a Cohesity DataProtect cluster on IBM Cloud](run-a-cohesity-cluster-on-ibm-cloud.md) answers whether a cluster can run on IBM Cloud.
- [Review what changed in Cohesity DataProtect 7.4 and 7.4.1](review-what-changed-in-cohesity-7-4.md) lists the release changes.

## Where these come from

- Helios Self-Managed overview: [https://docs.cohesity.com/docs/helios/2.0.0/self-managed/overview.htm](https://docs.cohesity.com/docs/helios/2.0.0/self-managed/overview.htm)
- Manage firewall ports: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Setup/OpenPorts.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Setup/OpenPorts.htm)
- FortKnox best practices: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/best-practices.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/best-practices.htm)
