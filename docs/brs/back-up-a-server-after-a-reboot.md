# Check Backup and Recovery agents after a server reboot

Reboot a protected Linux or Windows server and check which IBM Cloud Backup and Recovery agents start again by themselves and which you must start.

By the end of this tutorial you will have:

- rebooted a Linux server and read the state of its backup agent and its Connector Agent;
- rebooted a Windows server and read the state of its two agents and of SQL Server;
- the command that starts the Linux Connector Agent again;
- the check that shows whether a Connector Agent is connected to the service.

This tutorial changes nothing in the service. A backup that starts while the Connector Agent is down is in [Recover from a lost Connector Agent in Backup and Recovery](recover-from-a-lost-connector-agent.md).

![Two protected servers in a VPC are rebooted. The Windows server's Connector Agent reconnects to the Backup and Recovery instance. The Linux server's Connector Agent does not.](images/back-up-a-server-after-a-reboot.drawio.svg)

[Download the editable diagram](images/back-up-a-server-after-a-reboot.drawio.svg). Bold labels are the servers that this page reboots. Callout 1 is the Linux server, whose Connector Agent stays down after the reboot (step 1). Callout 2 is the Windows server, whose agents both return (step 2).

## Before you begin

- A Linux server with a finished backup, as made by [Back up Linux files with IBM Cloud Backup and Recovery](back-up-files-on-a-linux-server.md), that reaches the service through a Connector Agent.
- For the Windows part, a Windows server with a backup, as made by [Back up files on a Windows server](back-up-files-on-a-windows-server.md). Its SQL Server database comes from [Back up SQL Server](back-up-sql-server.md).
- The CLI variable `T`, which holds the tenant ID with its trailing slash. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) sets it.

The steps use these placeholders. Replace each one once and keep the value.

- `<LNX_IP>` is the address of the Linux server.
- `<SSH_USER>` is a user on the server that can run `sudo`.

## Terms used in this tutorial

- **Backup agent:** software on the server that reads the data for a backup. On Linux the service is `cohesity-agent`. On Windows it is `CohesityAgent`.
- **Connector Agent:** a small service on the server that connects the backup agent to the Backup and Recovery service. On Linux it is the process `connector_agent_exec`. On Windows it is the service `ConnectorAgent`.
- **`isConnected`:** the field of `connector-agent list` that shows whether the service sees the Connector Agent.
- **Delayed start:** a Windows service start type that starts the service about two minutes after boot, not at boot.

## Step 1: Reboot the Linux server and check the agents

Reboot the server, then read the state of both agents. The backup agent runs under systemd and is enabled, so it starts again. The Connector Agent has no systemd unit and no cron entry, so it does not.

```bash
ssh <SSH_USER>@<LNX_IP> 'sudo systemctl reboot'
```

Wait for SSH to answer again, then wait about 30 seconds and run:

```bash
ssh <SSH_USER>@<LNX_IP> 'systemctl is-active cohesity-agent; sudo /opt/connector_agent/bin/connector_agent.sh status'
ibmcloud backup-recovery connector-agent list --tenant-id $T --xibm-tenant-id $T --output json | jq -c '.connectorAgents[]|{c:.connectivityStatus.isConnected}'
```

The first command prints `active`. The second prints `connector_agent_exec is not running.` The `jq` line prints `false` for the server. SSH answered 43 seconds after the reboot command in the test.
<!-- ev: linux-reboot -->

IBM's own page states this behaviour: "The Linux Agent must be restarted manually each time the source is rebooted."

## Step 2: Start the Linux Connector Agent

Start the Connector Agent by hand. The command prints `connector_agent_exec started (PID: ...)` with a process ID. Run the `connector-agent list` command from step 1 again. The server showed `isConnected` true 89 seconds after the start.

```bash
ssh <SSH_USER>@<LNX_IP> 'sudo /opt/connector_agent/bin/connector_agent.sh start'
```

Agent version 7.3.12 and agent version 7.3.13 both behaved this way. The console has no page that shows the state of a Connector Agent. **System > Data Source Connections** lists only connector servers. Only the CLI shows `isConnected`.
<!-- ev: linux-start -->

## Step 3: Reboot the Windows server and check the agents

Reboot the Windows server, then read its services. Both Windows agents start again by themselves.

```powershell
Restart-Computer -Force
Get-Service CohesityAgent,ConnectorAgent,MSSQLSERVER
```

Run `Get-Service` after the server answers again. `CohesityAgent` and `ConnectorAgent` show `Running`. The Connector Agent connected 22 to 28 seconds after the reboot command.
<!-- ev: windows-reboot -->

`MSSQLSERVER` showed `Stopped` for the first two minutes. Its start type is `Automatic (Delayed Start)`. Read the start type with `sc.exe`. `START_TYPE` shows `AUTO_START (DELAYED)`. Windows starts such a service about two minutes after boot, and 2 minutes 23 seconds was measured. Check your database services after a reboot.

```powershell
sc.exe qc MSSQLSERVER | findstr START_TYPE
```

## Next steps

- [Recover from a lost Connector Agent in Backup and Recovery](recover-from-a-lost-connector-agent.md) shows what a backup does while the Connector Agent is down.
- To start the Linux Connector Agent at boot, add a systemd unit or a boot script that runs the `start` command. The source did not test one.

## Where these come from

- Connector Agent setup: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial)
