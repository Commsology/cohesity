# Order an IBM Cloud Backup and Recovery instance

Order an IBM Cloud Backup and Recovery instance in the console or with the CLI, point the backup-recovery plug-in at it, and check its starting state.

![You log in, choose a region and resource group, order a Backup and Recovery instance, then point the plug-in at it.](images/order-an-ibm-cloud-backup-and-recovery-instance.drawio.svg)

[Download the editable diagram](images/order-an-ibm-cloud-backup-and-recovery-instance.drawio.svg). Bold labels are what this page creates. Callout 1 is backup and Recovery instance. Callout 2 is backup-recovery plug-in.

Every other page in this series needs the instance that this page creates.

By the end of this tutorial you will have:

- an IBM Cloud Backup and Recovery instance in the state `active`, on the `premium` plan, with provider-managed encryption keys;
- the instance GUID and the tenant ID of the instance;
- the `backup-recovery` plug-in pointed at the instance, so that CLI commands reach it;
- the dashboard open and the four built-in protection policies identified, with the ones that carry a data lock marked.

This tutorial does not install a connector or register a server. The next pages do.

## Before you begin

- You have an IBM Cloud account, an API key in the environment variable `IC_API_KEY`, and a resource group to hold the instance.
- The IBM Cloud CLI is installed with the `backup-recovery` plug-in (version 1.5.0 was used) and the `vpc-infrastructure` plug-in.
- A VPC with a subnet that reaches the internet through a public gateway exists. The Linux server that later pages protect lives there. Ordering the instance does not use it.

The steps use these placeholders. Replace each one once and keep the value.

- `<REGION>` is the region of the instance, for example `eu-de`. The region `eu-de` was used for every result on this page.
- `<RESOURCE_GROUP>` is the name of your resource group.
- `<INSTANCE_NAME>` is the name you give the instance.

## Terms used in this tutorial

- **IBM Cloud Backup and Recovery:** an IBM-managed backup service for workloads on IBM Cloud. IBM runs the backup infrastructure. You install agents and connectors on the servers you protect. [IBM describes the service](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-about-baas).
- **Instance:** one ordered copy of the service, in one region and one resource group. One instance serves many connections, sources and protection groups. Each instance has its own dashboard.
- **Plan (`premium`):** the pricing plan. `premium` is the only plan. The service charges by the GB of backup data stored.
- **Storage target:** the place where backups are kept. The instance has its own storage target, type `kCloud`. You do not create a bucket.
- **Tenant ID:** the identifier of your tenant inside the service. Every `backup-recovery` command that works on data takes it in the option `--xibm-tenant-id`. The CLI needs it with a slash at the end.
- **GUID:** the unique identifier that IBM Cloud gives the instance. It is part of the instance's web address.
- **Service URL and connector service URL:** the web addresses of the instance. The service URL ends in `/v2`, the version of the API. The connector service URL is the same address without `/v2`. The plug-in stores both.
- **Plug-in:** an add-on for the IBM Cloud CLI. The `backup-recovery` plug-in adds the `ibmcloud backup-recovery` commands.
- **Protection policy:** a set of rules for a backup: how often it runs, how long it is kept, and whether it carries a data lock.
- **Data lock (DataLock):** write-once protection for a backup. A locked backup cannot be changed or deleted until the lock ends, not even by an administrator. [IBM describes DataLock](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-datalock).
- **Provider-managed keys:** IBM manages the encryption keys of the instance. The alternative is your own key in Key Protect.
- **Dashboard:** the web console of one instance. It is where you manage sources, policies and recoveries in the console route.

## Step 1: Log in and select the region and resource group

Log in with the API key and select the region and resource group, so that every later command works in them. The option `-q` runs the command in quiet mode.

```bash
ibmcloud login --apikey "$IC_API_KEY" -r <REGION> -g <RESOURCE_GROUP> -q
```

Look at the output for the account name, the region and the resource group you chose. The command works in the CLI route only. The console route needs no login step.

## Step 2: Order the instance

Order the instance. The service creates it in the state `provisioning` and changes it to `active` when it is ready.

In the console route:

1. Open **Catalog**, search for **Backup and Recovery**, and open the tile. The create page opens.
2. Set **Location** to your region, type a name in **Name**, and pick the **Resource group**. There is no plan to choose: the summary shows **Plan: Premium**.

   ![The create page with the name, the resource group and the Encryption switch turned off under Configure integration. The summary shows the region Frankfurt (eu-de) and the plan Premium.](../../ibm-brs/tutorials/images/B1-1-order-form.png)

3. Check **Configure integration** before you create. The **Encryption** switch was on by default. It was already filled in with a Key Protect instance and root key from another project in the account, with the warning "Service authorization required". Turn the switch off to get provider-managed keys, which is what the CLI route creates.

   ![Configure integration with the Encryption switch on by default, a key management instance and key already chosen, and a yellow notice "Service authorization required".](../../ibm-brs/tutorials/images/B1-1-encryption-default-on.png)

4. Tick **I have read and agree to the terms** and click **Create**. The instance page opens with the state **Pending**. Refresh the page until it shows **Active**.

   ![The instance page showing the instance Active, plan Premium, location eu-de and encryption Provider managed.](../../ibm-brs/tutorials/images/B1-2-instance-active.png)

In the CLI route, run the command. `premium` is the plan, `backup-recovery` is the service name.

```bash
ibmcloud resource service-instance-create <INSTANCE_NAME> backup-recovery premium <REGION> -g <RESOURCE_GROUP>
```

Then read the state and the GUID. Run the command every minute until the first column shows `active`.

```bash
ibmcloud resource service-instance <INSTANCE_NAME> --output json | jq -r '.[0]|[.state,.guid]|@tsv'
```

The first column shows `provisioning` while the service creates the instance and `active` when it is ready. The instance was `active` at the first check after 5 minutes 26 seconds in one CLI run, and after 14 minutes in another. In the console route it was `active` within 3 minutes 22 seconds. The time varies.
<!-- ev: order-active -->

The instance page shows "Provider managed" for an instance with your own key too. The label does not prove that the switch was off.

## Step 3: Point the plug-in at the instance

The plug-in needs the instance's addresses. Read the GUID and the tenant ID from the instance, put a slash at the end of the tenant ID, and set both URLs.

In the console route, open the instance page and scroll to **API details**. It shows the **Tenant ID** with the slash already on it, and the public and private endpoints. Use the copy button.

![API details of the instance: the Tenant ID ending in a slash with copy buttons, and the public and private endpoints.](../../ibm-brs/tutorials/images/B1-3-api-details.png)

In the CLI route, run the commands. They store the GUID in `GUID` and the tenant ID, plus the slash, in `T`. Later pages use `$T`.

```bash
J=$(ibmcloud resource service-instance <INSTANCE_NAME> --output json)
GUID=$(echo "$J" | jq -r '.[0].guid'); T=$(echo "$J" | jq -r '.[0].extensions."tenant-id"')/
ibmcloud backup-recovery config set service-url https://$GUID.<REGION>.backup-recovery.cloud.ibm.com/v2
ibmcloud backup-recovery config set connector-service-url https://$GUID.<REGION>.backup-recovery.cloud.ibm.com
```

Check that `echo $T` ends with a slash.
<!-- ev: config -->

## Step 4: Look at the starting state of the instance

A new instance has no connections and four protection policies. List them in the CLI route.

```bash
ibmcloud backup-recovery data-source-connection list --xibm-tenant-id $T --output json
```

The output shows `{}`: the instance has no connections yet.
<!-- ev: starting-state -->

List the policies.

```bash
ibmcloud backup-recovery protection-policy list --xibm-tenant-id $T --output json | jq -c '.policies[]|{id,name}'
```

The output lists four policies: Gold, Silver, Bronze and Basic. Basic runs daily and keeps each backup 30 days, with no data lock. Gold, Silver and Bronze carry a data lock equal to their retention: Gold 1 week, Silver 2 weeks and Bronze 30 days. A backup made with one of those policies cannot be deleted until its lock ends. Use Basic, or a policy of your own, for a test.
<!-- ev: policies -->

In the console route:

1. On the instance page, click **Launch dashboard**. The dashboard opens in a new tab. If your IBM Cloud console session has expired, sign in to IBM Cloud again first. After a new sign-in the tab stayed blank for about two minutes and then showed the Summary page. Wait for it and do not close the tab.

   ![The dashboard Summary page of a new instance with the Getting Started steps, Health All Healthy, and no protection activity.](../../ibm-brs/tutorials/images/B1-4-dashboard-summary.png)

2. Open **Data Protection > Policies**. A padlock marks the three policies that carry a data lock: **Bronze** (daily, kept and locked 30 days), **Gold** (every 4 hours, 1 week) and **Silver** (every 12 hours, 2 weeks). **Basic** (daily, kept 30 days) has no lock.

   ![The Policies page: Basic with Backup 1d and Retain 30d, and Bronze, Gold and Silver each with a padlock and a DataLock equal to their retention.](../../ibm-brs/tutorials/images/B1-5-default-policies.png)

## Next steps

The instance bills by the GB of backup data stored. Delete the instance when you no longer need it, so that nothing is left to bill.

- Install a connector or a Connector Agent on the Linux server that you want to protect. This installs the software that links the server to the instance.
- Then [Back up Linux files with IBM Cloud Backup and Recovery](back-up-files-on-a-linux-server.md) and [Restore Linux files with IBM Cloud Backup and Recovery](restore-files-to-a-linux-server.md).

## Where these come from

- IBM Cloud Backup and Recovery, about the service: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-about-baas](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-about-baas)
- Creating an instance: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-instance-creation](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-instance-creation)
- DataLock: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-datalock](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-datalock)
- The backup-recovery CLI plug-in: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-backup-recovery-cli-intro](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-backup-recovery-cli-intro)
