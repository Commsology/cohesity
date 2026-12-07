# Restore files to another server with Backup and Recovery

Restore a folder from one Linux server's IBM Cloud Backup and Recovery backup onto a second registered server, into a new directory, and check every file.

![A folder backed up from one Linux server is restored through the instance onto a second registered server, into a new directory, then checked.](images/restore-files-to-a-different-server.drawio.svg)

[Download the editable diagram](images/restore-files-to-a-different-server.drawio.svg). Bold labels are where the files are restored. Callout 1 is second Linux server registered source.

By the end of this tutorial you will have:

- a folder from the first server's backup restored onto a second server under `/restore`, in the CLI or in the console;
- a restore that finished with the status `Succeeded`;
- every restored file checked against a checksum list, with all files matching.

This tutorial restores to a different registered Linux server. [Restore Linux files with IBM Cloud Backup and Recovery](restore-files-to-a-linux-server.md) restores to the original server and path.

## Before you begin

- A finished full backup of the first server exists. [Back up Linux files with IBM Cloud Backup and Recovery](back-up-files-on-a-linux-server.md) makes one. You also need its protection group ID and the CLI variable `T`, which [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) sets.
- A second Linux server is registered as a source and reaches the service through a Connector Agent. [Install a Connector Agent on a Linux server](install-a-connector-agent-on-a-linux-server.md) does that.
- A checksum list of the folder exists on the first server. Step 1 makes it.

The steps use these placeholders. Replace each one once and keep the value.

- `<SNAPSHOT_ID>` is the ID of the snapshot to restore from.
- `<ALT_SOURCE_ID>` is the source ID of the second server. The service gave it when you registered the server.
- `<ALT_IP>` is the address of the second server.
- `<SSH_USER>` is a user on the server that can run `sudo`.

## Terms used in this tutorial

- **Snapshot:** the backup that a protection run created. A restore reads from a snapshot.
- **Source:** a server registered with the instance. Each source has a source ID.
- **Recovery:** the job that restores data from a snapshot.
- **`kPhysical`:** the environment type of a Linux server that runs a backup agent.
- **`RecoverFiles`:** the recovery action that restores files and folders.
- **`alternateRestoreDirectory`:** the directory on the target server that receives the restored folder. It applies when `restoreToOriginalPaths` is `false`.
- **Checksum list:** a file with one SHA-256 checksum per file. The command `sha256sum -c` recomputes each checksum and prints `OK` for each file that matches.

## Step 1: Make a checksum list on the first server

The list lets you prove, after the restore, that each restored file equals the backed-up file. Make it from the folder that you restore.

```bash
ssh <SSH_USER>@<SERVER_IP> 'cd /data && sudo find docs -type f -exec sha256sum {} + > docs-manifest.txt'
```

The command writes `docs-manifest.txt` on the first server. Copy it to the machine where you run the checks. `<SERVER_IP>` is the address of the first server.

## Step 2: Restore to the second server

Restore `/data/docs` onto the second server. The CLI route sends the target as the source ID of the second server and sets `restoreToOriginalPaths` to `false`. The restore then writes under `alternateRestoreDirectory`. `overwriteExisting`, `preserveAttributes` and `continueOnError` control whether the restore replaces existing files, keeps file attributes and carries on after a file error.

Write the request body. Use the field name `alternateRestoreDirectory`. A body that spelled it `alternateRestoreBaseDirectory` was refused with the message "Field alternate_restore_base_directory is not specified". That message names the field in another spelling and does not say that the name is wrong.

```bash
cat > rec-alt.json <<EOF
{"objects":[{"snapshotId":"<SNAPSHOT_ID>"}],"recoveryAction":"RecoverFiles",
 "recoverFileAndFolderParams":{"filesAndFolders":[{"absolutePath":"/data/docs","isDirectory":true}],"targetEnvironment":"kPhysical",
  "physicalTargetParams":{"recoverTarget":{"id":<ALT_SOURCE_ID>},"restoreToOriginalPaths":false,"alternateRestoreDirectory":"/restore","overwriteExisting":true,"preserveAttributes":true,"continueOnError":true}}}
EOF
ibmcloud backup-recovery recovery create --name restore-to-other-server --snapshot-environment kPhysical --xibm-tenant-id $T --physical-params @rec-alt.json
```

The recovery shows `Running`, then `Succeeded`. It took 27 seconds in the test.
<!-- ev: cli-restore -->

In the console route:

1. Register the second server if it is not a source yet. In **Sources**, click **Register Source**, choose **Physical** and click **Start Registration**. Keep **Direct**, pick the Connector Agent, click **Continue**, type the server's address and click **Complete**. The console shows "Updated Physical server successfully".
2. Click **Recover** and choose **Files or Folders**. Search for the protection group name and click the first server.
3. The snapshot list opens on the latest backup. Open `data`, tick `docs` and click **Next**.

   ![The file browser for the source server: /data open, docs ticked, 1 Selected.](../../ibm-brs/tutorials/images/B7a-1-select-docs.png)

4. Under **Recover To**, choose **New Server**. Set **Source** to **Physical Servers** and **Target** to the second server. **Path** starts as `/tmp/Recover_<date>_<time>`. Change it to `/restore`. Keep the **Recovery Options** and click **Recover**. The defaults are **Overwrite Existing File/Folder** No and the other three Yes.

   ![Recover To New Server: Physical Servers, the target server and the path /restore.](../../ibm-brs/tutorials/images/B7a-2-new-server.png)

5. Watch the task in **Recoveries**. It showed `Succeeded` after 23 seconds.

   ![Recoveries: the recovery task, Succeeded, 23s.](../../ibm-brs/tutorials/images/B7a-3-succeeded.png)

## Step 3: Check the files on the second server

Count the restored files, then check each one against the list. The command `sed` rewrites the paths in the list from `/data/docs/` to `/restore/docs/`, because the restore puts the folder `docs` directly under the path you set. It does not recreate `/data`.

```bash
ssh <SSH_USER>@<ALT_IP> 'sudo find /restore -type f | wc -l'
sed 's#  /data/docs/#  /restore/docs/#' docs-manifest.txt | ssh <SSH_USER>@<ALT_IP> 'sudo sha256sum -c - | grep -c ": OK"'
```

Both numbers equal the number of lines in the list. The CLI restore returned 500 and 500. The console restore returned 505 and 505, because the folder held five more files when it was backed up. The restored files are owned by `root` with mode 644, the same as on the first server.
<!-- ev: check -->

In the console route the list has paths relative to `docs`, so check from inside `/restore`:

```bash
ssh <SSH_USER>@<ALT_IP> 'cd /restore && sudo sha256sum -c - | grep -c ": OK$"' < docs-manifest.txt
```

## Next steps

Delete the restored folder and the instance when you no longer need them.

- [Back up a server after a reboot](back-up-a-server-after-a-reboot.md) shows which agents return by themselves when a protected server restarts.

This tutorial does not cover a restore to a server with no Connector Agent running, a restore from Linux to Windows, or a restore to a different agent version.

## Where these come from

- Recovering and restoring a backup in IBM Cloud Backup and Recovery: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-recovering-restoring-backup](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-recovering-restoring-backup)
