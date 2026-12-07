# Recover from a stopped agent in Defender Data Protect

Stop the agent of a Linux server during a Defender Data Protect backup, read how the cluster reports the run, find the skipped file and run the backup again.

By the end of this tutorial you will have:

- a backup run that ended as `SucceededWithWarning` after the agent stopped;
- a restore that shows which file the interrupted run did not save;
- a second run that saved the missing file, with no message.

![The Data Protect cluster runs a backup of a Linux server. The agent is stopped one minute into the run (1). The run ends with a warning (2). After the agent starts again, the next run saves the missing file (3).](images/stop-the-agent-during-a-backup.drawio.svg)

[Download the editable diagram](images/stop-the-agent-during-a-backup.drawio.svg). Bold labels with numbers are created in this tutorial; the frame holds what earlier tutorials built.

1. The agent stopped during the run (step 2).
2. The run that ends with a warning (step 3).
3. The run that saves the missing file (step 5).

## Before you begin

- A Linux server with the 7.4.1 agent is registered, and a file group protects `/data`. [Back up Linux files with Defender Data Protect](back-up-linux-files-with-defender-data-protect.md) builds this.
- You have SSH access with `sudo`, and a cluster access token in the variable `T`. The variable `B` holds the cluster address.
- The placeholders are `<SERVER_IP>`, `<SSH_USER>` and `<GROUP_ID>`.

## Terms used in this tutorial

- **Agent:** the service `cohesity-agent` on the server. It reads the files and sends them to the cluster.
- **`SucceededWithWarning`:** a run status. The run finished and saved most of the data, but it reports a problem.
- **Skipped file:** a file that the run could not read. The warning counts such files and does not name them.

## Step 1: Add new data

Add five files of 1 GiB each. A run reads only changed files. In the test, a first attempt took 18 seconds and read 0 bytes because nothing had changed, so it tested nothing.

```bash
ssh <SSH_USER>@<SERVER_IP> 'sudo mkdir -p /data/extra; for i in 1 2 3 4 5; do sudo dd if=/dev/urandom of=/data/extra/f$i bs=1M count=1024 status=none; done'
```

## Step 2: Start a run, then stop the agent

Start a run, wait about one minute, then stop the agent service on the server.

```bash
curl -sk -X POST -H "Authorization: Bearer $T" -H 'Content-Type: application/json' $B/irisservices/api/v1/public/protectionJobs/run/<GROUP_ID> -d '{"runType":"kRegular"}'
ssh <SSH_USER>@<SERVER_IP> 'sudo systemctl stop cohesity-agent'
```

The first command answers with no body. The second prints nothing.

## Step 3: Read the result of the run

Watch the run in the console, or list it through the API. The run stayed `Running` for 5 minutes and then ended as `SucceededWithWarning`, not as a failure. The only message was `[1-10-16] Number of files skipped due to errors 1`. It read 4,844,421,120 bytes and wrote 4,863,191,743.

## Step 4: Find the missing file

Restore `/data/extra` from the snapshot of that run and compare the files with the originals. Use the restore request in [Restore Linux files to another server with Data Protect](restore-to-another-server-with-defender-data-protect.md), with `/data/extra` as the path.

The restore returned `f1`, `f2`, `f3` and `f5` with the right checksums. `f4` was missing. Nothing in the run named it, so the comparison is the only way to find it.

## Step 5: Start the agent and run again

Start the agent, then run the group again. The next run saves what the interrupted run skipped.

```bash
ssh <SSH_USER>@<SERVER_IP> 'sudo systemctl start cohesity-agent'
curl -sk -X POST -H "Authorization: Bearer $T" -H 'Content-Type: application/json' $B/irisservices/api/v1/public/protectionJobs/run/<GROUP_ID> -d '{"runType":"kRegular"}'
```

The next run ended `Succeeded` with no message. It read exactly 1,073,741,824 bytes, which is `f4`.

## Next steps

The cluster does not report an interrupted run as failed, and the warning does not name the file. A check that looks only for failed runs misses the gap until the next run. Look for `SucceededWithWarning` as well. This page does not cover an agent that stays stopped for longer than one run, a network cut, or a database agent such as SQL Server or Oracle.

- [Recover from a cluster node reboot in Defender Data Protect](recover-from-a-cluster-node-reboot-in-defender-data-protect.md) reboots the cluster itself.

## Where these come from

- IBM Storage Defender documentation: [https://www.ibm.com/docs/en/storage-defender](https://www.ibm.com/docs/en/storage-defender)
