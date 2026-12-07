# Back up Oracle with IBM Storage Defender Data Protect

Install Oracle Database 23ai Free on a Linux server, register it with a Data Protect cluster, and run a full backup of the database `FREE` through Oracle RMAN.

By the end of this tutorial you will have:

- an Oracle Database 23ai Free instance in archive log mode with 100,000 test rows;
- the Cohesity agent installed and the server registered with the Oracle application;
- a protection group `d4d-ora-free` that names the database and its UUID;
- a finished full backup that reports `Succeeded` for the host and for the database.

This tutorial does not restore anything. [Restore Oracle with IBM Storage Defender Data Protect](restore-oracle-with-defender-data-protect.md) does.

![The Linux server with Oracle Database 23ai Free and the database FREE is registered with the Data Protect cluster. The new parts are rpcbind on the server and the protection group d4d-ora-free.](images/oracle-backup.drawio.svg)

[Download the editable diagram](images/oracle-backup.drawio.svg). Bold items are created in this tutorial; grey items were built earlier. Callout 1 is the registration (step 4), 2 is rpcbind (step 6), 3 is the protection group (step 5) and 4 is the full backup (step 7).

## Before you begin

- A Data Protect cluster is running and has a policy with a periodic full backup. [Back up SQL Server with IBM Storage Defender Data Protect](back-up-sql-server-with-defender-data-protect.md) creates `local-sql-weekly-full` in its step 5. The cluster has a storage domain with ID 2.
- A Red Hat Enterprise Linux 9.6 server (a minimal image, 2 vCPU and 8 GB of memory) that the cluster can reach. The login user is `vpcuser`.
- These placeholders are used in the steps. Replace each one once.
  - `<CLUSTER>` is the address of the cluster and `$T` an access token ([Back up SQL Server](back-up-sql-server-with-defender-data-protect.md), step 2).
  - `<ORA_IP>` is the address of the Oracle server.
  - `<POLICY_ID>` is the ID of the policy.
  - `<SOURCE_ID>` is the source ID that the registration in step 4 returns, and `<GROUP_NUMBER>` the numeric last part of the group ID from step 5.
  - `<DB_UUID>` and `<DB_ID>` come from the source tree in step 4.
  - `<ORACLE_PASSWORD>` is the password you give the database administrator accounts. Keep it in an environment variable, not in a file.

## Terms used in this tutorial

- **RMAN:** Oracle Recovery Manager, the Oracle tool that makes the backup. Data Protect starts it through the agent.
- **Archive log mode:** the database mode that keeps the redo logs after use. A native backup needs it.
- **FREE and FREEPDB1:** `FREE` is the container database. `FREEPDB1` is the pluggable database inside it that holds the test user and rows.
- **Database UUID:** the unique ID of the Oracle database. A protection group needs it as well as the database ID.
- **Cohesity agent:** software installed on the server. It runs RMAN and moves the data. The cluster serves the Linux agent for download.
- **View:** a storage share that the cluster exports over NFS. During an Oracle backup the server mounts a view and RMAN writes into it.
- **`rpcbind`:** the Linux service that NFS version 3 needs to find the other NFS services. The minimal Red Hat image masks it.
- **Policy with a periodic full:** a policy with a full backup on a schedule, as step 5 of the SQL Server tutorial makes.

## Step 1: Install Oracle Database 23ai Free

Install the packages the Cohesity agent and Oracle need, then run the Oracle Free installation. The installation imported the Oracle key, installed the preinstall package and the 1.39 GB database package, and configured the database. It took about 3 minutes for the packages and 5 minutes for the database after SSH became available.

```bash
sudo dnf -y install nfs-utils lvm2 lsof wget
```

The command ends with `Complete!`. After the configuration, `/etc/oratab` holds the line `FREE:/opt/oracle/product/23ai/dbhomeFree:N`.

## Step 2: Switch on archive log mode and create test data

Set `ORACLE_HOME` first, on its own line, then add its `bin` folder to `PATH` on the next line. Combined in one `export` line, `sqlplus` was not found. Run the SQL as the `oracle` user from a script file. The script shuts the database down, mounts it, runs `alter database archivelog`, opens it, creates a user `labuser` in `FREEPDB1` and inserts 100,000 rows into a table `items`.

```sql
select log_mode from v$database;
```

The `log_mode` is `ARCHIVELOG`. The table held 100000 rows and a checksum of 215403278512423. Compute a checksum over the rows with a query of your own, and keep the row count and the checksum for the restore tutorial.

## Step 3: Install the agent on the server

Download the RPM agent from the cluster, copy it to the server and install it. Check the size before you install.

```bash
curl -sk -H "Authorization: Bearer $T" -o agent.rpm "https://<CLUSTER>/irisservices/api/v1/public/physicalAgents/download?hostType=kLinux&pkgType=kRPM"
sudo rpm -ivh --nosignature /tmp/agent.rpm
```

The download answered HTTP 200 and was 92,672,654 bytes. After the install the service `cohesity-agent` is active and port 50051 listens.

## Step 4: Register the server with the Oracle application

Register the server as a physical Linux host with the `kOracle` application. The database does not appear in the source tree until you refresh the source.

```bash
curl -sk -X POST "https://<CLUSTER>/v2/data-protect/sources/registrations" -H "Authorization: Bearer $T" -H 'Content-Type: application/json' \
  -d '{"environment":"kPhysical","physicalParams":{"endpoint":"<ORA_IP>","hostType":"kLinux","physicalType":"kHost","applications":["kOracle"]}}'
curl -sk -X POST "https://<CLUSTER>/irisservices/api/v1/public/protectionSources/refresh/<SOURCE_ID>" -H "Authorization: Bearer $T"
```

The registration answers HTTP 201 and its check shows `kOracle` with `authenticationStatus` `kFinished`. The refresh answers HTTP 204. Wait about 20 seconds. The source tree then lists `Oracle Servers`, the host and the database `FREE` of type `kDatabase`. `<SOURCE_ID>` is the ID the registration returns. `<DB_ID>` is the ID of `FREE`. `<DB_UUID>` is the field `oracleProtectionSource.uuid` of that node.

## Step 5: Create the protection group

Create a paused group. The group needs the database UUID: a group without it failed with HTTP 403 ("Job request does not contain the Database UUID."). `numChannels` is the number of RMAN channels, which are parallel streams.

```bash
curl -sk -X POST "https://<CLUSTER>/v2/data-protect/protection-groups" -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d '{
  "name":"d4d-ora-free","policyId":"<POLICY_ID>","storageDomainId":2,"environment":"kOracle","isPaused":true,
  "oracleParams":{"persistMountpoints":false,"objects":[{"sourceId":<SOURCE_ID>,"dbParams":[{"databaseId":<DB_ID>,"dbChannels":[
    {"databaseUniqueName":"FREE","databaseUuid":"<DB_UUID>","hostInfo":{"id":"<SOURCE_ID>"},"maxNumHost":1,"numChannels":2}]}]}]}}'
```

The call answers with the group ID. Keep its numeric last part as `<GROUP_NUMBER>`.

## Step 6: Unmask rpcbind

The server must mount the cluster's view over NFS. On the minimal Red Hat image `rpcbind` is masked, and a run started now waits without end in the state `kWaitingForNextAttempt` with the message "[1-11-5] View not mounted on any host." Unmask and start the services first.

```bash
sudo systemctl unmask rpcbind.socket rpcbind
sudo systemctl enable --now rpcbind.socket rpcbind
sudo systemctl start rpc-statd
```

The cause showed only on a manual mount. `mount -t nfs -o vers=3 <CLUSTER>:/ /mnt/t` printed "Failed to start rpc-statd.service: Unit rpcbind.socket is masked." The agent log `/var/log/cohesity/linux_agent_exec.INFO` did not show it. Ports 111, 2049 and 443 from the server to the cluster were open; port 20048 was closed, and `showmount -e <CLUSTER>` still worked.

## Step 7: Run a full backup

Start a full run of the group with the v1 run call.

```bash
curl -sk -X POST "https://<CLUSTER>/irisservices/api/v1/public/protectionJobs/run/<GROUP_NUMBER>" -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d '{"runType":"kFull"}'
```

The call answers HTTP 204. The cluster mounts its view on the server under `/opt/cohesity/mount_paths/nfs_oracle_mounts/` and RMAN runs. The run ended `Succeeded` with type `kFull`. It read 3,696,280,064 bytes and wrote 440,459,284. Both objects, the host and `FREE`, were `kSuccessful`. After the `rpcbind` fix the backup took about 7 minutes.

## If it fails

- **The run stays at `kWaitingForNextAttempt` with "View not mounted on any host."** `rpcbind` is masked or stopped on the server. Run step 6. If you add the server's address to the cluster's NFS client list (`PUT /irisservices/api/v1/public/externalClientSubnets` replaces the whole list), this was not needed in the test.
- **The database is missing from the source tree.** Refresh the source and wait 20 seconds.

## Next steps

Leave the group and its backup for the restore. To remove the lab, follow [Clean up a Defender Data Protect lab](clean-up-a-defender-data-protect-lab.md).

- [Restore Oracle with IBM Storage Defender Data Protect](restore-oracle-with-defender-data-protect.md) damages the database and restores it from this backup.

## Where these come from

- IBM Storage Defender documentation: [https://www.ibm.com/docs/en/storage-defender](https://www.ibm.com/docs/en/storage-defender)
- Oracle Database Free: [https://www.oracle.com/database/free/](https://www.oracle.com/database/free/)
- Cohesity documentation: [https://docs.cohesity.com](https://docs.cohesity.com)
