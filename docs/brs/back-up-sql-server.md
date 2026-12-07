# Back up SQL Server with IBM Cloud Backup and Recovery

Run a native backup of the SQL Server database `labdb` with IBM Cloud Backup and Recovery, add rows, run it again, and read what each run read.

![A full native backup of the SQL Server database labdb runs, rows are added, and an incremental backup runs. The instance records what each run read.](images/back-up-sql-server.drawio.svg)

[Download the editable diagram](images/back-up-sql-server.drawio.svg). Bold labels are the two runs this page makes. Callout 1 is full native backup. Callout 2 is incremental backup after new rows.

By the end of this tutorial you will have:

- a finished full backup of `labdb`, with its size read from the run;
- a finished incremental backup of `labdb` after 5,000 rows were added;
- a policy with a weekly full backup, which removes the warnings that the console shows on the runs;
- the command that points the protection group at a database that has a new ID.

This tutorial does not restore anything. [Restore SQL Server with IBM Cloud Backup and Recovery](restore-sql-server.md) does.

## Before you begin

- You have an instance, and the CLI is set up with the variable `T` that holds the tenant ID with its trailing slash. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) does both.
- The Windows server that runs SQL Server is registered as a source, and a paused protection group named `b-sql-labdb` protects `labdb`. [Set up protection for SQL Server](set-up-protection-for-sql-server.md) does this.
- `labdb` holds 100,000 rows in the table `dbo.items`. The results in this tutorial come from that database.
- You have the ID of the protection group and the ID of its policy.

The steps use these placeholders. Replace each one once and keep the value.

- `<GROUP_ID>` is the ID of the protection group.
- `<POLICY_ID>` is the ID of the policy of the group.
- `<DB_OBJECT_ID>` is the ID that the service gives the database. Step 3 shows how to find it.

## Terms used in this tutorial

- **Source:** a server that you registered with the instance. The service reads its data through a backup agent that runs on the server.
- **Protection group:** the set of objects that one policy protects. Here it is one database.
- **Policy:** the rules of a backup: the schedule, how long a backup is kept, and options such as a periodic full backup.
- **Run:** one execution of a protection group. A run creates one backup.
- **Native backup (`kNative`):** a backup that uses SQL Server's own backup interface. The service reads the database through it.
- **Full backup:** a run that reads the whole database.
- **Incremental backup:** a run that reads what changed since the last run. For SQL Server it reads changed pages, not changed rows.
- **Periodic full backup:** a policy option that makes the service take a full backup on a set day. The incremental runs in between depend on it.
- **Object ID:** the number that the service gives each database or host that it finds on a source. A database that is dropped and restored gets a new one.
- **`kRegular`:** the run type that the CLI takes for a normal backup run.

## Step 1: Run a full backup

Start a run of the protection group. The group has no backup yet, so the run is a full backup.

```bash
ibmcloud backup-recovery protection-group-run create --id <GROUP_ID> --run-type kRegular --xibm-tenant-id $T
```

Read the result of the run. The command prints the name, status, times and statistics of each object in the run.

```bash
ibmcloud backup-recovery protection-group-run list --id <GROUP_ID> --xibm-tenant-id $T --include-object-details --output json \
  | jq -c '.runs[0].objects[]|{n:.object.name,a:(.archivalInfo.archivalTargetResults[0]|{status,startTimeUsecs,endTimeUsecs,stats})}'
```

The list shows two objects: `MSSQLSERVER/labdb` and the host. The full backup of 100,000 rows read 46.3 MB of a logical size of 151 MB, and sent 4.6 MB. The rows hold repeated padding, so they compress well. The data transfer took 5 seconds.
<!-- ev: full-run -->

## Step 2: Add rows and run an incremental backup

Add 5,000 rows to `labdb`, then run the group again. The command inserts 5,000 rows into `dbo.items`. Run it in a SQL command session on the server.

```sql
USE labdb; INSERT dbo.items(payload) SELECT TOP (5000) CONVERT(nvarchar(200), NEWID()) + REPLICATE('y',100) FROM sys.all_objects a CROSS JOIN sys.all_objects b
```

Run the group again with the `protection-group-run create` command of step 1, and read the result with the `list` command of step 1. Table 1 shows the runs on the database with ID 53, which is the new database of step 3.

| Run | Rows | Read | Transfer time |
|---|---|---|---|
| Full | 105,000 | 50.5 MB | 5 s |
| Incremental | 110,000 | 25.3 MB | 2 s |

Table 1. What each run read.

The incremental run read half of the full amount for about 4.8% more rows. SQL Server tracks changed pages, and the new rows were spread over fresh pages. The exact reason for the size was not found.

A `protection-group-run create` request returned OK once without starting a run. The same request a few minutes later started one at once. Check the run list after every request.
<!-- ev: incremental-runs -->

## Step 3: Point the group at a new database ID

A database that was dropped and restored has a new object ID, and a group that still holds the old ID protects nothing. Its next run read 0 bytes and listed only the host, with the status `SucceededWithWarning` and no message that names the cause. [Restore SQL Server with IBM Cloud Backup and Recovery](restore-sql-server.md) causes this. To fix it, find the new ID of the database in the source tree of the console or the API, then update the group.

The command sets the group to protect the object with the new ID. `kNative` is the native backup. `numStreams` is the number of parallel streams (3 here). `backupSystemDbs` false skips the system databases. `fullBackupsCopyOnly` false lets full backups reset the differential base. `kBackupAllDatabases` backs up every user database of the objects given.

```bash
ibmcloud backup-recovery protection-group update --id <GROUP_ID> --xibm-tenant-id $T --environment kSQL --name b-sql-labdb --policy-id <POLICY_ID> --is-paused \
  --mssql-params '{"protectionType":"kNative","nativeProtectionTypeParams":{"objects":[{"id":<DB_OBJECT_ID>}],"numStreams":3,"backupSystemDbs":false,"fullBackupsCopyOnly":false,"userDbBackupPreferenceType":"kBackupAllDatabases"}}'
```

The first run after the update read 50.5 MB: a full backup of the new database object, with 105,000 rows.
<!-- ev: new-id -->

## Step 4: Read the warnings in the console

Run the group from the console: open **Protection**, open the menu of the group and click **Run Now**. The runs showed a warning, and the **Protection** list counted them as **Warning**.

The host object reports `SucceededWithWarning`. The run page gives the reason. A full backup warns that it had no differential base: "Missing differential base, triggering full backup." An incremental backup warns that the policy has no periodic full backup. Console runs of 100,000 and then 105,000 rows read 50.5 MB and 25.3 MB.

![Protection list: the SQL group with a warning symbol, and one Warning in the counts.](../../ibm-brs/tutorials/images/B4c-1-sql-warning.png)

![Run Details of the first run: Warning, with the message Missing differential base, triggering full backup. The database shows Succeeded, 48.1 MiB read.](../../ibm-brs/tutorials/images/B4c-2-first-run-warning.png)
<!-- ev: warnings -->

## Step 5: Add a periodic full backup to the policy

Add a weekly full backup to the policy. This removes the warning. Open **Policies**, click the policy, then the menu and **Edit**. Under **Backup Options** on the right, click **Periodic Full Backup**. It opens at **Every Day**, which would make every run a full one. Choose **Week** and a day, keep **For 14 Days**, and click **Save**. The console lists the groups that use the policy. Click **Save Changes to Existing Policy**.

![Edit Protection Policy: Periodic Full Backup every Week on Sunday, for 14 Days.](../../ibm-brs/tutorials/images/B4c-3-periodic-full.png)

The next run, after 5,000 more rows, read 25.3 MB and showed `Succeeded` with no warning, and both objects were green.

![Run Details after the change: Succeeded, both objects green, 24.1 MiB read.](../../ibm-brs/tutorials/images/B4c-4-run-no-warning.png)
<!-- ev: periodic-full -->

## Next steps

Delete the instance when you no longer need it. [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md) lists what to remove.

- [Restore SQL Server with IBM Cloud Backup and Recovery](restore-sql-server.md) drops `labdb` and restores it from the backup that this page made.

## Where these come from

- Protecting Microsoft SQL Server: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
- Managing policies: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-manage-policies](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-manage-policies)
