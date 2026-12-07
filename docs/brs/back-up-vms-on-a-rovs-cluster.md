# Back up ROVS cluster VMs with IBM Cloud Backup and Recovery

Protect OpenShift Virtualization VMs on a ROVS cluster: make a paused protection group, run a full and an incremental backup, and check the VMs and the cluster.

![A paused protection group is created for the VMs in a namespace. A full and an incremental backup run, then the VM and the cluster are checked.](images/back-up-vms-on-a-rovs-cluster.drawio.svg)

[Download the editable diagram](images/back-up-vms-on-a-rovs-cluster.drawio.svg). Bold labels are what this page creates. Callout 1 is paused protection group. Callout 2 is full backup. Callout 3 is incremental backup.

By the end of this tutorial you will have:

- a namespace and its VMs that the service lists as a source, after a refresh;
- a paused protection group that selects the VMs, with no data lock on its policy;
- a finished full backup and a finished incremental backup, with the time, the data read and the data sent of each;
- a check that the VM still reads its files after a backup;
- a check that the backup left the cluster's operators and custom resource definitions as they were.

This tutorial does not restore anything. [Restore ROVS cluster VMs with IBM Cloud Backup and Recovery](restore-vms-on-a-rovs-cluster.md) does.

IBM documents this feature as not generally available, and intended for testing and proof-of-concept use in the AU-SYD region ([IBM Cloud docs](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-protecting-namespace-ocpvirt-vm)). IBM gives no list of other regions. The backup on this page ran with an instance in `eu-de` (Frankfurt), and it succeeded. Recovery is a full VM restore only.

## Before you begin

- You have an instance, and the CLI variables `GUID` (the instance GUID) and `T` (the tenant ID with its trailing slash). [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) sets both.
- The ROVS cluster runs a Data Source Connector and is registered as a source: [Install a Data Source Connector on a ROVS cluster](install-a-data-source-connector-on-a-rovs-cluster.md) and [Register a ROVS cluster and protect its VMs](register-a-rovs-cluster-and-protect-its-vms.md). The registration shows `authenticationStatus` `Finished`.
- A namespace on the cluster holds the VMs to protect. The results in this tutorial come from a namespace with two VMs (a RHEL 9 VM and a Windows Server 2022 VM), four disks of 120 GiB in all, each with 20 files of 1 GiB of random data.
- You can run `oc` against the cluster, and you wrote a checksum list (manifest) of the data files on each VM before the first backup.
- The backup-recovery plug-in works through the instance's public endpoint. The private endpoint is not needed.

The steps use these placeholders. Replace each one once and keep the value.

- `<SOURCE_ID>` is the ID of the registered cluster source.
- `<NAMESPACE_ID>` is the ID that the service gives the namespace in step 1.
- `<VM_ID_1>` and `<VM_ID_2>` are the IDs that the service gives the two VMs in step 1.
- `<POLICY_ID>` is the ID of a protection policy with no data lock. The built-in policy `Basic` keeps a backup 30 days and has no lock.
- `<GROUP_ID>` is the ID of the protection group, printed in step 2.
- `<RUN_ID>` is the ID of a run, read in step 3.
- `<REGION>` is the region of the instance.

## Terms used in this tutorial

- **ROVS:** Red Hat OpenShift Virtualization Service on IBM Cloud. OpenShift Virtualization runs VMs on an OpenShift cluster, as `VirtualMachine` objects.
- **Source:** a system that you registered with the instance. Here it is the OpenShift cluster.
- **Namespace:** the OpenShift project that holds the VMs. The service protects a namespace, and inside it you select VMs.
- **Data Source Connector:** a set of pods in the cluster that carries the backup data to the service. It is installed by a Helm chart.
- **Protection group:** the set of objects that one policy protects. A paused group does not run on a schedule, so only the runs you start happen.
- **Protection policy:** the rules of a backup, such as the schedule and the retention. A data lock stops anyone deleting a backup before the lock ends.
- **Leverage CSI snapshot:** a setting that makes the data mover read a snapshot of each disk, taken through the storage driver, not the live disk.
- **KubeVirt VM snapshot:** a snapshot of the whole VM. The service takes one per VM. With `GuestAgent` and `Online` in its indications, the guest agent in the VM froze the file systems while the snapshot was taken, and the VM kept running.
- **Velero and kopia:** the open-source backup engine and the copy tool that the service runs in its own namespace on the cluster.
- **OADP:** the OpenShift API for Data Protection operator, which Red Hat supplies. The service does not use it.
- **Custom resource definition (CRD):** an extension of the cluster API. Velero's CRDs have the group `velero.io`.
- **Regional DR:** OpenShift Data Foundation's disaster recovery. Its `VolumeReplicationGroup` (VRG) object reports whether kube objects are captured.
- **Full backup and incremental backup:** a full backup is the first run. An incremental run is every later run.
- **`kRegular`:** the run type that the CLI takes for a normal backup run.

## Step 1: Make the namespace and VMs visible to the service

The service lists only what existed when it last read the cluster. Refresh the source so that it reads the cluster again, then list the namespace and the VMs to get their IDs.

In the CLI route:

```bash
ibmcloud backup-recovery protection-source refresh --id <SOURCE_ID> --xibm-tenant-id $T
ibmcloud backup-recovery protection-source list --id <SOURCE_ID> --xibm-tenant-id $T --num-levels 4 --include-object-protection-info --output json \
  | jq -c '[.. | objects | select(.protectionSource?) | .protectionSource | {id,name,type:.kubernetesProtectionSource.type?}] | unique | map(select(.name|test("<NAMESPACE>")))'
```

`<NAMESPACE>` here is the name of your namespace. The refresh took 62 seconds and printed `OK`. The list shows the namespace (type `kNamespace`), each VM, the PVCs of their disks and, for a Windows VM with a virtual TPM, the PVC that holds the TPM state. Copy the IDs of the namespace and the VMs. The service knew nothing of a namespace made after the registration until the refresh.

In the console route, open **Protect > Kubernetes Cluster**. A namespace made after the registration is missing.

![Protect Kubernetes: 0 namespaces selected and no new namespace in the list.](../../ibm-brs/tutorials/images/B4e-1-ns-missing.png)

Close the form. Open **Sources**, open the menu of the Kubernetes source and click **Refresh**. The namespace is then listed.

![Sources: the Kubernetes source's menu with Protect, Edit, Unregister, Refresh and Maintenance.](../../ibm-brs/tutorials/images/B4e-2-refresh.png)

## Step 2: Create a paused protection group

Create a group that selects the VMs by ID, with a policy that has no data lock and with runs paused. A data lock on a policy stops you deleting the backups until the lock ends, and the built-in policies `Gold`, `Silver` and `Bronze` lock for 1 week to 30 days in Compliance mode.

In the CLI route, write the Kubernetes parameters to `pg-params.json`. `leverageCSISnapshot` makes the data mover read snapshots. `snapshotTimeoutSeconds` is how long the service waits for the snapshots. `backupOnlyPvc` false backs up the VMs and not only their PVCs.

```json
{"sourceId":<SOURCE_ID>,"leverageCSISnapshot":true,"snapshotTimeoutSeconds":300,
 "objects":[{"id":<NAMESPACE_ID>,"backupOnlyPvc":false,"failBackupOnHookFailure":true,
   "includeParams":{"selectedResources":[{"kind":"VirtualMachine","resourceList":[{"entityId":<VM_ID_1>},{"entityId":<VM_ID_2>}]}]}}]}
```

Create the group. `--is-paused` stops scheduled runs.

```bash
ibmcloud backup-recovery protection-group create --xibm-tenant-id $T --environment kKubernetes --name brs-vms \
  --policy-id <POLICY_ID> --is-paused --kubernetes-params @pg-params.json
```

The first line of output is the warning `There is an unsupported field in JSON flag 'kubernetes-params': '#.sourceId'`. The group is created all the same, and it has the source ID. The output holds the group ID.

In the console route, open the menu of the Kubernetes source and click **Protect**, or click **Protect > Kubernetes Cluster** at the top of **Protection**. Tick the namespace.

![Objects: one namespace ticked; 1 namespace, 1 manually protected.](../../ibm-brs/tutorials/images/B4e-3-select-ns.png)

Click the pencil on the namespace row. Switch on **VM Inclusion/Exclusion**, choose **Include**, pick the VM under **Include VMs** and click **Save**. Without this the group protects the whole namespace.

![Options for the namespace: VM Inclusion/Exclusion on, Include, one VM chosen.](../../ibm-brs/tutorials/images/B4e-4-include-vm.png)

Type a group name and pick the policy. **Leverage CSI snapshot** is **Yes**. Under **Additional Settings**, switch on **Pause Future Runs** and click **Protect**.

![The policy, Start Time and Leverage CSI snapshot Yes.](../../ibm-brs/tutorials/images/B4e-5-policy.png)

The group is created and **Protection** lists it as Paused.

![Protection: the group b-rovs-vms, Kubernetes, with its policy, Paused.](../../ibm-brs/tutorials/images/B4e-6-group-paused.png)

## Step 3: Run the full backup

Start a run of the group. The group has no backup yet, so this run reads every disk. The run is a direct archive: its backup target is the instance's own cloud storage (type `kCloud`), and there is no separate archive step.

In the CLI route, start the run, then list the runs to read the run ID.

```bash
ibmcloud backup-recovery protection-group-run create --id <GROUP_ID> --xibm-tenant-id $T --run-type kRegular
ibmcloud backup-recovery protection-group-run list --id <GROUP_ID> --xibm-tenant-id $T --num-runs 1 --include-object-details --output json
```

The first command answers with `{"protectionGroupId": "..."}`. The run ID is in the second command's output.

In the console route, open the group's menu and click **Run Now**. **Backup Type** is **Incremental**, and the line under **Backup** says **Retain 3m**, not the policy's retention. The run's real expiry date was not checked. Click **Run**.

![Run Now: all objects in the protection group, Incremental, Retain 3m.](../../ibm-brs/tutorials/images/B4e-7-run-now.png)

On the cluster the run did the following:

- The service logs "Using hybrid extender for tenant ... from realm ...". That is the data source connection, and the service asks it for a permit for the cluster address.
- It took one KubeVirt VM snapshot per VM, named `cohesity-vm-snap-<vm>-<task>-<n>`, with the indications `GuestAgent, Online`. The VMs kept running.
- About 35 VolumeSnapshots appeared and went again.
- It made one clone PVC per disk and two job pods in the service's own namespace, `brs-backup-agent-<uuid>`. The job pods only run `sleep` and hold the clones as raw block devices. The `cohesity-dm` pod on the same worker does the copy.
- It created nothing in `openshift-adp`.

## Step 4: Watch the run

Read the progress of the run through the REST API, because the CLI command `protection-group-run progress` could not be used. Get an IAM token with the scope `ibm backup-recovery` and the instance GUID, then call the progress endpoint with the header `X-IBM-Tenant-ID`. The first command writes the token to a file and prints nothing.

```bash
curl -s -X POST https://iam.cloud.ibm.com/identity/token -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=urn:ibm:params:oauth:grant-type:apikey&apikey=${IC_API_KEY}&response_type=cloud_iam&scope=ibm%20backup-recovery&resource_instance_id=${GUID}" | jq -r .access_token > .tok
curl -s "https://$GUID.<REGION>.backup-recovery.cloud.ibm.com/v2/data-protect/runs/<RUN_ID>/progress?includeEventLogs=true" \
  -H "Authorization: Bearer $(cat .tok)" -H "X-IBM-Tenant-ID: ${T}" | jq -r '.archivalRun[0]|"\(.status) \(.percentageCompleted)"'
```

The command prints the status and the percentage. During the full run the percentage reached 32.34 after 10 minutes and did not move until the run ended, and the byte counters stayed at the size of the metadata. A flat percentage does not mean the run is stuck. Wait for the status to change from `Running`.

## Step 5: Change the data and run an incremental backup

Rewrite 10% of the data on each VM, record a second manifest, and run the group again. On Linux, rewrite two of the 20 files in place:

```bash
cd /data/random && for f in r01 r02; do sudo dd if=/dev/urandom of=$f.bin bs=1M count=1024 conv=notrunc status=none; done
cd /data && sudo find random -type f -exec sha256sum {} + | sort -k2 | sudo tee /data/manifest-2.sha256 >/dev/null
```

`conv=notrunc` rewrites the file without cutting it. On the Windows VM, rewrite the same two files and write the second manifest the same way. Start the run as in step 3. Table 1 shows both runs.

| Run | Duration | Read | Sent | Read speed |
|---|---|---|---|---|
| Full, 4 disks, service in a different region | 2,443 s | 128.86 GB | 45.13 GB | 52.7 MB/s |
| Incremental, after 10% change | 1,357 s | 128.86 GB | 5.50 GB | 95.0 MB/s |
| Full, 2 disks, same region | 439 s | 64.43 GB | 22.88 GB | 147 MB/s |
| Incremental, same region | 407 s | 64.43 GB | 2.82 GB | 158 MB/s |

Table 1. What each run read and sent.
<!-- ev: runs -->

An incremental run does not read only the changes. It read every disk in full, as the full run did. Only the data sent fell, to 5.5 GB and 2.8 GB, because the service stores only what it does not already hold. That is why the incremental run was shorter but not short. The service has no changed-block tracking for these VMs in these runs. The same-region runs were 2.8 times faster to read, but they used one VM and two disks, so the speeds are not a like-for-like comparison.

## Step 6: Check that the VM still reads its files

After the first backup of a VM on one cluster, the running VM read zeros at the start of about 1,086 of 1,734 program and library files. Commands such as `head`, `diff` and `sudo` failed with "Exec format error". The data disk was not affected, and all 20 data files matched their manifest. A restart of the VM cured it. During the backup snapshot the storage driver flattened the shared boot-source image that the VM's root disk was cloned from, and the node's mapping still pointed at the old parent. A test without the service made the same flatten happen but not the zeros, so the cause is not proved. After the second run the VM read no zeros.

Run this on the VM after a backup. It counts the files in `/usr/bin`, `/usr/sbin` and `/usr/lib64` whose first byte reads as zero.

```bash
sudo sh -c "sync; echo 3 > /proc/sys/vm/drop_caches"
LC_ALL=C; z=0; e=0
for f in /usr/bin/* /usr/sbin/* /usr/lib64/*.so*; do
  [ -f "$f" ] && [ -r "$f" ] || continue
  IFS= read -r -d "" -n 4 x < "$f"
  if [ -z "$x" ]; then z=$((z+1)); else e=$((e+1)); fi
done
echo "zero=$z nonzero=$e"
```

On a healthy RHEL 9 VM the count `zero` is 0; after the restart it printed `zero=0 nonzero=1734`. If `zero` is not 0, stop and start the VM with `virtctl stop` and `virtctl start`.
<!-- ev: zeros -->

## Step 7: Check that the backup left the cluster as it was

The service runs its own Velero in its own namespace and does not use OADP. Check this on a cluster that also runs OADP or ODF Regional DR. Read the state before the first run, and again after each run.

```bash
oc get csv -n openshift-adp
oc get dpa -A -o 'custom-columns=NS:.metadata.namespace,NAME:.metadata.name,REASON:.status.conditions[0].reason,STATUS:.status.conditions[0].status'
oc get crd -o json | jq -r '.items[]|select(.spec.group=="velero.io")|[.metadata.name,.metadata.generation,.metadata.resourceVersion]|@tsv'
oc get vrg -A -o json | jq -r '.items[]|[.metadata.namespace,.metadata.name,.status.state,((.status.conditions//[])|map(.type+"="+.status)|join(" "))]|@tsv'
```

Compare the output with the first reading. In the runs, the 13 `velero.io` CRDs kept their generation, resource version and spec; the operator, the `DataProtectionApplication` (DPA), the subscriptions, the install plans, the storage profile and the VolumeSnapshotClasses did not change; and the service made no snapshot class. The service worked in three places only: the protected namespace, the restore namespace and its own agent namespace.

Two readings can mislead:

- The VRG condition `ClusterDataProtected` goes `False` for about 15 seconds every 5 minutes, in the disaster recovery capture cycle. A single reading is not a valid check. Read it again every 10 seconds until it shows `True`.
- When a restore makes a new namespace, OLM copies the cluster-wide operators' CSVs into it. That is not a change by the service.
<!-- ev: undisturbed -->

## Why a backup to another region is slow

A copy from the cluster's region to a service in another region ran at the network speed between the regions. A pod on a worker timed a 2 GiB transfer to an Object Storage bucket in each region, with 1 and 10 parallel streams. The connector pods send to an address on IBM's private service network, so the data does not cross the internet.

| From a ROVS worker, 2 GiB | Service region, far | Same region as the cluster |
|---|---|---|
| Round trip (TCP connect) | 0.30 s | 0.002 to 0.008 s |
| Upload, 1 stream | 14.9 MB/s | 65.2 MB/s |
| Upload, 10 streams | 43.0 MB/s | 356.6 MB/s |
| Download, 1 stream | 32.2 MB/s | 83.0 MB/s |
| Download, 10 streams | 30.8 MB/s | 368.0 MB/s |

Table 2. Transfer rates from a worker to Object Storage in each region.
<!-- ev: network -->

The full backup sent 45.1 GB in 2,443 s, about 18 MB/s, which is close to the one-stream upload rate to the far region. The incremental run sent only 5.5 GB, so distance did not limit it: it took 1,357 s because it read all 128.86 GB at 95 MB/s.

## Next steps

Delete the namespaces, the group and the instance when you no longer need them: [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md). The backups of these runs are billed storage until they expire or you delete them. The 50 GB the runs held cost about US$5.70 a month at US$0.114 per GB-month.

- [Restore ROVS cluster VMs with IBM Cloud Backup and Recovery](restore-vms-on-a-rovs-cluster.md) restores the VMs to a new namespace and to the original namespace from these backups.

## Where these come from

- Protecting a namespace with OpenShift Virtualization VMs: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-protecting-namespace-ocpvirt-vm](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-protecting-namespace-ocpvirt-vm)
- Recovering and restoring OpenShift Virtualization VMs: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-recover-restore-ocpvirt-vm](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-recover-restore-ocpvirt-vm)
