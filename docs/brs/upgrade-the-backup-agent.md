# Upgrade the backup agent in IBM Cloud Backup and Recovery

Find the agent versions on your sources, make an agent upgrade task with the CLI, read what it does, and see when the console offers Upgrade Agent.

![The agent versions on sources are listed, an upgrade task is made with the CLI, and its result and the console Upgrade Agent option are read.](images/upgrade-the-backup-agent.drawio.svg)

[Download the editable diagram](images/upgrade-the-backup-agent.drawio.svg). Bold labels are what this page does. Callout 1 is sources with agent versions. Callout 2 is agent upgrade task made with the CLI. Callout 3 is task result and console Upgrade Agent.

By the end of this tutorial you will have:

- the version and upgrade state of each backup agent on your Linux sources;
- an agent upgrade task, created and scheduled;
- the result of that task, read from the task list;
- the place in the console where an upgrade is offered.

An upgrade of an agent that is older than the newest version is not covered. Every agent was already current, and the service gives no way to download an older one. The result in steps 2 and 3 is therefore the result for a current agent.

## Before you begin

- A Linux server registered as a source with a backup agent. [Install a Connector Agent on a Linux server](install-a-connector-agent-on-a-linux-server.md) and [Set up protection for Linux files](set-up-protection-for-linux-files.md) do that.
- The CLI variable `T`, which [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) sets.

The steps use these placeholders. Replace each one once and keep the value.

- `<GUID>` is the GUID of the instance.
- `<IAM_TOKEN>` is a bearer token from `ibmcloud iam oauth-tokens`.
- `<AGENT_ID>` is the agent ID of the source. Step 1 reads it.
- `<NOW_PLUS_90S_USECS>` and `<NOW_PLUS_30MIN_USECS>` are times in microseconds since 1 January 1970: now plus 90 seconds, and now plus 30 minutes.

## Terms used in this tutorial

- **Backup agent:** software on the server that reads the data for a backup.
- **Agent upgrade task:** a request to the service to upgrade chosen agents in a time window.
- **`upgradability`:** the field that says whether an agent can be upgraded. `kCurrent` means the agent is on the newest version.
- **`kIneligible`:** the status of an agent that an upgrade task skipped because it cannot be upgraded.
- **Microseconds:** the unit of the task's schedule times. Take the current time in seconds since 1 January 1970 and multiply by 1,000,000.

## Step 1: Find the agents and their versions

The CLI has no list of agent versions, so call the v1 REST interface. It lists each physical source with its agents, their versions and their upgradability.

```bash
curl -s -H "Authorization: <IAM_TOKEN>" -H "X-IBM-Tenant-Id: $T" \
  "https://<GUID>.eu-de.backup-recovery.cloud.ibm.com/irisservices/api/v1/public/protectionSources?environments=kPhysical" \
  | jq -r '.. | .protectionSource? | select(.physicalProtectionSource.agents) | [.id,.name,(.physicalProtectionSource.agents[]|[.id,.version,.upgradability])] | @json'
```

Each line shows the source ID, its name, and for each agent its ID, version and upgradability. All three agents in the test showed the version `7.3.12_release-20260713_2e7241a2` and `kCurrent`. Use the `eu-de` in the address for an instance in Frankfurt; use your instance's region otherwise.
<!-- ev: versions -->

## Step 2: Make an upgrade task

Make a task for the agent. The schedule times start the task in 90 seconds and give it a window of 30 minutes.

```bash
ibmcloud backup-recovery agent-upgrade-task create --xibm-tenant-id $T --name upgrade-test --description "Upgrade test" \
  --agent-ids <AGENT_ID> --schedule-time-usecs <NOW_PLUS_90S_USECS> --schedule-end-time-usecs <NOW_PLUS_30MIN_USECS>
```

The reply shows a task ID and the status `Scheduled`. The reply carries the name `create_upgrade_task` and the description "Selective agent upgrade via CreateUpgradeTask API", not the name and description you gave.
<!-- ev: create -->

## Step 3: Read the task result

List the tasks until the task has left `Scheduled`.

```bash
ibmcloud backup-recovery agent-upgrade-task list --xibm-tenant-id $T --output json
```

The task showed `Scheduled` until about a minute after its start time. Then the task showed `Failed` and the agent showed `Skipped` with `kIneligible` and the message "The agent entity was marked nonupgradable." The agent process and the installed package did not change.
<!-- ev: result -->

## Step 4: Find Upgrade Agent in the console

Open **Data Protection > Sources**. The **Agents** summary at the top shows **Errors**, **Upgradable** and **Deployed**. It showed 0 errors, 0 upgradable and 4 deployed. Open a physical source's menu, the three dots at the end of its row. **Upgrade Agent** sits between **Refresh** and **Maintenance**, and it was greyed out.

![Sources: Agents 0 Errors, 0 Upgradable, 4 Deployed; a Linux source's menu with Upgrade Agent greyed out.](../../ibm-brs/tutorials/images/B7e-1-upgrade-greyed.png)

The console offers an upgrade only when **Upgradable** is greater than 0. It does not make the task that step 2 makes for an agent that is already current. What **Upgrade Agent** does when it is active was not tested.
<!-- ev: console -->

## Next steps

- When a new agent version is released, install the older agent first, keep its installer, then make the task. This was not run.
- An upgrade of a Windows agent, of the Connector Agent, and a run that starts during an upgrade are not covered.
- [Run backups on a schedule with IBM Cloud Backup and Recovery](run-backups-on-a-schedule.md) is the next page.

## Where these come from

- Connector Agent setup: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial)
