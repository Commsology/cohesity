# Check a Linux server after a reboot in Defender Data Protect

Reboot a Linux server that Defender Data Protect protects, then check that its agent, data disk and registration return and that the next backup runs.

By the end of this tutorial you will have:

- a rebooted Linux server whose Cohesity agent is enabled and active, with `/data` mounted;
- a source that the cluster still reports as registered;
- a backup run that finished after the reboot.

![The Data Protect cluster protects a Linux server. The server is rebooted (1), its agent starts again by itself (2), and the cluster runs a backup of /data (3).](images/reboot-a-source-server.drawio.svg)

[Download the editable diagram](images/reboot-a-source-server.drawio.svg). Bold labels with numbers are created in this tutorial; the frame holds what earlier tutorials built.

1. The reboot of the server (step 1).
2. The agent and the data disk after the reboot (step 2).
3. The registration and the next backup (steps 3 and 4).

## Before you begin

- A Linux server with the agent installed is registered on the cluster, and a file group protects its `/data` folder. [Back up Linux files with Defender Data Protect](back-up-linux-files-with-defender-data-protect.md) builds this.
- The server runs RHEL 9.6 with the 7.4.1 agent.
- You have SSH access with `sudo`, and a cluster access token in the variable `T`. The variable `B` holds the cluster address.
- The placeholders are `<SERVER_IP>` (the server's address), `<SSH_USER>` (a user that can run `sudo`), `<SOURCE_ID>` (the source ID of the server on the cluster) and `<GROUP_ID>` (the ID of its protection group).

## Terms used in this tutorial

- **Agent:** the service `cohesity-agent` on the server. It reads the files and sends them to the cluster.
- **Source ID:** the number the cluster gives a server when you register it.
- **`authenticationStatus`:** the field of the source's registration that shows whether the cluster can sign in to the agent. `kFinished` means it can.

## Step 1: Reboot the server

Restart the server with `systemctl`. The reboot stops the agent and unmounts `/data`.

```bash
ssh <SSH_USER>@<SERVER_IP> 'sudo systemctl reboot'
```

SSH answered again about 30 seconds later.

## Step 2: Check the agent and the data disk

Wait about 30 more seconds, then check three things: the agent starts at boot (`is-enabled`), the agent runs (`is-active`) and the `/data` disk is mounted (the count of mount lines).

```bash
ssh <SSH_USER>@<SERVER_IP> 'systemctl is-enabled cohesity-agent; systemctl is-active cohesity-agent; mount | grep -c " /data "'
```

```text
enabled
active
1
```

## Step 3: Check the registration

Ask the cluster for the registration of the source.

```bash
curl -sk -H "Authorization: Bearer $T" "$B/irisservices/api/v1/public/protectionSources/registrationInfo?ids=<SOURCE_ID>" | jq '.rootNodes[0].registrationInfo.authenticationStatus'
```

```text
"kFinished"
```

## Step 4: Run a backup

Run the protection group. The run type `kRegular` is a normal backup run.

```bash
curl -sk -X POST -H "Authorization: Bearer $T" -H 'Content-Type: application/json' $B/irisservices/api/v1/public/protectionJobs/run/<GROUP_ID> -d '{"runType":"kRegular"}'
```

The run finished with status Succeeded in 18 seconds and read 0 bytes, because no file had changed since the last backup.

## Next steps

This page covers a reboot while no backup runs. It does not cover a reboot during a backup or a Windows server. To see what happens when only the agent stops during a run, go to the next page.

- [Recover from a stopped agent in Defender Data Protect](recover-from-a-stopped-agent-in-defender-data-protect.md) stops the agent in the middle of a backup.

## Where these come from

- IBM Storage Defender documentation: [https://www.ibm.com/docs/en/storage-defender](https://www.ibm.com/docs/en/storage-defender)
