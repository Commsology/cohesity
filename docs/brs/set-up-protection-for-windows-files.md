# Set up IBM Cloud Backup and Recovery for Windows files

Register a Windows server as a source in IBM Cloud Backup and Recovery through its Connector Agent, then create a paused file-based group for `C:\data`.

![A Windows server is registered as a source through its Connector Agent. A 7-day policy and a paused protection group for C:\data are created.](images/set-up-protection-for-windows-files.drawio.svg)

[Download the editable diagram](images/set-up-protection-for-windows-files.drawio.svg). Bold labels are what this page creates in the instance. Callout 1 is registered source via Connector Agent. Callout 2 is protection group for C:\data (paused). Callout 3 is policy: keep 7 days.

By the end of this tutorial you will have:

- the Windows server registered as a source, with the source ID;
- a protection policy that backs up daily and keeps each backup 7 days, with no data lock;
- a file-based protection group for `C:\data` that is paused, so that only the runs you start happen.

This tutorial does not run a backup. [Back up Windows files with IBM Cloud Backup and Recovery](back-up-files-on-a-windows-server.md) does.

## Before you begin

- You have an instance, and the CLI is set up with the variable `T` that holds the tenant ID with its trailing slash. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) does both.
- A Connector Agent runs on the Windows server and you have its connection ID. [Install a Connector Agent on a Windows server](install-a-connector-agent-on-a-windows-server.md) does this.
- A policy that keeps backups 7 days exists, or you create it in step 2. [Set up IBM Cloud Backup and Recovery for Linux files](set-up-protection-for-linux-files.md) explains the policy fields.

The steps use these placeholders. Replace each one once and keep the value.

- `<CONNECTION_ID>` is the ID of the connection of the Connector Agent. `ibmcloud backup-recovery connector-agent list` shows it.
- `<WIN_IP>` is the address of the Windows server.
- `<SOURCE_ID>` is the ID of the registered source. Step 1 returns it.
- `<POLICY_NAME>` and `<GROUP_NAME>` are the names you give the policy and the group.
- `<POLICY_ID>` is the ID of the policy. Step 2 returns it.

## Terms used in this tutorial

- **Source:** a server that you register with the instance. The service reads its data through the backup agent on the server.
- **Connector Agent:** a small service on the host itself. It carries the data of that host to the service.
- **Protection policy:** the rules of a backup: the schedule and how long a backup is kept.
- **Protection group:** the set of objects and paths that one policy protects.
- **File-based group:** a group that backs up the files in the paths you name.
- **`kWindows`, `kHost`, `kFile`, `kVolume`:** the values the CLI takes for the host type, the physical type, the file-based protection type, and the volume protection type.
- **Skip Nested Mount Points:** the console setting that leaves out volumes mounted inside the protected path. The CLI field is `skipNestedVolumes`.

## Step 1: Register the server as a source

Register the server so that the service can read its files. Use `kWindows` as the host type.

In the CLI route:

```bash
ibmcloud backup-recovery protection-source register --environment kPhysical --xibm-tenant-id $T \
  --data-source-connection-id <CONNECTION_ID> --physical-params '{"endpoint":"<WIN_IP>","hostType":"kWindows","physicalType":"kHost"}'
```

The command returns the source ID. The registration worked at the first try.
<!-- ev: register -->

In the console route:

1. Open **Sources > Register Source > Physical > Start Registration**. Leave **Connection Type** at **Direct**, pick the agent in **Connector Agent** and click **Continue**.

   ![Register Physical Server: Direct, with the Connector Agent of the Windows server picked.](../../ibm-brs/tutorials/images/B3b-1-direct-agent.png)

2. Type the server's address and click **Complete**. The console shows "Registering". After a reload about 20 seconds later, the source shows 99.3 GiB.

   ![Sources: two physical sources, Linux and Windows.](../../ibm-brs/tutorials/images/B3b-2-sources.png)
<!-- ev: register-console -->

## Step 2: Create a policy that keeps backups 7 days

Create a policy with a daily incremental schedule and 7 days of retention, with no data lock. Skip this step if you made the policy for the Linux server and want to reuse it.

```bash
ibmcloud backup-recovery protection-policy create --xibm-tenant-id $T --name <POLICY_NAME> --description "daily, kept 7 days" \
  --backup-policy '{"regular":{"incremental":{"schedule":{"unit":"Days","daySchedule":{"frequency":1}}},"primaryBackupTarget":{"useDefaultBackupTarget":true},"retention":{"unit":"Days","duration":7}}}'
```

`<POLICY_NAME>` is the name you give the policy. The command returns the policy, including `<POLICY_ID>`.
<!-- ev: policy -->

## Step 3: Create a paused protection group for C:\data

Create a file-based group on `C:\data` and pause it, so that only the runs you start happen.

In the CLI route, write the path as `C:\\data` inside the JSON:

```bash
ibmcloud backup-recovery protection-group create --xibm-tenant-id $T --environment kPhysical --name <GROUP_NAME> \
  --policy-id <POLICY_ID> --is-paused \
  --physical-params '{"protectionType":"kFile","fileProtectionTypeParams":{"objects":[{"id":<SOURCE_ID>,"filePaths":[{"includedPath":"C:\\data","skipNestedVolumes":false}]}],"performSourceSideDeduplication":false}}'
```

`<GROUP_NAME>` is the name you give the group. The group answers `protectionType: kFile`. The recovery record of a snapshot of this group shows `protectionType: kVolume` on the object. That field belongs to the recovery record, not to the group.
<!-- ev: group -->

In the console route:

1. Make the group as in [Set up IBM Cloud Backup and Recovery for Linux files](set-up-protection-for-linux-files.md), step 3: **Protect > Physical Server > File-based**, tick the server, name the group and pick the policy.

2. Click the pencil on the server's row. On Windows, the server's options open at **All volumes**, not at a folder.

   ![Options for the Windows server as they open: All volumes chosen.](../../ibm-brs/tutorials/images/B3b-3-windows-all-volumes.png)

3. Choose **Specify directories**. **Include Path** shows `C:\`. Type `C:\data`. **Skip Nested Mount Points** is ticked.

   ![Specify directories with Include Path C:\data and Skip Nested Mount Points ticked.](../../ibm-brs/tutorials/images/B3b-4-include-path.png)

4. Switch on **Pause Future Runs** and click **Protect**. Windows has one more row under **Additional Settings**: **Crash Consistent Backups**, set to Disabled.

The console stores the path as `/C/data`, and the CLI shows `"includedPath":"/C/data"` with `skipNestedVolumes` true. A restore needs that form of the path. The page `/protection/protect/physical-files/create` of the console opens the full form at once, with **New Group** and **Existing Group**.
<!-- ev: group-console -->

## Next steps

To remove the group, policy and source, follow [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md).

- [Back up Windows files with IBM Cloud Backup and Recovery](back-up-files-on-a-windows-server.md) runs the first backup of this group.
- [Set up IBM Cloud Backup and Recovery for SQL Server](set-up-protection-for-sql-server.md) registers SQL Server on this server.

## Where these come from

- Getting started with IBM Cloud Backup and Recovery: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
- Managing policies: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-manage-policies](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-manage-policies)
