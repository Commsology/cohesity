# Set up IBM Cloud Backup and Recovery for Linux files

Register a Linux server as a source in IBM Cloud Backup and Recovery, create a daily backup policy, and create a paused file-based protection group for `/data`.

![A Linux server is registered as a source. A 7-day policy and a paused protection group for /data are created.](images/set-up-protection-for-linux-files.drawio.svg)

[Download the editable diagram](images/set-up-protection-for-linux-files.drawio.svg). Bold labels are what this page creates in the instance. Callout 1 is registered source. Callout 2 is protection group for /data (paused). Callout 3 is policy: keep 7 days.

By the end of this tutorial you will have:

- the Linux server registered as a source, with the source ID;
- a protection policy that backs up daily and keeps each backup 7 days, with no data lock;
- a file-based protection group for `/data` that is paused, so that only the runs you start happen.

This tutorial does not run a backup. [Back up Linux files with IBM Cloud Backup and Recovery](back-up-files-on-a-linux-server.md) does.

## Before you begin

- You have an instance, and the CLI is set up with the variable `T` that holds the tenant ID with its trailing slash. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) does both.
- A connector or agent is connected, and you have its connection ID. [Install a Data Source Connector on a VPC](install-a-data-source-connector-on-vpc.md) or [Install a Connector Agent on a Linux server](install-a-connector-agent-on-a-linux-server.md) makes one.
- The Linux server runs the backup agent and has a `/data` folder.

The steps use these placeholders. Replace each one once and keep the value.

- `<CONNECTION_ID>` is the ID of the connection. For a connector server, `ibmcloud backup-recovery data-source-connection list` shows it. For a Connector Agent, `ibmcloud backup-recovery connector-agent list` shows it.
- `<SERVER_IP>` is the address of the Linux server.
- `<SOURCE_ID>` is the ID of the registered source. Step 1 returns it.
- `<POLICY_NAME>` and `<GROUP_NAME>` are the names you give the policy and the group.
- `<POLICY_ID>` is the ID of the policy. Step 2 returns it.

## Terms used in this tutorial

- **Source:** a server that you register with the instance. The service reads its data through the backup agent on the server.
- **Connector server:** a Data Source Connector, a virtual server in your VPC that carries the data of many hosts to the service.
- **Connector Agent:** a small service on the host itself. It carries the data of that host and needs no connector server.
- **Connection:** the link between the instance and a connector server or a Connector Agent. Registration names the connection that the source uses.
- **Protection policy:** the rules of a backup: the schedule and how long a backup is kept.
- **Data lock (DataLock):** write-once protection. A locked backup cannot be deleted until the lock ends, not even by an administrator.
- **Protection group:** the set of objects and paths that one policy protects. Here it is the `/data` folder of one server.
- **File-based group:** a group that backs up the files in the paths you name. Its incremental runs read only what changed. A volume-based group reads the whole volume every time.
- **`kPhysical`, `kLinux`, `kHost`, `kFile`:** the values the CLI takes for the environment (a physical server), the host type, the physical type, and the protection type (file-based).
- **`authenticationStatus`:** the field that shows whether the service reached the server. It starts at `Pending` and changes to `Finished`.

## Step 1: Register the server as a source

Register the server so that the service can read its files. The command is the same for a connector server and a Connector Agent.

In the CLI route:

```bash
ibmcloud backup-recovery protection-source register --environment kPhysical --xibm-tenant-id $T \
  --data-source-connection-id <CONNECTION_ID> --physical-params '{"endpoint":"<SERVER_IP>","hostType":"kLinux","physicalType":"kHost"}'
```

The command returns the source ID, with `authenticationStatus` at `Pending`. On a connector server it showed `Finished` 6 seconds later. A registration that ran before the connector had finished joining failed once with "Cannot find a valid connector for tenant". It worked about 2 minutes later. With a Connector Agent the first attempt worked.
<!-- ev: register-cli -->

In the console route:

1. Open **Data Protection > Sources**, click **Register Source**, choose **Physical** and click **Start Registration**. **Connection Type** starts at **Direct**. For a connector server, choose **External Data Source** and pick the connection in **Data Source Connection**. Click **Continue**.

   ![Register Physical Server, step 1: External Data Source chosen and the connection picked.](../../ibm-brs/tutorials/images/B3a-1-register-external.png)

2. Type the server's address in **Hostname or IP Address** and click **Complete**. The console shows "Updated Physical server successfully", and the source shows 99.9 GiB.

   ![Register Physical Server, step 2: the server address in Hostname or IP Address.](../../ibm-brs/tutorials/images/B3a-2-source-address.png)

   ![Sources: one physical source, not protected, 99.9 GiB.](../../ibm-brs/tutorials/images/B3a-3-source-registered.png)
<!-- ev: register-console -->

## Step 2: Create a policy that keeps backups 7 days

Create a policy with a daily incremental schedule and 7 days of retention. It has no data lock, so you can delete its backups when you clean up.

In the CLI route:

```bash
ibmcloud backup-recovery protection-policy create --xibm-tenant-id $T --name <POLICY_NAME> --description "daily, kept 7 days" \
  --backup-policy '{"regular":{"incremental":{"schedule":{"unit":"Days","daySchedule":{"frequency":1}}},"primaryBackupTarget":{"useDefaultBackupTarget":true},"retention":{"unit":"Days","duration":7}}}'
```

The command returns the policy, including `<POLICY_ID>`. `useDefaultBackupTarget` sends the backup to the instance's own storage.
<!-- ev: policy -->

In the console route:

1. Open **Policies** and click **Create Policy**. The dialog opens with a data lock already set: **Retain for** 2 Weeks and **Lock** 2 Weeks.

   ![Create Protection Policy as it opens: Backup every 1 Day, Retain for 2 Weeks, Lock 2 Weeks.](../../ibm-brs/tutorials/images/B3a-4-policy-default-lock.png)

2. Point at the **Lock** field and click the minus sign that appears. The field becomes **+ Add DataLock**. Set **Retain for** to 7 **Days** and click **Create**.

   ![The same dialog with the lock removed: Retain for 7 Days and the + Add DataLock link.](../../ibm-brs/tutorials/images/B3a-5-policy-no-lock.png)

The console saves the policy as "Retain 1w" with no lock. The CLI shows the retention as `{"duration":1,"unit":"Weeks"}`.

![Policies: a daily policy with Backup 1d and Retain 1w, and no lock symbol.](../../ibm-brs/tutorials/images/B3a-6-policy-list.png)
<!-- ev: policy-console -->

## Step 3: Create a paused protection group for /data

Create a file-based group on `/data`. Pause it so that the daily schedule does not start runs you did not ask for.

In the CLI route:

```bash
ibmcloud backup-recovery protection-group create --xibm-tenant-id $T --environment kPhysical --name <GROUP_NAME> \
  --policy-id <POLICY_ID> --is-paused \
  --physical-params '{"protectionType":"kFile","fileProtectionTypeParams":{"objects":[{"id":<SOURCE_ID>,"filePaths":[{"includedPath":"/data","skipNestedVolumes":false}]}],"performSourceSideDeduplication":false}}'
```

`includedPath` is the folder to protect. `skipNestedVolumes` set to `false` includes volumes mounted inside it. `performSourceSideDeduplication` set to `false` leaves deduplication to the service. The data in the test had no hard links.
<!-- ev: group -->

In the console route:

1. Open **Protection**, click **Protect > Physical Server > File-based**. The console offers no volume-based type. Under **Add Objects**, pick **Physical Servers** and tick the server. Type a group name, pick the policy, and click **More Options**.

   ![Add Objects: Physical Servers with the server ticked.](../../ibm-brs/tutorials/images/B3a-7-add-objects.png)

2. Click the pencil on the server's row. **Specify directories** is chosen and **Include Path** is `/`, the whole server. Change it to `/data` and click **Save**.

   ![Options for the server: Specify directories, autofs skipped, Include Path /data.](../../ibm-brs/tutorials/images/B3a-8-include-path.png)

3. Under **Additional Settings**, click **Pause Future Runs**, switch it on, and click the tick. The start time is the moment you open the form, so without the pause the daily schedule runs from now. Click **Protect**.

   ![Additional Settings: Pause Future Runs switched on.](../../ibm-brs/tutorials/images/B3a-9-pause-runs.png)

   ![Protection: a group of type Physical Files with the policy and the status Paused.](../../ibm-brs/tutorials/images/B3a-10-group-paused.png)

The CLI shows the group with `isPaused` true, `kFile`, the path `/data` and source-side deduplication off.
<!-- ev: group-console -->

## Next steps

To remove the group, policy and source, follow [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md).

- [Back up Linux files with IBM Cloud Backup and Recovery](back-up-files-on-a-linux-server.md) runs the first full and incremental backups of this group.

## Where these come from

- Getting started with IBM Cloud Backup and Recovery: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
- Managing policies: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-manage-policies](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-manage-policies)
