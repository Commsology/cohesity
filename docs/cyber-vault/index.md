# Use the IBM Cloud Cyber Vault Beta with Storage Defender

The Cyber Vault Beta is a locked IBM Cloud bucket that Storage Defender Data Protect archives to. Five tutorials get access, create it, archive and restore.

This set covers the Beta only. It is closed, runs in `us-south`, and has no SLA, no warranty and no support, so it is not for production. It is not the deployable architecture "COS Cyber Vault for Storage Defender", which is a different product. Table 1 compares the two.

![Architecture of the set: Data Protect cluster A in your VPC archives backups of your source servers to the Cyber Vault Beta bucket in us-south, using the write key (1, 2). Cluster B holds only the read key and retrieves and restores the data from the vault (3).](images/cyber-vault-with-defender.drawio.svg)

[Download the editable diagram](images/cyber-vault-with-defender.drawio.svg) to open it in draw.io. Grey labels are your existing servers. Bold labels are what the tutorials set up.

1. A Data Protect cluster that holds the vault's write key.
2. Archive copies, each locked in compliance mode.
3. A second cluster that holds only the read key and rebuilds the data.

## Terms used on this page

- **Cyber Vault (Beta):** an IBM Cloud Object Storage feature. One API call creates a locked bucket, two access keys and network rules.
- **Deployable architecture (DA):** a Terraform template in the IBM Cloud catalog that builds ordinary resources in your account.
- **Object lock in compliance mode:** a setting that nobody can shorten or remove, not even an administrator, until each object's lock date.
- **Write key and read key:** two HMAC keys of the vault. The write key can write archive data. The read key can only read.
- **S3 Compatible:** the Data Protect external target type for object storage that uses the Amazon S3 protocol.

## The two vault products

| | COS Cyber Vault for Storage Defender (DA) | IBM Cloud Cyber Vault (Beta) |
|---|---|---|
| What it is | A Terraform deployable architecture that builds ordinary resources in your account | A managed Cloud Object Storage feature: one API call makes a locked bucket, credentials and network rules |
| Regions | 11 regions, including eu-de | `us-south` only |
| Lock | Optional. When on: compliance mode, default 1 to 1000 years | Compliance mode, default 0 to 3,650 days. A default of 0 means that the backup software locks each object |
| Credentials | One HMAC key with the role Writer | Two HMAC keys: write and read |

Table 1. The two IBM products with "cyber vault" in the name.

## How Data Protect uses the Beta vault

Register the vault in Data Protect as an **S3 Compatible** target, with the regular storage class, the vault's HMAC key, and object lock on. IBM's own demo for the DA registers the bucket this way. The Beta fits how Cohesity works: IBM's Beta documentation says to set the default retention to 0 for backup software that manages its own per-object retention. Data Protect then sets a compliance lock on each object that lasts until its snapshot expires.

The DA differs. With its lock on, it always sets a default retention of at least 1 year. Cohesity does not allow a default retention on a bucket that holds incremental-forever archives, and 7.4.1 allows only incremental forever for S3 Compatible targets.

The vault allows requests only from the VPCs and private address ranges that you name when you create it. A Data Protect cluster outside them cannot reach it.

## Tutorials

Do the tutorials in order.

| Page | What you do |
|---|---|
| [Get access to the IBM Cloud Object Storage Cyber Vault Beta](get-access-to-the-cyber-vault-beta.md) | Get the account onto the closed Beta and grant the two Cyber Vault roles |
| [Create an IBM Cloud Object Storage Cyber Vault Beta](create-an-ibm-cloud-object-storage-cyber-vault-beta.md) | Create the vault and read its keys |
| [Add the Cyber Vault Beta to IBM Storage Defender as a target](add-the-cyber-vault-beta-to-storage-defender-as-a-target.md) | Register the vault as an S3 Compatible target with compliance lock and make an archive policy |
| [Archive IBM Storage Defender backups to the Cyber Vault Beta](archive-storage-defender-backups-to-the-cyber-vault-beta.md) | Archive five workloads and read the real lock dates |
| [Restore IBM Storage Defender data from the Cyber Vault Beta](restore-storage-defender-data-from-the-cyber-vault-beta.md) | Restore on the same cluster and on a second cluster |

The Defender pages that build the clusters and protection groups are on the [Storage Defender index](../defender/index.md). The Backup and Recovery service pages are on the [IBM Cloud Backup and Recovery index](../brs/index.md).

## What the tests showed

- A cluster that holds only the read key found every archived group.
- A rebuild on a new cluster worked for Windows files, SQL Server and Linux files. It did not work for Oracle and for OpenShift virtual machines.
- The vault holds archive data chunks locked for longer than the archive retention: with a retention of 1 day, 18 days in one run and 9 to 15 days in a later run. Read the real lock dates from the bucket before you plan a delete.

## Where these come from

- IBM Cloud Object Storage, Cyber Vault overview: [https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-cyber-vault-overview](https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-cyber-vault-overview)
- IBM Cloud docs source for the Cyber Vault topics: [https://github.com/ibm-cloud-docs/cloud-object-storage](https://github.com/ibm-cloud-docs/cloud-object-storage)
- Terraform module for the DA: [https://github.com/terraform-ibm-modules/terraform-ibm-cos-storage-defender](https://github.com/terraform-ibm-modules/terraform-ibm-cos-storage-defender)
