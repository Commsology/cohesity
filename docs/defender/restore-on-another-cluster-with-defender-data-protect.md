# Replicate and restore on a second Data Protect cluster

Replicate Linux file backups from one Defender Data Protect cluster to a second cluster, then restore the files from the copy on the second cluster.

By the end of this tutorial you will have:

- two clusters that list each other as remote clusters, with their storage domains paired;
- a policy and a protection group whose runs replicate to the second cluster;
- a replicated snapshot of `/data/extra` on the second cluster, 5,368,709,120 bytes;
- the folder restored from that copy to a server of the second cluster, with matching checksums.

![A Linux server is protected by the source Data Protect cluster. The two clusters are registered with each other (1). A policy and a group replicate to the second cluster (2). The folder is restored from the copy to a server of the second cluster (3).](images/restore-on-another-cluster.drawio.svg)

[Download the editable diagram](images/restore-on-another-cluster.drawio.svg). Bold labels with numbers are created in this tutorial; the frame holds what earlier tutorials built.

1. The two clusters registered with each other (steps 1 and 3).
2. The policy and the group with a replication target (steps 2 and 4).
3. The restore on the second cluster (step 5).

## Before you begin

- A source cluster runs Data Protect 7.4.1 and protects a Linux server, as in [Back up Linux files with Defender Data Protect](back-up-linux-files-with-defender-data-protect.md). The folder `/data/extra` on that server holds five files of 1 GiB each.
- A second cluster of the same version has a free storage domain and a registered Linux server of its own. The source cluster and the second cluster can reach each other on ports 443 and 11111.
- You have an access token for each cluster. `T` and `B` are the token and address of the source cluster. `RT` and `RB` are the token and address of the second cluster.
- The placeholders are `<SECOND_CLUSTER_IP>`, `<SOURCE_CLUSTER_IP>`, `<ADMIN_PASSWORD>` (the admin password of the cluster that is being registered), `<SECOND_CLUSTER_ID>` (the cluster ID of the second cluster), `<SECOND_CLUSTER_NAME>`, `<POLICY_ID>`, `<GROUP_ID>`, `<SOURCE_SERVER_IP>` (the protected server), `<TARGET_ID>` (the source ID of the second cluster's server) and `<SNAPSHOT_ID>`.

## Terms used in this tutorial

- **Remote cluster:** another Data Protect cluster that this cluster knows, used for replication.
- **Replication:** copying backups from one cluster to another, so that the second cluster holds them.
- **Storage domain:** the pool on a cluster where its backups are kept. Replication needs a pair: a local storage domain and a remote one.
- **View box:** the older name for a storage domain. The API field `viewBoxPairInfo` holds the pair.
- **Protection group and policy:** the group is the set of objects that a policy protects. The policy holds the schedule, the retention and the replication target.

## Step 1: Register the second cluster on the source cluster

Register the second cluster for replication, then add the storage domain pair. Both clusters use storage domain ID 2 here, so the pair maps 2 to 2.

```bash
curl -sk -X POST -H "Authorization: Bearer $T" -H 'Content-Type: application/json' $B/irisservices/api/v1/public/remoteClusters \
  -d '{"remoteIps":["<SECOND_CLUSTER_IP>"],"userName":"admin","password":"<ADMIN_PASSWORD>","purposeReplication":true,"purposeRemoteAccess":false,"compressionEnabled":true}'
```

The call answers HTTP 201. Add the pair with `PUT .../remoteClusters/<SECOND_CLUSTER_ID>` and the same body plus `"viewBoxPairInfo":[{"localViewBoxId":2,"remoteViewBoxId":2}]`.

## Step 2: Make a policy and a group with a replication target

The policy keeps each backup 1 day on the source cluster and sends each run to the second cluster, where it is also kept 1 day. The policy has no DataLock, so it can be deleted later.

```bash
curl -sk -X POST -H "Authorization: Bearer $T" -H 'Content-Type: application/json' $B/v2/data-protect/policies -d '{
 "name":"repl-1d","backupPolicy":{"regular":{"incremental":{"schedule":{"unit":"Days","daySchedule":{"frequency":1}},"retention":{"unit":"Days","duration":1}}}},
 "remoteTargetPolicy":{"replicationTargets":[{"schedule":{"unit":"Runs","frequency":1},"retention":{"unit":"Days","duration":1},
 "targetType":"RemoteCluster","remoteTargetConfig":{"clusterId":<SECOND_CLUSTER_ID>,"clusterName":"<SECOND_CLUSTER_NAME>"}}]}}'
```

The call answers HTTP 201. Then create a paused file group for `/data/extra` on the protected server. Use the group request of the Linux backup tutorial with the new policy ID and the path `/data/extra`.

## Step 3: Register the source cluster on the second cluster

Replication needs each cluster to list the other. Run the registration on the second cluster, with the storage domain pair in the same call.

```bash
curl -sk -X POST -H "Authorization: Bearer $RT" -H 'Content-Type: application/json' $RB/irisservices/api/v1/public/remoteClusters \
  -d '{"remoteIps":["<SOURCE_CLUSTER_IP>"],"userName":"admin","password":"<ADMIN_PASSWORD>","purposeReplication":true,"purposeRemoteAccess":false,"compressionEnabled":true,"viewBoxPairInfo":[{"localViewBoxId":2,"remoteViewBoxId":2}]}'
```

## Step 4: Run the group and check the replication

Run the group with a normal backup run.

```bash
curl -sk -X POST -H "Authorization: Bearer $T" -H 'Content-Type: application/json' $B/irisservices/api/v1/public/protectionJobs/run/<GROUP_ID> -d '{"runType":"kRegular"}'
```

In the run details, look at the replication entry. After both registrations, it moved to `Running` within 12 seconds and ended `Succeeded`. It held 5,368,709,120 bytes logical and sent 5,454,483,250 bytes.

## Step 5: Restore on the second cluster

Find the replicated object on the second cluster, which keeps the source server's name, then restore the folder to a server of the second cluster. The request is the one used in [Restore Linux files to another server with Data Protect](restore-to-another-server-with-defender-data-protect.md), sent to the second cluster.

```bash
curl -sk -H "Authorization: Bearer $RT" "$RB/v2/data-protect/search/protected-objects?searchString=<SOURCE_SERVER_IP>"
curl -sk -X POST -H "Authorization: Bearer $RT" -H 'Content-Type: application/json' $RB/v2/data-protect/recoveries -d '{
 "name":"restore-on-second-cluster","snapshotEnvironment":"kPhysical","physicalParams":{"objects":[{"snapshotId":"<SNAPSHOT_ID>"}],"recoveryAction":"RecoverFiles",
 "recoverFileAndFolderParams":{"filesAndFolders":[{"absolutePath":"/data/extra","isDirectory":true}],"targetEnvironment":"kPhysical",
 "physicalTargetParams":{"restoreToOriginalPaths":false,"alternateRestoreDirectory":"/tmp/restore","overwriteExisting":true,"preserveAttributes":true,"continueOnError":true,"recoverTarget":{"id":<TARGET_ID>}}}}}'
```

The search returns the object and the group that was replicated, with the snapshot ID in `localSnapshotInfo`. The recovery finished with Succeeded in 1 minute 48 seconds. The SHA-256 hashes of the five files on the second cluster's server all matched the originals. The agent on that server wrote the files.

## If it fails

- **The replication shows `Skipped` with "Failed to find remote storage domain mapping".** The storage domain pair is missing. The backup itself still shows Succeeded, and the cluster raises the alert `ProtectionGroupReplicationFailed`. Add the pair as in step 1.
- **The replication stays `Accepted` with no message.** The second cluster does not list the source cluster. In the test it stayed so for 14 minutes. Do step 3.

## Next steps

This page covers a file restore. It does not cover restoring a database on the second cluster, replication through a firewall that opens only port 443, or a second cluster of an older version. Delete the policy and group when you finish, then follow the clean-up page.

- [Upgrade Defender Data Protect from 7.3.2 to 7.4.1](upgrade-ibm-storage-defender-data-protect.md) upgrades a cluster from 7.3.2 to 7.4.1.

## Where these come from

- IBM Storage Defender documentation: [https://www.ibm.com/docs/en/storage-defender](https://www.ibm.com/docs/en/storage-defender)
