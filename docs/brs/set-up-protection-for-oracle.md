# Set up IBM Cloud Backup and Recovery for an Oracle database

Install the agents on an Oracle server, register the host as an Oracle source in IBM Cloud Backup and Recovery, and create a paused group for its database.

By the end of this tutorial you will have:

- the backup agent and the Connector Agent running on the Oracle server, with the Connector Agent claimed by your instance;
- the host registered as an Oracle source, with its database found and its ID read;
- a protection group for the database, created through the REST API and paused.

This tutorial stops at the group. It does not run a backup.

![The Oracle server in a VPC subnet, the instance with its connection, the Oracle source and the protection group.](images/set-up-protection-for-oracle.drawio.svg)

[Download the diagram](images/set-up-protection-for-oracle.drawio.svg). Bold items are created in this tutorial and carry a number. The grey frame is the subnet that already holds the server.

1. The Oracle server with the backup agent and the Connector Agent.
2. The Oracle source, registered on the host, with the database `FREE`.
3. The protection group for the database, paused.

## Before you begin

- You have an instance, and the CLI is set up with the variable `T` that holds the tenant ID with its trailing slash, and the variable `GUID` that holds the instance GUID. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) does both.
- An Oracle server runs in your VPC. The results here come from Oracle Database 23ai Free on Red Hat.
- A policy exists. [Set up IBM Cloud Backup and Recovery for Linux files](set-up-protection-for-linux-files.md) creates a daily policy that keeps backups 7 days.
- You can use `sudo` on the server.

The steps use these placeholders. Replace each one once and keep the value.

- `<ORA_IP>` is the address of the Oracle server.
- `<CONNECTION_ID>` is the ID of the Connector Agent's connection, from `ibmcloud backup-recovery connector-agent list`.
- `<SOURCE_ID>` is the ID of the Oracle source. Step 2 returns it.
- `<DB_ID>` is the ID of the database in the source tree. Step 2 shows it.
- `<POLICY_ID>` is the ID of the policy.
- `TOK` is a shell variable that holds an IAM access token. [Install a Connector Agent on a Linux server](install-a-connector-agent-on-a-linux-server.md) shows how to get one. `<REGION>` is the region of the instance.

## Terms used in this tutorial

- **Backup agent:** software on the server that reads the data and sends it to the service. On Linux it runs as root and switches to the `oracle` user for `sqlplus` and `rman`.
- **Connector Agent:** a small service on the host that carries its data to the service. A claim joins it to your instance.
- **Source:** a server registered with the instance.
- **`kOracle`:** the value the API takes for the Oracle environment.
- **`forceRegister`:** a registration option that registers again over an existing source.
- **`sqlplus` and `rman`:** the Oracle command-line tool and Oracle's backup tool. The agent uses both.
- **Oracle Grid (CRS):** Oracle's clustering software. A single-instance database does not have it.

## Is Oracle on a VPC server supported?

IBM's documentation gives two answers. The [offering comparison chart](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-baas_comp_chart) lists Oracle only on VMware. The [Oracle adapter page](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-installing-oracle-adapter) lists Linux and Windows servers with no VMware limit.

On a VPC server, the registration and the protection group in this tutorial worked: the service found the database. The first backup did not finish. The run stayed in progress and could not be cancelled. Until IBM states which answer is correct, treat Oracle backup on a VPC server as unconfirmed, and ask IBM support before you rely on it.

## Step 1: Install the agents and claim the Connector Agent

Follow [Install a Connector Agent on a Linux server](install-a-connector-agent-on-a-linux-server.md) on the Oracle server. Then allow the `oracle` user to run without a terminal, which IBM's page asks for.

```bash
echo 'Defaults:oracle !requiretty' | sudo tee /etc/sudoers.d/oracle-brs; sudo chmod 440 /etc/sudoers.d/oracle-brs; sudo visudo -cf /etc/sudoers.d/oracle-brs
```

`visudo -cf` checks the syntax of the new file. The claim returns HTTP 204 `registered`.

The backup agent restarts itself after the registration. In the test it restarted 69 seconds after the registration, not after the claim. A new log file appears when the agent starts again, and the old log ends with "Stopping agent to start it using custom certificate". Wait for it before step 3.

```bash
sudo ls -t /var/log/cohesity/linux_agent_exec.*INFO* | head -2
```

The output lists two files. The newer one is the log of the restarted agent.
<!-- ev: install -->

## Step 2: Register the host as an Oracle source

Register the host with the host type `kLinux` and the application `kOracle`. `forceRegister` set to `true` registers the application over the host source.

```bash
ibmcloud backup-recovery protection-source register --environment kPhysical --xibm-tenant-id $T --data-source-connection-id <CONNECTION_ID> \
  --physical-params '{"endpoint":"<ORA_IP>","hostType":"kLinux","physicalType":"kHost","applications":["kOracle"],"forceRegister":true}'
```

The command returns the source ID. The registration then shows `registeredAppsInfo` with `"environment":"kOracle"` and `"authenticationStatus":"kFinished"`. The source tree shows `Oracle Servers` and the database `FREE`. Read the IDs with the REST API.

```bash
curl -s "https://$GUID.<REGION>.backup-recovery.cloud.ibm.com/irisservices/api/v1/public/protectionSources?environments=kOracle&allUnderHierarchy=true" \
  -H "Authorization: Bearer $TOK" -H "X-IBM-Tenant-ID: $T"
```

Take the `id` of the database `FREE` as `<DB_ID>`. The agent log shows the discovery: `Fetching DBInfo for : FREE, ORACLE_HOME : /opt/oracle/product/23ai/dbhomeFree` and `Got the DBInfo successfully Num DBs: 1`. The log also holds errors about `CRS="true"` in the inventory file. They are harmless: that is the check for Oracle Grid, which a single instance does not have.
<!-- ev: register -->

## Step 3: Create a paused protection group

Create the group through the REST API. The `protection-group create` command of the plug-in accepts only `kPhysical`, `kSQL` and `kKubernetes`, and has no Oracle parameters.

```bash
curl -s -X POST "https://$GUID.<REGION>.backup-recovery.cloud.ibm.com/v2/data-protect/protection-groups" \
  -H "Authorization: Bearer $TOK" -H "X-IBM-Tenant-ID: $T" -H "Content-Type: application/json" \
  -d '{"name":"b-ora-free","policyId":"<POLICY_ID>","environment":"kOracle","isPaused":true,"priority":"kMedium","oracleParams":{"objects":[{"sourceId":<SOURCE_ID>,"dbParams":[{"databaseId":<DB_ID>}]}]}}'
```

`isPaused` set to `true` keeps the group from running on a schedule. `priority` sets the group's priority among runs. `sourceId` and `databaseId` name the host and the database. The answer holds the ID of the group, `storageDomainId`, a start time of 02:00 in America/Los_Angeles and SLA values of 60 minutes for an incremental run and 120 minutes for a full run. The group uses operating-system authentication, because the request gives no credentials.
<!-- ev: group -->

## Do not start a run before the agent restarts

A first run that started 13 seconds before the agent restarted stayed at `Running` with 0 bytes read. It could not be cancelled. It blocked the group: a new run, a delete of the group, a second group for the same database and a delete of the source all failed while it ran. Look for the new log file from step 1 before you start a run, not for a fixed wait.

## Next steps

To remove the group and the source, follow [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md).

## Where these come from

- Offering comparison chart: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-baas_comp_chart](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-baas_comp_chart)
- Installing the Oracle adapter: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-installing-oracle-adapter](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-installing-oracle-adapter)
- Getting started with IBM Cloud Backup and Recovery: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
- Connector Agent setup: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial)
