# Restore Linux files to another server with Data Protect

Restore a folder from a Linux backup on an IBM Storage Defender Data Protect cluster to a second registered Linux server, and check that the files match.

By the end of this tutorial you will have:

- a fresh backup of the `/data` folder of a Linux server, with the ID of its snapshot;
- the folder `/data/typical/docs`, 20,000 files, restored to `/tmp/restore` on a second server;
- a hash comparison that shows the restored files match the source.

![The Data Protect cluster protects the source Linux server. A fresh snapshot of /data is restored to a second Linux server, which holds the files in /tmp/restore/docs.](images/restore-to-another-server.drawio.svg)

[Download the editable diagram](images/restore-to-another-server.drawio.svg). Bold labels with numbers are created in this tutorial; the frame holds what earlier tutorials built.

1. The fresh backup and its snapshot (steps 1 and 2).
2. The restored folder on the second server (steps 3 and 4).

## Before you begin

- A Data Protect 7.4.1 cluster protects a Linux server with the file group from [Back up Linux files with Defender Data Protect](back-up-linux-files-with-defender-data-protect.md). That tutorial also explains the group.
- A second Linux server is registered as a source on the same cluster, with its agent running.
- You have a cluster access token. The variable `T` holds it, and `B` holds the cluster address, for example `https://<CLUSTER_IP>`.
- You know four values, used as placeholders in the steps:
    - `<GROUP_ID>` is the ID of the protection group, a number such as `21`.
    - `<SOURCE_ID>` is the source ID of the original server. It is also the ID of its object.
    - `<TARGET_ID>` is the source ID of the second server.
    - `<SNAPSHOT_ID>` is found in step 2.

## Terms used in this tutorial

- **Protection group:** the set of objects and paths that one policy protects. A run of the group creates a backup.
- **Snapshot:** the backup that one run creates for one object. A restore reads from a snapshot.
- **Source ID:** the number the cluster gives a server when you register it. The cluster uses it for the server's object as well.
- **Recovery:** a restore request. The cluster runs it as a task.
- **`kRegular`:** the run type for a normal backup run.
- **Alternate restore directory:** a folder on the target where the restored folder is placed, instead of the original path.

## Step 1: Run a fresh backup

The policy of the original group keeps each backup for 1 day, so an older snapshot may have expired. Run the group again to get a snapshot that is still kept.

```bash
curl -sk -X POST -H "Authorization: Bearer $T" -H 'Content-Type: application/json' $B/irisservices/api/v1/public/protectionJobs/run/<GROUP_ID> -d '{"runType":"kRegular"}'
```

The call answers HTTP 204. In the test, the backup finished with status Succeeded in 15 minutes.

## Step 2: Find the snapshot ID

A recovery names a snapshot, not a group. List the snapshots of the original server's object and take the newest.

```bash
curl -sk -H "Authorization: Bearer $T" $B/v2/data-protect/objects/<SOURCE_ID>/snapshots | jq -r '.snapshots[0].id'
```

The command prints one snapshot ID. Copy it as `<SNAPSHOT_ID>`.

## Step 3: Restore the folder to the second server

Send a recovery request. `RecoverFiles` restores files and folders. `restoreToOriginalPaths` is `false` and `alternateRestoreDirectory` names the folder on the target. `recoverTarget` names the second server by its source ID.

```bash
curl -sk -X POST -H "Authorization: Bearer $T" -H 'Content-Type: application/json' $B/v2/data-protect/recoveries -d '{
 "name":"restore-to-second-server","snapshotEnvironment":"kPhysical","physicalParams":{"objects":[{"snapshotId":"<SNAPSHOT_ID>"}],
 "recoveryAction":"RecoverFiles","recoverFileAndFolderParams":{"filesAndFolders":[{"absolutePath":"/data/typical/docs","isDirectory":true}],
 "targetEnvironment":"kPhysical","physicalTargetParams":{"restoreToOriginalPaths":false,"alternateRestoreDirectory":"/tmp/restore",
 "overwriteExisting":true,"preserveAttributes":true,"continueOnError":true,"saveSuccessFiles":true,"recoverTarget":{"id":<TARGET_ID>}}}}}'
```

The cluster accepts the request and the recovery finished with status Succeeded in 2 minutes 57 seconds for 20,000 files. The field name is `alternateRestoreDirectory`. The name `alternateRestoreBaseDirectory` is refused with HTTP 403. Send the request once: a second call with the same body answered HTTP 500 `Duplicate API request`.

## Step 4: Check the files

The restore places the folder you named under the alternate directory, as `/tmp/restore/docs`, not at its full original path. Run the same command in `/data/typical/docs` on the source and in `/tmp/restore/docs` on the second server. It hashes every file, sorts the hashes and hashes the list.

```bash
find . -type f -print0 | sort -z | xargs -0 sha256sum | sha256sum
```

Both servers printed the same hash for 20,000 files.

## Next steps

Delete the second server and the cluster when you finish. [Clean up a Defender Data Protect lab on IBM Cloud](clean-up-a-defender-data-protect-lab.md) gives the order.

- [Restore on another cluster with Defender Data Protect](restore-on-another-cluster-with-defender-data-protect.md) restores the same kind of backup on a second cluster.

## Where these come from

- IBM Storage Defender documentation: [https://www.ibm.com/docs/en/storage-defender](https://www.ibm.com/docs/en/storage-defender)
