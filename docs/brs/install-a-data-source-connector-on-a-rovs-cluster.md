# Install a Backup and Recovery Data Source Connector on ROVS

Create a ROKS VPC connection in the instance dashboard, install the Data Source Connector on a ROVS cluster with Helm, and check that two connectors work.

![A connection is created in the instance dashboard. A namespace and a pull secret are made on the ROVS cluster, and Helm installs the connector, which reaches the instance.](images/install-a-data-source-connector-on-a-rovs-cluster.drawio.svg)

[Download the editable diagram](images/install-a-data-source-connector-on-a-rovs-cluster.drawio.svg). Bold labels are what this page creates. Callout 1 is rOKS VPC connection in the instance dashboard. Callout 2 is namespace and pull secret. Callout 3 is data Source Connector (Helm chart, storage class set).

ROVS is Red Hat OpenShift Virtualization Service on IBM Cloud. The connector runs as pods in the cluster.

By the end of this tutorial you will have:

- a connection of type ROKS VPC in the instance, made from the instance dashboard;
- the Data Source Connector installed with Helm in the namespace `ibm-brs-data-source-connector`, with two pods running;
- a storage class set on the connector's volume claims, so that the pods start;
- the connection showing a green tick and 2 connectors.

This tutorial does not register the cluster as a source. [Register a ROVS cluster and protect its VMs with IBM Cloud Backup and Recovery](register-a-rovs-cluster-and-protect-its-vms.md) does.

## Before you begin

- You have an instance. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) makes one. IBM documents backup of OpenShift Virtualization VMs as not generally available and intended for testing in the AU-SYD region ([IBM Cloud docs](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-protecting-namespace-ocpvirt-vm)). The connector on this page worked with an instance in `eu-de` (Frankfurt). The instance and the cluster may be in different regions.
- You have admin access to the cluster, and `oc`, `helm` (version 4.3.0 was used), `jq` and `kubectl` are installed.
- The cluster API is reachable from your workstation. If the cluster API sits behind a context-based restriction (CBR) rule, your public IP address must be in the allowed zone, or `oc` fails with `i/o timeout`.
- The workstation reaches `icr.io`, the IBM container registry, over port 443. Pulling the chart failed with `i/o timeout` on a workstation whose VPN DNS resolved `icr.io` to a private address. It worked after `icr.io` resolved to a public address.
- The cluster has room for the connector: 2 replicas, 4 CPU and 10 Gi of memory in all, and 5 Gi of storage for each replica.
- `KUBECONFIG` points at the cluster.

The steps use these placeholders. Replace each one once and keep the value.

- `<TOKEN_FILE>` is a file with mode 600 that holds the registration token.
- `<CHART_VERSION>` is the chart version in the Helm command that the dashboard shows.
- `<STORAGE_CLASS>` is the default storage class of the cluster. On a ROVS cluster with OpenShift Data Foundation it is `ocs-storagecluster-ceph-rbd`.

## Terms used in this tutorial

- **ROVS:** Red Hat OpenShift Virtualization Service on IBM Cloud, a ROKS cluster that runs VMs.
- **Data Source Connector:** the component that links the cluster to the service. On a cluster it is a StatefulSet of pods, installed from a Helm chart.
- **Data source connection (connection):** the record in the instance that the connectors join. The connection holds the registration token.
- **Deployment Platform:** the type of cluster that the connection serves. **ROKS VPC** matches an OpenShift cluster on VPC.
- **Registration token:** a secret in the Helm command. It carries an expiry time. Copy it at install time and do not keep it.
- **Helm chart:** the package of Kubernetes objects that Helm installs. The connector chart is `oci://icr.io/brs-charts/brs-ds-connector-chart`.
- **Storage class:** the cluster setting that says which storage supplies a volume claim. The chart's default class is `ibmc-vpc-block-metro-5iops-tier`.
- **PVC:** a persistent volume claim, a request for storage. Each connector pod asks for one.
- **Pull secret:** the secret `all-icr-io` that lets the cluster pull images from `icr.io`.

## Why the storage class is set

The chart asks for a volume on the storage class `ibmc-vpc-block-metro-5iops-tier`. A ROVS cluster does not have that class. The default install reports `STATUS: deployed`, but the pod stays `Pending` because its claim cannot bind. Setting the storage class to the cluster's own class fixes it.

## Step 1: Create the connection in the instance dashboard

The Helm command comes from the connection. Create the connection in the instance dashboard, not in the Backup Recovery Manager.

Open **System > Data Source Connections** and click **New Connection**. Under **Deployment Platform**, choose **ROKS > ROKS VPC** and click **Create**.

![Create Data Source Connection: the Deployment Platform list with VMware, VPC, ROKS Classic and ROKS VPC.](../../ibm-brs/tutorials/images/B2d-1-platform.png)

Step 2 of the dialog shows a `helm install` command with a copy button. The command holds the registration token. Put the token in a file with mode 600 and read it from there. Do not paste the command into a file you keep. Click **Done**.

![Install Data Source Connection: the helm install command and its copy button.](../../ibm-brs/tutorials/images/B2d-2-helm.png)

Do not create the connection from the Sources wizard. **Register Source > Kubernetes Cluster** offers **Create Data Source Connection** on its first page, but that path gives the VMware flow, an OVA link and a token, not a Helm command. It made a connection that stayed `Unused`.

![The Sources wizard's own connection step: Copy OVA URL and a token, blurred.](../../ibm-brs/tutorials/images/B2d-4-wrong-path.png)

The connection list shows the type as `kRoksVpc` and a name that ends in `-RoksVpc`.

## Step 2: Create the namespace and copy the pull secret

The connector pods run in their own namespace and pull images with the secret `all-icr-io`. Create the namespace and copy the secret from the `default` namespace, with the fields that bind it to `default` removed.

```bash
NS=ibm-brs-data-source-connector
oc create ns $NS
oc get secret all-icr-io -n default -o json \
  | jq 'del(.metadata.namespace,.metadata.resourceVersion,.metadata.uid,.metadata.creationTimestamp,.metadata.managedFields,.metadata.ownerReferences)' \
  | oc apply -n $NS -f -
```

The namespace and the secret exist. Check with `oc get secret all-icr-io -n $NS`.

## Step 3: Install the connector with the storage class set

Run the Helm command from the dashboard with two settings added. `volumeClaimTemplate.storageClass` sets the storage class of each pod's volume. `replicaCount=2` runs two connector pods. `imagePullSecrets` names the pull secret.

```bash
helm install brs-dsc oci://icr.io/brs-charts/brs-ds-connector-chart --version <CHART_VERSION> \
  --set secrets.registrationToken="$(cat <TOKEN_FILE>)" --set imagePullSecrets="{all-icr-io}" \
  --set volumeClaimTemplate.storageClass=<STORAGE_CLASS> --set replicaCount=2 -n $NS
```

Helm prints `STATUS: deployed`. The first pod, `brs-dsc-brs-ds-connector-chart-0`, was `1/1 Running` after 2 minutes 34 seconds, and the second pod a few minutes later.
<!-- ev: install -->

If you run the command as copied, without the storage class, the pod stays `Pending` and its claim reports `storageclass.storage.k8s.io "ibmc-vpc-block-metro-5iops-tier" not found`. To recover, remove the release and the claim, then run step 3 again with the storage class.

```bash
helm uninstall brs-dsc -n $NS
oc delete pvc primary-vol-brs-dsc-brs-ds-connector-chart-0 -n $NS
```

## Step 4: Check the pods and the connection

Read the pods, then the connection. Each pod shows `READY` `1/1` and `STATUS` `Running`.

```bash
oc get pods -n $NS
oc get statefulset -n $NS
ibmcloud backup-recovery data-source-connection list --xibm-tenant-id "<TENANT_ID>/" --output json
```

`<TENANT_ID>` is the tenant ID of the instance, and the trailing slash is required. The connection lists two `connectorIds`. In the dashboard, **Data Source Connections** shows the connection with a green tick and **2** connectors.

![Data Source Connections: the RoksVpc connection healthy with 2 connectors.](../../ibm-brs/tutorials/images/B2d-3-connection-healthy.png)

## Step 5: Remove the connector

To remove the connector, uninstall the release, list the claims and delete each one that is left. `<PVC_NAME>` is a name from the list. Helm leaves the connector's volume claim behind: the claim stayed `Bound` after its release was removed. Do not remove the connector while a source is registered through it. Remove the registration first.

```bash
helm uninstall brs-dsc -n $NS
oc get pvc -n $NS
oc delete pvc <PVC_NAME> -n $NS
```

The release is uninstalled. `helm list -n $NS` prints an empty list and `oc get pods -n $NS` prints "No resources found".

## Next steps

- [Register a ROVS cluster and protect its VMs with IBM Cloud Backup and Recovery](register-a-rovs-cluster-and-protect-its-vms.md) registers the cluster. Registration deploys the Datamover, a DaemonSet, and Velero on the cluster through the connector.
- [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md) removes the whole setup.

## Where these come from

- IBM's page "Create a data source connection for Kubernetes/OpenShift" in the IBM Cloud Backup and Recovery documentation, which gives the Helm chart, its settings and the resource needs: [https://cloud.ibm.com/docs/backup-recovery](https://cloud.ibm.com/docs/backup-recovery)
- Getting started with IBM Cloud Backup and Recovery: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
