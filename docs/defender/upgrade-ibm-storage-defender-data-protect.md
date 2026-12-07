# Upgrade Defender Data Protect from 7.3.2 to 7.4.1

Upgrade a one-node Data Protect cluster from 7.3.2 to 7.4.1 with the web page's own calls, then check that an older backup restores and a new one runs.

By the end of this tutorial you will have:

- the 7.4.1 upgrade package on the cluster, with its hash checked;
- a cluster that reports 7.4.1, after an upgrade that took 15 minutes 18 seconds, with the cluster unreachable for 9 minutes 21 seconds of it;
- a backup made before the upgrade that restores with the same checksum;
- a new backup after the upgrade that read only the changed file.

![A temporary web server on the KVM host serves the package (1). The Data Protect cluster upgrades from 7.3.2 to 7.4.1 (2). A Linux server keeps its 7.3.2 agent. A restore and a new backup check the result (3).](images/upgrade-defender-data-protect.drawio.svg)

[Download the editable diagram](images/upgrade-defender-data-protect.drawio.svg). Bold labels with numbers are created in this tutorial; the frame holds what earlier tutorials built.

1. The package served over HTTP (step 3).
2. The upgrade of the cluster (steps 4 and 5).
3. The restore and the new backup after it (step 6).

## Before you begin

- A one-node cluster runs Data Protect 7.3.2. To build one, follow [Install Data Protect on a bare metal KVM server](install-data-protect-on-a-bare-metal-kvm-server.md) with the 7.3.2 image in the table of step 1.
- A Linux server with the 7.3.2 agent is registered, with a file group on `/data` and a policy that keeps each backup 7 days. The agent comes from the 7.3.2 cluster and needs the packages `lsof` and `wget`. [Back up Linux files with Defender Data Protect](back-up-linux-files-with-defender-data-protect.md) builds this. The test used 3 files of 1 GiB and 5,000 small files, 5,003 files in all.
- A first backup of that group has finished. In the test it wrote 3,312,798,471 bytes.
- You have SSH access to the bare metal host, a cluster access token in the variable `T`, and the files in step 1 on the host.
- The placeholders are `<CLUSTER_IP>`, `<HOST_IP>` (the address of the KVM host on the private network), `<SSH_USER>`, `<SOURCE_ID>` (the source ID of the Linux server), `<GROUP_ID>` and `<SERVER_IP>`.

## Terms used in this tutorial

- **Upgrade package:** a `.tar.gz` file that the cluster installs to move to a new version.
- **Pre-check:** a test that the cluster runs before an upgrade to find problems.
- **Increment:** a backup that reads only what changed since the last backup.
- **Agent:** the service on the Linux server. The cluster does not upgrade it.
- **`currentOperation`:** the field of `GET /v2/clusters/status` that shows `Upgrade` while an upgrade runs and `None` when it ends.

## Step 1: Get the files

The Cohesity downloads page needs a support sign-in. The file links do not: all three answered HTTP 200 with no login. The 7.4.1 package is the IBM image `M16MTEN`. A smaller package named "minimal" also exists and was not used.

| File | Link, after `https://www.downloads.cohesity.com/artifacts/` | Bytes | SHA-256 |
|---|---|---|---|
| 7.3.2 ROBO KVM image | `7.3.2/20260129-222510/release_full/vm_robo_image_kvm/cohesity-kvm-robo-7.3.2_release-20260123_529553a9.qcow2` | 43,028,381,696 | `cb635617c76a76d73b44dbbe80d0e48eef9130ec56c45a9be0ae90479b371796` |
| 7.3.2 install script | `7.3.2/20260129-222510/release_full/vm_robo_image_kvm/kvm_install.sh` | 16,343 | `a621295d…eba1e8` (the same as the 7.4.1 script) |
| 7.4.1 upgrade package | `7.4.1/20260723-171657/release_full/tar/cohesity-7.4.1_release-20260723_91509e0b.tar.gz` | 12,894,914,873 | `974800eed9b26c7c3ce3b4cff52f1be6cac221edf8318b03f35df601da5a04ce` |

Table 1. The files of the upgrade.

Download the package to the bare metal host, for example in `/cohesity/images`, and compare its size and SHA-256 with the table. The 43 GB image took about 45 minutes to download and the 12.9 GB package 10 minutes.

## Step 2: Record the state before the upgrade

Read the cluster's version and the source's status, so that you can compare afterwards.

```bash
curl -sk -H "Authorization: Bearer $T" https://<CLUSTER_IP>/irisservices/api/v1/public/cluster | jq -r '.clusterSwVersion'
```

The version printed is the 7.3.2 build. Also hash the data on the server, as in [Restore Linux files to another server with Data Protect](restore-to-another-server-with-defender-data-protect.md) step 4. The test's hash covered 5,003 files.

## Step 3: Serve the package to the cluster

The cluster can fetch the package from a web address, within two limits: the address must be plain HTTP that the cluster can reach without signing in, and the file name must start with `cohesity`. IBM's guide uploads it in the web page instead, under **Settings**, **Software Update**, **Upgrade**. The calls in this step are the ones the web page makes. The cluster refused a pre-signed Cloud Object Storage link with "Forbidden: Access to this resource is restricted", and it needs a file name that starts with `cohesity`. So serve one file over plain HTTP from the host, on its private address only. A hard link keeps the original name.

```bash
sudo mkdir -p /cohesity/serve && sudo ln /cohesity/images/cohesity-7.4.1_release-20260723_91509e0b.tar.gz /cohesity/serve/
sudo python3 -m http.server 8080 --bind <HOST_IP> --directory /cohesity/serve
```

In a second session, tell the cluster to download the package.

```bash
curl -sk -X PUT -H "Authorization: Bearer $T" -H 'Content-Type: application/json' https://<CLUSTER_IP>/v2/clusters/softwares \
  -d '{"operationType":"DownloadUpgradePackage","upgradeParams":{"packageUrl":{"url":"http://<HOST_IP>:8080/cohesity-7.4.1_release-20260723_91509e0b.tar.gz"}}}'
```

The call answers HTTP 202. In the test, `GET /v2/clusters/packages` listed the package as `Available` 10 minutes later, with a matching `sha256` and `isDowntimeRequired` set to `false`. Stop the web server and delete the hard link once the package is `Available`.

## Step 4: Run the pre-check

Ask the cluster to assess the update in its `Pre` phase, then read the status.

```bash
curl -sk -X PUT -H "Authorization: Bearer $T" -H 'Content-Type: application/json' https://<CLUSTER_IP>/v2/clusters/softwares \
  -d '{"operationType":"AssessSoftwareUpdate","assessSoftwareUpdateParams":{"packageType":"Upgrade","versionName":"7.4.1_release-20260723_91509e0b","phase":"Pre"}}'
curl -sk -H "Authorization: Bearer $T" "https://<CLUSTER_IP>/v2/clusters/operation-status?operationTypes=AssessSoftwareUpdate"
```

The pre-check reported Success within 20 seconds.

## Step 5: Start the upgrade and wait

`abortOnPreChecksFailure` stops the upgrade if a pre-check fails.

```bash
curl -sk -X PUT -H "Authorization: Bearer $T" -H 'Content-Type: application/json' https://<CLUSTER_IP>/v2/clusters/softwares \
  -d '{"operationType":"Upgrade","upgradeParams":{"versionName":"7.4.1_release-20260723_91509e0b","abortOnPreChecksFailure":true}}'
```

The call answers HTTP 202. Read `GET /v2/clusters/status` every 15 seconds. Table 2 shows the test.

| Minutes into the upgrade | What the status showed |
|---|---|
| 0 | The upgrade was accepted. The API stayed up and already printed the target version while `currentOperation` was `Upgrade`. |
| 4 min 21 s | The web page and the API stopped answering. |
| 13 min 42 s | The web page and the API answered again, with `currentOperation` still `Upgrade`. That is 9 minutes 21 seconds out. |
| 15 min 18 s | `currentOperation` was `None`. |

Table 2. The upgrade of a one-node cluster.

## Step 6: Check the cluster, then restore and back up

Read the cluster again, then check the source, the restore and the next backup.

```bash
curl -sk -H "Authorization: Bearer $T" https://<CLUSTER_IP>/irisservices/api/v1/public/cluster | jq -r '.clusterSwVersion'
```

The cluster showed the 7.4.1 build and one node. Source `<SOURCE_ID>` showed `kFinished`. The agent stayed at 7.3.2 and worked, and the group, policy and snapshot were still there. The only alert was `LowReplicationFactor`, which a one-node cluster always raises. The cluster offers an agent upgrade through `autoAgentUpgrade`, which the test did not use.

Restore the snapshot made before the upgrade to a folder on the server, with the request in the restore tutorial linked in step 2. It finished in 92 seconds with 5,003 files, and the hash matched the one from before the upgrade. Then change one file of 512 MiB and run the group. The run finished with Succeeded in 34 seconds and read 536,870,912 bytes, only the changed file, so the increment built on the old snapshot. A restore of that snapshot gave 5,004 files with a hash that equals the source.

## Next steps

This page covers a one-node cluster. It does not cover a multi-node cluster, an agent upgrade, an upgrade through the Data Management Service, an upgrade while a backup runs or a revert. A cluster that is already on 7.4.1 needs no upgrade. Delete the extra cluster and servers with the clean-up page.

- [Clean up a Defender Data Protect lab on IBM Cloud](clean-up-a-defender-data-protect-lab.md) removes the cluster, the servers and the rest in an order that works.

## Where these come from

- Cohesity downloads: [https://downloads.cohesity.com/downloads](https://downloads.cohesity.com/downloads)
- Cohesity artifact links: [https://www.downloads.cohesity.com/artifacts/](https://www.downloads.cohesity.com/artifacts/)
