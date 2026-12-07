# Install a Backup and Recovery Data Source Connector on VPC

Install the backup agent on a Linux server, create a connection, build a Data Source Connector server in your VPC from the IBM catalog image, and claim it.

![Data Source Connector on a VPC. The diagram shows: Linux server backup agent installed; Data Source Connector server from the catalog image; Backup and Recovery instance; Connection in the instance.](images/install-a-data-source-connector-on-vpc.drawio.svg)

[Download the editable diagram](images/install-a-data-source-connector-on-vpc.drawio.svg). Bold labels are what this page creates. Callout 1 is Linux server backup agent installed. Callout 2 is data Source Connector server from the catalog image. Callout 3 is connection in the instance.

The Data Source Connector is the virtual server that links your VPC to IBM Cloud Backup and Recovery. One connector serves many servers.

By the end of this tutorial you will have:

- the backup agent installed on the Linux server, running and listening on ports 50051 and 59999;
- a connection in the instance, with a registration token;
- a Data Source Connector server running in your VPC from the catalog image;
- the connector claimed, with the connection showing one healthy connector.

This tutorial does not register the server as a source. [Set up protection for Linux files with IBM Cloud Backup and Recovery](set-up-protection-for-linux-files.md) does. To skip the connector server, use [Install a Backup and Recovery Connector Agent on Linux](install-a-connector-agent-on-a-linux-server.md).

## Before you begin

- You have an instance and the CLI is set up with the variable `T`, which holds the tenant ID with its trailing slash. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) does both.
- A Red Hat Linux server in a VPC exists, and you can reach it with SSH. The VPC has a subnet and a security group for the connector.
- You have the `vpc-infrastructure` CLI plug-in and `jq`.
- A workstation that can reach the connector's address in the VPC, for example through a transit gateway or VPN, is ready for step 4.

The steps use these placeholders. Replace each one once and keep the value.

- `<SERVER_IP>` is the address of the Linux server, and `<SSH_USER>` is a user on it that can run `sudo`.
- `<CONNECTION_ID>` is the ID of the connection from step 2.
- `<CATALOG_ID>` and `<OFFERING_ID>` identify the connector image in the catalog, and `<VERSION_CRN>` and `<PLAN_CRN>` are its version and plan.
- `<CONNECTOR_IP>` is the address of the connector server.

## Terms used in this tutorial

- **Backup agent:** software installed on the server that reads its data and sends it to the service. Every protected server needs it.
- **Data Source Connector:** a virtual server that links your VPC to the service. One connector serves many hosts. IBM's pricing notes name at least two connectors for production.
- **Data source connection (connection):** the record in the instance that a connector joins. The connection holds the registration token.
- **Registration token:** a secret that proves a connector belongs to your instance. It is valid for 24 hours. Keep it private.
- **Claim:** pasting the token into the connector's setup page so that the connector joins the connection.
- **Catalog image offering:** an image that IBM publishes in the VPC catalog. The connector image is one. It needs a version and a plan to create a server.
- **Tenant ID:** the identifier of your tenant in the instance. The CLI sends it in the header `--xibm-tenant-id`.

## Why a connector server

The service cannot reach inside your VPC. The connector runs in your VPC, opens the connection to the service, and passes data from the backup agents to it. Without a VPE the connector reaches the service over the internet path, here a public gateway in the VPC. IBM's page names a VPE for speed. [Reach the service over a private endpoint](reach-the-service-over-a-private-endpoint.md) sets one up.

## Step 1: Install the backup agent on the server

The agent reads the server's files for the service. Download the RPM installer through the CLI, copy it to the server and install it. The installer needs `lsof` and `wget`, and the protection steps later need `nfs-utils` and `lvm2`, so install all four first.

In the console, the installer is offered only inside the source registration dialog: **Data Protection > Sources > Register Source > Physical**. Choose **External Data Source**, click **Continue**, then **Download Backup Agent**. In **Download Agents** choose **Agent** Linux and **Type** RPM for Red Hat. The dialog also offers Script Installer, Debian, Suse RPM and PowerPC RPM. The CLI command in this step gives the same file.

![Download Agents with Agent set to Linux and the Type list open: Script Installer, RPM, Debian, Suse RPM and PowerPC RPM.](../../ibm-brs/tutorials/images/B2a-0b-agent-download.png)

```bash
ibmcloud backup-recovery agent-download --xibm-tenant-id $T --platform kLinux --linux-params-package-type kRPM --output-file brs-agent.rpm
scp brs-agent.rpm <SSH_USER>@<SERVER_IP>:/tmp/
ssh <SSH_USER>@<SERVER_IP> 'sudo dnf -y install nfs-utils lvm2 lsof wget && sudo rpm -Uvh /tmp/brs-agent.rpm'
ssh <SSH_USER>@<SERVER_IP> 'sudo systemctl is-active cohesity-agent; sudo ss -ltn | grep -E "50051|59999"'
```

The installer file is about 91 MB. The check prints `active`, and the agent listens on 50051 and 59999. Without `lsof` and `wget`, `rpm` stopped with "Failed dependencies".
<!-- ev: agent-install -->

## Step 2: Create the connection

The connection is what the connector joins. Create it in the dashboard or with the CLI.

In the console, open **System > Data Source Connections** and click **New Connection**. **Deployment Platform** starts at **VMware**. Choose **VPC**. The list also has ROKS and IKS, on Classic and on VPC. There is no name field, so the service generates the name `data-source-connection-<number>`. Click **Create**. Step 2 of the dialog shows a link to create the connector server, a link to create a VPE gateway, and the registration token with copy and download buttons. Copy the token now, or keep the dialog open.

![The New Connection dialog with the Deployment Platform list open: VMware, VPC, ROKS Classic and ROKS VPC.](../../ibm-brs/tutorials/images/B2a-1-deployment-platform.png)

![Install Data Source Connection: links to create a VPC Data Source Connector and a VPE gateway, and the registration token, blurred.](../../ibm-brs/tutorials/images/B2a-2-connection-token.png)

In the CLI route, run the command. `--connection-name` names the connection. The CLI help lists only Kubernetes types, but a command with no type creates a VPC connection.

```bash
ibmcloud backup-recovery data-source-connection create --connection-name <CONNECTION_NAME> --xibm-tenant-id $T --output json
```

The output holds `connectionId` and a `registrationToken`. To make another token later, run this command and keep the file private.

```bash
ibmcloud backup-recovery data-source-connection registration-token-generate --connection-id <CONNECTION_ID> --xibm-tenant-id $T --output json | jq -r . > claim-token.txt
```

## Step 3: Create the connector server from the catalog image

The connector image is a VPC catalog image offering, not a public image. Create a server from it with 4 vCPU and 16 GB, which are IBM's default settings.

In the console, click **Create a VPC Data Source Connector** in the dialog from step 2. The catalog page opens in a new tab with the target, the delivery method (Server Image), the latest version and the free plan already chosen. Click **Continue**. The **Virtual server for VPC** form opens with the image filled in. Check every field. The form started at a zone, resource group, profile and VPC that were not the ones wanted. Set the zone, name and resource group, change the profile to **bxf-4x16**, pick one SSH key, and edit the network attachment: keep your subnet and tick your security group instead of the VPC default. **Create virtual server** stays disabled until you pick an SSH key, although the connector refuses SSH logins.

![The catalog page for Backup and Recovery Data Source Connector: Virtual private cloud (x86), Server Image, version 7.3.13.](../../ibm-brs/tutorials/images/B2a-3-catalog-tile.png)

![The Virtual server for VPC form with zone, name and resource group set; the summary shows 4 vCPUs, 16 GiB and the connector image.](../../ibm-brs/tutorials/images/B2a-4-connector-server-form.png)

In the CLI route, find the image, read its versions and plan, and create the server. `catalog-image-offerings` lists the offerings; the connector is `content-ibm-backup-recovery-ds-connector-7`.

```bash
ibmcloud is catalog-image-offerings
ibmcloud is catalog-image-offering <CATALOG_ID> <OFFERING_ID> --output JSON \
  | jq -c '.kinds[0].versions[]|{version,crn:.version_locator_crn,state:.state.current}'
```

The versions listed were 7.2.17, 7.2.18 and 7.3.12, all `consumable`. The plan CRN is `.plans[0].crn` in the same JSON. Create the server with both the version and the plan. Without a plan, the command failed with "Plan is required with the catalog offering or version".

```bash
ibmcloud is instance-create <NAME> <VPC> <ZONE> bx2-4x16 <SUBNET> \
  --catalog-offering-version <VERSION_CRN> --catalog-offering-plan <PLAN_CRN> \
  --keys <SSH_KEY> --sgs <SECURITY_GROUP> --resource-group-name <RESOURCE_GROUP>
```

The connector's web page answered about 1.5 to 2 minutes after the create. The key you attach gives no login: SSH to the connector is refused.
<!-- ev: connector-create -->

## Step 4: Claim the connector

A new connector has the login `admin` with the password `admin`, and that default password has expired. The setup page makes you set a new password, then takes the registration token. The connector's API rejects the default login until the password changes, so this step uses the browser.

1. Open `https://<CONNECTOR_IP>/` and accept the certificate warning, because the page has a self-signed certificate. Log in as `admin` with `admin`. Set a new password and keep it. IBM cannot recover it.
2. The **Backup Service Connector Configuration** page opens. The network settings are filled in from DHCP, with IBM's DNS servers, `time.google.com` for NTP, and the domain name `cloud.ibm.com`. Under **Connector Details**, replace the default name `Data-Source-Connector` with your own. Paste the token into **Connection Claim Token**. Click **Save**. **Save** stays disabled while **Domain Names** is empty.

![The connector setup page: DHCP network settings, DNS, NTP, Domain Names cloud.ibm.com, a connector name, and an empty Connection Claim Token marked Required.](../../ibm-brs/tutorials/images/B2a-5-connector-setup.png)

Instead of the browser, a script drove a headless Chrome through the same page. The page sends a login, a password change, a save of the setup page and then `POST /v2/data-source-connector/registration` with the token, which answers 204. A plain `curl` replay of these calls was not tried.
<!-- ev: claim -->

## Step 5: Check that the connector is connected

The page may show **Unhealthy** at first, with "Connection dropped to dataplane due to internal error". Wait and reload. In one run the connector dropped twice over about 3 minutes before it stayed connected.

![The connector's status page: Unhealthy, with "Connection dropped to dataplane due to internal error".](../../ibm-brs/tutorials/images/B2a-6-connector-unhealthy-first.png)

![The same page a few minutes later: Healthy.](../../ibm-brs/tutorials/images/B2a-7-connector-healthy.png)

Check from the CLI. `connectivityStatus` holds `isConnected`.

```bash
ibmcloud backup-recovery data-source-connector list --xibm-tenant-id $T --connection-id <CONNECTION_ID> --output json | jq -c '.connectors[]|{connectorId,connectorName,connectivityStatus}'
```

The output shows `isConnected` as `true` with a last-connected timestamp. In the dashboard, **System > Data Source Connections** lists the connection with a green tick and one connector.

![Data Source Connections: 1 Healthy; one connection with 0 sources and 1 connector.](../../ibm-brs/tutorials/images/B2a-8-connection-healthy.png)

## Next steps

The connector server runs all the time and is billed while it exists. Delete the server and the connection when you no longer need them, as [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md) describes.

- [Set up protection for Linux files with IBM Cloud Backup and Recovery](set-up-protection-for-linux-files.md) registers the server as a source through this connector.

## Where these come from

- Connector and instance setup (`instance-setup`): [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-instance-setup](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-instance-setup)
- Getting started with IBM Cloud Backup and Recovery: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
