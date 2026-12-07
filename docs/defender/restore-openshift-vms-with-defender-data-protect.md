# Restore OpenShift VMs with IBM Storage Defender Data Protect

Restore one virtual machine from the local snapshot of a backed-up OpenShift namespace into a new namespace, and check that its data is identical.

By the end of this tutorial you will have:

- the ID of the local snapshot of the namespace `cohesity-t3`;
- a finished restore of the VM `d4e-rhel9` into the new namespace `cohesity-d4e-restore`;
- a running VM whose 20 files, manifest and two sampled files match the source checksums.

![The Data Protect cluster restores the local snapshot of the namespace cohesity-t3 into the new namespace cohesity-d4e-restore, where the VM d4e-rhel9 runs. The files are then checked against the manifest.](images/openshift-vm-restore.drawio.svg)

[Download the editable diagram](images/openshift-vm-restore.drawio.svg). Bold items are created in this tutorial; grey items were built earlier. Callout 1 is the restore (step 2), 2 the new namespace and VM (step 2) and 3 the check (step 3).

## Before you begin

- [Back up OpenShift VMs with IBM Storage Defender Data Protect](back-up-openshift-vms-with-defender-data-protect.md) is done. The run has two copies: the local one and the one in the vault. This page restores the local copy.
- `<CLUSTER_IP>` is the address of the Data Protect cluster and `$T` an access token. `<OBJECT_ID>` is the ID of the namespace `cohesity-t3` in the source tree.
- You saved the SHA-256 of the manifest and of the files `f1.bin` and `f20.bin` from the source VM.
- You have `virtctl` and the SSH key of the VM.

## Terms used in this tutorial

- **Snapshot:** the backup of one run. A run with an archive copy has two snapshots with the same run instance: the local one and the vault one, whose ID ends with `vaultId`.
- **`RecoverNamespaces`:** the recovery action that restores a namespace, or chosen resources of it.
- **`selectedResources`:** the field that picks resources inside the namespace. `kind: VirtualMachine` picks a VM.
- **Instant recovery:** a restore that starts the VM from the backup before the copy ends. `useInstantRecovery: false` turns it off.

## Step 1: Find the snapshot

List the snapshots of the namespace object. Choose the one that is not the vault copy.

```bash
curl -sk -H "Authorization: Bearer $T" https://<CLUSTER_IP>/v2/data-protect/objects/<OBJECT_ID>/snapshots | jq -r '.snapshots[]|[.id,.runInstanceId]|@tsv'
```

Two snapshots share one run instance ID. The ID of the vault snapshot ends with `vaultId`. The other is `<LOCAL_SNAPSHOT_ID>`.

## Step 2: Restore the VM into a new namespace

Restore only the VM `d4e-rhel9` into a new namespace, so that the original VM stays untouched.

```bash
jq -n --arg s "<LOCAL_SNAPSHOT_ID>" '{name:"d4e-rhel9-restore-local",snapshotEnvironment:"kKubernetes",
  kubernetesParams:{recoveryAction:"RecoverNamespaces",recoverNamespaceParams:{targetEnvironment:"kKubernetes",
   kubernetesTargetParams:{objects:[{snapshotId:$s,targetNamespaceName:"cohesity-d4e-restore",
     includeParams:{selectedResources:[{kind:"VirtualMachine",resourceList:[{name:"d4e-rhel9"}]}]},useInstantRecovery:false}],
   renameRecoveredNamespacesParams:{prefix:"",suffix:""},recoveryTargetConfig:{recoverToNewSource:false}}}}}' \
 | curl -sk -X POST https://<CLUSTER_IP>/v2/data-protect/recoveries -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d @-
```

The response holds a recovery ID. Read `GET /v2/data-protect/recoveries/<RECOVERY_ID>` until the status is `Succeeded`. The restore took 5 minutes 6 seconds. The VM was `Running` afterwards, and SSH worked one minute after it booted.

## Step 3: Check the VM, not the job

A job that reports `Succeeded` does not prove the data is right. Compare the restored files with the manifest from the source VM.

```bash
virtctl ssh -n cohesity-d4e-restore -i <SSH_KEY> -t -oStrictHostKeyChecking=no -t -oUserKnownHostsFile=/dev/null cloud-user@vm/d4e-rhel9 \
  -c 'cd /data/d4e && sudo sha256sum -c /data/manifest.sha256 | grep -c OK; sudo sha256sum /data/manifest.sha256; sudo sha256sum f1.bin f20.bin'
```

| Check | Source | Restored from the local copy |
|---|---|---|
| Files that match the manifest | 20 of 20 | 20 of 20 |
| SHA-256 of the manifest | the value you saved | same |
| SHA-256 of `f1.bin` | the value you saved | same |
| SHA-256 of `f20.bin` | the value you saved | same |

The restored VM boots and its data is identical.

## Next steps

Not covered: restoring over the original VM, restoring a single file without an agent, and a Windows VM. Remove the lab with [Clean up a Defender Data Protect lab](clean-up-a-defender-data-protect-lab.md).

## Where these come from

- IBM Storage Defender documentation: [https://www.ibm.com/docs/en/storage-defender](https://www.ibm.com/docs/en/storage-defender)
- OpenShift Virtualization: [https://docs.redhat.com/en/documentation/openshift_container_platform](https://docs.redhat.com/en/documentation/openshift_container_platform)
