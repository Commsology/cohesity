# Back up Windows files with IBM Cloud Backup and Recovery

Run a full backup of `C:\data` on a Windows server with IBM Cloud Backup and Recovery, change some files, run an incremental backup, and compare the two runs.

![A full backup of C:\data runs first. After files change, an incremental backup runs and the two runs are compared.](images/back-up-files-on-a-windows-server.drawio.svg)

[Download the editable diagram](images/back-up-files-on-a-windows-server.drawio.svg). Bold labels are the two runs this page makes. Callout 1 is full backup run. Callout 2 is incremental backup run after changes.

By the end of this tutorial you will have:

- a finished full backup of `C:\data`, with its status, size and duration read from the run;
- a finished incremental backup that read only the files changed since the full backup;
- a comparison of the two runs that shows what an incremental backup saves.

This tutorial does not restore anything. [Restore Windows files with IBM Cloud Backup and Recovery](restore-files-to-a-windows-server.md) does.

## Before you begin

- You have an instance, and the CLI is set up with the variable `T` that holds the tenant ID with its trailing slash. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) does both.
- The Windows server is registered as a source, and a protection group protects its `C:\data` folder. [Set up protection for Windows files](set-up-protection-for-windows-files.md) does this. The group is file-based and paused.
- At least 2 minutes have passed since the Windows server joined the service. A run that starts sooner can stay at `Running`. [Back up Linux files with IBM Cloud Backup and Recovery](back-up-files-on-a-linux-server.md) shows how to cancel such a run.
- `C:\data` holds test files. The results in this tutorial come from 506 files, 96.4 MB in all, in the folders `C:\data\docs` and `C:\data\big`.
- You have the ID of the protection group.

The steps use these placeholders. Replace each one once and keep the value.

- `<GROUP_ID>` is the ID of the protection group.

## Terms used in this tutorial

- **Source:** a server that you registered with the instance. The service reads its data through a backup agent that runs on the server.
- **Protection group:** the set of objects and paths that one policy protects. Here it is the `C:\data` folder of one server. A paused group does not run on a schedule, so only the runs you start happen.
- **Run:** one execution of a protection group. A run creates one backup.
- **Full backup:** a run that reads every file in the group.
- **Incremental backup:** a run that reads only what changed since the last run. This group is file-based, so an incremental run reads only the changed files.
- **`kRegular`:** the run type that the CLI takes for a normal backup run. A group with no backup yet takes a full one.
- **Archival target result:** the part of the run that reports on the storage target, which is the instance's own storage. The result of the backup is in `objects[0].archivalInfo.archivalTargetResults[0]` of the run.
- **`startTimeUsecs` and `endTimeUsecs`:** the start and end of the run in microseconds since 1 January 1970. Subtract the first from the second for the duration.

## Why a full run comes first and an incremental run follows

A full backup copies all the data once. An incremental backup then copies only the files that changed, which sends less data and takes less time. Table 1 in step 2 shows the difference.

## Step 1: Run a full backup

Start a run of the protection group. The group has no backup yet, so the run is a full backup. `--run-type kRegular` asks for a normal backup run.

```bash
ibmcloud backup-recovery protection-group-run create --id <GROUP_ID> --run-type kRegular --xibm-tenant-id $T
```

About 20 seconds later the run shows as `Running`, then `Accepted`, then `Succeeded`. Read the result with the next command. It prints the status, the start and end times and the statistics of the run. Run it again until `status` is no longer `Running`.

```bash
ibmcloud backup-recovery protection-group-run list --id <GROUP_ID> --xibm-tenant-id $T --include-object-details --output json \
  | jq -c '.runs[0].objects[0].archivalInfo.archivalTargetResults[0]|{status,startTimeUsecs,endTimeUsecs,stats}'
```

The full backup read 96.4 MB in 506 files, sent 97.7 MB, and took 58 seconds.
<!-- ev: full-run -->

## Step 2: Change the data and run an incremental backup

Add six new files, then run the group again. The new files give the incremental run something to read.

The commands write five small files into `C:\data\docs` and one 3 MB file into `C:\data\big`. Run them in PowerShell on the server. Use folders that exist in your `C:\data`.

```powershell
$rng=[System.Security.Cryptography.RandomNumberGenerator]::Create()
1..5 | ForEach-Object { $b=New-Object byte[] 1536; $rng.GetBytes($b); [IO.File]::WriteAllText("C:\data\docs\new$_.txt",[Convert]::ToBase64String($b)) }
$b=New-Object byte[] (3MB); $rng.GetBytes($b); [IO.File]::WriteAllBytes("C:\data\big\new.bin",$b)
```

Run the group again with the `protection-group-run create` command of step 1, and read the result with the `list` command of step 1. Table 1 compares the runs.

| Run | Files | Read | Sent | Time |
|---|---|---|---|---|
| Full | 506 | 96.4 MB | 97.7 MB | 58 s |
| Incremental, after 6 new files | 512 | 3.2 MB | 3.1 MB | 20 s |

Table 1. What each run read and how long it took, with the CLI.

The incremental run read only the changed files: 3.2 MB against 96.4 MB for the full run. A similar change on a Linux server read 5.9 MB, and the reason for the difference was not found.
<!-- ev: incremental-runs -->

## Step 3: Run both backups in the console

Run the same two backups from the console. Open **Protection**, open the menu of the group (three dots) and click **Run Now**. Change the data between the two runs with the PowerShell of step 2.

Click the group name to see its runs. In the console, the first run read 96.4 MB in 31 seconds. After the six new files, the second run read 3.2 MB in 18 seconds.

![Group Details of the Windows group: a run of 32 seconds that read 92 MiB, and a run of 18 seconds that read 3 MiB.](../../ibm-brs/tutorials/images/B4b-1-runs.png)
<!-- ev: console-runs -->

## Next steps

Delete the instance when you no longer need it, so that nothing is left to bill. [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md) lists what to remove.

- [Restore Windows files with IBM Cloud Backup and Recovery](restore-files-to-a-windows-server.md) deletes a folder on the server and restores it from the backup that this page made.

## Where these come from

- Getting started with IBM Cloud Backup and Recovery, agents and physical sources: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
- Managing policies: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-manage-policies](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-manage-policies)
