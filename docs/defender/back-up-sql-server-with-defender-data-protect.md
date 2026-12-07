# Back up SQL Server with IBM Storage Defender Data Protect

Register SQL Server 2022 with a Data Protect cluster and run a full backup of the database `labdb` with a policy that has a weekly full backup.

By the end of this tutorial you will have:

- the SQL application registered on the Windows server, with all four registration checks passing;
- a policy `local-sql-weekly-full` with a daily incremental and a weekly full backup;
- a protection group `d4c-sql-labdb` that protects the database `labdb`;
- a finished full backup of `labdb` that reports `Succeeded` with no warning.

This tutorial does not restore anything. [Restore SQL Server with IBM Storage Defender Data Protect](restore-sql-server-with-defender-data-protect.md) does.

![The Windows server with SQL Server 2022 and the database labdb is registered with the Data Protect cluster. The new parts are the policy local-sql-weekly-full and the protection group d4c-sql-labdb.](images/sql-backup.drawio.svg)

[Download the editable diagram](images/sql-backup.drawio.svg). Bold items are created in this tutorial; grey items were built earlier. The key under the diagram numbers the parts. Callout 1 is the SQL registration (step 3), 2 the policy (step 5), 3 the protection group (step 6) and 4 the full backup (step 7).

## Before you begin

- A Data Protect cluster is running, and a Windows server is registered as a source with the Defender agent installed. [Back up Windows files with IBM Storage Defender Data Protect](back-up-windows-files-with-defender-data-protect.md) does both. The server's source ID is `<SOURCE_ID>`.
- The cluster has a storage domain with ID 2 (the default domain of a new cluster).
- You can sign in to the cluster's API. These placeholders are used in every command. Replace each one once.
  - `<CLUSTER>` is the address of the Data Protect cluster.
  - `<WIN_IP>` is the address of the Windows server.
  - `$T` holds an access token. Get it with the command in step 2.
  - `<POLICY_ID>` and `<DB_OBJECT_ID>` are IDs that steps 5 and 4 return.
- You can run PowerShell on the server over SSH, as an administrator.

## Terms used in this tutorial

- **Registration:** the record that tells the cluster a server is a source. A server registered as a plain Windows host (`kWindows`) has no SQL application until you add `kSQL`.
- **Data Protect cluster:** the IBM Storage Defender Data Protect cluster. It holds the backups.
- **Protection policy:** the rules of a backup: the schedule and how long a backup is kept.
- **Protection group:** the set of objects that one policy protects. Here the object is one database.
- **Storage domain:** where the cluster stores backup data. Its ID is 2 here.
- **DataLock:** a lock that stops anyone deleting a backup before its retention ends. The policy in step 5 sets `Compliance` mode for 1 day.
- **VDI:** the SQL Server virtual device interface. Data Protect uses it for a native SQL backup, and it needs a periodic full backup in the policy.
- **`forceRegister`:** a field of the registration call. It tells the cluster to change the existing registration of a source that is already registered.
- **`SYSTEM`:** the Windows account (`NT AUTHORITY\SYSTEM`) that the agent uses to log in to SQL Server. It must be a sysadmin of SQL Server.

## Step 1: Install SQL Server on the server

Skip this step if SQL Server 2022 and the database `labdb` already exist. The installer runs as a scheduled task under `SYSTEM`, because an interactive SSH session cannot run it. Wait until the downloaded ISO file reaches 1,163,053,056 bytes before you start setup; a slow download took about 12 minutes.

```powershell
schtasks /Create /TN sqlinst /TR "powershell -NoProfile -ExecutionPolicy Bypass -File C:\sql\inst4.ps1" /SC ONCE /ST 00:00 /RU SYSTEM /RL HIGHEST /F
schtasks /Run /TN sqlinst
```

`C:\sql\inst4.ps1` is your own setup script. The setup finished with exit code 3010, which means success with a reboot pending, and the service `MSSQLSERVER` was `Running`. Make `NT AUTHORITY\SYSTEM` a sysadmin of the instance; `IS_SRVROLEMEMBER` returned 1 afterwards. Create the database `labdb` with a table `dbo.items` of 100,000 rows. Read its row count and checksum, and keep them for the restore tutorial:

```sql
SELECT COUNT(*), CHECKSUM_AGG(BINARY_CHECKSUM(id,payload)) FROM dbo.items
```

The test run returned 100000 and -729248352.

SQL statements that hold `NT AUTHORITY\SYSTEM` fail with "Incorrect syntax near '\'" when you pass them on the `ssh ... powershell -File q.ps1 -Sql "..."` command line. Put them in a `.ps1` file, copy it to the server and run the file.

## Step 2: Reboot and wait for SQL Server

Setup leaves a reboot pending. Restart the server, then get an access token on your workstation while you wait.

```powershell
shutdown /r /t 5
```

```bash
T=$(curl -sk -X POST https://<CLUSTER>/irisservices/api/v1/public/accessTokens -H 'Content-Type: application/json' \
  -d '{"domain":"LOCAL","username":"admin","password":"<ADMIN_PASSWORD>"}' | jq -r .accessToken)
```

The service `MSSQLSERVER` has start type Automatic but started 2 minutes 23 seconds after the reboot, later than the Cohesity agent service. Wait about 3 minutes before you continue.

## Step 3: Register the SQL application

The server was registered as a plain Windows host, so the cluster shows no SQL source. Registration `PUT` on the v2 call and `PATCH` do not change that reliably. Send a `POST` to the v2 registrations call with `forceRegister` set. It keeps the source ID, so the file group on the server is not affected.

```bash
curl -sk -X POST "https://<CLUSTER>/v2/data-protect/sources/registrations" -H "Authorization: Bearer $T" -H 'Content-Type: application/json' \
  -d '{"environment":"kPhysical","physicalParams":{"endpoint":"<WIN_IP>","hostType":"kWindows","physicalType":"kHost","applications":["kSQL"],"forceRegister":true}}'
```

The call answers HTTP 201 and keeps the source ID. `PUT` on `/v2/data-protect/sources/registrations/<SOURCE_ID>` answered HTTP 200 and listed `kSQL`, but in one test the SQL tree stayed empty after 2 minutes. `PATCH` answered HTTP 400 ("Protection Source patching is not implemented for environment: kPhysical"). The older v1 calls answered 404 or 409.

## Step 4: Check the registration and find the database

Read the registration checks and the SQL tree. The source tree lists the database objects, and the group in step 6 needs the ID of the database.

```bash
curl -sk "https://<CLUSTER>/irisservices/api/v1/public/protectionSources/registrationInfo?ids=<SOURCE_ID>" -H "Authorization: Bearer $T"
curl -sk "https://<CLUSTER>/irisservices/api/v1/public/protectionSources?id=<SQL_ROOT_ID>&environments=kSQL" -H "Authorization: Bearer $T"
```

`<SQL_ROOT_ID>` is the ID of the `MS SQL Servers` root node. In the test it was the parent of the host node. Four checks come back `kPass` about 30 seconds after the registration: `kAreSQLInstancesRunning`, `kCheckServiceLoginsConfig`, `kIsAgentRunning` and `kCheckSQLDiskSpace`. The tree runs from the root through the host and the instance `MSSQLSERVER` to the databases `labdb`, `msdb`, `model` and `master`. Note the `id` of `labdb`: it is `<DB_OBJECT_ID>`.

## Step 5: Create a policy with a periodic full backup

A SQL group needs a policy with a periodic full backup. With the plain daily policy a run ended `SucceededWithWarning`: the database object was `kSuccessful`, the host object carried the message "Protection Policy local-daily does not specify a periodic full backup. VDI backups require a periodic full to be configured in the protection policy."

The field for the full schedule is `regular.full`. A policy sent with the name `regular.fullBackups` was accepted with HTTP 201 and stored with `fullBackups: null`, so the policy had no full backup. A policy under DataLock cannot be deleted (HTTP 403), so a wrong policy stays on the cluster.

```bash
curl -sk -X POST "https://<CLUSTER>/v2/data-protect/policies" -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d '{
  "name":"local-sql-weekly-full",
  "backupPolicy":{"regular":{
    "incremental":{"schedule":{"unit":"Days","daySchedule":{"frequency":1}}},
    "full":{"schedule":{"unit":"Weeks","weekSchedule":{"dayOfWeek":["Sunday"]}}},
    "retention":{"unit":"Days","duration":1,"dataLockConfig":{"mode":"Compliance","unit":"Days","duration":1,"enableWormOnExternalTarget":false}}}}}'
```

The response holds the policy ID. Keep it as `<POLICY_ID>`. Read the stored policy back and check that `full` is not `null`.

## Step 6: Create the protection group

Create a paused group on the database object. A paused group does not run on a schedule, so only the runs you start happen. `numStreams` is the number of parallel streams of the backup.

```bash
curl -sk -X POST "https://<CLUSTER>/v2/data-protect/protection-groups" -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d '{
  "name":"d4c-sql-labdb","policyId":"<POLICY_ID>","storageDomainId":2,"environment":"kSQL","isPaused":true,
  "mssqlParams":{"protectionType":"kNative","nativeProtectionTypeParams":{"objects":[{"id":<DB_OBJECT_ID>}],"numStreams":3,
  "backupSystemDbs":false,"fullBackupsCopyOnly":false,"userDbBackupPreferenceType":"kBackupAllDatabases"}}}'
```

The call returns the group ID. The old v1 run call in step 7 takes the numeric last part of that ID, for example `338` from `...:338`. If you created the group with another policy first, move it to the new one with a `PUT` of the whole group.

## Step 7: Run a full backup

Run the group with a full backup, using the v1 run call with the numeric group ID `<GROUP_NUMBER>`.

```bash
curl -sk -X POST "https://<CLUSTER>/irisservices/api/v1/public/protectionJobs/run/<GROUP_NUMBER>" -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d '{"runType":"kFull"}'
```

The call answers HTTP 204. The run finished `Succeeded` with no message in 11 seconds and read 46,258,176 bytes. It wrote 133,499 bytes, because the first run on the plain policy had already stored the data. Check the run status in the console under **Protection**, or read the group's runs.

## Next steps

Leave the group and the backup in place for the restore. To remove the lab, follow [Clean up a Defender Data Protect lab](clean-up-a-defender-data-protect-lab.md).

- [Restore SQL Server with IBM Storage Defender Data Protect](restore-sql-server-with-defender-data-protect.md) damages `labdb` and restores it from this backup.

## Where these come from

- IBM Storage Defender documentation: [https://www.ibm.com/docs/en/storage-defender](https://www.ibm.com/docs/en/storage-defender)
- Cohesity DataProtect documentation for the Cohesity cluster API (`/v2/data-protect`): [https://docs.cohesity.com](https://docs.cohesity.com)
