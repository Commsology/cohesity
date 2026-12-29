# Protect workloads with Cohesity backup on IBM Cloud

Learn which Cohesity-based backup products IBM sells, how IBM runs each one, and where to start: a managed service, a cluster you run, or a locked copy.

![Workloads are protected by IBM Cloud Backup and Recovery or by a Cohesity cluster that you run. The cluster can archive to a Cyber Vault in Object Storage.](images/index.drawio.svg)

[Download the editable diagram](images/index.drawio.svg). Bold labels are the three ways this site covers Cohesity backup on IBM Cloud. Callout 1 is IBM Cloud Backup and Recovery, which IBM runs. Callout 2 is Defender Data Protect or a self-managed Cohesity cluster, which you run. Callout 3 is Cyber Vault (Beta), a locked copy in Object Storage.

This set has four products that share one backup engine from Cohesity. Each product has its own pages. Pick the one that matches who runs the backup software for you.

The tests ran from September to November 2026. The lab's servers and clusters have since been deleted, and no new tests are being run (28 December 2026).

## Terms used on these pages

- **Cohesity DataProtect:** Cohesity's backup software. You run it as a cluster of one or more nodes.
- **IBM Storage Defender Data Protect:** the same software under the IBM name. IBM resells it. The images are byte-identical to Cohesity's, and Defender 2.2.1 is DataProtect 7.4.1.
- **IBM Cloud Backup and Recovery (BRS):** a backup service that IBM runs in IBM Cloud regions, with Cohesity software inside. You install an agent and a connector, and IBM runs the rest.
- **IBM Cloud Cyber Vault:** an IBM Cloud Object Storage bucket, run by IBM, that holds a locked copy of backups. Nobody can delete the data until the lock date. It is in closed Beta.
- **Cluster:** one or more Cohesity nodes that store the backups and run the backup jobs.
- **Source:** a server, database or VM that a backup reads.
- **Object lock:** an Object Storage setting that stops a stored object from being changed or deleted until a retention date.

## The products

| Product | Who runs the backup software | What you get |
|---|---|---|
| IBM Cloud Backup and Recovery | IBM | A managed service. You register sources and set policies. |
| IBM Storage Defender Data Protect | You | A Cohesity cluster that you install, for example on a bare metal server. |
| Self-managed Cohesity DataProtect | You | The same cluster, bought from Cohesity. |
| IBM Cloud Cyber Vault (Beta) | IBM | A locked bucket that a Defender cluster archives to. |

Table 1. The four products and who runs each one.

## Where the pages are

| If you want to | Start here |
|---|---|
| Use the IBM-managed backup service | [IBM Cloud Backup and Recovery](brs/index.md) |
| Buy and read about the IBM Storage Defender products | [IBM Storage Defender Data Protect](defender/index.md) |
| Run a Cohesity cluster yourself | [Self-managed Cohesity](self-managed/index.md) |
| Keep a locked copy of backups in the Cyber Vault (Beta) | [IBM Cloud Cyber Vault (Beta)](cyber-vault/index.md) |
| Build the servers, KVM host and OpenShift Virtualization cluster that the tutorials back up | [Build the test environment](foundation/index.md) |
| See what worked and what did not | [Results of the Cohesity tests on IBM Cloud](findings.md) |

Table 2. Where each question is answered.

## How IBM sells and runs the products

- IBM Storage, the IBM business unit, resells Cohesity DataProtect as IBM Storage Defender Data Protect. The software is the same.
- IBM Cloud Backup and Recovery is a separate service. IBM runs it in IBM Cloud regions and manages the Cohesity engine. Cohesity's documents do not name it, so use IBM's documents for IBM-specific facts.
- A Cohesity cluster on IBM Cloud virtual servers (VSIs) is not supported. The supported places are a Virtual Edition on a Red Hat KVM host on a VPC bare metal server, and a Virtual Edition on VMware. Cohesity 7.4.1 also added a Virtual Edition for Red Hat OpenShift, but the scope that it supports is not published.
- Support dates differ by vendor. IBM ended Data Protect 7.1.2 and 7.2.x on 8 June 2026, while Cohesity still lists 7.1 as long-term support. For Defender, IBM's dates apply.

## Where these come from

- IBM Cloud Backup and Recovery documentation: [https://cloud.ibm.com/docs/backup-recovery](https://cloud.ibm.com/docs/backup-recovery)
