# Protect ROVS VMs with IBM Cloud Backup and Recovery

Register a Red Hat OpenShift Virtualization Service (ROVS) cluster in IBM Cloud Backup and Recovery, then create a paused protection group for one VM.

![A service account token registers a ROVS cluster as a source. After a refresh the instance lists a VM, and a paused protection group is created for it.](images/register-a-rovs-cluster-and-protect-its-vms.drawio.svg)

[Download the editable diagram](images/register-a-rovs-cluster-and-protect-its-vms.drawio.svg). Bold labels are what this page creates. Callout 1 is service account and token. Callout 2 is rOVS cluster registered as a source. Callout 3 is paused protection group for one VM.

By the end of this tutorial you will have:

- a service account and a token that let the service read the cluster;
- the cluster registered as a Kubernetes source, with its agent running on the cluster;
- a protection group for one VM in a namespace, paused so that only the runs you start happen.

This tutorial does not run a backup. [Back up VMs on a ROVS cluster with IBM Cloud Backup and Recovery](back-up-vms-on-a-rovs-cluster.md) does.

IBM's pages on protecting and recovering OpenShift Virtualization VMs say the feature is for testing and proof-of-concept scenarios in the AU-SYD region, and that recovery is a full VM restore. The steps here ran with the instance and the cluster both in eu-de, and an instance in au-syd also registered a cluster in eu-de.

## Before you begin

- You have a ROVS cluster, and `oc` is logged in to it as a cluster administrator. A Data Source Connector for the cluster is installed, and its connection has connectors. [Install a Data Source Connector on a ROVS cluster](install-a-data-source-connector-on-a-rovs-cluster.md) does this.
- You have an instance, and the CLI is set up with the variable `T` that holds the tenant ID with its trailing slash. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) does both. Without the slash, every command failed with `KStatusUnauthorized`: "Neither session cookie nor token is present in the request."
- A VM runs in a namespace of the cluster.
- A policy exists. [Set up IBM Cloud Backup and Recovery for Linux files](set-up-protection-for-linux-files.md) creates a daily policy that keeps backups 7 days.
- No other Cohesity registration owns the cluster. A cluster can have one registration. A second registration failed with "already registered".

The steps use these placeholders. Replace each one once and keep the value.

- `<CLUSTER_ENDPOINT>` is the URL of the cluster's API server. `oc cluster-info` prints it.
- `<SOURCE_ID>`, `<NAMESPACE_ID>` and `<VM_ID>` are the IDs of the source, the namespace and the VM. Steps 3 and 4 read them.
- `<POLICY_ID>` is the ID of the policy.

## Terms used in this tutorial

- **ROVS:** Red Hat OpenShift Virtualization Service, the IBM Cloud service that runs OpenShift Virtualization.
- **Source (Kubernetes):** a cluster registered with the instance. The service reads its namespaces, VMs and volumes through the cluster API.
- **Service account:** an identity inside the cluster. `brs-sa` is the one this page creates for the service.
- **Bearer token:** a secret that proves the service account's identity. The console field is **Password-Bearer Token**. It is a secret, so do not print it.
- **Data Source Connection (`RoksVpc`):** the link between the instance and the connector that reaches the cluster.
- **Datamover and Velero:** the agent that registration puts on the cluster. `cohesity-dm` is the Datamover, a DaemonSet with one pod on each worker. `velero` is a Deployment.
- **Protection group:** the set of objects that one policy protects. Here it is one VM.
- **CSI snapshot:** a volume snapshot taken through the Container Storage Interface. **Leverage CSI snapshot** makes the backup read a snapshot instead of a live volume.

## Step 1: Create the service account and its token

Create the service account `brs-sa`, give it the `cluster-admin` role, and create a token secret for it. The registration needs this token, not the Helm registration token. The service answered a Helm token with "Unauthorized access. Please check the credentials."

```bash
oc create sa brs-sa -n default
oc create clusterrolebinding brs-sa-admin --clusterrole=cluster-admin --serviceaccount=default:brs-sa
cat <<'YAML' | oc apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: brs-sa-token
  namespace: default
  annotations:
    kubernetes.io/service-account.name: brs-sa
type: kubernetes.io/service-account-token
YAML
```

The commands create the service account, the cluster role binding and the secret. The secret's `token` field holds a token of 888 characters. Copy it without showing it (macOS):

```bash
oc get secret brs-sa-token -n default -o jsonpath='{.data.token}' | base64 -d | pbcopy
```
<!-- ev: token -->

## Step 2: Register the cluster as a source

Register the cluster so that the service can read its namespaces and VMs.

1. Open **Data Protection > Sources**, click **Register Source**, choose **Kubernetes Cluster** and click **Start Registration**.

   ![Select Source: Kubernetes Cluster chosen, with the list of what you need.](../../ibm-brs/tutorials/images/B3e-1-select-k8s.png)

2. Under **Data Source Connection**, pick the `-RoksVpc` connection and click **Continue**. Do not use **Create Data Source Connection** here.

   ![Register Kubernetes Source, step 1: the RoksVpc connection picked.](../../ibm-brs/tutorials/images/B3e-2-connection.png)

3. Fill in **Source Details**. **Kubernetes Cluster Endpoint** is `<CLUSTER_ENDPOINT>`. **Password-Bearer Token** is the token from step 1. **Kubernetes Distribution** is **IBM Red Hat OpenShift Kubernetes Service**. The other choice is IBM Kubernetes Service.

   ![Source Details: the endpoint, the token field and the distribution.](../../ibm-brs/tutorials/images/B3e-3-details.png)

   The **Optional** section holds the Datamover connection type (**Host Port**), a priority class, labels, annotations and image paths. The test kept every default.

   ![Source Details, Optional: priority class, labels, annotations and image paths, all empty.](../../ibm-brs/tutorials/images/B3e-4-optional.png)

4. Click **Complete**. The console shows "Registered Kubernetes Source successfully", and the source shows 340 GiB.

   ![Sources: the Kubernetes source, not protected, 340 GiB.](../../ibm-brs/tutorials/images/B3e-5-registered.png)

Registration failed with "already registered" when another Cohesity cluster registration owned the endpoint, and with `KInternalError: Encountered HTTP connection error` when the connection had no connectors. Check that the connection lists connectors before you register.
<!-- ev: register -->

## Step 3: Check the agent on the cluster

Registration deploys the Datamover and Velero on the cluster. Look for their namespace.

```bash
oc get ns | grep brs-backup-agent
```

The output shows a namespace `brs-backup-agent-<UUID>`. It holds the Deployment `velero` and the DaemonSet `cohesity-dm` with 3 pods, one for each worker.
<!-- ev: agent -->

## Step 4: Refresh the source so it lists a new namespace

A namespace made after the registration is not listed. **Protect > Kubernetes Cluster** shows the namespaces without it. Close the form, open the menu of the Kubernetes source in **Sources** and click **Refresh**. The namespace is listed after the refresh.

![Protect Kubernetes: 0 namespaces selected and the new namespace missing from the list.](../../ibm-brs/tutorials/images/B4e-1-ns-missing.png)

![Sources: the Kubernetes source's menu with Protect, Edit, Unregister, Refresh and Maintenance.](../../ibm-brs/tutorials/images/B4e-2-refresh.png)

In the CLI route, `protection-source refresh` does the same. It took 62 seconds. The second command lists the namespace and VM IDs:

```bash
ibmcloud backup-recovery protection-source refresh --id <SOURCE_ID> --xibm-tenant-id $T
ibmcloud backup-recovery protection-source list --id <SOURCE_ID> --xibm-tenant-id $T --num-levels 4 --include-object-protection-info --output json \
  | jq -c '[.. | objects | select(.protectionSource?) | .protectionSource | {id,name,type:.kubernetesProtectionSource.type?}] | unique'
```

The output lists the namespace as `kNamespace`, the VMs, their PVCs and the vTPM state volume of a Windows VM, each with an `id`. Take the namespace ID as `<NAMESPACE_ID>` and the VM ID as `<VM_ID>`.
<!-- ev: refresh -->

## Step 5: Create a paused protection group for one VM

Create a group that protects one VM in the namespace. Pause it so that only the runs you start happen.

In the console route:

1. Open the same source menu and click **Protect**, or click **Protect > Kubernetes Cluster** at the top of **Protection**. Tick the namespace.

   ![Objects: the namespace ticked; 1 namespace, 1 manually protected.](../../ibm-brs/tutorials/images/B4e-3-select-ns.png)

2. Click the pencil on the namespace row. Switch on **VM Inclusion/Exclusion**, choose **Include**, pick the VM under **Include VMs** and click **Save**. Without this the group protects the whole namespace.

   ![Options for the namespace: VM Inclusion/Exclusion on, Include, one VM picked.](../../ibm-brs/tutorials/images/B4e-4-include-vm.png)

3. Type a group name and pick the policy. **Leverage CSI snapshot** is **Yes**. Under **Additional Settings**, switch on **Pause Future Runs** and click **Protect**. The group is created and shows Paused.

   ![The policy, Start Time, and Leverage CSI snapshot Yes.](../../ibm-brs/tutorials/images/B4e-5-policy.png)

   ![Protection: the group of type Kubernetes with the policy, Paused.](../../ibm-brs/tutorials/images/B4e-6-group-paused.png)

In the CLI route, put the group's parameters in a file. `leverageCSISnapshot` is the CSI setting. `snapshotTimeoutSeconds` is the time the service waits for the snapshot. `backupOnlyPvc` set to `false` backs up the VM and its volumes. `failBackupOnHookFailure` set to `true` fails the backup if a backup hook fails. `selectedResources` names the VMs by ID.

```bash
cat > pg-params.json <<'JSON'
{"sourceId":<SOURCE_ID>,"leverageCSISnapshot":true,"snapshotTimeoutSeconds":300,
 "objects":[{"id":<NAMESPACE_ID>,"backupOnlyPvc":false,"failBackupOnHookFailure":true,
   "includeParams":{"selectedResources":[{"kind":"VirtualMachine","resourceList":[{"entityId":<VM_ID>}]}]}}]}
JSON
ibmcloud backup-recovery protection-group create --xibm-tenant-id $T --environment kKubernetes --name <GROUP_NAME> \
  --policy-id <POLICY_ID> --is-paused --kubernetes-params @pg-params.json
```

`<GROUP_NAME>` is the name you give the group. The CLI prints a warning, "There is an unsupported field in JSON flag 'kubernetes-params': '#.sourceId'", and still creates the group. The group has `sourceId` set. The policies Gold, Silver and Bronze carry a Compliance data lock of 1 week to 30 days, so their backups cannot be deleted before the lock ends. The policy used in the test had no lock.
<!-- ev: group -->

## Next steps

Removing an OpenShift registration deleted the `velero.io` custom resource definitions once. Read [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md) before you remove the source.

- [Back up VMs on a ROVS cluster with IBM Cloud Backup and Recovery](back-up-vms-on-a-rovs-cluster.md) runs the first backup of this group.

## Where these come from

- Protecting namespaces and OpenShift Virtualization VMs: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-protecting-namespace-ocpvirt-vm](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-protecting-namespace-ocpvirt-vm)
- Recovering and restoring OpenShift Virtualization VMs: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-recover-restore-ocpvirt-vm](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-recover-restore-ocpvirt-vm)
