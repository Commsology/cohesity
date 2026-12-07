# Restore SQL Server with IBM Storage Defender Data Protect

Damage the SQL Server database `labdb`, restore it from a Data Protect cluster snapshot over the original database, and check that every row is back.

By the end of this tutorial you will have:

- a damaged `labdb` with 95,000 rows and a different checksum;
- a finished restore over the original that reports `Succeeded`;
- a check that `labdb` has 100,000 rows and the checksum it had before the damage.

![The Windows server with the database labdb is restored from the full snapshot held by the Data Protect cluster, over the original database.](images/sql-restore.drawio.svg)

[Download the editable diagram](images/sql-restore.drawio.svg). Bold items are used in this tutorial; grey items were built earlier. Callout 2 is the snapshot that the restore uses; the arrow shows the restore over the original. The damage in step 1 happens on the server.

## Before you begin

- [Back up SQL Server with IBM Storage Defender Data Protect](back-up-sql-server-with-defender-data-protect.md) is done. The group `d4c-sql-labdb` has a finished full backup, and you saved the row count (100000) and checksum (-729248352) of `labdb`.
- `<CLUSTER>` is the address of the Data Protect cluster and `$T` an access token, as in the backup tutorial.
- `<DB_OBJECT_ID>` is the ID of the `labdb` object in the SQL source tree (13 in the test).

## Terms used in this tutorial

- **Snapshot:** the backup that one run creates. Every snapshot has an ID.
- **Object:** one protected item. Here it is the database `labdb`.
- **Restore over the original:** the restore writes the database back to the source server and replaces it. `recoverToNewSource: false` selects it.
- **`overwritingPolicy`:** what the restore does with an existing database. `Overwrite` replaces it.
- **`sqlTargetParams`:** the part of the recovery request that describes the SQL target.
- **Checksum:** a number that `CHECKSUM_AGG(BINARY_CHECKSUM(id,payload))` computes over the rows. The same data gives the same number.

## Step 1: Damage the database

Overwrite 20,000 rows and delete 5,000 so that the restore has something to repair. Run the statements from a `.ps1` file on the server.

```sql
USE labdb; UPDATE TOP (20000) dbo.items SET payload = REPLICATE('Z',200)
USE labdb; DELETE TOP (5000) FROM dbo.items WHERE payload <> REPLICATE('Z',200)
USE labdb; SELECT COUNT(*), CHECKSUM_AGG(BINARY_CHECKSUM(id,payload)) FROM dbo.items
```

The last query returned 95000 and 425478857, against 100000 and -729248352 before.

## Step 2: Find the snapshot ID

Read the snapshot list of the database object. Use this list, not the run record: a snapshot ID taken from the run record failed with HTTP 500 ("No finished or archived backup run exists with specified start time").

```bash
curl -sk "https://<CLUSTER>/v2/data-protect/objects/<DB_OBJECT_ID>/snapshots" -H "Authorization: Bearer $T"
```

The list held two snapshots: the first run of type `kRegular` and the second of type `kFull`. Use the ID of the `kFull` snapshot as `<SNAPSHOT_ID>`.

## Step 3: Restore over the original

Send the recovery request. The environment field is named `sqlTargetParams`; the name `mssqlTargetParams` failed with HTTP 400 ("Parameters 'sqlTargetParams' must be specified for environment type 'kSQL'.").

```bash
curl -sk -X POST "https://<CLUSTER>/v2/data-protect/recoveries" -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d '{
  "name":"d5c-restore-labdb","snapshotEnvironment":"kSQL",
  "mssqlParams":{"recoveryAction":"RecoverApps","recoverAppParams":[{"snapshotId":"<SNAPSHOT_ID>","targetEnvironment":"kSQL",
  "sqlTargetParams":{"recoverToNewSource":false,"originalSourceConfig":{"overwritingPolicy":"Overwrite","keepCdc":false,"withNoRecovery":false,"captureTailLogs":false}}}]}}'
```

The response holds a recovery ID. Read `GET /v2/data-protect/recoveries/<RECOVERY_ID>` until the status is `Succeeded`. The restore took 22 seconds. It replaced the database in place and the instance kept running.

## Step 4: Check the rows

Run the count and checksum query from step 1 again.

```text
before: 100000,-729248352
now:    100000,-729248352
```

Every row is back and the checksum matches.

## Next steps

The restore used the full backup. Point-in-time restore from the log, a restore to a new database name and a restore to another server (`recoverToNewSource: true`) are not covered here. To remove the lab, see [Clean up a Defender Data Protect lab](clean-up-a-defender-data-protect-lab.md).

## Where these come from

- IBM Storage Defender documentation: [https://www.ibm.com/docs/en/storage-defender](https://www.ibm.com/docs/en/storage-defender)
- Cohesity DataProtect documentation: [https://docs.cohesity.com](https://docs.cohesity.com)
