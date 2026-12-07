# Restore Windows files with IBM Cloud Backup and Recovery

Delete a folder on a Windows server, restore it from an IBM Cloud Backup and Recovery backup, and check every file against a checksum list.

![A folder is deleted on a Windows server and restored from a snapshot with the CLI and the console, then the files are checked.](images/restore-files-to-a-windows-server.drawio.svg)

[Download the editable diagram](images/restore-files-to-a-windows-server.drawio.svg). Bold labels are what this page does. Callout 1 is recovery task CLI or console. Callout 2 is checksum list compared.

By the end of this tutorial you will have:

- deleted the `C:\data\docs` folder on the server to simulate a loss;
- restored `C:\data\docs` to its original place, with the CLI or in the console;
- the path format that the CLI restore needs for a Windows folder;
- checked every file against a checksum list, with all files matching.

This tutorial restores a folder to its original place on the same server. It does not restore to a different server, a single file, a different drive or a Windows system volume.

## Before you begin

- A finished backup of `C:\data` exists. [Back up Windows files with IBM Cloud Backup and Recovery](back-up-files-on-a-windows-server.md) makes one. You also need the ID of its protection group and the CLI variable `T`, which [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) sets.
- A checksum list of the files in `C:\data` exists on the server at `C:\manifest-before.txt`, with a PowerShell script `verify.ps1` that compares the files with it. You made both before the backup. The list held 503 files.
- You have the ID of the registered server as a source. The service gave it when the server was registered.

The steps use these placeholders. Replace each one once and keep the value.

- `<WIN_IP>` is the address of the Windows server, and `<ADMIN_USER>` is an administrator on it.
- `<SNAPSHOT_ID>` is the ID of the backup to restore from. It is `archivalInfo.archivalTargetResults[0].snapshotId` of the backup run, as in [Restore Linux files with IBM Cloud Backup and Recovery](restore-files-to-a-linux-server.md).
- `<SOURCE_ID>` is the ID of the registered server.
- `<NAME>` is a name for the recovery.

## Terms used in this tutorial

- **Snapshot:** the backup that a run creates. A restore reads from one snapshot.
- **Recovery:** one restore job. It has a name, a status and messages.
- **`RecoverFiles`:** the recovery action that restores files and folders.
- **`kPhysical`:** the environment type of a server registered as a physical source. A Windows server with a backup agent is a `kPhysical` source.
- **Original path:** the place the files were in when they were backed up. The restore puts them back there when `restoreToOriginalPaths` is true.
- **Snapshot file view:** the way the service shows the files of a snapshot. The drive letter appears there as a folder named `C`.

## Step 1: Delete the folder

Delete `C:\data\docs` on the server so that there is something to restore. The command removes the folder and everything in it.

```bash
ssh <ADMIN_USER>@<WIN_IP> 'powershell -NoProfile -Command "Remove-Item -Recurse -Force C:\data\docs"'
```

Three files are left in `C:\data`.
<!-- ev: delete -->

## Step 2: Restore the folder with the CLI

Write the restore request to a file, then start the recovery. The request asks for the folder `/C/data/docs` to go back to its original place, over any existing files (`overwriteExisting`), with its attributes (`preserveAttributes`), and to carry on if one file fails (`continueOnError`). `recoverTarget.id` is the source ID of the server.

Write the path as `/C/data/docs`. The service looks the path up in the snapshot file view, where the drive is a folder named `C`. The path `C:\data\docs` failed with `Error while calling FileStat for C:\data\docs: [kNotFound]: Bridge error: Directory not present`.

```bash
cat > rec.json <<'JSONEND'
{"objects":[{"snapshotId":"<SNAPSHOT_ID>"}],"recoveryAction":"RecoverFiles",
 "recoverFileAndFolderParams":{"filesAndFolders":[{"absolutePath":"/C/data/docs","isDirectory":true}],"targetEnvironment":"kPhysical",
  "physicalTargetParams":{"recoverTarget":{"id":<SOURCE_ID>},"restoreToOriginalPaths":true,"overwriteExisting":true,"preserveAttributes":true,"continueOnError":true}}}
JSONEND
ibmcloud backup-recovery recovery create --name <NAME> --snapshot-environment kPhysical --xibm-tenant-id $T --physical-params @rec.json
```

The recovery succeeded in 13 seconds. To read the messages of a recovery, list it and select it by name:

```bash
ibmcloud backup-recovery recovery list --xibm-tenant-id $T --output json | jq '.recoveries[]|select(.name=="<NAME>")|.messages'
```
<!-- ev: cli-restore -->

## Step 3: Restore the folder in the console

The console route has no path to type, so the path problem of step 2 does not arise. Open **Recoveries**, then **Recover**, then **Files or Folders**. Search for the group and click the server. The browser shows the drive as a folder named `C`. Open `C`, then `data`, and tick `docs`. The selection reads `/C/data`. Click **Next**.

![The snapshot browser at the top level, which shows one folder, C.](../../ibm-brs/tutorials/images/B5b-1-drive-folder.png)

![The folder C, then data, with docs ticked: 1 Selected, docs, /C/data.](../../ibm-brs/tutorials/images/B5b-2-select-folder.png)

Keep **Original Server** and **Recover to Original Path**, and click **Recover**. The recovery succeeded in 9 seconds on the first try.
<!-- ev: console-restore -->

## Step 4: Check the files

Run the checksum script on the server. It compares every file in `C:\data` with `C:\manifest-before.txt`.

```powershell
.\verify.ps1
```

The output is `ok=503 bad=0 missing=0`: all 503 files match, none differ and none is missing.
<!-- ev: verify -->

## Next steps

Delete the instance when you no longer need it. [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md) lists what to remove.

- [Restore files to a different server](restore-files-to-a-different-server.md) restores a backup to a server other than the one it came from.

## Where these come from

- Getting started with IBM Cloud Backup and Recovery, agents and physical sources: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
