# Install a Backup and Recovery Connector Agent on Linux

Install the backup agent and the Connector Agent on a Linux server, claim the agent with one command, and check that it is connected, with no connector server.

![A Linux server runs the backup agent and the Connector Agent. The Connector Agent is claimed by the instance and connects without a connector server.](images/install-a-connector-agent-on-a-linux-server.drawio.svg)

[Download the editable diagram](images/install-a-connector-agent-on-a-linux-server.drawio.svg). Bold labels are what this page installs on one Linux server. Callout 1 is backup agent Linux. Callout 2 is Connector Agent on the same server.

The Connector Agent is a small program on the server itself. It opens a direct connection to IBM Cloud Backup and Recovery and replaces the connector server for that host.

By the end of this tutorial you will have:

- the backup agent installed, running and listening on ports 50051 and 59999;
- the Connector Agent installed from the installer that the service gives you, running and listening on `127.0.0.1:8080`;
- the Connector Agent claimed, with `isConnected` set to `true` in the connector agent list;
- the command that shows when the backup agent has finished restarting.

This tutorial does not register the server as a source. [Set up protection for Linux files with IBM Cloud Backup and Recovery](set-up-protection-for-linux-files.md) does. For many servers behind one connector, use [Install a Backup and Recovery Data Source Connector on VPC](install-a-data-source-connector-on-vpc.md).

## Before you begin

- You have an instance and the CLI is set up with the variable `T`, which holds the tenant ID with its trailing slash. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) does both.
- A Red Hat Linux server exists, you can reach it with SSH, and it has outbound access to the internet. The Connector Agent needs outbound TCP 443, 29991 (broker) and 11117 (bridge). It needs 1 vCPU and 512 MB for about every 100 MB/s of data.
- You have an IAM API key in the environment variable `IC_API_KEY`, `curl` and `jq`.
- You have the instance GUID in the variable `GUID` and the region of the instance. Step 2 builds the instance address from them.

The steps use these placeholders. Replace each one once and keep the value.

- `<SERVER_IP>` is the address of the Linux server, and `<SSH_USER>` is a user on it that can run `sudo`.
- `<REGION>` is the region of the instance, for example `eu-de`.
- `<CONNECTION_NAME>` is the name you give the connection.

## Terms used in this tutorial

- **Backup agent:** software installed on the server that reads its data and sends it to the service.
- **Connector Agent:** a small service on the source host that opens a direct connection to the service. IBM's page lists Linux and Windows hosts and says it suits cases such as Oracle RAC.
- **Connector server:** a Data Source Connector, a virtual server in your VPC that serves many hosts. The Connector Agent needs none.
- **Registration token:** a secret, a JWT, that proves the agent belongs to your instance. Keep it private and delete it after use.
- **Claim:** sending the token to the Connector Agent so that it joins the service.
- **IAM token:** a short-lived bearer token made from your API key. Step 2 uses it to download the installer.
- **`joinExistingConnection`:** a field of the claim. `false` makes a stand-alone agent with its own connection. IBM says to use `true` to add more agents to one connection, for Oracle RAC.

## Why a Connector Agent

A connector server is a 4-vCPU, 16 GB server that runs all the time, with a catalog image, a browser step and a password to keep. The Connector Agent needs none of these. It is one program per host, so every protected host needs its own agent, while one connector server serves many hosts. Both routes need the backup agent. Backup and restore ran at the same speed on both routes. IBM's pages document no proxy for the Connector Agent, so the server needs a direct path to the service, here a public gateway in the VPC.

## Step 1: Install the backup agent

The backup agent reads the server's files. Download the RPM through the CLI, copy it to the server and install it.

```bash
ibmcloud backup-recovery agent-download --xibm-tenant-id $T --platform kLinux --linux-params-package-type kRPM --output-file brs-agent.rpm
scp brs-agent.rpm <SSH_USER>@<SERVER_IP>:/tmp/
ssh <SSH_USER>@<SERVER_IP> 'sudo rpm -Uvh /tmp/brs-agent.rpm; sudo systemctl is-active cohesity-agent; sudo ss -ltn | grep -E "50051|59999"'
```

The check prints `active`, and the agent listens on 50051 and 59999. If `rpm` stops with "Failed dependencies", install `lsof`, `wget`, `nfs-utils` and `lvm2` with `dnf`, then run `rpm` again.

## Step 2: Download and install the Connector Agent

The service gives you the installer through its API. In the console it is offered in the source registration dialog: **Data Protection > Sources > Register Source > Physical**, with **Connection Type** at **Direct**, then **Download Connector Agent**. The dialog has an **Operating System** list (Linux, Windows), the **Configuration Token** with copy, download and refresh buttons, and the download link. The API call in this step gives the same installer.

![Download Connector Agent: Operating System Linux, the Configuration Token blurred, and the Download Connector Agent link.](../../ibm-brs/tutorials/images/B2b-1-connector-agent-download.png)

The call needs an IAM token. The token is a secret: keep it in a file with mode 600 and delete it at the end. The platform name is `kLinux`; `linux` and `Linux` were refused with HTTP 400, "platform in path should be one of [kLinux kWindows]".

```bash
TOK=$(curl -s -X POST https://iam.cloud.ibm.com/identity/token -H 'Content-Type: application/x-www-form-urlencoded' \
      -d "grant_type=urn:ibm:params:oauth:grant-type:apikey&apikey=$IC_API_KEY" | jq -r .access_token)
curl -s -o connector_agent_installer "https://$GUID.<REGION>.backup-recovery.cloud.ibm.com/v2/connector-agents/download/kLinux" \
  -H "Authorization: Bearer $TOK" -H "X-IBM-Tenant-ID: $T"
scp connector_agent_installer <SSH_USER>@<SERVER_IP>:/tmp/
```

The response is HTTP 200 with a file of about 28.6 MB, a self-extracting script. Install it. `-y` skips the "install? [y/N]" question.

```bash
ssh <SSH_USER>@<SERVER_IP> 'chmod +x /tmp/connector_agent_installer; sudo /tmp/connector_agent_installer -- --install -y'
ssh <SSH_USER>@<SERVER_IP> 'sudo /opt/connector_agent/bin/connector_agent.sh status; sudo ss -ltn | grep 8080'
```

The status says `connector_agent_exec is running ... and healthy.` The agent listens on `127.0.0.1:8080` only. The installer makes the user `connector_agent`. It installs to `/opt/connector_agent`, with configuration in `/etc/connector_agent` and logs in `/var/log/connector_agent`. IBM's page says to restart the Linux agent by hand after a reboot.
<!-- ev: connector-agent-install -->

## Step 3: Claim the Connector Agent

The registration token comes from the CLI. The console has no claim step: its dialog says to enter the token on the server, but the agent's only interface is the local port. Send the token to that port with `curl`.

```bash
ibmcloud backup-recovery connector-agent config-get --xibm-tenant-id $T --output json | jq -r .registrationToken > claim.tok
jq -nc --rawfile t claim.tok '{registrationToken:($t|rtrimstr("\n")),connectionName:"<CONNECTION_NAME>",joinExistingConnection:false}' \
  | ssh <SSH_USER>@<SERVER_IP> 'curl -s -i -X POST -H "Content-Type: application/json" -d @- http://localhost:8080/v1/connector-agents/registration'
```

The token is a JWT of about 908 characters. Do not print it. The agent answers `HTTP/1.1 204 No Content` with the header `X-Registration-Status: registered`. Delete `claim.tok` afterwards.

## Step 4: Check that the agent is connected

List the Connector Agents. Both `--tenant-id` and `--xibm-tenant-id` are needed. The agent connected within about 10 seconds of the claim in one run.

```bash
ibmcloud backup-recovery connector-agent list --tenant-id $T --xibm-tenant-id $T --output json
```

The output lists the agent with `connectionName`, `connectivityStatus` with `isConnected` `true`, and `softwareVersion`. After a claim in the dashboard dialog, close the dialog and start the registration again. The **Connector Agent** field then lists the connection name you sent. A dialog left open from before the claim showed an empty list until the page was reloaded.

![Register Physical Server with Direct chosen; the Connector Agent field lists the claimed agent.](../../ibm-brs/tutorials/images/B2b-2-agent-in-register-list.png)

**System > Data Source Connections** does not list the Connector Agent's connection. It shows only connector servers' connections, and `data-source-connection list` returns `{}` for a tenant that has only Connector Agents.

![Data Source Connections: one connection, the connector server's, with 1 connector; no entry for the Connector Agent.](../../ibm-brs/tutorials/images/B2b-3-connections-page-no-agent.png)

## Step 5: Wait for the backup agent to restart after registration

When you register the source in the next tutorial, the backup agent stops itself to start with a new certificate. Its log says `Stopping agent to start it using custom certificate`. It restarts every 10 seconds for about a minute, then stays up. The restart came 64 to 70 seconds after the source registration in most runs, and within 45 seconds in one. A server that was claimed but not registered ran for 7 minutes with no restart. A backup run that started during the restart stayed at `Running`.

To check that the process is stable, list the newest agent log files. New files every 10 seconds mean it is still restarting.

```bash
ssh <SSH_USER>@<SERVER_IP> 'sudo ls -t /var/log/cohesity/linux_agent_exec.*INFO.* | head -3'
```

## Next steps

To remove the agent, delete the connection and the source, as [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md) describes.

- [Set up protection for Linux files with IBM Cloud Backup and Recovery](set-up-protection-for-linux-files.md) registers the server as a source through this agent.
- [Install a Backup and Recovery Connector Agent on Windows](install-a-connector-agent-on-a-windows-server.md) does the same on Windows.

## Where these come from

- Connector Agent setup: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial)
- Getting started with IBM Cloud Backup and Recovery: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
