# Run backups on a schedule with IBM Cloud Backup and Recovery

Give a protection group a policy that runs every 5 minutes, switch on its schedule, watch runs start by themselves, and put the group back.

![A 5-minute policy is attached to a protection group, its schedule is switched on, runs start by themselves, and the original policy is put back.](images/run-backups-on-a-schedule.drawio.svg)

[Download the editable diagram](images/run-backups-on-a-schedule.drawio.svg). Bold labels are what this page creates. Callout 1 is 5-minute policy. Callout 2 is protection group schedule on. Callout 3 is runs that start by themselves.

By the end of this tutorial you will have:

- a protection policy that backs up every 5 minutes and keeps each backup 1 day;
- a protection group that runs by itself on that policy;
- three scheduled runs, with their start times and the amount each read;
- the group back on its original policy and paused, and the test policy deleted.

This tutorial does not cover blackout windows, a daily or weekly schedule over a real day, or retention expiry. A 5-minute policy is for testing only.

## Before you begin

- A paused protection group with a finished full backup, as made by [Back up Linux files with IBM Cloud Backup and Recovery](back-up-files-on-a-linux-server.md), and the CLI variable `T` from [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md).
- The group's Connector Agent is running. A run that starts while it is down waits ([Recover from a lost Connector Agent in Backup and Recovery](recover-from-a-lost-connector-agent.md)).

The steps use these placeholders. Replace each one once and keep the value.

- `<GROUP_ID>`, `<GROUP_NAME>` and `<SOURCE_ID>` are the ID and name of the group and the source ID of its server.
- `<ORIGINAL_POLICY_ID>` is the ID of the policy the group uses now. `<POLICY_ID_5MIN>` is the ID of the new policy.
- `<SSH_USER>` and `<SERVER_IP>` are a user that can run `sudo` on the server, and its address.

## Terms used in this tutorial

- **Protection policy:** the rules of a backup: the schedule and how long a backup is kept.
- **Protection group:** the set of objects and paths that one policy protects. A paused group does not run on a schedule.
- **Incremental run:** a run that reads only what changed since the last run.
- **Retention:** how long the service keeps a backup before it expires.
- **Lock:** a data lock period that a policy adds to its backups. The dialog does not accept a lock longer than the retention.
- **Start window:** the time of day a daily policy starts runs. A policy with a schedule in minutes has none.

## Step 1: Create a 5-minute policy

Create a policy with an incremental schedule of every 5 minutes and a retention of 1 day. `unit` and `frequency` set the schedule, and `useDefaultBackupTarget` keeps the instance's own storage as the target.

```bash
ibmcloud backup-recovery protection-policy create --xibm-tenant-id $T --name every-5min --description "Test policy" \
  --backup-policy '{"regular":{"incremental":{"schedule":{"unit":"Minutes","minuteSchedule":{"frequency":5}}},"primaryBackupTarget":{"useDefaultBackupTarget":true},"retention":{"unit":"Days","duration":1}}}'
```

The command creates the policy. In the console, open **Policies** and click **Create Policy**. Name it `every-5min`. Set **Backup every** to `5` and the unit to **Minutes**. The unit list has Minutes, Hours, Days, Week and Month. Set **Retain for** to `1` **Day**. The dialog adds a **Lock** of 2 Weeks, then says "Maximum value is 0". Remove the lock with the minus button that appears when you hover over it. Click **Create**. The console shows "Protection Policy created", and the list shows Backup 5m, Retain 1d.

![Create Protection Policy: Backup every 5 Minutes, Retain for 1 Day, the lock removed.](../../ibm-brs/tutorials/images/B7d-1-policy-5min.png)

## Step 2: Switch the group to the new policy and run it

Add a 2 MB file on the server first, so that the first run has something to read.

```bash
ssh <SSH_USER>@<SERVER_IP> 'sudo bash -c "head -c 2M /dev/urandom > /data/big/sched1.bin"'
```

Update the group with the new policy and without `--is-paused`. The update takes the same object list as the create. The group runs on its schedule from the update.

```bash
ibmcloud backup-recovery protection-group update --id <GROUP_ID> --xibm-tenant-id $T --environment kPhysical --name <GROUP_NAME> --policy-id <POLICY_ID_5MIN> \
  --physical-params '{"protectionType":"kFile","fileProtectionTypeParams":{"objects":[{"id":<SOURCE_ID>,"filePaths":[{"includedPath":"/data","skipNestedVolumes":false}]}],"performSourceSideDeduplication":false}}'
```

In the console, open the group's menu in **Protection** and click **Edit**. Pick the new policy under **Policy**. **Start Time** changes to **Not Applicable**. Under **Additional Settings**, click the **Pause Future Runs** row and switch it off. Click **Save**. The console shows "Protection Group successfully updated".

![Edit Protection: policy every-5min, Every 5 minutes, Retain 1 day; Start Time Not Applicable.](../../ibm-brs/tutorials/images/B7d-2-group-policy.png)

## Step 3: Read the scheduled runs

Open the group's **Runs**, or list the runs as in step 2 of the back-up page. The first run started seconds after the update and read the new 2 MB file. Later runs read nothing, because nothing changed.

| Route | Run | Start after the previous run | Read |
|---|---|---|---|
| CLI | 1 | 15 seconds after the update | 2.1 MB |
| CLI | 2 | 4 min 4 s | 0 |
| CLI | 3 | 4 min 7 s | 0 |
| Console | 1 | seconds after the save | 2 MiB |
| Console | 2 | 4 min 46 s | 0 |
| Console | 3 | 4 min 53 s | 0 |

Table 1. Scheduled runs of the 5-minute policy.

The gaps were under 5 minutes in both routes. The group still showed a start window of 02:00 America/Los_Angeles after the CLI update, but the runs did not wait for it.
<!-- ev: runs -->

![Group Details: the group on the 5-minute policy, with incremental runs at 2:16pm, 2:21pm and 2:25pm.](../../ibm-brs/tutorials/images/B7d-3-scheduled-runs.png)

## Step 4: Put the group back

Pause the group on its original policy first, then delete the test policy, so that the group does not use a policy that is gone.

```bash
ibmcloud backup-recovery protection-group update ... --policy-id <ORIGINAL_POLICY_ID> --is-paused ...
ibmcloud backup-recovery protection-policy delete --id <POLICY_ID_5MIN> --xibm-tenant-id $T --force
```

Give the same object list as in step 2 where the command shows `...`. In the console, **Edit** the group, pick the original policy, switch **Pause Future Runs** on and click **Save**. Then open the test policy's menu in **Policies**, click **Delete** and confirm. `protection-group list` shows the group paused on the original policy, and the console shows "Protection Policy deleted". No run started after the save. The **Policies** list showed the old group count until the page was reloaded.
<!-- ev: restore -->

## Next steps

- [Read and set up alerts in IBM Cloud Backup and Recovery](set-up-backup-alerts.md) shows which events raise an alert.
- Delete the instance when you no longer need it, so that nothing is left to bill.

## Where these come from

- Managing policies: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-manage-policies](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-manage-policies)
