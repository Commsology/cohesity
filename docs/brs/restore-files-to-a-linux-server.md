# Restore Linux files with IBM Cloud Backup and Recovery

Delete a folder on a Linux server, restore it from an IBM Cloud Backup and Recovery backup, and check every file against a checksum list.

![A folder is deleted on a Linux server, restored from a snapshot by a recovery task, and every file is checked against a checksum list.](images/restore-files-to-a-linux-server.drawio.svg)

[Download the editable diagram](images/restore-files-to-a-linux-server.drawio.svg). Bold labels are what this page does. Callout 1 is recovery task. Callout 2 is checksum list compared.

By the end of this tutorial you will have:

- deleted the `/data/docs` folder on the server to simulate a loss;
- the snapshot ID of the backup to restore from;
- restored `/data/docs` to its original place, in the console or with the CLI;
- checked every file against a checksum list, with all files matching.

This tutorial restores a folder to its original place on the same server. It does not restore a single file, a folder to a different path, or a folder to a different server.

## Before you begin

- A finished backup of `/data` exists. [Back up Linux files with IBM Cloud Backup and Recovery](back-up-files-on-a-linux-server.md) makes one. You also need the ID of its protection group and the CLI variable `T`, which [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) sets.
- A checksum list of the files in `/data` exists on the server at `/root/manifest-before.sha256`. You made it with `sha256sum` before the backup. In the test it listed 503 files.
- You have the ID of the registered server as a source. The service gave it when the server was registered.

The steps use these placeholders. Replace each one once and keep the value.

- `<SSH_USER>` and `<SERVER_IP>` are a user that can run `sudo` on the server, and its address.
- `<GROUP_ID>` is the ID of the protection group.
- `<SNAPSHOT_ID>` is the ID of the snapshot to restore. Step 2 reads it.
- `<SOURCE_ID>` is the ID of the registered server.
- `<RECOVERY_NAME>` is a name for the recovery.

## Terms used in this tutorial

- **Snapshot:** the backup that a protection run created. A restore reads from a snapshot.
- **Recovery:** the job that restores data from a snapshot. The service lists each recovery with a status.
- **Source:** a server registered with the instance. A restore to the original server uses its source ID as the target.
- **`kPhysical`:** the environment type of a physical or virtual Linux server that runs a backup agent.
- **`RecoverFiles`:** the recovery action that restores files and folders from a snapshot.
- **Original path:** the folder where the files were when they were backed up. A restore to the original path puts them back there.
- **Overwrite existing:** whether the restore replaces files that already exist at the target.
- **Checksum list:** a file with one SHA-256 checksum per file. The command `sha256sum -c` recomputes each checksum and prints `OK` for each file that matches.

## Why this check proves the backup

A restore that reports `Succeeded` only shows that the service finished. The checksum list was made before the backup, so a match of every file shows that the restored files are the files that were backed up.

## Step 1: Delete the folder

Delete `/data/docs` on the server, to simulate the loss of the files. In the test the folder held 500 files, and 3 files were left in `/data`.

```bash
ssh <SSH_USER>@<SERVER_IP> 'sudo rm -r /data/docs'
```

Check that the folder no longer exists on the server.

## Step 2: Read the snapshot ID

Read the ID of the snapshot to restore from the latest run of the protection group. In the console route, skip this step: the file browser opens on the latest snapshot.

```bash
ibmcloud backup-recovery protection-group-run list --id <GROUP_ID> --xibm-tenant-id $T --include-object-details --output json \
  | jq -r '.runs[0].objects[0].archivalInfo.archivalTargetResults[0].snapshotId'
```

The output shows one snapshot ID. Use it as `<SNAPSHOT_ID>`.

## Step 3: Restore the folder

Restore `/data/docs` from the snapshot to its original place, and overwrite files that exist.

In the console route:

1. Open **Recoveries**, click **Recover > Files or Folders**. Search for the group name and click the server in the result.
2. The file browser opens on the latest snapshot. The list at top right picks another one. Open `data`, tick `docs` and click **Next**.

   ![The snapshot browser with data opened, docs ticked, and 1 Selected showing docs in /data.](../../ibm-brs/tutorials/images/B5a-1-select-folder.png)

3. **Recover To** is **Original Server** with **Recover to Original Path** on. **Overwrite Existing File/Folder** is **No** by default, which differs from the CLI request body in this step. The folder was deleted, so nothing needed overwriting. Click **Recover**.

   ![Recover options: Original Server, Recover to Original Path on, Overwrite No, Preserve attributes Yes, and Continue on Error Yes.](../../ibm-brs/tutorials/images/B5a-2-recover-options.png)

In the CLI route, write the request body to a file. Table 1 explains the fields.

```bash
cat > rec.json <<EOF
{"objects":[{"snapshotId":"<SNAPSHOT_ID>"}],"recoveryAction":"RecoverFiles",
 "recoverFileAndFolderParams":{"filesAndFolders":[{"absolutePath":"/data/docs","isDirectory":true}],"targetEnvironment":"kPhysical",
  "physicalTargetParams":{"recoverTarget":{"id":<SOURCE_ID>},"restoreToOriginalPaths":true,"overwriteExisting":true,"preserveAttributes":true,"continueOnError":true}}}
EOF
```

| Field | Value | What it does |
|---|---|---|
| `snapshotId` | `<SNAPSHOT_ID>` | The backup to restore from |
| `recoveryAction` | `RecoverFiles` | Restores files and folders. `RecoverFilesAndFolders` is rejected. |
| `absolutePath`, `isDirectory` | `/data/docs`, `true` | The folder to restore |
| `recoverTarget` | `<SOURCE_ID>` | The registered server that receives the files |
| `restoreToOriginalPaths` | `true` | Puts the files back where they were |
| `overwriteExisting` | `true` | Replaces files that already exist |
| `preserveAttributes` | `true` | Keeps the file attributes |
| `continueOnError` | `true` | Keeps restoring if one file fails |

Table 1. The fields of the recovery request.

The service rejected the value `RecoverFilesAndFolders` and listed the valid actions: `RecoverPhysicalVolumes`, `InstantVolumeMount`, `RecoverFiles`, `RecoverSystem` and `RecoverSnapshotToView`.

Create the recovery. `--snapshot-environment kPhysical` says that the snapshot comes from a physical server.

```bash
ibmcloud backup-recovery recovery create --name <RECOVERY_NAME> --snapshot-environment kPhysical --xibm-tenant-id $T --physical-params @rec.json
```

The command starts the recovery. Step 4 reads its status.

## Step 4: Wait for the recovery to succeed

Read the status of the recovery. Run the command until the status is `Succeeded`.

```bash
ibmcloud backup-recovery recovery list --xibm-tenant-id $T --output json | jq -r '.recoveries[]|select(.name=="<RECOVERY_NAME>")|.status'
```

The output shows `Running` first and `Succeeded` about 12 seconds later in both CLI runs, one on each connection route.
<!-- ev: recovery-status -->

In the console route, the recovery details show the result. The recovery finished in 23 seconds.

![Recovery details: Succeeded in 23 seconds, from Cloud Archive, with docs Finished.](../../ibm-brs/tutorials/images/B5a-3-recovery-done.png)

## Step 5: Check the files against the checksum list

Check every restored file against the list. The command changes to `/`, because the list holds absolute paths, and counts the lines that print `OK`.

```bash
ssh <SSH_USER>@<SERVER_IP> 'sudo bash -c "cd /; sha256sum -c /root/manifest-before.sha256 | grep -c \": OK\""'
```

The output shows 503, the number of files in the list: 503 of 503 files matched. This held for both CLI runs and for the console run. After the console restore, `/data/docs` held 505 files: the 500 in the list and 5 added by the incremental backup test.
<!-- ev: checksum -->

If the count is lower than the number of lines in the list, a file is missing or changed.

## Next steps

Delete the instance when you no longer need it, so that nothing is left to bill.

- [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) is the first page of the series, if you start again.

## Where these come from

- Recovering and restoring a backup in IBM Cloud Backup and Recovery: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-recovering-restoring-backup](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-recovering-restoring-backup)
