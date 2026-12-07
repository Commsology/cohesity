# Back up Linux files with IBM Cloud Backup and Recovery

Run a full backup of `/data` on a Linux server with IBM Cloud Backup and Recovery, change some files, run an incremental backup, and compare the two runs.

![A full backup of /data runs first. After files change, an incremental backup runs and the two runs are compared.](images/back-up-files-on-a-linux-server.drawio.svg)

[Download the editable diagram](images/back-up-files-on-a-linux-server.drawio.svg). Bold labels are the two runs this page makes. Callout 1 is full backup run. Callout 2 is incremental backup run after changes.

By the end of this tutorial you will have:

- a finished full backup of `/data`, with its status, size and duration read from the run;
- a finished incremental backup that read only the files changed since the full backup;
- a comparison of the two runs that shows what an incremental backup saves;
- the command that cancels a run that stays at `Running` without moving data.

This tutorial does not restore anything. [Restore Linux files with IBM Cloud Backup and Recovery](restore-files-to-a-linux-server.md) does.

## Before you begin

- You have an instance, and the CLI is set up with the variable `T` that holds the tenant ID with its trailing slash. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) does both.
- The Linux server is registered as a source, and a protection group protects its `/data` folder. The group is file-based and paused, with a policy that keeps each backup 7 days.
- You have the ID of the protection group.
- `/data` holds test files. The results in this tutorial come from 506 files, 97 MB in all.

The steps use these placeholders. Replace each one once and keep the value.

- `<GROUP_ID>` is the ID of the protection group.
- `<SERVER_IP>` is the address of the Linux server.
- `<SSH_USER>` is a user on the server that can run `sudo`.
- `<RUN_ID>` and `<ARCHIVAL_TASK_ID>` identify one run. They are used only in step 4.

## Terms used in this tutorial

- **Source:** a server that you registered with the instance. The service reads its data through a backup agent that runs on the server.
- **Backup agent:** software installed on the server. It reads the files and sends them to the service.
- **Connector server and Connector Agent:** the two ways that the data travels from the server to the service. A connector server is a Data Source Connector, a virtual server in your VPC that serves many hosts. A Connector Agent is a small service on the host itself that needs no connector server. Both routes ran at the same speed.
- **Protection policy:** the rules of a backup: the schedule and how long a backup is kept.
- **Protection group:** the set of objects and paths that one policy protects. Here it is the `/data` folder of one server. A paused group does not run on a schedule, so only the runs you start happen.
- **Run:** one execution of a protection group. A run creates one backup.
- **Full backup:** a run that reads every file in the group.
- **Incremental backup:** a run that reads only what changed since the last run. This group is file-based, so an incremental run reads only the changed files. A volume-based group reads the whole volume every time.
- **Snapshot:** the backup that a run creates. It expires when its retention ends.
- **`kRegular`:** the run type that the CLI takes for a normal backup run. A group with no backup yet takes a full one.
- **Archival target result:** the part of the run that reports on the storage target. The target is the instance's own storage, type `kCloud`. The result of the backup is in `objects[0].archivalInfo.archivalTargetResults[0]` of the run.
- **`startTimeUsecs` and `endTimeUsecs`:** the start and end of the run in microseconds since 1 January 1970. Subtract the first from the second for the duration.

## Why a full run comes first and an incremental run follows

A full backup copies all the data once. An incremental backup then copies only the files that changed, which sends less data and takes less time. A file-based group makes this possible. The table in step 3 shows the difference.

## Step 1: Run a full backup

Start a run of the protection group. The group has no backup yet, so the run is a full backup.

In the console route, open **Protection**, open the menu of the group (three dots) and click **Run Now**. **Backup Type** starts at **Incremental**. Leave it and click **Run Now**. The group's own page has no **Run Now** while the group is paused, so use the list.

![The Run Now dialog for the group: Backup all Objects in the Protection Group, Backup Type Incremental, and the Run Now button.](../../ibm-brs/tutorials/images/B4a-1-run-now.png)

In the CLI route, run the command. `--run-type kRegular` asks for a normal backup run.

```bash
ibmcloud backup-recovery protection-group-run create --id <GROUP_ID> --run-type kRegular --xibm-tenant-id $T
```

The command starts the run. Step 2 reads the result.

## Step 2: Read the result of the run

Read the status, the times and the statistics of the run from the archival target result. Run the command again until the status is no longer `Running`.

In the CLI route:

```bash
ibmcloud backup-recovery protection-group-run list --id <GROUP_ID> --xibm-tenant-id $T --include-object-details --output json \
  | jq -c '.runs[0].objects[0].archivalInfo.archivalTargetResults[0]|{status,startTimeUsecs,endTimeUsecs,stats}'
```

The output shows the status of the run, its start and end times, and its statistics. Check `status` first. A full backup that read 97.1 MB took 59 to 63 seconds on the CLI route and 34 seconds on the console route. About 98 to 100 MB was sent.
<!-- ev: full-run -->

In the console route, click the group name to see its runs, and a run to see its details. The console labels the first run "Incremental" too, although it read every file.

![Group Details with two runs: one of 35 seconds that read 92.6 MiB and one of 19 seconds that read 3 MiB, both labelled Incremental.](../../ibm-brs/tutorials/images/B4a-2-runs.png)

## Step 3: Change the data and run an incremental backup

Add six new files, then run the group again. The new files give the incremental run something to read.

The command writes five small files into `/data/docs` and one 3 MB file into `/data/big` on the server. Use folders that exist in your `/data`.

```bash
ssh <SSH_USER>@<SERVER_IP> 'sudo bash -c "for i in 1 2 3 4 5; do head -c 2048 /dev/urandom | base64 > /data/docs/new$i.txt; done; head -c 3M /dev/urandom > /data/big/new.bin"'
```

Run the group again as in step 1. Read the result as in step 2. Table 1 compares the runs.

| Route | Run | Files | Read | Time |
|---|---|---|---|---|
| Connector server, CLI | full | 506 | 97.1 MB | 63 s |
| Connector server, CLI | incremental | 509 | 5.9 MB | 28 s |
| Connector Agent, CLI | full | 506 | 97.1 MB | 59 s |
| Connector Agent, CLI | incremental | 508 | 5.9 MB | 27 s |
| Connector server, console | full | 506 | 97.1 MB | 34 s |
| Connector server, console | incremental | 512 | 3.2 MB | 15 s |

Table 1. What each run read and how long it took.

The incremental runs read only the changed files: 3.2 to 5.9 MB, against 97.1 MB for a full run. The amount read for a comparable change varied between runs. In the console run, the second backup sent 5.6 KB, and the run details showed 8 of 512 entities changed.
<!-- ev: incremental-runs -->

Each backup is kept for the retention of the policy. With a 7-day policy, the run details show a snapshot expiry 7 days after the run.

![Run Details of the second run: 15 seconds, 3 MiB read, 5.5 KiB written, 8 of 512 entities changed, and the snapshot expiry date.](../../ibm-brs/tutorials/images/B4a-3-run-details.png)

## Step 4: Cancel a run that stays at Running

Wait until the backup agent has restarted before the first run. With a Connector Agent, the agent restarted about a minute after the server was registered. A run that started 47 seconds after registration stayed at `Running` with 0 bytes for 10 minutes 30 seconds. A run started after the restart worked. The connector server route did not show this, because its connector had been joined for a while before the first run.

To cancel such a run, the CLI needs the ID of the archival task as well as the run ID. Read the task ID from `archivalInfo.archivalTargetResults[0].archivalTaskId` of the run. `--action Cancel` cancels the run.

```bash
ibmcloud backup-recovery protection-group-run perform-action --id <GROUP_ID> --xibm-tenant-id $T --action Cancel \
  --cancel-params '[{"runId":"<RUN_ID>","archivalTaskId":["<ARCHIVAL_TASK_ID>"]}]'
```

The same command with only the run ID failed with the message "Task Id must be specified for cancellation." With both IDs it succeeded, and the run then showed `Failed`.
<!-- ev: cancel -->

Start a new run. It ran normally once the agent had restarted.

## Next steps

Delete the instance when you no longer need it, so that nothing is left to bill.

- [Restore Linux files with IBM Cloud Backup and Recovery](restore-files-to-a-linux-server.md) deletes a folder on the server and restores it from the backup that this page made.

## Where these come from

- Getting started with IBM Cloud Backup and Recovery, agents and physical sources: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
- Connector Agent setup: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial)
- Managing policies: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-manage-policies](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-manage-policies)
