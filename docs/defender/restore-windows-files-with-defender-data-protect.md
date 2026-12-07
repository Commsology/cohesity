# Restore Windows files with IBM Storage Defender Data Protect

Overwrite files on a Windows server, restore the folder from a Data Protect cluster snapshot to its original place, and check that all 503 files are back.

By the end of this tutorial you will have:

- a damaged `C:\data` with 250 files overwritten and 1 deleted;
- a finished restore to the original paths that reports `Succeeded`;
- a check that reports 503 files correct, none wrong and none missing.

![The Windows server folder C:\data is restored from the snapshot of the last backup held by the Data Protect cluster, over the original files.](images/windows-restore.drawio.svg)

[Download the editable diagram](images/windows-restore.drawio.svg). Bold items are used in this tutorial; grey items were built earlier. Callout 2 is the snapshot that the restore uses; the arrow shows the restore over the original. The damage in step 1 happens on the server.

## Before you begin

- [Back up Windows files with IBM Storage Defender Data Protect](back-up-windows-files-with-defender-data-protect.md) is done. The group has a finished backup of `C:\data`, which holds 503 files (92 MB).
- `<CLUSTER>` is the address of the Data Protect cluster and `$T` an access token. `<GROUP_ID>` is the ID of the protection group and `<SOURCE_ID>` the ID of the registered Windows server.
- A verify script on the server (`verify.ps1`) that checks every file against a list of expected checksums and prints counts of `ok`, `bad` and `missing`.

## Terms used in this tutorial

- **Snapshot:** the backup of one run. Its ID is in the run record.
- **Restore to the original place:** `restoreToOriginalPaths: true` writes files back to the paths they were read from.
- **`overwriteExisting`:** lets the restore replace files that exist.
- **Windows path form:** the cluster writes `C:\data` as `/C/data`.

## Step 1: Damage the files

Overwrite the first 250 files in `C:\data\docs` and delete `C:\data\big\b1.bin`. Then run the verify script to confirm the damage.

```powershell
Get-ChildItem C:\data\docs -File | Select-Object -First 250 | ForEach-Object { Set-Content $_.FullName "ENCRYPTED-BY-TEST" }
Remove-Item C:\data\big\b1.bin
```

The verify script reported `ok=252 bad=250 missing=1`.

## Step 2: Restore the folder

Read the snapshot ID from the last run of the group, then restore `/C/data` over the original files.

```bash
curl -sk -H "Authorization: Bearer $T" "https://<CLUSTER>/v2/data-protect/protection-groups/<GROUP_ID>/runs?numRuns=1&includeObjectDetails=true"
```

The snapshot ID is `objects[0].localSnapshotInfo.snapshotInfo.snapshotId`. Use it as `<SNAPSHOT_ID>`.

```bash
curl -sk -X POST "https://<CLUSTER>/v2/data-protect/recoveries" -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d '{
 "name":"d5b-restore-win","snapshotEnvironment":"kPhysical","physicalParams":{"objects":[{"snapshotId":"<SNAPSHOT_ID>"}],"recoveryAction":"RecoverFiles",
 "recoverFileAndFolderParams":{"filesAndFolders":[{"absolutePath":"/C/data","isDirectory":true}],"targetEnvironment":"kPhysical",
 "physicalTargetParams":{"recoverTarget":{"id":<SOURCE_ID>},"restoreToOriginalPaths":true,"overwriteExisting":true,"alternateRestoreDirectory":"","preserveAttributes":true,"continueOnError":true}}}}'
```

The recovery was `Accepted` and then `Succeeded` 8 seconds later.

## Step 3: Check the files

Run the verify script again.

```powershell
verify.ps1
```

```text
ok=503 bad=0 missing=0
```

All 503 files are back.

## Next steps

Not covered: a restore to another server or path, a restore of one file, and a reboot of the server during the restore. Remove the lab with [Clean up a Defender Data Protect lab](clean-up-a-defender-data-protect-lab.md).

## Where these come from

- IBM Storage Defender documentation: [https://www.ibm.com/docs/en/storage-defender](https://www.ibm.com/docs/en/storage-defender)
- Cohesity documentation: [https://docs.cohesity.com](https://docs.cohesity.com)
