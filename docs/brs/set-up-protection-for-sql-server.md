# Set up IBM Cloud Backup and Recovery for SQL Server

Register SQL Server on a Windows server as an application source in IBM Cloud Backup and Recovery, and create a paused native protection group for one database.

![SQL Server on a Windows server is registered as an application source, the database is found, and a paused native protection group is created for it.](images/set-up-protection-for-sql-server.drawio.svg)

[Download the editable diagram](images/set-up-protection-for-sql-server.drawio.svg). Bold labels are what this page creates or finds. Callout 1 is application source: SQL Server on the host. Callout 2 is database labdb. Callout 3 is native protection group (paused).

By the end of this tutorial you will have:

- SQL Server registered as an application on the Windows source, with its registration checks passing;
- the ID of the database you want to protect;
- a native protection group for that database that is paused, so that only the runs you start happen.

This tutorial does not run a backup. [Back up SQL Server with IBM Cloud Backup and Recovery](back-up-sql-server.md) does.

## Before you begin

- The Windows server is registered as a physical source. [Set up IBM Cloud Backup and Recovery for Windows files](set-up-protection-for-windows-files.md) does this. You need its source ID and its connection ID.
- SQL Server runs on the server and holds the database to protect. The results here come from SQL Server 2022 and a database named `labdb`.
- A daily policy that keeps backups 7 days exists. [Set up IBM Cloud Backup and Recovery for Linux files](set-up-protection-for-linux-files.md) creates one.
- The CLI is set up with the variable `T` that holds the tenant ID with its trailing slash. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) does this.

The steps use these placeholders. Replace each one once and keep the value.

- `<SOURCE_ID>` is the ID of the Windows source.
- `<CONNECTION_ID>` is the ID of the connection of the Connector Agent.
- `<WIN_IP>` is the address of the Windows server.
- `<GUID>` is the GUID of the instance, and `<REGION>` is its region.
- `<POLICY_ID>` is the ID of the policy, and `<GROUP_NAME>` is the name you give the group.
- `<DB_ID>` is the ID of the database. Step 2 finds it.
- `TOK` is a shell variable that holds an IAM access token. [Install a Connector Agent on a Linux server](install-a-connector-agent-on-a-linux-server.md) shows how to get one. The token is a secret, so keep it out of files you share.

## Terms used in this tutorial

- **Application source:** a registration of an application, here SQL Server, on a host that is already a source.
- **Native backup (`kNative`):** a backup in which SQL Server backs itself up through the backup agent. The console calls this VDI-based. VDI is the SQL Server Virtual Device Interface.
- **Protection group:** the set of objects that one policy protects. Here it is one database.
- **`forceRegister`:** a registration option that registers again over an existing source. The source keeps its ID.
- **`kSQL`:** the value the CLI takes for the SQL Server environment.

## Step 1: Register SQL Server on the host

Register SQL Server as an application on the source. The checks in the registration confirm that the service can reach SQL Server.

In the CLI route, run the registration command again with `applications` set to `kSQL` and `forceRegister` set to `true`. The source keeps the same ID.

```bash
ibmcloud backup-recovery protection-source register --environment kPhysical --xibm-tenant-id $T --data-source-connection-id <CONNECTION_ID> \
  --physical-params '{"endpoint":"<WIN_IP>","hostType":"kWindows","physicalType":"kHost","applications":["kSQL"],"forceRegister":true}'
```

The `registration-update` command answers with `"applications":["kSQL"]`, but it registered nothing: `registeredAppsInfo` stayed null and no SQL source appeared, also after a reboot of the server. Use `register` with `forceRegister`.

Check the registration. The four checks `kAreSQLInstancesRunning`, `kCheckServiceLoginsConfig`, `kIsAgentRunning` and `kCheckSQLDiskSpace` each return `kPass`.

```bash
curl -s "https://<GUID>.<REGION>.backup-recovery.cloud.ibm.com/irisservices/api/v1/public/protectionSources/registrationInfo?ids=<SOURCE_ID>" \
  -H "Authorization: Bearer $TOK" -H "X-IBM-Tenant-ID: $T" | jq '.rootNodes[].registrationInfo.registeredAppsInfo'
```
<!-- ev: register -->

In the console route:

1. Open **Sources > Register Source**, choose **Microsoft SQL** and click **Start Registration**.

   ![Select Source with Microsoft SQL chosen, and what it needs: a connection, the backup agent and an address.](../../ibm-brs/tutorials/images/B3c-1-select-sql.png)

2. Pick **Direct** and the Windows agent, click **Continue**, type the server's address and click **Complete**.

   ![Register Microsoft SQL Server, step 2: Hostname or IP Address.](../../ibm-brs/tutorials/images/B3c-2-sql-host.png)

A separate **Microsoft SQL** section appears in **Sources**. After a reload about 30 seconds later it showed 181.6 MiB. The console registers SQL in its own step, so the `registration-update` problem does not arise.

![Sources: Physical (2), both protected, and Microsoft SQL (1) at 181.6 MiB.](../../ibm-brs/tutorials/images/B3c-3-sql-registered.png)
<!-- ev: register-console -->

## Step 2: Find the database

Read the ID of the database from the source tree. A protection group points at this ID.

The CLI command `protection-source list --environments kSQL --all-under-hierarchy` fails on a Windows host: "error unmarshalling property 'vsswriters' ... json: cannot unmarshal string into Go value of type bool". The REST API works:

```bash
curl -s "https://<GUID>.<REGION>.backup-recovery.cloud.ibm.com/irisservices/api/v1/public/protectionSources?environments=kSQL&allUnderHierarchy=true" \
  -H "Authorization: Bearer $TOK" -H "X-IBM-Tenant-ID: $T" \
  | jq -c '[.. | objects | select(has("protectionSource")) | .protectionSource | select(.environment=="kSQL") | {id,name,t:.sqlProtectionSource.type}]'
```

The output lists the SQL Server root (`MS SQL Servers`), the instance `MSSQLSERVER`, the system databases `master`, `model` and `msdb`, and your database. Take the `id` of your database as `<DB_ID>`. In the console route, step 3 shows the same tree.
<!-- ev: find-db -->

## Step 3: Create a paused protection group for the database

Create a native group for the database and pause it.

In the CLI route:

```bash
ibmcloud backup-recovery protection-group create --xibm-tenant-id $T --environment kSQL --name <GROUP_NAME> --policy-id <POLICY_ID> --is-paused \
  --mssql-params '{"protectionType":"kNative","nativeProtectionTypeParams":{"objects":[{"id":<DB_ID>}],"numStreams":3,"backupSystemDbs":false,"fullBackupsCopyOnly":false,"userDbBackupPreferenceType":"kBackupAllDatabases"}}'
```

`<GROUP_NAME>` is the name you give the group. `numStreams` is the number of parallel backup streams. `backupSystemDbs` set to `false` leaves out the system databases. `fullBackupsCopyOnly` set to `false` lets the full backups take part in the SQL Server backup chain.

**A group points at the ID of the database.** If the database is dropped and restored, its ID changes and the group stops protecting it. [Restore SQL Server with IBM Cloud Backup and Recovery](restore-sql-server.md) shows the effect.
<!-- ev: group -->

In the console route:

1. Open **Protection > Protect > Databases > Microsoft SQL Server**. **Backup Type** offers one choice, **VDI-based**. The console stores it as `kNative`, the type the CLI group uses.

   ![New Protection for SQL: Backup Type VDI-based, with IBM's note on retention for VDI backups.](../../ibm-brs/tutorials/images/B3c-4-backup-type.png)

2. Under **Add Objects**, pick **MS SQL Servers**, open the server and `MSSQLSERVER`, and tick your database, not **System Databases**.

   ![Add Objects: MS SQL Servers, MSSQLSERVER opened, labdb ticked.](../../ibm-brs/tutorials/images/B3c-5-select-db.png)

3. Name the group and pick the policy. In **More Options**, switch on **Pause Future Runs**. Click **Protect**. The form also shows **Number of Streams** at 3 and **Make Full Backups Copy-only** Off. **Run Incremental On Log Chain Break** and **Auto-protect New DB's During Log** are off by default.

   ![Protection: the SQL group of type Microsoft SQL, Paused.](../../ibm-brs/tutorials/images/B3c-6-groups.png)
<!-- ev: group-console -->

## Add a periodic full backup to the policy

A policy with no periodic full backup makes every SQL run end with a warning. Open **Policies**, click the policy, then the menu and **Edit**, and use **Periodic Full Backup** as [Back up SQL Server with IBM Cloud Backup and Recovery](back-up-sql-server.md) describes. Do this before the first run.

## Next steps

To remove the group, policy and source, follow [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md).

- [Back up SQL Server with IBM Cloud Backup and Recovery](back-up-sql-server.md) runs the first backup.

## Where these come from

- Getting started with IBM Cloud Backup and Recovery: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
