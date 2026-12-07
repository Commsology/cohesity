# Restore SQL Server with IBM Cloud Backup and Recovery

Drop the SQL Server database `labdb`, restore it from an IBM Cloud Backup and Recovery backup to its original place, and compare the row count and checksum.

![The database labdb is dropped, restored from a backup snapshot to its original place, and its row count and checksum are compared.](images/restore-sql-server.drawio.svg)

[Download the editable diagram](images/restore-sql-server.drawio.svg). Bold labels are what this page does. Callout 1 is recovery to the original place. Callout 2 is labdb back: row count and checksum compared.

By the end of this tutorial you will have:

- dropped `labdb` to simulate a loss;
- restored `labdb` over its original place, with the CLI or in the console;
- compared the row count and checksum before and after, with both matching;
- put the protection group back on the restored database, which has a new ID.

This tutorial restores to the original instance and overwrites. It does not restore to a point in time, from a log backup, or to another SQL Server instance.

## Before you begin

- A finished backup of `labdb` exists. [Back up SQL Server with IBM Cloud Backup and Recovery](back-up-sql-server.md) makes one. You also need its snapshot ID, and the CLI variable `T`, which [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) sets.
- A file on the server, `C:\sql\labdb-before.txt`, holds the row count and checksum of `labdb` from before the backup. The results in the steps show `100000,1393371002` in the CLI run and `100000,843702434` in the console run, because the data was rebuilt between the two.
- You can run SQL commands on the server. The commands in the steps use `Q`, a small PowerShell function that sends one statement to SQL Server.

The steps use these placeholders. Replace each one once and keep the value.

- `<SNAPSHOT_ID>` is the ID of the backup to restore. It is `archivalInfo.archivalTargetResults[0].snapshotId` of the backup run, as in [Restore Linux files with IBM Cloud Backup and Recovery](restore-files-to-a-linux-server.md).

## Terms used in this tutorial

- **Snapshot:** the backup that a run creates. A restore reads from one snapshot.
- **Recovery:** one restore job, with a name and a status.
- **`RecoverApps`:** the recovery action that restores an application, here a database.
- **`kSQL`:** the environment type of a Microsoft SQL Server source.
- **Original source:** the SQL Server instance that the backup came from. `recoverToNewSource` false restores to it.
- **`overwritingPolicy` `Overwrite`:** replace the database if it exists.
- **`captureTailLogs`:** back up the end of the transaction log before the restore. Here it is false.
- **`withNoRecovery`:** leave the restored database in the restoring state so that more logs can be applied. Here it is false, so the database comes online.
- **Object ID:** the number that the service gives each database it finds on a source. A restored database gets a new one.
- **Recovery point:** one backup that a restore can use.

## Step 1: Drop the database

Drop `labdb` so that there is something to restore. The first statement closes other connections, and the second removes the database. The count of databases named `labdb` is then 0.

```powershell
Q "ALTER DATABASE labdb SET SINGLE_USER WITH ROLLBACK IMMEDIATE; DROP DATABASE labdb"
Q "SELECT COUNT(*) FROM sys.databases WHERE name='labdb'"
```

The second statement returns 0.
<!-- ev: drop -->

## Step 2: Restore the database with the CLI

Write the restore request to a file, then start the recovery. The request restores the application of the snapshot to the original source and overwrites.

```bash
cat > rec-sql.json <<'JSONEND'
{"recoverAppParams":[{"snapshotId":"<SNAPSHOT_ID>","targetEnvironment":"kSQL","sqlTargetParams":{"recoverToNewSource":false,"originalSourceConfig":{"overwritingPolicy":"Overwrite","captureTailLogs":false,"withNoRecovery":false}}}],"recoveryAction":"RecoverApps"}
JSONEND
ibmcloud backup-recovery recovery create --name b-sql-restore --snapshot-environment kSQL --xibm-tenant-id $T --mssql-params @rec-sql.json
```

Read the status of the recovery. It shows `Running`, then `Succeeded`.

```bash
ibmcloud backup-recovery recovery list --xibm-tenant-id $T --output json | jq -r '.recoveries[]|select(.name=="b-sql-restore")|.status'
```

The recovery succeeded in 23 seconds.
<!-- ev: cli-restore -->

## Step 3: Check the database

Compare the row count and checksum of the restored database with the file from before the backup. In the CLI run, both lines were identical:

```text
before: 100000,1393371002
after:  100000,1393371002
```

The row count and checksum match.
<!-- ev: check -->

## Step 4: Restore the database in the console

The console route restores the same way. Drop the database again first, as in step 1. Open **Recoveries**, then **Recover**, then **Databases**, then **Microsoft SQL**. Search for `labdb` and tick `MSSQLSERVER/labdb`. The latest backup is chosen. To pick another, click the pencil beside it, choose **List**, pick the time and click **Select Recovery Point**. Click **Next: Recover Options**.

![Recover Microsoft SQL: labdb ticked, with the selected recovery point.](../../ibm-brs/tutorials/images/B5c-1-select-db.png)

![Edit recovery point, List view: two backups, both labelled Incremental, with the earlier one chosen.](../../ibm-brs/tutorials/images/B5c-2-recovery-point.png)

**Targets** starts at **Recover as a new Database**. Choose **Overwrite Original Database**. The console warns that this cannot be undone. Click **Recover**. The recovery succeeded in 23 seconds.

![Targets: Overwrite Original Database chosen, with the warning. WITH RECOVERY is on.](../../ibm-brs/tutorials/images/B5c-3-overwrite.png)

The row count and checksum of the restored database matched `labdb-before.txt`: `100000,843702434` before and after.
<!-- ev: console-restore -->

## Step 5: Put the protection group back on the database

After the restore, the database has a new object ID: 49 became 53 in the CLI run, and 652 became 656 in the console run. The protection group still holds the old ID, so the next run read 0 bytes and listed only the host. The **Protection** list showed 0/0 objects. The **Cloud Archive** tab of the run said `Canceled` and repeated the periodic full backup message from [Back up SQL Server with IBM Cloud Backup and Recovery](back-up-sql-server.md), which is not the cause.

![Protection list: the SQL group at 0/0 objects, Canceled, with 1 Missed.](../../ibm-brs/tutorials/images/B5c-5-zero-objects.png)

![Run Details, Cloud Archive tab: Canceled, 0 bytes, with the periodic full backup message.](../../ibm-brs/tutorials/images/B5c-4-run-canceled.png)

To fix it, open the menu of the group and click **Edit**. The Edit page says what is wrong: objects of the group are missing from the source and will be removed when you save. Click the pencil under **Objects**, tick `labdb` again and click **Save**. The next run read 50.5 MB, a full backup of the new database, and listed `MSSQLSERVER/labdb` again. The CLI route to the same fix is step 3 of the backup page. Whether auto-protect of the whole instance avoids the problem was not tested.

![Edit Protection: the warning that protected objects are missing from the source, with 0 Microsoft SQL Objects.](../../ibm-brs/tutorials/images/B5c-6-edit-missing.png)

![Edit Protection: labdb ticked again, with 1 Microsoft SQL Object.](../../ibm-brs/tutorials/images/B5c-7-reselect-db.png)
<!-- ev: new-id -->

## Next steps

Delete the instance when you no longer need it. [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md) lists what to remove.

## Where these come from

- Recovering Microsoft SQL Server databases: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
