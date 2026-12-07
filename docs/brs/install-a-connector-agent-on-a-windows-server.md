# Install a Backup and Recovery Connector Agent on Windows

Install the Windows backup agent and the Connector Agent, claim the Connector Agent, and check that it is connected, with no connector server needed.

![A Windows server runs the backup agent and the Connector Agent. The Connector Agent is claimed by the instance and connects without a connector server.](images/install-a-connector-agent-on-a-windows-server.drawio.svg)

[Download the editable diagram](images/install-a-connector-agent-on-a-windows-server.drawio.svg). Bold labels are what this page installs on one Windows server. Callout 1 is Windows backup agent. Callout 2 is Connector Agent on the same server.

The steps match the Linux tutorial. Only the installers and the commands differ.

By the end of this tutorial you will have:

- the Windows backup agent installed silently, with the service `CohesityAgent` running and port 50051 listening;
- the Connector Agent installed, with the service `ConnectorAgent` running and listening on `127.0.0.1:8080`;
- the Connector Agent claimed, with `isConnected` set to `true`;
- the command that shows when the backup agent has finished restarting.

This tutorial does not register the server as a source. [Set up protection for Windows files with IBM Cloud Backup and Recovery](set-up-protection-for-windows-files.md) does.

## Before you begin

- You have an instance and the CLI is set up with the variable `T`, which holds the tenant ID with its trailing slash. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) does both.
- A Windows Server 2022 server exists, you can run PowerShell on it and copy files to it, and it has outbound access to the internet. The Connector Agent needs outbound TCP 443, 29991 and 11117.
- You have an IAM token in the variable `TOK` and the instance GUID in `GUID`. [Install a Backup and Recovery Connector Agent on Linux](install-a-connector-agent-on-a-linux-server.md), step 2, shows how to make the token.
- You have `jq` on your workstation.

The steps use these placeholders. Replace each one once and keep the value.

- `<WIN_IP>` is the address of the Windows server, and `<SSH>` stands for an SSH command that logs in to it as `Administrator`.
- `<REGION>` is the region of the instance, for example `eu-de`.
- `<CONNECTION_NAME>` is the name you give the connection.

## Terms used in this tutorial

- **Backup agent:** software installed on the server that reads its data and sends it to the service. On Windows it runs as the service `CohesityAgent`.
- **Connector Agent:** a small service on the source host that opens a direct connection to the service. On Windows it runs as the service `ConnectorAgent`.
- **Registration token:** a secret that proves the agent belongs to your instance. Keep it in a file, copy it, and delete it.
- **Claim:** sending the token to the Connector Agent so that it joins the service.
- **Silent install:** an install with switches that suppress every dialog. `/type=onlyagent` installs the agent only. `/ACCEPTEULA=yes` accepts the licence. `/verysilent` shows no window.

## Step 1: Install the Windows backup agent

The backup agent reads the server's files. Download the installer through the CLI, copy it to the server and install it silently.

In the console, open **Data Protection > Sources > Register Source > Physical**, choose **External Data Source**, pick the connection, click **Continue**, then **Download Backup Agent**. With **Agent** set to Windows there is no **Type** list, only **Download**. The CLI command gives the same installer.

![Download Agents with Agent set to Windows: no Type list, only the Download button.](../../ibm-brs/tutorials/images/B2c-1-backup-agent-windows.png)

```bash
ibmcloud backup-recovery agent-download --xibm-tenant-id $T --platform kWindows --output-file win-agent.exe
scp win-agent.exe Administrator@<WIN_IP>:C:/win-agent.exe
```

The installer is a PE32 `.exe` of about 21.9 MB. Install it on the server in PowerShell. The switches are Cohesity's installer switches, and the install worked with them.

```powershell
Start-Process C:\win-agent.exe -ArgumentList '/type=onlyagent','/ACCEPTEULA=yes','/verysilent' -Wait
Get-Service CohesityAgent; Get-NetTCPConnection -State Listen -LocalPort 50051
```

The service `CohesityAgent` is `Running` and port 50051 listens. On Linux the agent also listens on 59999. On Windows only 50051 was seen.
<!-- ev: win-agent-install -->

## Step 2: Install the Connector Agent

Download the Connector Agent installer from the service's API, copy it to the server and install it. In the console, the dialog is the one the Linux tutorial describes: start the registration with **Direct** and click **Download Connector Agent**. Set **Operating System** to Windows. The token and the link are the same as for Linux. The API call gives the same installer.

![Download Connector Agent with Operating System Windows; the Configuration Token is blurred.](../../ibm-brs/tutorials/images/B2c-2-connector-agent-windows.png)

```bash
curl -s -o connector_agent_installer.exe "https://$GUID.<REGION>.backup-recovery.cloud.ibm.com/v2/connector-agents/download/kWindows" \
  -H "Authorization: Bearer $TOK" -H "X-IBM-Tenant-ID: $T"
scp connector_agent_installer.exe Administrator@<WIN_IP>:C:/connector_agent_installer.exe
```

The file is a PE32+ `.exe` of about 75 MB. Copying the two installers took most of the time in this tutorial, from 83 seconds to about 2 minutes. Install it. Piping `y` answers the install question.

```powershell
'y' | & C:\connector_agent_installer.exe -install
Get-Service ConnectorAgent; Get-NetTCPConnection -State Listen -LocalPort 8080
```

The service `ConnectorAgent` starts and listens on `127.0.0.1:8080` only. The program is in `C:\Program Files\ConnectorAgent`, its configuration in `C:\ProgramData\ConnectorAgent` and its logs in `C:\ProgramData\ConnectorAgent\logs`. The install took 14 seconds.
<!-- ev: win-connector-install -->

## Step 3: Claim the Connector Agent

The registration token comes from the CLI. The console has no claim step. Build a claim file on your workstation, copy it to the server and send it to the agent's local port.

```bash
ibmcloud backup-recovery connector-agent config-get --xibm-tenant-id $T --output json | jq -r .registrationToken > claim.tok
jq -nc --rawfile t claim.tok '{registrationToken:($t|rtrimstr("\n")),connectionName:"<CONNECTION_NAME>",joinExistingConnection:false}' > claim.json
scp claim.json Administrator@<WIN_IP>:C:/claim.json
```

On the server, send the file and delete it. `joinExistingConnection` is `false` for a stand-alone agent.

```powershell
$r = Invoke-WebRequest -UseBasicParsing -Method POST -ContentType 'application/json' -InFile C:\claim.json -Uri http://localhost:8080/v1/connector-agents/registration
"{0} {1}" -f $r.StatusCode, $r.Headers['X-Registration-Status']
Remove-Item C:\claim.json
```

The output is `204 registered`. Delete `claim.tok` and `claim.json` on your workstation.

## Step 4: Check that the agent is connected

List the Connector Agents. The first check, 12 seconds after the claim, showed `isConnected` as `false`. The agent was connected on the next check, about 15 seconds after the claim.

```bash
ibmcloud backup-recovery connector-agent list --tenant-id $T --xibm-tenant-id $T --output json | jq -c '.connectorAgents[]'
```

Read `connectivityStatus` for `isConnected` `true`. The list showed no `softwareVersion` for the Windows agent, although the Linux agent shows one. In the console, reload **Sources** and start a Direct registration. The **Connector Agent** list shows every claimed agent. Pick the Windows one in the next tutorial.

![Register Physical Server, Direct: the Connector Agent list shows two claimed agents.](../../ibm-brs/tutorials/images/B2c-3-both-agents-listed.png)

## Step 5: Wait for the backup agent to restart after registration

When you register the source in the next tutorial, the Windows backup agent restarts itself. In one run the process `cohesity_windows_agent_service` started again 64 seconds after the registration. The restart follows the source registration, not the claim. A run that starts during the restart can stay at `Running`. Check that the process start time stops changing.

```powershell
Get-Process | Where-Object { $_.ProcessName -match 'ohesity|connector' } | Select-Object ProcessName,Id,StartTime
```

Windows runs the agent as a service, so a reboot restarts it, according to IBM's page. The Linux agent needs a manual restart.

## Next steps

To remove the agents, delete the connection and the source, as [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md) describes.

- [Set up protection for Windows files with IBM Cloud Backup and Recovery](set-up-protection-for-windows-files.md) registers the server as a source through this agent.

## Where these come from

- Connector Agent setup: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial)
- Getting started with IBM Cloud Backup and Recovery: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
