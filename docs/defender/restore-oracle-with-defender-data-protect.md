# Restore Oracle with IBM Storage Defender Data Protect

Damage the Oracle database `FREE`, restore it from a Data Protect cluster snapshot over the original, and check that every row is back.

By the end of this tutorial you will have:

- a damaged table `items` with 95,000 rows and a different checksum;
- a finished restore over the original that reports `Succeeded`;
- a check that the table has 100,000 rows and the checksum it had before.

![The Linux server with the Oracle database FREE is restored from the full snapshot held by the Data Protect cluster, over the original database.](images/oracle-restore.drawio.svg)

[Download the editable diagram](images/oracle-restore.drawio.svg). Bold items are used in this tutorial; grey items were built earlier. Callout 2 is the snapshot that the restore uses; the arrow shows the restore over the original. The damage in step 1 happens on the server.

## Before you begin

- [Back up Oracle with IBM Storage Defender Data Protect](back-up-oracle-with-defender-data-protect.md) is done. The group `d4d-ora-free` has a finished full backup, and you saved the row count (100000) and the checksum of the table `items`.
- `<CLUSTER>` is the address of the Data Protect cluster and `$T` an access token.
- `<DB_ID>` is the ID of the database `FREE` in the source tree.

## Terms used in this tutorial

- **Snapshot:** the backup that a run creates. It has an ID.
- **Restore over the original:** the restore writes the database back to its own server. `recoverToNewSource: false` selects it.
- **`overwriteExisting`:** a field that lets the restore replace the existing database.
- **Checksum:** a number computed over the rows. The same data gives the same number.

## Step 1: Damage the data

Overwrite the first 20,000 rows and delete every row with an ID over 95,000. Run the SQL as `labuser` in `FREEPDB1`.

```sql
update items set payload = rpad('Z',200,'Z') where id <= 20000;
delete from items where id > 95000;
commit;
```

A count and checksum query then returned 95000 and 204203077526879, against 100000 and 215403278512423 before.

## Step 2: Find the snapshot ID

Read the snapshot list of the database object. Use this list and not the run record, as in the SQL Server restore.

```bash
curl -sk "https://<CLUSTER>/v2/data-protect/objects/<DB_ID>/snapshots" -H "Authorization: Bearer $T"
```

The list held one snapshot, of type `kFull`. Its ID is `<SNAPSHOT_ID>`.

## Step 3: Restore over the original

Send the recovery request. The body differs from the SQL Server one: `recoverAppParams` is one object, not a list, and `objects` sits in `oracleParams` next to it. Three earlier attempts with other shapes answered HTTP 400 ("cannot unmarshal array into Go struct field RecoverOracleParams.oracleParams.recoverAppParams" and "objects in body is required").

```bash
curl -sk -X POST "https://<CLUSTER>/v2/data-protect/recoveries" -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d '{
  "name":"d5d-restore-free","snapshotEnvironment":"kOracle",
  "oracleParams":{"recoveryAction":"RecoverApps",
    "objects":[{"snapshotId":"<SNAPSHOT_ID>"}],
    "recoverAppParams":{"targetEnvironment":"kOracle","oracleTargetParams":{"recoverToNewSource":false,"originalSourceConfig":{"overwriteExisting":true}}}}}'
```

The status is `Accepted` and then `Succeeded`. The restore took 2 minutes 38 seconds. The database was open and answered queries afterwards; it was not stopped first.

## Step 4: Check the rows

Run the count and checksum query as the `oracle` user and compare it with the values you saved.

```text
before: 100000,215403278512423
now:    100000,215403278512423
```

Every row is back and the checksum matches.

## Next steps

Only a restore over the original was run. A restore to another server, under a new name, or to a point in time with the archive logs is not covered. To remove the lab, see [Clean up a Defender Data Protect lab](clean-up-a-defender-data-protect-lab.md).

## Where these come from

- IBM Storage Defender documentation: [https://www.ibm.com/docs/en/storage-defender](https://www.ibm.com/docs/en/storage-defender)
- Cohesity documentation: [https://docs.cohesity.com](https://docs.cohesity.com)
