# Archive IBM Storage Defender backups to the Cyber Vault Beta

Run Data Protect protection groups so each backup also archives to the Cyber Vault Beta, then read the run sizes and the real lock dates in the vault.

![Backups archived to the Cyber Vault Beta. The diagram shows: Protection groups with archive copy; Data Protect cluster; Cyber Vault Beta lock dates.](images/archive-storage-defender-backups-to-the-cyber-vault-beta.drawio.svg)

[Download the editable diagram](images/archive-storage-defender-backups-to-the-cyber-vault-beta.drawio.svg). Bold labels are what this page runs and reads. Callout 1 is protection groups with archive copy. Callout 2 is Cyber Vault Beta lock dates.

By the end of this tutorial you will have:

- archive copies of five workloads in the vault: Linux files, Windows files, SQL Server, Oracle and OpenShift virtual machines;
- the time, size and result of each archive run;
- the lock dates that the vault holds, which are longer than the 1-day archive retention;
- an OpenShift virtual machine restored from its vault copy with identical data.

![The Data Protect Run Now dialog for a protection group, with the backup line and the archive line "Archive to the vault, Retain for 1 days".](../../cyber-vault/tutorials/images/V4-1-run-now-archive.png)

## Before you begin

- A Data Protect 7.4.1 cluster has the vault registered as an external target and the policy that archives to it. [Add the Cyber Vault Beta to IBM Storage Defender as a target](add-the-cyber-vault-beta-to-storage-defender-as-a-target.md) does both. `<CLUSTER>` is the cluster address, `<TOKEN>` its API token and `<TARGET_ID>` the ID of the vault target.
- Protection groups for the workloads exist, each with a local backup. The Defender pages on the [Storage Defender index](../defender/index.md) build them.
- Each group in the console route uses the policy from the previous page.

## Terms used in this tutorial

- **Protection group:** the set of objects that one policy protects, such as the `/data` folder of a server.
- **Run:** one execution of a protection group. A run makes a local backup and, with an archive target, an archive copy.
- **Archive copy:** a second copy of a backup, written to an external target. In the vault, each object carries a compliance lock.
- **Logical size and sent size:** the logical size is the data that the run read. The sent size is what reached the vault after compression and after leaving out unchanged data.
- **Cloud chunk file:** the object that Data Protect writes for archived data. **Archive metadata** and **snap tree objects** are the objects that describe it.
- **Compliance mode:** a lock that nobody can shorten, not even an administrator.

## Step 1: Run each group with an archive copy

Start a run through the v1 API with an explicit archive target. The v1 call `protectionJobs/run/<GROUP_ID>` takes `copyRunTargets`, a list of archive copies to make. `type` `kArchival` asks for an archive copy, `vaultId` is the ID of the vault target, `vaultType` `kCloud` marks a cloud target, and `daysToKeep` is the archive retention in days. A v2 run call that did not name the target skipped the archive without an error, so use this call.

```bash
curl -sk -X POST https://<CLUSTER>/irisservices/api/v1/public/protectionJobs/run/<GROUP_ID> -H "Authorization: Bearer <TOKEN>" -H 'Content-Type: application/json' \
  -d '{"runType":"kRegular","copyRunTargets":[{"type":"kArchival","archivalTarget":{"vaultId":<TARGET_ID>,"vaultName":"cv-beta-vault","vaultType":"kCloud"},"daysToKeep":1}]}'
```

The call returned HTTP 204 for each group. `<GROUP_ID>` is the numeric ID of the group in the v1 API. Repeat the call for every group.

In the console route, open **Data Protection > Protection**, open a group and click **Run Now**. The dialog carries the policy's archive line, "Archive to the vault, Retain for 1 days", so you do not choose a target. Click **Start**.
<!-- ev: run -->

## Step 2: Read the result of each archive

Open **Data Protection > Protection**. Each finished run shows a local and a cloud status icon. The runs of the five workloads gave these results.

| Workload | Archive time | Logical size | Sent to the vault | Result |
|---|---|---|---|---|
| Linux files | 601 s | 25.78 GB | 19.43 GB | Succeeded, about 32 MB/s |
| Windows files | 34 s | 96.4 MB | 96.5 MB | Succeeded |
| SQL Server | 4 s | 25.3 MB | 4.15 MB | Succeeded |
| Oracle | 49 s | 4.21 GB | 0.52 GB | Succeeded |
| OpenShift VMs | about 1.5 min after the local backup | 37.6 GB | 3.73 GB | Succeeded |

Table 1. Archive runs to the vault with the write key.

Data Protect archives all five workloads to the vault. Windows ran first and alone. The Linux, SQL Server and Oracle groups then ran at the same time, and the Oracle local backup took 9 min 43 s because it ran beside the Linux archive.

In the console route, three groups of 503 files each (Linux, Windows, and one SQL database of 100,000 rows) all showed Succeeded and 3 of 3 met their SLA. The runs took 10 to 11 s, and the Linux archive copy took 39 s for 92.6 MiB.

![Protection page: three groups Succeeded, 3 met SLA, local and cloud icons green](../../cyber-vault/tutorials/images/V4-2-three-groups-archived.png)
<!-- ev: results -->

## Step 3: Back up OpenShift virtual machines from a cluster with a host name

OpenShift VM backup needs a Data Protect cluster that was installed with a host name. A cluster built without one could not back up OpenShift VMs, so the OpenShift VMs ran on a second cluster. That cluster has its own copy of the vault target, with the same write key and bucket, and its own 1-day policy. The run call is the call in step 1, with that cluster's address, group ID and vault target ID.

```bash
curl -sk -X POST https://<CLUSTER2>/irisservices/api/v1/public/protectionJobs/run/<GROUP_ID2> -H "Authorization: Bearer <TOKEN2>" -H 'Content-Type: application/json' \
  -d '{"runType":"kRegular","copyRunTargets":[{"type":"kArchival","archivalTarget":{"vaultId":<TARGET_ID2>,"vaultName":"cv-beta-vault","vaultType":"kCloud"},"daysToKeep":1}]}'
```

The local backup succeeded after about 30 minutes, and it read 37.6 GB, both disks in full. The archive succeeded about 2 minutes later and sent 3.73 GB. The run made two snapshots of the same data: the local one, and the copy in the vault, whose snapshot ID ends with the vault target ID.
<!-- ev: openshift -->

## Step 4: Check the lock dates that the vault holds

Open a run and its **Cloud Archive** tab. It shows **Archive Object Lock Expiry Time** one day after the run, which matches the 1-day retention.

![Cloud Archive tab: Succeeded on the vault target, Archive Object Lock Enabled, Archive Object Lock Expiry Time one day after the run](../../cyber-vault/tutorials/images/V4-3-cloud-archive-tab.png)

The vault holds the data longer than the console shows. Read the lock of every version of every object with the read key and any S3 client that lists object versions and reads each object's retention. After the three console runs, with a 1-day retention, the vault held these locks.

| Object kind | Count | Locked until |
|---|---|---|
| `archive_metadata` | 3 | 1 day after the run |
| `cloud_chunk_file` | 35 | 9, 14 and 15 days after the run |
| `metadata/snap_tree_objects` | 8 | the same three dates |
| `configs` | | no lock |

Table 2. The locks of the archive objects after three runs with 1-day retention.

Data Protect locks the archived data chunks for 9 to 15 days. Only the metadata follows the 1-day retention. The vault was created with a maximum lock of 3 days, and it accepted these longer locks without an error. IBM says that a vault with locked objects cannot be deleted. A delete request on a vault that held locked data was accepted, and the vault stayed in `deleting`. Read the latest lock date from the bucket and do not delete the vault before it.
<!-- ev: lock-dates -->

## Step 5: Restore the OpenShift virtual machine from the vault copy

Restore the vault copy to a new namespace and compare it with the source. The restore uses the v2 recovery call, with the vault copy's snapshot ID and a new namespace name. The body is the same as for a restore from the local backup, which the OpenShift pages on the [Storage Defender index](../defender/index.md) give.

```bash
curl -sk -X POST https://<CLUSTER2>/v2/data-protect/recoveries -H "Authorization: Bearer <TOKEN2>" -H 'Content-Type: application/json' -d @restore-vault.json
```

The restore succeeded in 6 min 6 s. In the restored VM, 20 of 20 files matched the manifest and the SHA-256 of the manifest was the same as on the source, as were the SHA-256 values of the two files that were compared. An OpenShift VM comes back from the vault with identical data.
<!-- ev: openshift-restore -->

## Next steps

Delete nothing in the vault until the latest lock date has passed. The archive objects are locked in compliance mode, so no key can remove them earlier.

- [Restore IBM Storage Defender data from the Cyber Vault Beta](restore-storage-defender-data-from-the-cyber-vault-beta.md) restores the other four workloads from the vault.

## Where these come from

- IBM Cloud Object Storage, Cyber Vault overview: [https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-cyber-vault-overview](https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-cyber-vault-overview)
