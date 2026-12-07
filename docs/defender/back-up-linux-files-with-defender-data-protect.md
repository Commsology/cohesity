# Back up Linux files with Defender Data Protect

Register a Linux server with a Defender Data Protect cluster, create a daily policy and a file group for `/data`, and run the first backup.

By the end of this tutorial you will have:

- a Linux server with about 19 GiB of test data in 181,552 files under `/data`, and a list of every file's SHA-256 hash;
- the Data Protect agent installed on the server and the server registered as a source;
- a daily policy and a paused file group for `/data`;
- a finished first backup.

This tutorial does not restore anything. [Restore Linux files with Defender Data Protect](restore-linux-files-with-defender-data-protect.md) does.

![A Linux source server with a data volume mounted on /data (1) sends its files, through the agent, to a policy named local-daily and a file group named local-src-data on the Data Protect cluster (2).](images/back-up-linux.drawio.svg)

[Download the editable diagram](images/back-up-linux.drawio.svg). The grey frame is the cluster built earlier. Bold labels are created in this tutorial.

1. The source server with its data volume, test data, agent and registration (steps 1 to 3).
2. The policy and the file group, and the first run (steps 4 and 5).

## Before you begin

- You finished [Install Data Protect on a bare metal KVM server](install-data-protect-on-a-bare-metal-kvm-server.md). The cluster answers at `<CLUSTER>`. Calls to its API carry the access token in `T`, which you get as in step 6 of that tutorial.
- The source server goes in the same zone as the cluster. The placeholders are `<VPC_NAME>`, `<ZONE>`, `<SUBNET_NAME>`, `<SSH_KEY>`, `<SG_NAME>`, `<RESOURCE_GROUP>` and `<RHEL_IMAGE>`, a Red Hat Enterprise Linux 9.6 minimal image from `ibmcloud is images`.
- The group commands name a storage domain by its ID. The cluster built in the previous tutorial used ID 2. Use the ID of your own storage domain.

## Terms used in this tutorial

- **Source:** a server that you register with the cluster so that it can protect its data.
- **Agent:** software on the source server that reads its files and sends them to the cluster. The cluster serves the Linux agent itself, as an RPM package.
- **`kPhysical`:** the environment type that the cluster gives a server that is not a virtual machine under a registered hypervisor. A VPC virtual server registered with an agent counts as `kPhysical`.
- **File group (`kFile`):** a protection group that backs up the files under the paths you name.
- **Policy:** the schedule and retention of a backup. The `local-daily` policy runs once a day, keeps a backup for 1 day and locks it in `Compliance` mode for 1 day.
- **Storage domain:** the place on the cluster where backups are stored.
- **Paused group:** a group that does not run on its schedule. Only the runs you start happen.
- **Manifest:** a file that lists a SHA-256 hash for every file. You compare it with the restored data in the restore tutorial.

## Step 1: Create the source server and its data volume

Create a virtual server in the cluster's zone and attach a 100 GB volume. The test data goes on the volume, so that it is not on the boot disk. `--auto-delete true` deletes the volume with the server.

```bash
ibmcloud is instance-create <SOURCE_NAME> <VPC_NAME> <ZONE> bx2-4x16 <SUBNET_NAME> --image <RHEL_IMAGE> \
  --keys <SSH_KEY> --pnac-vni-sgs <SG_NAME> --resource-group-name <RESOURCE_GROUP>
ibmcloud is volume-create <SOURCE_NAME>-data 10iops-tier <ZONE> --capacity 100 --resource-group-name <RESOURCE_GROUP>
ibmcloud is instance-volume-attachment-add src-data <SOURCE_NAME> <SOURCE_NAME>-data --auto-delete true
```

Check that the instance is `running` and note its address as `<SOURCE_IP>`.

## Step 2: Fill `/data` with test data and record a manifest

Format the volume, mount it on `/data` and fill it with files. The data in this tutorial held four sets: 10 files of 1 GiB from `/dev/urandom`, 10 log files of 200 MiB of generated lines, copies of `/usr/lib` and `/usr/share` (about 6.8 GB), and 20,000 files of 4 to 64 KiB. Use your own data if you prefer. Then write the manifest, sorted by path.

```bash
sudo mkfs.xfs /dev/<DATA_DEVICE>
sudo mkdir -p /data && sudo mount /dev/<DATA_DEVICE> /data
cd /data && sudo find . -type f -print0 | sort -z | xargs -0 -P4 -n50 sha256sum | sort -k2 > /root/manifest-pre.sha256
```

`<DATA_DEVICE>` is the device of the attached volume (it was `/dev/vdd`). Mount the volume by UUID in `/etc/fstab` so that it survives a reboot. The data held 181,552 files and 20,431,638,786 bytes (19.0 GiB), and the manifest had 181,552 lines. Copy the manifest off the server, so that you can compare restored data with it later.

## Step 3: Install the agent and register the server

The cluster serves its Linux agent. Download it from the cluster, install it on the server, then register the server. `--nogpgcheck` is needed because the package is not signed with a key that `dnf` knows.

```bash
curl -sk -H "Authorization: Bearer $T" -o agent.rpm "https://<CLUSTER>/irisservices/api/v1/public/physicalAgents/download?hostType=kLinux&pkgType=kRPM"
sudo dnf install -y --nogpgcheck ./agent.rpm
curl -sk -X POST https://<CLUSTER>/irisservices/api/v1/public/protectionSources/register -H "Authorization: Bearer $T" -H 'Content-Type: application/json' \
  -d '{"environment":"kPhysical","endpoint":"<SOURCE_IP>","hostType":"kLinux","physicalType":"kHost"}'
```

Copy `agent.rpm` to the server and run the install there. The file was 92,672,654 bytes. After the install the agent listened on ports 50051 and 59999. The registration returned the source with its `id`, its `name` (the server's address) and `"environment":"kPhysical"`. Note the `id` as `<SOURCE_ID>`.

## Step 4: Create the policy and the file group

Create a policy that runs daily with the DataLock from [Configure IBM Storage Defender Data Protect](configure-ibm-storage-defender-data-protect.md), then a file group that uses it. The group is paused and indexes `/data`.

```bash
curl -sk -X POST https://<CLUSTER>/v2/data-protect/policies -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d '{"name":"local-daily","backupPolicy":{"regular":{"incremental":{"schedule":{"unit":"Days","daySchedule":{"frequency":1}}},"retention":{"unit":"Days","duration":1,"dataLockConfig":{"mode":"Compliance","unit":"Days","duration":1,"enableWormOnExternalTarget":false}}}}}'
jq -n --arg pid "<POLICY_ID>" --argjson sid <SOURCE_ID> '{name:"local-src-data",policyId:$pid,storageDomainId:2,environment:"kPhysical",isPaused:true,
 physicalParams:{protectionType:"kFile",fileProtectionTypeParams:{indexingPolicy:{enableIndexing:true,includePaths:["/data"],excludePaths:[]},
 objects:[{id:$sid,filePaths:[{includedPath:"/data",skipNestedVolumes:true}]}]}}}' \
  | curl -sk -X POST https://<CLUSTER>/v2/data-protect/protection-groups -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d @-
```

`<POLICY_ID>` is the policy ID from the first reply, in the form `<CLUSTER_ID>:<INCARNATION_ID>:<NUMBER>`. Each call returned HTTP 201. `skipNestedVolumes` set to `true` leaves out any volume mounted under `/data`. The group's ID has the same form. Its last number is the ID of the job that step 5 runs.

## Step 5: Run the first backup

Start the group with the v1 run call. `kRegular` is a normal run. The group has no earlier backup, so the run reads every file.

```bash
curl -sk -X POST https://<CLUSTER>/irisservices/api/v1/public/protectionJobs/run/<JOB_ID> -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d '{"runType":"kRegular"}'
```

`<JOB_ID>` is the last number of the group ID. The run ended with status `Success`, read about 20 GB and took 18 minutes. Follow the run in the cluster console.

## Next steps

Keep the server, its volume and the manifest for the restore tutorial. Delete the server and the volume when you no longer need them. [Clean up a Defender Data Protect lab](clean-up-a-defender-data-protect-lab.md) gives an order that works.

- [Restore Linux files with Defender Data Protect](restore-linux-files-with-defender-data-protect.md) deletes data from the server and restores it from this backup.
- [Back up Windows files with Defender Data Protect](back-up-windows-files-with-defender-data-protect.md) protects a Windows server in the same way.

## Where these come from

- IBM Storage Defender Data Protect guide: [https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf](https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf)
