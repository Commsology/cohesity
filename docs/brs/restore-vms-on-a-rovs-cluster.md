# Restore ROVS cluster VMs with IBM Cloud Backup and Recovery

Restore backed-up OpenShift Virtualization VMs into a new namespace, then into the original namespace from an older backup, and check each against a manifest.

![VM backups are restored into a new namespace and checked against a manifest, then an older backup is restored into the original namespace and the copy is deleted.](images/restore-vms-on-a-rovs-cluster.drawio.svg)

[Download the editable diagram](images/restore-vms-on-a-rovs-cluster.drawio.svg). Bold labels are what this page does. Callout 1 is new namespace restored copy. Callout 2 is manifest compared. Callout 3 is original namespace older backup restored.

By the end of this tutorial you will have:

- restored the backed-up VMs into a new namespace on the same cluster, with both VMs running;
- deleted a VM and restored it into the original namespace from the older of two backups;
- checked each restored disk against the checksum manifest recorded before that backup, with every file matching;
- the duration and speed of each restore.

This tutorial restores whole VMs. IBM documents recovery of these VMs as a full VM restore only, and as intended for testing and proof-of-concept use in the AU-SYD region ([IBM Cloud docs](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-recover-restore-ocpvirt-vm)). The restores on this page ran with an instance in `eu-de` (Frankfurt), and they succeeded.

## Before you begin

- Two backups of the protection group exist: a full backup and an incremental one. [Back up ROVS cluster VMs with IBM Cloud Backup and Recovery](back-up-vms-on-a-rovs-cluster.md) makes them. You need the CLI variables `GUID` and `T` from [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md), the IAM token file `.tok` from step 4 of the backup page, and the manifests written before each backup.
- You can run `oc` and `virtctl` against the cluster.
- You have the ID of the protected namespace's VMs, `<VM_ID_1>` and `<VM_ID_2>`, and the snapshot IDs of both runs.

The steps use these placeholders. Replace each one once and keep the value.

- `<SNAPSHOT_ID_RUN2>` and `<SNAPSHOT_ID_RUN1>` are the snapshot IDs of the later and the earlier run. Read one from `objects[0].archivalInfo.archivalTargetResults[0].snapshotId` in the output of `protection-group-run list --include-object-details`.
- `<VM_ID_1>`, `<VM_NAME_1>` and `<VM_ID_2>`, `<VM_NAME_2>` are the ID and the name of each VM.
- `<NAMESPACE>` is the protected namespace. The restore copy is named with the prefix `copy-`, so `copy-<NAMESPACE>`.
- `<REGION>` is the region of the instance.

## Terms used in this tutorial

- **Snapshot (recovery point):** the backup that one run created. A restore chooses one snapshot, so it chooses a point in time.
- **`RecoverNamespaces`:** the recovery action that restores a namespace, or the VMs selected inside it. Console and REST use the same body.
- **Prefix:** text added to the name of the restored namespace. The default `copy-` makes a new namespace next to the original.
- **Manifest:** a list of the SHA-256 checksums of the data files, written on the VM before a backup. Hashing the files again and comparing proves that a restore returned the right content.
- **DataVolume and PVC:** the objects that hold a VM's disks. A restore recreates them and the VM.
- **Virtual TPM (vTPM) state:** the storage that holds a Windows VM's virtual security chip. A restore of a Windows VM brings it back as a new PVC.
- **Guest agent:** software in the VM that lets the host run commands in it. It is used here to hash files in a Windows VM.

## Step 1: Restore into a new namespace

Restore both VMs from the later backup into a new namespace. The service restores whole namespaces, and the request selects the VMs inside it. A new name makes the restore safe, because an existing VM is skipped and never overwritten.

Build the request body. `kind` and `resourceList` select the VMs. Each entry needs both `entityId` and `name`; a first call with the ID only was refused with the message `Entity name missing in VM resource being restored.` `prefix` sets the new namespace name, and `recoverToNewSource` false keeps the same cluster.

```bash
jq -n --arg s "<SNAPSHOT_ID_RUN2>" '{name:"restore-copy-run2", snapshotEnvironment:"kKubernetes",
 kubernetesParams:{recoveryAction:"RecoverNamespaces", objects:[{snapshotId:$s}],
  recoverNamespaceParams:{targetEnvironment:"kKubernetes", kubernetesTargetParams:{
   renameRecoveredNamespacesParams:{prefix:"copy-"}, recoveryTargetConfig:{recoverToNewSource:false},
   objects:[{snapshotId:$s, includeParams:{selectedResources:[{kind:"VirtualMachine",
     resourceList:[{entityId:<VM_ID_1>,name:"<VM_NAME_1>"},{entityId:<VM_ID_2>,name:"<VM_NAME_2>"}]}]}}]}}}}' > rec1.json
```

Send it through REST, because the CLI example does not show the VM selection.

```bash
curl -s -X POST "https://$GUID.<REGION>.backup-recovery.cloud.ibm.com/v2/data-protect/recoveries" -H "Authorization: Bearer $(cat .tok)" \
  -H "X-IBM-Tenant-ID: ${T}" -H "Content-Type: application/json" -d @rec1.json
```

The answer holds the recovery `id`, the `name` and `"status":"Accepted"`.

In the console route, open **Recoveries** and click **Recover > Kubernetes Cluster > Namespace**. Search for the namespace and tick the row with the namespace symbol, not the group. The latest backup is chosen. Click **Next: Recover Options**.

![Recover Kubernetes Namespaces: the namespace ticked, with the recovery point 9:05am.](../../ibm-brs/tutorials/images/B5e-1-select-ns.png)

**Recover To** starts at **Original Location** with **Rename: Prefix copy-**, so the restore goes to a new namespace on the same cluster. Keep the defaults and click **Recover**.

![Recover options: Original Location, Rename Prefix copy-, and the other defaults.](../../ibm-brs/tutorials/images/B5e-2-options.png)

## Step 2: Watch the restore on the cluster

The service creates the objects in a fixed order. Watching them tells you the restore is moving, because the job status does not report progress: `aggregatedStats` stayed 0 for the whole recovery.

```bash
oc get ns copy-<NAMESPACE>
oc get pvc,vm,vmi -n copy-<NAMESPACE>
```

The order seen on the cluster:

- The namespace `copy-<NAMESPACE>` is created. The Windows vTPM state PVC first appears on the storage class `cohesity-dummy-storage-class`, Pending, and is gone about a minute later.
- The disk PVCs are created on the storage class of the originals and become `Bound`. A job pod `cohesity-job-<id>-...` in the new namespace holds the disks as raw block devices.
- When the recovery ends `Succeeded`, the service creates the VMs and the DataVolumes, the Secrets of the whole namespace (for example the cloud-init and sysprep Secrets), and a new vTPM state PVC. Both VMs were `Running` 35 seconds later.

Table 1 shows the restore times.

| Restore | Region of the service | Disks | Duration | Speed |
|---|---|---|---|---|
| Two VMs, new namespace | Far from the cluster | 128.85 GB | 3,803 s (63.4 min) | 33.9 MB/s |
| One VM, original namespace, older point | Far | 64.4 GB | 2,242 s | 28.7 MB/s |
| One VM, new namespace (console) | Same region | 64.4 GB | 343 s | about 190 MB/s |
| One VM, original namespace (console) | Same region | 64.4 GB | 330 s | about 190 MB/s |

Table 1. Restore durations. Speed is the size of the disks divided by the duration.
<!-- ev: restore-times -->

The restore speed to a far region sits at the download rate between the regions, about 31 MB/s. A service in the cluster's own region restored about six times faster.

## Step 3: Check the restored data against the manifest

A job that reports `Succeeded` does not prove that the VM boots and holds the right data. Check the VMs, then hash the files.

On the Linux VM, check that the manifest on the restored disk is the one recorded before the later backup (manifest 2), and that all files match.

```bash
virtctl ssh -n copy-<NAMESPACE> -i <SSH_KEY> --local-ssh-opts="-o StrictHostKeyChecking=no" <USER>@vm/<VM_NAME_1> \
  -c 'sha256sum /data/manifest.sha256; cd /data && sudo sha256sum -c /data/manifest.sha256 | grep -c OK'
```

`<SSH_KEY>` is the private key that the VM accepts, and `<USER>` is the VM's login user. The first line must equal the checksum you recorded for manifest 2. The second line prints the count of files that match: 20 of 20.

On the Windows VM, run a script in the guest that hashes the 20 files and compares them with the manifest. Send the script into the guest with the guest agent and start it with `Start-Process`; it ran for 3 minutes and reported 20 of 20.

Both VMs were `Ready` with `oc get vmi`. The Linux VM's serial console reached the login prompt, and the Windows VM's guest agent connected. The restored Windows VM booted although its sysprep CD was restored with it. In the console route, the same check on the single Linux VM gave manifest 2 and 20 of 20 matching files, and the check from the backup page found no file that reads as zeros.

![Recoveries: both namespace recoveries Succeeded, 5m 30s and 5m 43s.](../../ibm-brs/tutorials/images/B5e-5-both-succeeded.png)
<!-- ev: restore-check -->

## Step 4: Restore into the original namespace from the older backup

Delete a VM and restore it into its own namespace from the first backup. The disk held manifest 2 before the delete. If manifest 1 comes back, the restore used the point in time you chose. If the VM still exists, a restore reports `Succeeded` and changes nothing, so delete the VM first.

```bash
oc delete vm <VM_NAME_1> -n <NAMESPACE>
```

The VM's DataVolumes and PVCs go with it. The other VM, its disks and the Secrets stay. Build the body as in step 1 with these changes: the snapshot is `<SNAPSHOT_ID_RUN1>`, the `prefix` and the `suffix` are both empty, and only the VM that you deleted is selected. Send it to the same URL.

In the console route, start as in step 1, then click the pencil beside the recovery point. Both runs are listed as **Incremental**, although the first run was the full one. Choose the earlier time and click **Select Recovery Point**.

![Edit recovery point: two runs, both Incremental; the earlier one chosen.](../../ibm-brs/tutorials/images/B5e-3-recovery-point.png)

Click **Next: Recover Options**, click the pencil on **Rename** and clear **Add Prefix**. The console warns that the namespace already exists and will be overwritten. Click **Recover**.

![Recovery Options with the prefix cleared, and the warning that 1 of 1 namespace will be overwritten.](../../ibm-brs/tutorials/images/B5e-4-overwrite.png)

The recovery ended `Succeeded`. The VM came back with the labels `velero.io/backup-name` and `velero.io/restore-name`, and was `Running` with its console at the login prompt. The Windows VM kept running through the restore.

Hash the files as in step 3. The manifest on the restored disk was manifest 1, not manifest 2, and 20 of 20 files matched. The files rewritten before the later backup came back with their earlier content.
<!-- ev: restore-original -->

## Step 5: Delete the restored copy

Delete the copy namespace to release the worker capacity and the storage that the restored VMs use.

```bash
oc delete ns copy-<NAMESPACE> --wait=true --timeout=600s
```

The command printed `namespace "copy-<NAMESPACE>" deleted` after about 5 minutes, and no persistent volume that names the namespace was left. Before and after, the 13 `velero.io` CRDs and the `DataProtectionApplication` were unchanged.

If `ibmcloud ks cluster config --cluster <CLUSTER_NAME>` answers "The specified cluster could not be found" (G0004), the CLI targets a resource group that does not hold the cluster. Run `ibmcloud target --unset-resource-group` and repeat the command.

## Next steps

- [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md) deletes the groups, sources and instance so that nothing is left to bill.

## Where these come from

- Recovering and restoring OpenShift Virtualization VMs: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-recover-restore-ocpvirt-vm](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-recover-restore-ocpvirt-vm)
- Protecting a namespace with OpenShift Virtualization VMs: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-protecting-namespace-ocpvirt-vm](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-protecting-namespace-ocpvirt-vm)
