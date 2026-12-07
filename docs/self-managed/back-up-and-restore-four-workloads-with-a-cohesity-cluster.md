# Back up and restore four workloads with a Cohesity cluster

Protect Linux files, Windows files, SQL Server and Oracle with a one-node Cohesity 7.4.1 cluster, then damage each workload and restore it from its backup.

By the end of this tutorial you will have:

- three new source servers (Windows files, SQL Server, Oracle) next to an existing Linux file server, each with test data;
- a policy with no DataLock, and four protection groups that run only when you start them;
- a first full backup of each workload, with the data read and the time taken;
- a restore of each workload to its original place, checked against the data before the damage.

![One Cohesity cluster in its own subnet protects four source servers in a second subnet over the agent port 50051. The Windows file server, the SQL Server host and the Oracle host are new. The Linux file server and the cluster exist before this tutorial.](images/back-up-and-restore-four-workloads.drawio.svg)

[Download the editable diagram](images/back-up-and-restore-four-workloads.drawio.svg) to open it in draw.io. Grey items exist before this tutorial. Bold items are created here. The numbers are the callouts:

1. The Windows file server, Windows Server 2022 with 503 test files.
2. The SQL Server host, Windows Server 2022 with SQL Server 2022 Developer and a database `labdb` of 100,000 rows.
3. The Oracle host, RHEL 9.6 with Oracle Database 23ai Free and 100,000 rows.
4. The agent connection on port 50051, which the cluster uses to back up all four servers.

## Before you begin

- A one-node ROBO cluster runs on a bare metal KVM host, with DataProtect 7.4.1 (`7.4.1_release-20260723_91509e0b`). The [foundation set](../foundation/index.md) builds the host, and [Plan a Cohesity Virtual Edition install on RHEL KVM](plan-a-cohesity-virtual-edition-install-on-rhel-kvm.md) explains the install.
- A Linux file server is already a source on the cluster. Its folder `/data/s4a` holds 503 files.
- You can build the three new servers as the foundation set describes: Windows file server, SQL Server host and Oracle host.
- The cluster has no Helios account, so Helios is not part of this tutorial.

The steps use these placeholders. Replace each one once and keep the value.

- `<CLUSTER_IP>` is the address of the Cohesity cluster.
- `<TOKEN>` is an access token for the cluster.
- `<HOST_IP>` is the address of the server you register.
- `<VPC>`, `<ZONE>`, `<SUBNET>`, `<SECURITY_GROUP>`, `<KEY>` and `<RESOURCE_GROUP>` are the names of your VPC, zone, subnet, security group, SSH key and resource group.

## Terms used in this tutorial

- **Source:** a server that you register with the cluster.
- **Agent:** software on a source server that reads its data for the cluster. It listens on TCP 50051.
- **Protection policy:** the schedule and retention of a backup.
- **Protection group:** the objects that one policy protects. A paused group runs only when you start it.
- **DataLock:** a write-once lock on a backup. A policy without it can be deleted at clean-up.
- **Run:** one execution of a protection group.
- **Full backup:** a run that reads every object in the group.
- **`kPhysical`, `kSQL`, `kOracle`:** the API values for a physical server and for the SQL Server and Oracle applications on it.
- **`rpcbind`:** the Linux service that NFS needs. The Oracle backup mounts a view over NFS.
- **Snapshot:** the backup that a run creates. A restore takes the ID of a snapshot.

## Step 1: Build the three servers

Create the servers in a subnet of their own, so that other tests stay untouched. Table 1 lists them. Build each as the foundation set describes. The SQL setup ran as a scheduled task as `SYSTEM`. The Oracle data script runs as the `oracle` user, not as root (`sudo -u oracle`), because as root it fails with `ORA-01017`.

| Server | Image | Content |
|---|---|---|
| Windows file server | Windows Server 2022 | 503 test files |
| SQL Server host | Windows Server 2022 | SQL Server 2022 Developer, database `labdb` with 100,000 rows |
| Oracle host | RHEL 9.6 minimal | Oracle Database 23ai Free, 100,000 rows |
| Linux file server (existing) | RHEL | Folder `/data/s4a` with 503 files |

Table 1. The source servers.

```bash
ibmcloud is instance-create <WIN_NAME> <VPC> <ZONE> bx2-2x8 <SUBNET> --image ibm-windows-server-2022-full-standard-amd64-41 --keys <KEY> --sgs <SECURITY_GROUP> --user-data @userdata.ps1 --resource-group-name <RESOURCE_GROUP>
ibmcloud is instance-create <ORA_NAME> <VPC> <ZONE> bx2-2x8 <SUBNET> --image ibm-redhat-9-6-minimal-amd64-13 --keys <KEY> --sgs <SECURITY_GROUP> --resource-group-name <RESOURCE_GROUP>
```

Repeat the first command for the SQL Server host. SSH answered on the three servers in 5 minutes. The SQL install exited with code 0, and the ISO download took about 20 minutes. Unmask `rpcbind` on the Oracle host before its first backup. The minimal image masks it:

```bash
sudo systemctl unmask rpcbind.socket rpcbind && sudo systemctl enable --now rpcbind.socket rpcbind
```

With `rpcbind` running, the Oracle backup mounted its view at once. The cluster's list of allowed NFS clients was not needed.
<!-- ev: servers -->

## Step 2: Check that the servers reach the cluster

The cluster and the agents need these ports open. Test them from each server. The security group in the test allowed all traffic inside the lab subnets, so no rule was added.

On the Oracle host, check 443, 111, 2049 and 3000 to the cluster. On the Windows servers, check 443, 111, 2049, 445 and 3000. From your workstation, check the agent ports 50051 and 59999 on the Oracle host.

In the test, from the Oracle host to the cluster, ports 443, 111, 2049 and 3000 were open and port 20048 was closed. `showmount -e` worked anyway, and nothing needed port 20048. From the Windows server, ports 443, 111, 2049, 445 and 3000 were all reachable. [Open the ports and plan the network for a Cohesity cluster](open-the-ports-and-plan-the-network-for-a-cohesity-cluster.md) lists every port.

## Step 3: Create a policy with no DataLock

Create a daily policy that keeps backups 3 days and has no DataLock, so the clean-up can delete it. The body is a JSON file, here `pol-s.json`. Use `"full"` for the full-backup setting, not `"fullBackups"`, which the API refused.

```bash
curl -sk -X POST "https://<CLUSTER_IP>/v2/data-protect/policies" -H "Authorization: Bearer <TOKEN>" -H 'Content-Type: application/json' -d @pol-s.json
```

The API answered HTTP 201.

## Step 4: Install the agents and register the servers

Download each agent from the cluster that will use it, never from another cluster. Install the agents, then register the servers.

```bash
curl -sk -H "Authorization: Bearer <TOKEN>" -o agent.rpm "https://<CLUSTER_IP>/irisservices/api/v1/public/physicalAgents/download?hostType=kLinux&pkgType=kRPM"
curl -sk -H "Authorization: Bearer <TOKEN>" -o win-agent.exe "https://<CLUSTER_IP>/irisservices/api/v1/public/physicalAgents/download?hostType=kWindows"
```

The Linux agent was 92,672,654 bytes and the Windows agent 21,896,312 bytes. Install the Windows agent with `/VERYSILENT`, then reboot before the first group runs. On the SQL Server host, wait until the `MSSQLSERVER` service is `Running` after the reboot.

Register each server. SQL Server and Oracle use `applications`. Windows files do not.

```bash
curl -sk -X POST "https://<CLUSTER_IP>/v2/data-protect/sources/registrations" -H "Authorization: Bearer <TOKEN>" -H 'Content-Type: application/json' \
  -d '{"environment":"kPhysical","physicalParams":{"endpoint":"<HOST_IP>","hostType":"kWindows","physicalType":"kHost","applications":["kSQL"],"forceRegister":true}}'
```

The API answered HTTP 201 for each registration. After registering the Oracle host, the database did not appear in the source tree call (`protectionSources?id=<ROOT>`) for several minutes. It still did not appear after the agent log said `Got the DBInfo successfully Num DBs: 1`. `GET /v2/data-protect/search/objects?environments=kOracle` listed it, with the object ID and the UUID in `globalId`.
<!-- ev: register -->

## Step 5: Create the protection groups and run each once

Create one protection group per workload through `/v2/data-protect/protection-groups`, with the policy from step 3. Create every group paused and start each by hand, so the cluster makes no daily runs. Table 2 gives the groups and the first full run of each.

| Workload | Group | First full run | Data |
|---|---|---|---|
| Linux files, `/data/s4a` | `s4a-lin-data` | 10 s | 97 MB read |
| Windows files, `C:\data` | `s4b-win-data` | 11 s | 96 MB read |
| SQL Server `labdb` | `s4c-sql-labdb` | 11 s | 46 MB read |
| Oracle `FREE` | `s4d-ora-free` | 5 min 4 s | 3.7 GB read |

Table 2. The protection groups and the first full run of each.

Check that each run ends with the status `Succeeded`. [Back up Linux files with IBM Cloud Backup and Recovery](../brs/back-up-files-on-a-linux-server.md) shows how to read a run.

## Step 6: Damage each workload and restore it

Each restore test starts with damage, so a pass means data came back. Read the snapshot ID from the object's snapshot list, then start the recovery to the original place.

| Workload | Damage | Restore time | Check | Result |
|---|---|---|---|---|
| Linux files | Delete `docs`, overwrite `b1.bin` | 17 s | 503 of 503 files, hashes match | Pass |
| Windows files | Delete `docs` and `b1.bin` (501 missing) | 11 s | `ok=503 bad=0 missing=0` | Pass |
| SQL Server | Change 20,000 rows, delete 5,000 (95,000 rows left) | 26 s | 100,000 rows, checksum -1838507113 as before | Pass |
| Oracle | Change 20,000 rows, delete 5,000 (95,000 rows left) | 2 min 59 s | 100,000 rows, checksum 214170491984609 as before | Pass |

Table 3. The damage, the restore and the check for each workload.

```bash
curl -sk -X POST "https://<CLUSTER_IP>/v2/data-protect/recoveries" -H "Authorization: Bearer <TOKEN>" -H 'Content-Type: application/json' -d @rec-s4a.json
```

The command restores `/data/s4a` on the Linux server to its original path. `rec-s4a.json` names the snapshot ID and the original location. The first Oracle restore ran on an undamaged database, because the damage step failed on shell quoting. Redo the damage and the restore, and use the second result.
<!-- ev: restores -->

## What differs from a Defender cluster

Nothing in the backup or restore bodies: the engine is the same and the v2 API is the same. This cluster has no vault and no replication, and no Helios claim step. The [Defender set](../defender/index.md) covers those.

## Next steps

Delete the test servers, the groups and the policy when you finish: [Clean up a self-managed Cohesity lab](clean-up-a-self-managed-cohesity-lab.md).

- [Test failures on a self-managed Cohesity cluster](test-failures-on-a-self-managed-cohesity-cluster.md) lists the node-loss, upgrade and second-cluster restore results.
- [Archive Cohesity backups to IBM Cloud Object Storage](archive-cohesity-backups-to-ibm-cloud-object-storage.md) adds an off-cluster copy.

## Where these come from

- Cohesity DataProtect 7.4.1 documentation: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Setup/OpenPorts.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Setup/OpenPorts.htm)
- Cohesity REST API on the cluster, paths `/v2/data-protect/` and `/irisservices/api/v1/public/`, as used in the commands in this tutorial.
