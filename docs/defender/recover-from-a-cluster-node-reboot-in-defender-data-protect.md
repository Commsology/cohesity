# Recover from a cluster node reboot in Defender Data Protect

Reboot the single node of a Defender Data Protect cluster, wait for the web page and v2 API, and check that groups, snapshots and sources are intact.

By the end of this tutorial you will have:

- a cluster whose web page and v2 API answer again after the reboot;
- five protection groups still paused, four snapshots still listed and the sources still registered;
- a backup and a restore that finished after the reboot, including a restore from a snapshot made before it.

![A Data Protect cluster runs as a guest on a bare metal server and protects three sources. The guest is rebooted (1) and the groups, snapshots and sources are checked (2).](images/reboot-the-cluster-node.drawio.svg)

[Download the editable diagram](images/reboot-the-cluster-node.drawio.svg). Bold labels with numbers are created in this tutorial; the frame holds what earlier tutorials built.

1. The reboot of the cluster guest (step 2).
2. The checks before and after (steps 1 and 3).

## Before you begin

- A one-node Data Protect cluster 7.4.1 runs as a KVM guest on a VPC bare metal server, as built in [Install Data Protect on a bare metal KVM server](install-data-protect-on-a-bare-metal-kvm-server.md). Three sources are registered with five protection groups, all paused, as in the backup tutorials from [Back up Linux files with Defender Data Protect](back-up-linux-files-with-defender-data-protect.md) onward.
- You have SSH access to the bare metal host, and a cluster access token in the variable `T`. The variable `B` holds the cluster address.
- The placeholders are `<SSH_USER>` (a user on the host that can run `sudo`), `<HOST_IP>` (the bare metal host), `<GUEST_NAME>` (the KVM guest that is the cluster node) and `<CLUSTER_IP>`. The variable `T` must be a fresh token after the reboot.

## Terms used in this tutorial

- **Node:** one server of a Data Protect cluster. Here the cluster has one node, a KVM guest.
- **v2 API:** the REST calls under `/v2/data-protect/`. The web page answers before this API does.
- **`NodeRebooted`:** the alert that the cluster raises after a node restarts.
- **`LowReplicationFactor`:** an alert that a one-node cluster raises all the time, because it cannot keep two copies of the data.

## Step 1: Record the state before the reboot

List the groups and their paused flag, and count the snapshots of one source, so that you can compare afterwards.

```bash
curl -sk -H "Authorization: Bearer $T" $B/v2/data-protect/protection-groups | jq -r '.protectionGroups[]|[.name,.isPaused]|@tsv'
curl -sk -H "Authorization: Bearer $T" $B/v2/data-protect/objects/<SOURCE_ID>/snapshots | jq '.snapshots|length'
```

The first command lists five groups, all paused. The second printed 4 in the test.

## Step 2: Reboot the guest and wait

`virsh reboot` asks the guest for a clean shutdown and start. The loop waits until the web page answers HTTP 200.

```bash
ssh <SSH_USER>@<HOST_IP> 'sudo virsh reboot <GUEST_NAME>'
until [ "$(curl -sk -m 4 -o /dev/null -w '%{http_code}' https://<CLUSTER_IP>/)" = 200 ]; do sleep 5; done
```

`virsh` printed `Domain '<GUEST_NAME>' is being rebooted`. The web page went down at once and answered again 197 seconds later. A login at 3 minutes 50 seconds worked, but the first v2 API call returned no `protectionGroups` key. It worked about 80 seconds later. Wait for the v2 API, not only the web page. In all, the API worked about 5 minutes after the command.

## Step 3: Check the cluster

Repeat the commands of step 1 and look at the sources and alerts. The five groups were still paused, the four snapshots were still listed and the three sources showed `kFinished` in `authenticationStatus`. The cluster raised the alert `NodeRebooted`. The three `LowReplicationFactor` alerts were there before the test.

Then run a backup of a group. It finished with Succeeded in under 40 seconds and read 0 bytes, because nothing had changed. Finally restore one file from a snapshot made before the reboot, with the request in [Restore Linux files to another server with Data Protect](restore-to-another-server-with-defender-data-protect.md). It finished in 11 seconds and the file's SHA-256 hash matched the one taken before.

## Next steps

This page covers a clean reboot of the guest. It does not cover a power cut (`virsh destroy`), a reboot during a backup or a reboot of the bare metal host.

- [Restore on another cluster with Defender Data Protect](restore-on-another-cluster-with-defender-data-protect.md) copies backups to a second cluster.

## Where these come from

- IBM Storage Defender documentation: [https://www.ibm.com/docs/en/storage-defender](https://www.ibm.com/docs/en/storage-defender)
