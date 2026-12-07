# Back up OpenShift VMs with IBM Storage Defender Data Protect

Register an OpenShift Virtualization cluster with a Data Protect cluster that has a host name, then back up a virtual machine and archive the run to a vault.

By the end of this tutorial you will have:

- a Data Protect cluster created with a host name, with a DNS record and a worker firewall rule for it;
- a RHEL virtual machine `d4e-rhel9` with 2.1 GB of test data and a SHA-256 manifest;
- the OpenShift cluster registered as a source;
- a protection group `d4e-ocp-vms` and a finished backup that read 37.6 GB locally and sent 3.73 GB to the vault.

This tutorial does not restore anything. [Restore OpenShift VMs with IBM Storage Defender Data Protect](restore-openshift-vms-with-defender-data-protect.md) does.

![An OpenShift cluster with the VM d4e-rhel9 is registered with a Data Protect cluster that was created with a host name. The new parts are the cluster, its DNS record, the protection group d4e-ocp-vms and the archive copy in the vault.](images/openshift-vm-backup.drawio.svg)

[Download the editable diagram](images/openshift-vm-backup.drawio.svg). Bold items are created in this tutorial; grey items were built earlier. Callout 1 is the Data Protect cluster (step 2), 2 the DNS record and firewall rule (step 2), 3 the registration and group (steps 4 to 6) and 4 the archive copy (step 6).

## A cluster that already runs OADP

Registration installs its own copy of Red Hat's backup operator (OADP). Cohesity documents a second OADP operator on one cluster as not supported. Its documented fix, deleting the existing Velero definitions, breaks any other tool that depends on OADP, such as ODF Regional DR. The cluster on this page already ran OADP, and the registration and backup worked. That was one cluster: it does not make the setup supported. On a cluster whose OADP protects something else, register a different cluster or remove the other use of OADP first.

## Before you begin

- If Backup and Recovery holds the cluster, the variable `TENANT` holds the tenant ID of the Backup and Recovery instance with its trailing slash, as the variable `T` does in [Order an IBM Cloud Backup and Recovery instance](../brs/order-an-ibm-cloud-backup-and-recovery-instance.md).
- An OpenShift Virtualization cluster. One OpenShift cluster can have only one Cohesity registration, from one Cohesity cluster or from IBM Cloud Backup and Recovery. If Backup and Recovery holds it, step 1 frees it and step 7 gives it back.
- A node for the Data Protect cluster and a vault target for the archive copy. [Install Data Protect on a bare metal KVM server](install-data-protect-on-a-bare-metal-kvm-server.md) builds the node. The vault target has the ID `<VAULT_ID>` and the name `<VAULT_NAME>`.
- Images of the data mover and the plugin in a registry that the cluster can reach, and a service account with a token on the OpenShift cluster.
- `oc`, `jq`, `curl` and `virtctl` on your workstation.
- These placeholders are used in the steps. Replace each one once.
  - `<CLUSTER_IP>` is the address of the Data Protect node, and `<CLUSTER_HOST_NAME>` is the host name you give it.
  - `$T` is an access token for the Data Protect API ([Back up SQL Server with IBM Storage Defender Data Protect](back-up-sql-server-with-defender-data-protect.md), step 2).
  - `<NODE_ID>` is the ID that `freeNodes` returns for the node.
  - `<REGISTRY>` is the registry path of your images, and `<OCP_ENDPOINT>` the API address of the OpenShift cluster.
  - `<SOURCE_ID>` is the source ID that the registration in step 4 returns.
  - `<CLUSTER_ID>` is the ID in the name of the namespace that the registration creates, `cohesity-<CLUSTER_ID>`. Read it with `oc get ns`.

## Terms used in this tutorial

- **OpenShift Virtualization:** the OpenShift feature that runs virtual machines as Kubernetes objects.
- **Data mover:** a pod that the registration starts on every worker. It reads the VM disks and sends them to the cluster at `https://<host name>:3000`.
- **OADP and Velero:** Red Hat's backup operator (OADP) and the open-source tool it runs (Velero). Registration installs them in the namespace `cohesity-<CLUSTER_ID>`. Cohesity documents a second OADP operator on one cluster as not supported.
- **Host name:** the DNS name of the Data Protect cluster. The data mover connects to it, and the cluster certificate lists it.
- **SAN:** a name or address listed in a certificate. The cluster certificate has no IP address entries.
- **Protection group:** the set of objects that one policy protects. Here it is a namespace.
- **CSI snapshot:** a snapshot of a volume taken through the storage driver. `leverageCSISnapshot: true` turns it on.
- **Vault:** an archive target. A run can send a second copy there with a retention in days.
- **`restorecon`:** the command that resets the SELinux label of a file or folder to the system default.

## Step 1: Free the OpenShift cluster from Backup and Recovery

Skip this step if no other Cohesity registration exists. Backup and Recovery stops protecting the cluster until step 7. Save the Velero definitions and each group first: removing the Backup and Recovery agent deleted all 13 `velero.io` definitions on the cluster.

```bash
oc get crd -o name | grep velero.io | xargs oc get -o yaml > velero-crds.yaml
ibmcloud backup-recovery protection-group get --id <GROUP_ID> --xibm-tenant-id "$TENANT" --output json > group-<n>.json
ibmcloud backup-recovery protection-group delete --id <GROUP_ID> --xibm-tenant-id "$TENANT" --delete-snapshots=false --force
ibmcloud backup-recovery protection-source registration-delete --id <SOURCE_ID> --xibm-tenant-id "$TENANT" --force
```

The agent namespace and its Velero went at once, and so did all 13 definitions. Recreate them from the saved file as 13 separate documents with the server-set fields removed (`oc create -f velero-crds-clean.json`). The OADP operator already on the cluster needs them, and its CSV was `Succeeded` again afterwards. The OADP controller then still held a stale view ("the server could not find the requested resource"). Restarting its deployment did not help. Touching the `DataProtectionApplication` did.

```bash
oc annotate dpa <NAME> -n openshift-adp reconcile-nudge="$(date -u +%s)" --overwrite
```

The application reported `Reconciled=True` and its storage location `Available`.

## Step 2: Create the Data Protect cluster with a host name

Set `hostname` when you create the cluster. The data mover reaches the cluster at `https://<host name>:3000`. A cluster created without a host name uses its IP address, the certificate has no IP address entry, and every backup failed with "x509: cannot validate certificate for <IP> because it doesn't contain any IP SANs". The calls that update the host name later answered HTTP 200 and changed nothing, so it cannot be repaired afterwards.

```bash
curl -sk -X POST -H "Authorization: Bearer $T" -H 'Content-Type: application/json' \
  https://<CLUSTER_IP>/irisservices/api/v1/nexus/cluster/virtual_robo_create -d '{
 "clusterName":"<CLUSTER_NAME>","hostname":"<CLUSTER_HOST_NAME>","ntpServers":["<NTP>"],"dnsServers":["<DNS1>","<DNS2>"],
 "domainNames":["<DOMAIN>"],"clusterDomain":"<DOMAIN>","clusterGateway":"<GATEWAY>","clusterSubnetCidrLen":"24",
 "enableSoftwareEncryption":true,"enableFipsMode":true,"enableHardwareEncryption":false,"metadataFaultTolerance":0,"rotationalPolicy":90,
 "ipPreference":1,"ntpAuthenticationEnabled":false,"vips":[],"nodeIp":"<CLUSTER_IP>",
 "appsSubnet":"172.31.253.0","appsSubnetMask":"255.255.255.0","nodes":[{"id":<NODE_ID>,"ip":"<CLUSTER_IP>","ipmiIp":""}]}'
```

The call answers HTTP 202 and the cluster is ready after about 8 minutes. `GET /v2/clusters` then shows `networkConfig.hostNames` with your host name. Then do two things so that the workers can reach it:

- Add an A record from `<CLUSTER_HOST_NAME>` to `<CLUSTER_IP>` in the private DNS zone that the OpenShift cluster's VPC uses.
- Add one inbound rule to the security group of the OpenShift workers: TCP 30000 to 32767 from `<CLUSTER_IP>/32`. The Data Protect node's own security group must allow TCP 3000, 111 and 2049 from the workers.

## Step 3: Create a test virtual machine

Create a RHEL 9 VM `d4e-rhel9` in the namespace `cohesity-t3` with a 30 GiB root disk, a 5 GiB data disk with serial `d4edata` and the instance type `u1.large`. Pass the cloud-init script as a Secret, because it is over 2,048 bytes. It formats the data disk, mounts it on `/data`, writes 20 files of 100 MB from `/dev/urandom` and writes a SHA-256 manifest.

```bash
oc get vm d4e-rhel9 -n cohesity-t3
```

The VM was created with 20 files and 2.1 GB of data. Keep the SHA-256 of the manifest and of two files for the restore check. The guest agent must be able to open the mount point. The folder `/data` that cloud-init made had the SELinux label `unlabeled_t`, and the VM snapshot's filesystem freeze failed with "failed to open /data: Permission denied". Fix the label inside the VM.

```bash
sudo restorecon -Rv /data
```

## Step 4: Register the OpenShift cluster

Register the cluster with the service account token. Never print the token. `datamoverServiceType: 1` selects NodePort for the data mover.

```bash
SA=$(oc get secret cohesity-t3-sa-token -n cohesity-t3 -o jsonpath='{.data.token}' | base64 -d)
jq -n --arg tok "$SA" '{environment:"kKubernetes",kubernetesType:"kCluster",endpoint:"<OCP_ENDPOINT>",
 kubernetesCredentials:{clientPrivateKey:$tok},
 kubernetesParams:{kubernetesDistribution:"kOpenshift",datamoverImageLocation:"<REGISTRY>/cohesity-datamover:7.4.1",
 cohesityDataprotectPluginImageLocation:"<REGISTRY>/cohesity-dataprotect-plugin:7.4.1",veleroImageLocation:"",veleroAwsPluginImageLocation:"",
 veleroKubevirtPluginImageLocation:"",veleroOpenshiftPluginImageLocation:"",initContainerImageLocation:"",datamoverServiceType:1}}' \
 | curl -sk -X POST https://<CLUSTER_IP>/irisservices/api/v1/public/protectionSources/register -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d @-
```

The call answers HTTP 200 and the source reaches `kFinished` after about 2 minutes. The registration creates the namespace `cohesity-<CLUSTER_ID>`, a second OADP operator with its Velero, and the data mover DaemonSet with 3 pods on NodePorts 32000 to 32002. The 13 `velero.io` definitions kept their generation.

## Step 5: Give the new namespace the image pull secret

Copy the pull secret into the new namespace, link it to every service account there, and restart Velero so that its pod pulls the images.

```bash
oc get secret <PULL_SECRET> -n cohesity-t3 -o json | jq --arg ns cohesity-<CLUSTER_ID> '{apiVersion,kind,type,data,metadata:{name:"<PULL_SECRET>",namespace:$ns}}' | oc apply -f -
for sa in $(oc get sa -n cohesity-<CLUSTER_ID> -o name | cut -d/ -f2); do oc secrets link -n cohesity-<CLUSTER_ID> $sa <PULL_SECRET> --for=pull; done
oc delete pod -n cohesity-<CLUSTER_ID> -l component=velero
```

## Step 6: Create the group and run a backup with an archive copy

Create a paused group on the namespace with CSI snapshots on. Then run it with a copy to the vault that is kept 1 day. `<POLICY_ID>` is a daily policy that keeps the local backup 1 day. `<NAMESPACE_OBJECT_ID>` is the ID of the namespace in the source tree, and `<RUN_GROUP_NUMBER>` the numeric last part of the group ID.

```bash
jq -n --arg p "<POLICY_ID>" '{name:"d4e-ocp-vms",policyId:$p,storageDomainId:2,environment:"kKubernetes",isPaused:true,
  kubernetesParams:{sourceId:<SOURCE_ID>,objects:[{id:<NAMESPACE_OBJECT_ID>}],leverageCSISnapshot:true}}' \
 | curl -sk -X POST https://<CLUSTER_IP>/v2/data-protect/protection-groups -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d @-
curl -sk -X POST https://<CLUSTER_IP>/irisservices/api/v1/public/protectionJobs/run/<RUN_GROUP_NUMBER> -H "Authorization: Bearer $T" -H 'Content-Type: application/json' \
  -d '{"runType":"kRegular","copyRunTargets":[{"type":"kArchival","archivalTarget":{"vaultId":<VAULT_ID>,"vaultName":"<VAULT_NAME>","vaultType":"kCloud"},"daysToKeep":1}]}'
```

The storage location was `Available` on the first run. The VM snapshot stayed `InProgress` for about 20 minutes while the filesystem freeze failed, and the run retried by itself after `restorecon`. The local backup then succeeded and read 37.6 GB, both disks in full. The archive copy succeeded and sent 3.73 GB, because the empty parts of the disks compress.

## Step 7: Give the cluster back to Backup and Recovery

Do this only if you did step 1. Delete the group without its snapshots, delete the registration, and register the cluster again with Backup and Recovery.

```bash
curl -sk -X DELETE "https://<CLUSTER_IP>/v2/data-protect/protection-groups/<GROUP_ID>?deleteSnapshots=false" -H "Authorization: Bearer $T"
curl -sk -X DELETE https://<CLUSTER_IP>/v2/data-protect/sources/registrations/<SOURCE_ID> -H "Authorization: Bearer $T"
BRS_SA_TOKEN=$(oc get secret <BRS_SECRET> -n default -o jsonpath='{.data.token}' | base64 -d)
ibmcloud backup-recovery protection-source register --environment kKubernetes --name <BRS_INSTANCE_NAME> --connection-id <CONNECTION_ID> \
  --kubernetes-params '{"endpoint":"<BRS_ENDPOINT>","clientPrivateKey":"'"${BRS_SA_TOKEN}"'","kubernetesDistribution":"kROKS","kubernetesType":"kCluster"}' \
  --xibm-tenant-id "$TENANT" --output json
```

Both deletes answer HTTP 204. The namespace was removed in 5 minutes and all 13 definitions stayed. The new registration kept the earlier source ID, showed `Pending` and then `Finished` after 23 seconds, and created a new agent namespace. Recreate each Backup and Recovery group from its saved JSON with `POST /v2/data-protect/protection-groups`, after you remove `id`, `isActive`, `lastModifiedTimestampUsecs`, `numProtectedObjects`, `permissions` and `startTime`. The old groups stay in the list as `_DELETED_<name>` and still hold the old backups.

## If it fails

- **A backup fails after about 12 minutes with "Backup storage location is not available after waiting for 10 seconds".** Velero cannot verify the Data Protect certificate because the cluster has no host name. Create a cluster with a host name (step 2).
- **The VM snapshot stays `InProgress`.** The guest agent cannot open `/data`. Run `restorecon -Rv /data` in the VM.

## Next steps

Keep the group and its two copies for the restore. Not covered: a Windows VM, an incremental run after a data change, and restoring a Backup and Recovery backup made before step 7.

- [Restore OpenShift VMs with IBM Storage Defender Data Protect](restore-openshift-vms-with-defender-data-protect.md) restores the VM from the local copy.

## Where these come from

- IBM Storage Defender documentation: [https://www.ibm.com/docs/en/storage-defender](https://www.ibm.com/docs/en/storage-defender)
- OpenShift Virtualization: [https://docs.redhat.com/en/documentation/openshift_container_platform](https://docs.redhat.com/en/documentation/openshift_container_platform)
- IBM Cloud Backup and Recovery: [https://cloud.ibm.com/docs/backup-recovery](https://cloud.ibm.com/docs/backup-recovery)
