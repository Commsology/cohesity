# Recover from a lost Connector Agent in Backup and Recovery

Start a backup while the Connector Agent on a Linux server is down, watch the run wait, then start the agent and see the run finish.

![A run is started while the Connector Agent on a Linux server is stopped, so it waits. When the agent starts, the run finishes.](images/recover-from-a-lost-connector-agent.drawio.svg)

[Download the editable diagram](images/recover-from-a-lost-connector-agent.drawio.svg). Bold labels are what happens on this page. Callout 1 is Linux server Connector Agent stopped. Callout 2 is backup and Recovery instance run waits. Callout 3 is run finishes after agent starts.

By the end of this tutorial you will have:

- a backup run that stayed at `Running` with 0 bytes while the Connector Agent was down;
- the Connector Agent started again and shown as connected;
- the same run finished with the status `Succeeded`;
- the signs in the console that a run is waiting for a lost agent.

This tutorial does not cause the outage on a schedule. [Check Backup and Recovery agents after a server reboot](back-up-a-server-after-a-reboot.md) shows why the agent is down after a Linux reboot.

## Before you begin

- A protection group with a finished full backup, as made by [Back up Linux files with IBM Cloud Backup and Recovery](back-up-files-on-a-linux-server.md). The group's server reaches the service through a Connector Agent.
- The Connector Agent on the server is not running. Stop it with `connector_agent.sh stop`, or reboot the server as in the reboot page.
- The CLI variable `T`, which [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) sets.

The steps use these placeholders. Replace each one once and keep the value.

- `<GROUP_ID>` is the ID of the protection group.
- `<SSH_USER>` and `<LNX_IP>` are a user that can run `sudo` on the server, and its address.

## Terms used in this tutorial

- **Connector Agent:** a small service on the server that connects the backup agent to the service. When it is down, the service cannot reach the server.
- **Protection group:** the set of objects and paths that one policy protects.
- **Run:** one execution of a protection group.
- **`isConnected`:** the field of `connector-agent list` that shows whether the service sees the Connector Agent.
- **`kRegular`:** the run type that the CLI takes for a normal backup run.

## Step 1: Start a run while the agent is down

Start a run of the group. The service accepts it, but cannot send work to the server.

```bash
ibmcloud backup-recovery protection-group-run create --id <GROUP_ID> --run-type kRegular --xibm-tenant-id $T
```

Read the run as in step 2 of the back-up page. The status stayed `Running` with `bytesRead` 0 for 3 minutes. No failure and no message appeared. The group is not damaged by this wait.
<!-- ev: cli-wait -->

In the console route, open **Protection**, open the group's menu, click **Run Now**, keep **Incremental** and click **Run Now**. The group's page shows the run as running with 0 bytes read for 6 minutes.

![Group Details: the incremental run running for 4m 6s with 0 Bytes read and 0/1 objects.](../../ibm-brs/tutorials/images/B7c-1-run-waiting.png)

Open the run. Within 5 minutes the **Backup** tab shows **1 Failed** object, while the only object is still running and its **Message** column is empty. The **Cloud Archive** tab's **Show Activity** says "All backup tasks finished" two minutes after the start, although nothing was read. Neither screen says that the agent is down. The **1 Failed** count is not a final result.

![Run Details, Backup tab: 0 Succeeded, 1 Failed, the server still running with 0 Bytes and no message.](../../ibm-brs/tutorials/images/B7c-2-one-failed.png)

![Archival Task Activity: 1 active tasks remaining, then All backup tasks finished.](../../ibm-brs/tutorials/images/B7c-3-activity.png)

## Step 2: Start the Connector Agent

Start the agent on the server. The service then connects and sends the waiting run to the server.

```bash
ssh <SSH_USER>@<LNX_IP> 'sudo /opt/connector_agent/bin/connector_agent.sh start'
ibmcloud backup-recovery connector-agent list --tenant-id $T --xibm-tenant-id $T --output json | jq -c '.connectorAgents[]|{c:.connectivityStatus.isConnected}'
```

The agent showed `isConnected` true after 89 seconds in the CLI test, and at once in the console test. The run showed `Succeeded` about 3 minutes later in the CLI test and about 2 minutes later in the console test. The CLI run read 0 bytes, because no file had changed. The console run read 2 MiB, and the **Failed** count went back to 0.
<!-- ev: restart -->

The archival start time of the run was the time the agent came back, not the time of the request. The run did not start working until the agent returned.

![Run Details: Succeeded, 1 Succeeded, 0 Failed; the object read 2 MiB, 2 of 508 entities changed.](../../ibm-brs/tutorials/images/B7c-4-succeeded.png)

## Next steps

- A lost connector gives a silent wait, not an error. Watch `connector-agent list` as well as the run status.
- [Run backups on a schedule with IBM Cloud Backup and Recovery](run-backups-on-a-schedule.md): a scheduled backup that starts while the agent is down waits the same way.
- [Read and set up alerts in IBM Cloud Backup and Recovery](set-up-backup-alerts.md) shows that this outage raises no alert.

## Where these come from

- Connector Agent setup: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial)
