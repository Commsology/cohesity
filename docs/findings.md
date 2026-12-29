# Review the results of the Cohesity tests on IBM Cloud

Find which Cohesity-based backup products worked on IBM Cloud, which failed, and the one result that needs a check by hand after every Linux restore.

![Four tested areas: IBM Cloud Backup and Recovery, Defender Data Protect, the Cyber Vault Beta and a self-managed Cohesity cluster. Data Protect and the self-managed cluster archive to the vault.](images/findings.drawio.svg)

[Download the editable diagram](images/findings.drawio.svg). Bold labels are the four areas tested. Callout 1 is IBM Cloud Backup and Recovery. Callout 2 is Defender Data Protect. Callout 3 is Cyber Vault (Beta). Callout 4 is self-managed Cohesity DataProtect cluster.

The tests ran from September to November 2026. The lab's servers and clusters have since been deleted, and no new tests are being run (28 December 2026).

The tests used Cohesity DataProtect 7.4.1, the same build as IBM Storage Defender Data Protect, unless a row names another version. A result of pass means the data was compared after the restore, not only that the job reported success.

## Terms used on this page

- **BRS:** IBM Cloud Backup and Recovery, the backup service that IBM runs.
- **Hard link:** a second directory entry that points to the same file data on a Linux file system.
- **Connector Agent:** a small service on the source server that sends data to BRS.
- **VPE:** virtual private endpoint, a private address in your VPC for an IBM Cloud service.
- **Cyber Vault:** an IBM-run Object Storage bucket with a compliance lock. It is in closed Beta in us-south.
- **ROVS:** Red Hat OpenShift Virtualization Service on IBM Cloud.

## Check restored Linux files one by one

A file-based Linux backup stores every hard link after the first as an empty file. The restore still reports `Succeeded`. On a self-managed cluster 219,333 files came back empty. On a restore from the Cyber Vault, 13,902 of 181,552 files came back empty. All the products share one engine, so all are affected. A volume backup of the same data does not have this problem. If a Linux server holds hard links, compare the restored files with the originals and do not rely on the status.

## IBM Cloud Backup and Recovery

| Workload | Result |
|---|---|
| Linux files, back up and restore | Passed. A full backup took about 60 seconds, and 503 of 503 files matched. |
| Windows files | Passed. 503 of 503 files matched. The restore path is written `/C/data/docs`, not `C:\data\docs`. |
| SQL Server | Passed. 100,000 rows matched. A restored database dropped out of its protection group without a warning and had to be added back. |
| Oracle on a VPC server | Failed. The server registered and the database was found. The first backup stuck in `Canceling` and blocked every backup after it. The restore was not run. |
| OpenShift Virtualization VMs | Passed, but slow and not generally available. A full backup ran at 52.7 MB/s and a restore at about 30 MB/s. Every backup read each disk in full. IBM offers it only in au-syd, for testing. |
| Restore to another server | Passed. 500 of 500 files matched. |
| Reboot a source server | Windows passed. On Linux the Connector Agent did not start after a reboot, and backups waited with no error. |
| Alerts | A failed restore raised an alert. A stuck run and a six-minute agent outage raised none. |
| Private endpoint | Passed for API calls. The endpoint needs its own security group. |
| Customer-supplied encryption key | Passed. The key is tied to the instance. What happens to the data when the key is disabled was not tested. |
| IBM's Classic-to-VPC migration tool | Passed for Linux and Windows files after fixes. The connectors did not connect until a security group was corrected. The tool could not copy a second time, and its connector has a hard-coded login. |

Table 1. Results for IBM Cloud Backup and Recovery. See [IBM Cloud Backup and Recovery](brs/index.md).

## IBM Storage Defender Data Protect

All tests ran on a single-node cluster that was a KVM guest on a VPC bare metal server.

| Workload | Result |
|---|---|
| Install on bare metal KVM | Passed. This is a supported layout. |
| Linux files | Passed, with the hard-link gap. 181,540 of 181,552 files matched. |
| Windows files | Passed. 503 of 503 files matched. The agent needed a reboot after install. |
| SQL Server | Passed. 100,000 rows matched. |
| Oracle | Passed after `rpcbind` was started on the Oracle server. |
| OpenShift VMs | Passed on a cluster built with a host name. A cluster built with only an IP address could not do it. |
| Restore to another server, reboot a source, reboot the node | Passed. |
| Stop the agent during a backup | Partly. The run ended as a warning, and one file was missing without being named. |
| Replicate to a second cluster and restore there | Passed once both clusters listed each other. |
| Upgrade 7.3.2 to 7.4.1 | Passed in 15 minutes. The package says no downtime, but the single node was unreachable for 9 minutes 21 seconds. |

Table 2. Results for Defender Data Protect. See [IBM Storage Defender Data Protect](defender/index.md).

## Defender with the IBM Cloud Cyber Vault (Beta)

| Check | Result |
|---|---|
| Get Beta access | The account must be allow-listed. Until then every vault create fails with no error text. |
| Add the vault to Defender and archive five workloads | Passed. |
| Restore from the vault to the same cluster and to a second cluster | Passed for Linux, Windows and SQL Server. Oracle on a second cluster stalled. |
| Attack, delete the cluster, rebuild from the vault alone | Passed for Windows, SQL Server and Linux (with the hard-link gap). Failed for Oracle and for OpenShift VMs. |
| The vault's own claims | The data stayed locked when a Defender administrator deleted the archive and the target. A write window also blocked reads and lists. Denied requests left no audit event. A delete of a vault that held locked data was accepted and then stuck in `deleting`. |
| Lock length | With a policy of 1 day, Defender locked the archive for 18 days in one run and for 9 to 15 days in a later run. Nothing can shorten a compliance lock. |

Table 3. Results for the Cyber Vault. See [IBM Cloud Cyber Vault (Beta)](cyber-vault/index.md).

## Self-managed Cohesity DataProtect

| Check | Result |
|---|---|
| Single-node cluster on bare metal KVM | Passed. Supported. |
| Single-node Virtual Edition on OpenShift Virtualization (ROVS) | Passed. New in 7.4.1. |
| Cluster on VPC virtual servers (OCI image, KVM image, nested KVM; one and three nodes) | All worked. None is supported by Cohesity or IBM. |
| One shared address for three nodes | A VPC load balancer worked. Cohesity's own virtual IP addresses received no traffic on VPC. |
| Lose one node of three | Data stayed safe. The API stopped for about 5 minutes and NFS for 8 to 10 minutes. |
| Archive to IBM Cloud Object Storage with object lock | Worked when the bucket was registered as S3 Compatible with HMAC keys. The locks came out longer than the policy said. If Cohesity manages the encryption keys, no other cluster can read the archive. |
| Back up and restore four workloads | Passed. |
| Back up OpenShift VMs | Passed, except restoring files into a running VM. Every backup read each disk in full. |

Table 4. Results for self-managed clusters. See [Self-managed Cohesity](self-managed/index.md).

## What was not tested

- Oracle on BRS beyond the first backup.
- VMware, PowerVS and Db2.
- Helios, because the lab had no account.

## Next steps

- To repeat a test, build the sources first with [Build the test environment](foundation/index.md).
- Return to [Protect workloads with Cohesity backup on IBM Cloud](index.md).

## Where these come from

- IBM Cloud Backup and Recovery documentation: [https://cloud.ibm.com/docs/backup-recovery](https://cloud.ibm.com/docs/backup-recovery)
