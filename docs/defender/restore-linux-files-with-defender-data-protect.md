# Restore Linux files with IBM Storage Defender Data Protect

Damage the files in `/data` on a Linux server, restore the folder from the Data Protect cluster's own snapshot, and compare the result with a manifest.

By the end of this tutorial you will have:

- a damaged `/data` in which a sample of 2,018 files shows 1,872 changed;
- a finished restore of `/data` to the original paths from the local snapshot, with no vault;
- a comparison with the manifest: 181,552 files checked, 181,540 matching and 12 different.

![The Linux server folder /data is restored from the local snapshot of the last backup held by the Data Protect cluster, over the original files.](images/linux-restore.drawio.svg)

[Download the editable diagram](images/linux-restore.drawio.svg). Bold items are used in this tutorial; grey items were built earlier. Callout 2 is the snapshot that the restore uses; the arrow shows the restore over the original. The damage in step 2 happens on the server.

## Before you begin

- [Back up Linux files with IBM Storage Defender Data Protect](back-up-linux-files-with-defender-data-protect.md) is done. The group has a finished backup of `/data` (about 19 GiB in 181,552 files), and you made the manifest of SHA-256 sums before the backup.
- `<CLUSTER>` is the address of the Data Protect cluster and `$T` an access token. `<GROUP_ID>` is the group ID and `<SOURCE_ID>` the ID of the registered Linux server.

## Terms used in this tutorial

- **Local snapshot:** the backup that a run keeps on the cluster that made it. A restore from it needs no vault.
- **Manifest:** a list of the SHA-256 checksum of every file, made before the backup.
- **Original server:** the registered server the files came from. `restoreToOriginalPaths: true` writes them back to the same paths.
- **Ransomware simulation:** a script that overwrites files with other data, as ransomware does. Empty files stay empty, so they still match.

## Step 1: Find the snapshot ID

Read the snapshot ID from the last run of the group.

```bash
curl -sk -H "Authorization: Bearer $T" "https://<CLUSTER>/v2/data-protect/protection-groups/<GROUP_ID>/runs?numRuns=1&includeObjectDetails=true"
```

The ID is `objects[0].localSnapshotInfo.snapshotInfo.snapshotId`. Use it as `<SNAPSHOT_ID>`.

## Step 2: Damage the files

Run a script on the server that overwrites the files in `/data`. In the test, a sample of 2,018 files showed 146 matching (empty files) and 1,872 different.

## Step 3: Restore from the local snapshot

Restore the folder `/data` to the original paths. The cluster made this backup, so the restore to the original server works from its local snapshot.

```bash
curl -sk -X POST https://<CLUSTER>/v2/data-protect/recoveries -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d '{"name":"restore-local-data","snapshotEnvironment":"kPhysical","physicalParams":{"objects":[{"snapshotId":"<SNAPSHOT_ID>"}],"recoveryAction":"RecoverFiles","recoverFileAndFolderParams":{"filesAndFolders":[{"absolutePath":"/data","isDirectory":true}],"targetEnvironment":"kPhysical","physicalTargetParams":{"restoreToOriginalPaths":true,"overwriteExisting":true,"preserveAttributes":true,"continueOnError":true,"saveSuccessFiles":true,"recoverTarget":{"id":<SOURCE_ID>}}}}}'
```

The recovery ended `Succeeded` after about 28 minutes for 19 GiB.

## Step 4: Compare with the manifest

Check every file against the manifest you made before the backup. For example, run `sha256sum -c` over the manifest from `/data`.

The comparison checked 181,552 files. 181,540 matched and 12 differed. The 12 are empty files in `typical/osfiles`, of the `__pycache__` kind.

## Next steps

Remove the lab with [Clean up a Defender Data Protect lab](clean-up-a-defender-data-protect-lab.md).

## Where these come from

- IBM Storage Defender documentation: [https://www.ibm.com/docs/en/storage-defender](https://www.ibm.com/docs/en/storage-defender)
- Cohesity documentation: [https://docs.cohesity.com](https://docs.cohesity.com)
