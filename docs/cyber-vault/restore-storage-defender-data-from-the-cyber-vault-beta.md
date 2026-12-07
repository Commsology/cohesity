# Restore IBM Storage Defender data from the Cyber Vault Beta

Damage test data on four workloads, then restore it from the Cyber Vault Beta to the same Data Protect cluster and to a second cluster, and compare.

![Data restored from the Cyber Vault Beta. The diagram shows: Same cluster restore; Cyber Vault Beta; Second cluster restore to new source.](images/restore-storage-defender-data-from-the-cyber-vault-beta.drawio.svg)

[Download the editable diagram](images/restore-storage-defender-data-from-the-cyber-vault-beta.drawio.svg). Bold labels are where the data is restored. Callout 1 is same cluster restore. Callout 2 is second cluster restore to new source.

By the end of this tutorial you will have:

- Linux files, Windows files, SQL Server and Oracle restored from the vault copy on the cluster that wrote it;
- Linux files, Windows files and SQL Server restored from the vault on a second cluster, and the reason Oracle did not restore there;
- a second cluster that finds all five archived groups with only the read key;
- the commands that put the servers back under the first cluster.

![The recovery point picker, where the cloud icon for the vault target selects the vault copy.](../../cyber-vault/tutorials/images/V5-1-recovery-point-vault.png)

## Before you begin

- The five workloads are archived to the vault. [Archive IBM Storage Defender backups to the Cyber Vault Beta](archive-storage-defender-backups-to-the-cyber-vault-beta.md) does it. The archive retention is 1 day.
- A second Data Protect 7.4.1 cluster exists for the second-cluster steps. It holds the vault's write key as a target, as [Add the Cyber Vault Beta to IBM Storage Defender as a target](add-the-cyber-vault-beta-to-storage-defender-as-a-target.md) shows, or only the read key for the vault-alone step.
- `<CLUSTER>` and `<CLUSTER2>` are the cluster addresses. `<TOKEN>` and `<TOKEN2>` are their API access tokens. `<OBJECT_ID>` is the ID of the protected object.

## Terms used in this tutorial

- **Vault copy and local copy:** the two snapshots of one backup. The vault copy is the one whose snapshot ID decodes to `h_vaultId`.
- **CloudRetrieve:** the task that downloads the metadata of an archived group from the vault to a cluster that has not seen it. The restore then reads the data.
- **Recover to a new source:** restore to a server that is registered on the second cluster, not to the original, because the second cluster does not know the original.
- **Read key:** the vault key that can only read. A cluster that holds only this key can find and read archives, but cannot write.
- **Backup agent:** the software on a server that moves its data. An agent trusts one cluster at a time.
- **RMAN:** Oracle Recovery Manager, which Data Protect drives to restore an Oracle database.

## Step 1: Damage the data

Each restore starts from damaged data, so a pass means that data came back. The runs deleted the files in `C:\data` on Windows, dropped the database `labdb` on SQL Server, deleted the data files of the Oracle database, and encrypted every file under `/data` on Linux with a test script.

No command is given, because any way of damaging your own test data works.

## Step 2: Restore from the vault on the same cluster

The cluster that wrote the archive reads it back. The vault copy is the snapshot whose ID decodes with `h_vaultId`. The snapshot ID in the run record is refused, so take the ID from the object's snapshot list.

```bash
curl -sk "https://<CLUSTER>/v2/data-protect/objects/<OBJECT_ID>/snapshots" -H "Authorization: Bearer <TOKEN>"
```

The call returned HTTP 200. Pick the snapshot whose ID decodes with `h_vaultId`, and use it in the restore. For files on Windows and Linux, post a `kPhysical` `RecoverFiles` recovery with that snapshot ID to `/v2/data-protect/recoveries`. For SQL Server, use the environment `kSQL` with `mssqlParams.recoverAppParams[].sqlTargetParams`. For Oracle, use the environment `kOracle` with `oracleParams.objects` and `recoverAppParams`, for one object. The request bodies are the ones for a restore from the local copy, which the pages on the [Storage Defender index](../defender/index.md) give. Only the snapshot ID changes.

```bash
curl -sk -X POST "https://<CLUSTER>/v2/data-protect/recoveries" -H "Authorization: Bearer <TOKEN>" -H 'Content-Type: application/json' -d @rec-files.json
```

The call returned HTTP 201. Table 1 gives the results.

| Workload | Time | Check | Result |
|---|---|---|---|
| SQL Server database | 1 min 54 s | table rows and checksum match | passed |
| Windows files | 2 min 24 s | 503 of 503 files match | passed |
| Oracle | 5 min 18 s | checksum matches | passed |
| Linux files | 35 min 16 s | 167,638 of 181,552 files match | passed; the files that did not match were hard links |

Table 1. Restores from the vault on the cluster that wrote the archive.

In the console route, open **Recoveries > Recover > Files or Folders**, search for the folder and tick it. The selection says **From: Local**. Click the pencil, then the cloud icon whose tooltip is the vault target, and click **Select Recovery Point**. Choose **Recover To Original Server**, **Overwrite: No**, and start. The restore succeeded in 2 min 27 s, and 503 of 503 files matched.

![Recovery Succeeded](../../cyber-vault/tutorials/images/V5-2-recovery-succeeded.png)
<!-- ev: mode1 -->

## Step 3: Point the server agents at the second cluster

A server agent trusts one cluster at a time, so swap the agent on each server and register the server on the second cluster. On Linux, install the second cluster's agent package over the first and keep the old `agent.cfg`, which step 7 needs. On Windows, uninstall the agent, reboot, and install the second cluster's agent. Windows registration on the second cluster failed with a transport error until the agent trusted that cluster.

```bash
sudo rpm -Uvh --force agent-d4e.rpm
curl -sk -X POST "https://<CLUSTER2>/v2/data-protect/sources/registrations" -H "Authorization: Bearer <TOKEN2>" -H 'Content-Type: application/json' \
  -d '{"environment":"kPhysical","physicalParams":{"endpoint":"<HOST_IP>","hostType":"kWindows","physicalType":"kHost","applications":["kSQL"],"forceRegister":true}}'
```

The first command is for Linux, with the package file from the second cluster. The second command registers a Windows server with SQL Server on the second cluster. `forceRegister` `true` registers a server that another cluster already holds. The registration succeeded, and the Windows source got a new source ID, as did the SQL objects.
<!-- ev: agents -->

## Step 4: Find and download the archive on the second cluster

The second cluster has not seen the archive. It searches the vault for the group, then downloads the group's metadata. These three calls do it. The request bodies are not reproduced here.

```bash
curl -sk -X POST "https://<CLUSTER2>/v2/data-protect/remoteVaults/searchJobs" -H "Authorization: Bearer <TOKEN2>"
curl -sk "https://<CLUSTER2>/v2/data-protect/remoteVaults/searchJobResults?searchJobId=<ID>" -H "Authorization: Bearer <TOKEN2>"
curl -sk -X POST "https://<CLUSTER2>/v2/data-protect/remoteVaults/restoreTasks" -H "Authorization: Bearer <TOKEN2>"
```

The search job lists the archived groups. The `restoreTasks` call, with the type `CloudRetrieve`, downloads the group. A second CloudRetrieve of a group that was already downloaded failed. The downloads took about 4 min for Windows files, about 1.5 min for SQL Server and about 20 min for Linux files.
<!-- ev: retrieve -->

## Step 5: Restore to a new source on the second cluster

Restore the downloaded group to the server that is now registered on the second cluster. "Restore to original" is refused, because the original server is not a registered source on this cluster. SQL Server also needs `dataFileDirectoryLocation` and `logFileDirectoryLocation` in the request.

```bash
curl -sk -X POST "https://<CLUSTER2>/v2/data-protect/recoveries" -H "Authorization: Bearer <TOKEN2>" -H 'Content-Type: application/json' -d @rec-new-source.json
```

| Workload | Download | Restore | Check | Result |
|---|---|---|---|---|
| Windows files | about 4 min | 2 min 25 s | 503 of 503 files match | passed |
| SQL Server | about 1.5 min | about 1 min 55 s | checksum matches | passed |
| Linux files | about 20 min | 25 min | 167,638 files match, same hard-link gap | passed |
| Oracle | done | stalls | none | failed |

Table 2. Restores on the second cluster.

The Oracle restore ran 30 minutes on the second host and stopped at the control file step of RMAN. Cancel a stalled restore with `POST /v2/data-protect/recoveries/<ID>/cancel`, which returned HTTP 204. The Oracle restore needed the same SID (`FREE`), Oracle software on the target but no `FREE` database there, an existing `dbFilesDestination` folder, and `rpcbind` unmasked. A restore with the SID `FREEB` failed.
<!-- ev: mode2 -->

## Step 6: Find the archive with only the read key

Add the vault to the second cluster as a new target that holds only the read key. A search then lists all five archived groups in under 60 seconds, so a cluster with only the read key finds every archive. The download and restore with the read key were not run on this cluster, because the groups were already downloaded. The same flow rebuilt Linux files on a new cluster from the vault alone in 41 minutes. To finish this step for every workload, use a third cluster.
<!-- ev: mode3 -->

## Step 7: Put the servers back under the first cluster

Swapping the agent breaks the registration on the first cluster, with the message "The Agent is no longer registered with the cluster". On Linux and Oracle servers, restore the saved agent configuration, and the refresh works. On Windows, no saved copy exists. Delete the two protection groups without their snapshots, delete the source, register the server again, and create the groups again.

```bash
sudo cp /etc/cohesity-agent/agent.cfg.rpmsave /etc/cohesity-agent/agent.cfg && sudo systemctl restart cohesity-agent
```

The Windows commands are two DELETE calls: `DELETE /v2/data-protect/protection-groups/<GROUP_ID>?deleteSnapshots=false` and `DELETE /v2/data-protect/sources/registrations/<SOURCE_ID>`. The new Windows source has a new ID, and the new groups are paused.
<!-- ev: put-back -->

## Next steps

The vault keeps its locked archive objects until their locks end, so there is nothing to clean up in it. Remove the second cluster's copy of the target if you no longer need it.

- [Use the IBM Cloud Cyber Vault Beta with Storage Defender](index.md) lists the pages of this set.

## Where these come from

- IBM Cloud Object Storage, Cyber Vault overview: [https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-cyber-vault-overview](https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-cyber-vault-overview)
