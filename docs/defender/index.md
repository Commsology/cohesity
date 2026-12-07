# IBM Storage Defender Data Protect guides in reading order

IBM Storage Defender Data Protect is Cohesity DataProtect, resold by IBM. These guides cover the product, building a cluster, and protecting workloads.

![Defender Data Protect guides in reading order. The diagram shows: Overview pages product family; Tutorials: build the cluster; Tutorials: back up; Tutorials: restore; Tutorials: recover, replicate, upgrade; Tutorials: clean up.](images/index.drawio.svg)

[Download the editable diagram](images/index.drawio.svg). Bold labels are the six sections of this page, in reading order. Callout 1 is overview pages product family. Callout 2 is tutorials: build the cluster. Callout 3 is tutorials: back up. Callout 4 is tutorials: restore. Callout 5 is tutorials: recover, replicate, upgrade. Callout 6 is tutorials: clean up.

Read the overview pages first, then follow the tutorials in order. Each tutorial lists the earlier pages it needs under "Before you begin".

## Overview pages

1. [Understand IBM Storage Defender and Data Protect](defender-and-data-protect.md): the parts of the family and how Data Protect fits in.
2. [Find IBM Storage Defender components and licences](defender-portfolio-and-licences.md): the components in the bundle, product numbers and Resource Unit licensing.
3. [Understand the IBM Storage Defender Data Management Service](defender-data-management-service.md): the IBM-run service that manages Data Protect clusters, and DMS Private.
4. [Understand the IBM Storage Defender Data Resiliency Service](defender-data-resiliency-service.md): governance, test recovery and threat detection.
5. [Check how IBM Storage Defender Data Protect uses IBM Cloud](data-protect-on-ibm-cloud.md): what IBM's documents state about running with IBM Cloud.
6. [Find IBM Storage Defender downloads and versions](defender-downloads-and-versions.md): the download images and which Defender release holds which Data Protect version.
7. [Check IBM Storage Defender Data Protect support dates](data-protect-support-and-lifecycle.md): end-of-support dates and compatibility.
8. [Find IBM Redbooks about IBM Storage Defender Data Protect](defender-redbooks.md): the IBM Redbooks and Redpapers on the products.

## Tutorials: build the cluster

1. [Download IBM Storage Defender Data Protect for KVM](download-ibm-storage-defender-data-protect.md): find the image, check its hash and know what the licence covers.
2. [Install Data Protect on a bare metal KVM server](install-data-protect-on-a-bare-metal-kvm-server.md): build a one-node cluster on an IBM Cloud VPC bare metal server.
3. [Configure IBM Storage Defender Data Protect security](configure-ibm-storage-defender-data-protect.md): read security settings, add a Security Officer, use DataLock and indexing.

## Tutorials: back up

4. [Back up Linux files with Defender Data Protect](back-up-linux-files-with-defender-data-protect.md): register a Linux server and run a file backup.
5. [Back up Windows files with Defender Data Protect](back-up-windows-files-with-defender-data-protect.md): install the agent on Windows Server and back up a folder.
6. [Back up SQL Server with IBM Storage Defender Data Protect](back-up-sql-server-with-defender-data-protect.md): register SQL Server and back up a database.
7. [Back up Oracle with IBM Storage Defender Data Protect](back-up-oracle-with-defender-data-protect.md): install Oracle Database Free and back it up through RMAN.
8. [Back up OpenShift VMs with IBM Storage Defender Data Protect](back-up-openshift-vms-with-defender-data-protect.md): register an OpenShift Virtualization cluster and back up a VM.

## Tutorials: restore

9. [Restore Linux files with IBM Storage Defender Data Protect](restore-linux-files-with-defender-data-protect.md): restore a damaged folder from a snapshot.
10. [Restore Windows files with IBM Storage Defender Data Protect](restore-windows-files-with-defender-data-protect.md): restore a Windows folder to its original place.
11. [Restore SQL Server with IBM Storage Defender Data Protect](restore-sql-server-with-defender-data-protect.md): restore a damaged database over the original.
12. [Restore Oracle with IBM Storage Defender Data Protect](restore-oracle-with-defender-data-protect.md): restore the Oracle database over the original.
13. [Restore OpenShift VMs with IBM Storage Defender Data Protect](restore-openshift-vms-with-defender-data-protect.md): restore a VM into a new namespace.

## Tutorials: recover, replicate and upgrade

14. [Restore Linux files to another server with Data Protect](restore-to-another-server-with-defender-data-protect.md): restore a folder to a second server.
15. [Check a Linux server after a reboot in Defender Data Protect](recover-from-a-source-server-reboot-in-defender-data-protect.md): check the agent, disk and next backup.
16. [Recover from a stopped agent in Defender Data Protect](recover-from-a-stopped-agent-in-defender-data-protect.md): read how the cluster reports an interrupted run and run it again.
17. [Recover from a cluster node reboot in Defender Data Protect](recover-from-a-cluster-node-reboot-in-defender-data-protect.md): reboot the node and check groups, snapshots and sources.
18. [Replicate and restore on a second Data Protect cluster](restore-on-another-cluster-with-defender-data-protect.md): replicate backups and restore from the copy.
19. [Upgrade Defender Data Protect from 7.3.2 to 7.4.1](upgrade-ibm-storage-defender-data-protect.md): upgrade a one-node cluster and check older and new backups.

## Tutorials: clean up

20. [Clean up a Defender Data Protect lab on IBM Cloud](clean-up-a-defender-data-protect-lab.md): delete the cluster, servers and services in an order that works.
