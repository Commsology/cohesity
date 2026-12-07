# Install Backup and Recovery on an OpenShift or IKS cluster

Create a data source connection in the dashboard, install the Data Source Connector on an IKS or ROKS cluster with Helm, and check that its pods run.

By the end of this tutorial you will have:

- a data source connection for your cluster type, created in the instance dashboard;
- the Data Source Connector running as a StatefulSet in the namespace `ibm-brs-data-source-connector`;
- the commands that check, upgrade and re-register the connector.

![A Helm chart from IBM Container Registry installs the Data Source Connector StatefulSet in your IKS or ROKS cluster, which connects over ports 443 and 29991 to the Backup and Recovery instance.](images/install-on-cluster.drawio.svg)

[Download the diagram](images/install-on-cluster.drawio.svg). Bold parts are what this page creates. Grey is what already exists.

1. The connector pods in the namespace `ibm-brs-data-source-connector`.
2. The instance whose dashboard holds the connection that the pods register with.

This page does not register the cluster as a source. For a cluster that runs OpenShift Virtualization, [Install a Data Source Connector on an OpenShift Virtualization cluster](install-a-data-source-connector-on-a-rovs-cluster.md) covers the same install with a test record.

## Before you begin

- You have an IBM Cloud Backup and Recovery instance. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) creates one.
- You have an IKS or ROKS cluster and administrator rights on it.
- The cluster has room for the connector. Table 1 gives the figures.
- These tools are installed: the IBM Cloud CLI, the IKS CLI plug-in (`ibmcloud plugin install kubernetes-service`), `kubectl` or the OpenShift CLI `oc`, and Helm.

The steps use these placeholders. Replace each one once and keep the value.

- `<API_KEY>` is your IBM Cloud API key.
- `<CLUSTER_NAME>` is the name of the cluster.
- `<REGISTRATION_TOKEN>` is the token that the dashboard shows when you create the connection.
- `<RELEASE_NAME>` is a name for the Helm release. IBM's examples use `brs-ds-connector` and `ibm-brs-dsc`.

## Terms used in this tutorial

- **IKS and ROKS:** IBM Cloud Kubernetes Service and Red Hat OpenShift on IBM Cloud.
- **Data Source Connection:** a logical object in the instance that groups connectors. One connection can serve several clusters on the same deployment platform.
- **Deployment platform:** the cluster type that you pick when you create the connection: ROKS VPC, IKS VPC, ROKS classic or IKS classic.
- **Data Source Connector:** the component that carries data between the cluster and the service. On a cluster it runs as a StatefulSet.
- **StatefulSet:** a Kubernetes workload whose pods keep their own names and storage. The connector runs two pods by default.
- **Helm:** the package tool for Kubernetes. A Helm chart is a package, and a release is one install of it.
- **Registration token:** a secret from the dashboard that ties the connector pods to the connection.
- **Security context constraints (SCC):** OpenShift's rules for what a pod may do. The chart turns them on by default for OpenShift.
- **Datamover and Velero:** backup components that registration deploys later. They are not part of this install.
- **Taint and toleration:** a taint keeps pods off a node unless the pod has a matching toleration.

## What the connector needs

| Item | Value |
|---|---|
| Workload | A StatefulSet of 2 replicas by default |
| Per replica | 2 CPU and 5 GiB |
| Total for two replicas | 4 CPU and 10 GiB of memory |
| Storage class on ROKS VPC | `ibmc-vpc-block-metro-5iops-tier`, used by default |

Table 1. What the connector uses on cluster nodes.

## Step 1: Create the data source connection

Create the connection in the instance dashboard. Do not create it in the Backup and Recovery Manager. The deployment platform options (ROKS VPC, IKS VPC, ROKS classic, IKS classic) are not available there for Kubernetes and OpenShift connections.

In the dashboard, pick the deployment platform that matches your cluster, create the connection, and copy the Helm install command that the dashboard shows. Step 3 uses it.

The dashboard shows a Helm command that holds the registration token.

## Step 2: Log in and get the cluster configuration

Log in to IBM Cloud, list your clusters, and download the cluster configuration with administrator rights. The configuration lets `helm` and `kubectl` reach the cluster.

```bash
ibmcloud login -a cloud.ibm.com --apikey "<API_KEY>"
ibmcloud ks cluster ls
ibmcloud ks cluster config --cluster <CLUSTER_NAME> --admin
```

The cluster list shows each cluster's name, ID, state and provider. The cluster you use has the state `normal`.

## Step 3: Install the connector with Helm

Install the chart from IBM Container Registry. The registry needs no `helm registry login`. The flags `--namespace` and `--create-namespace` put the pods in their own namespace.

```bash
helm upgrade --install <RELEASE_NAME> oci://icr.io/brs-charts/brs-ds-connector-chart \
  --version 7.3.12-release-20260713-2e7241a2 \
  --set secrets.registrationToken=<REGISTRATION_TOKEN> \
  --namespace ibm-brs-data-source-connector --create-namespace
```

The chart version is the one that IBM's page shows. Take the version from the command that the dashboard gave you if it differs.

These optional flags change the install.

| Flag | What it does |
|---|---|
| `--set volumeClaimTemplate.storageClass=<storage-class-name>` | Sets the storage class for the connector's persistent volume. Classic clusters need it, because the default VPC storage class cannot be used on Classic clusters. A VPC File CSI storage class needs a custom storage class with GID 1000 and UID 1000, because the connector runs as a non-root application |
| `--set replicaCount=<number>` | Sets the number of connector pods |
| `--set fullnameOverride=<name>` | Gives the connector pods a fixed name |
| `--set deploymentPlatform.rocp.sccEnabled=false` | Turns off security context constraints. Use it on IKS, because SCC belongs to OpenShift |
| `--set nodeSelector.<key>="<value>"` | Runs the pods on nodes with a label. Every worker pool carries the label `ibm-cloud.kubernetes.io/worker-pool-name=<worker-pool-name>` |
| `--set "tolerations[<index>].key"`, `.operator`, `.value`, `.effect` | Lets the pods run on tainted nodes. Operators are `Equal` and `Exists`. Effects are `NoSchedule`, `PreferNoSchedule` and `NoExecute` |

Table 2. Optional Helm flags.

IBM's page gives the default `replicaCount` as 3 in the flag list and as 2 in its resource section.

## Step 4: Check the install

List the Helm releases and the pods in the namespace.

```bash
helm list -n ibm-brs-data-source-connector
kubectl get pods -n ibm-brs-data-source-connector
```

The `helm list` output has a row for your release with the status `deployed`, and the chart and app version columns show the version installed. The pods are the connector replicas. Check that each pod shows `Running`.

Datamover and Velero are not in this list. Registration of the cluster as a source deploys them later.

## Step 5: Run the connector on a dedicated worker pool (optional)

A dedicated worker pool keeps the connector apart from other workloads. IBM suggests it for workload isolation and performance ([IBM: Data Source Connector for IKS and ROKS](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-data-source-connector-iks-roks)). Create the pool as IBM's worker pool documentation describes, then taint it.

```bash
ibmcloud ks worker-pool taint set --cluster <CLUSTER_NAME> --worker-pool <WORKER_POOL_NAME> \
  --taint "dedicated=data-source-connector:NoSchedule" -f
```

Install the chart with a node selector and a matching toleration. `<WORKER_POOL_NAME>` is the pool you created. The `\\.` escapes the dots in the label key.

```bash
helm upgrade --install dsc oci://icr.io/brs-charts/brs-ds-connector-chart \
  --version 7.3.12-release-20260713-2e7241a2 \
  --namespace ibm-brs-data-source-connector --create-namespace \
  --set secrets.registrationToken=<REGISTRATION_TOKEN> \
  --set fullnameOverride=dsc --set replicaCount=2 \
  --set nodeSelector.ibm-cloud\\.kubernetes\\.io/worker-pool-name="<WORKER_POOL_NAME>" \
  --set "tolerations[0].key=dedicated" --set "tolerations[0].operator=Equal" \
  --set "tolerations[0].value=data-source-connector" --set "tolerations[0].effect=NoSchedule"
```

The pods run on the nodes of that pool.

## Step 6: Check the version and upgrade

Upgrades of the connector are manual. IBM releases new connector versions with new service releases, and the service release notes announce them.

Read the installed version from the Helm chart or from the container image.

```bash
helm list -n ibm-brs-data-source-connector
kubectl get statefulset -n ibm-brs-data-source-connector -o jsonpath='{.items[0].spec.template.spec.containers[0].image}'
```

The image tag holds the version number. To list the versions available, log in to the registry and list the images.

```bash
ibmcloud cr login
ibmcloud cr images --restrict ext/brs/brs-ds-connector
```

Compare the two. An upgrade needs a fresh registration token from the dashboard. Run `helm upgrade` with the release name, the new `--version` and the token.

```bash
helm upgrade <RELEASE_NAME> oci://icr.io/brs-charts/brs-ds-connector-chart \
  --version <NEW_VERSION> --set secrets.registrationToken=<REGISTRATION_TOKEN> \
  --namespace ibm-brs-data-source-connector
```

`<NEW_VERSION>` is the chart version from the registry list.

To replace only the token, patch the secret and restart the StatefulSet. With the release name `dsc`, the secret is `dsc-brs-ds-connector-chart-reg-token` and the StatefulSet is `dsc-brs-ds-connector-chart`. `<BASE64_TOKEN>` is the new token, base64 encoded.

```bash
oc patch secret dsc-brs-ds-connector-chart-reg-token -n ibm-brs-data-source-connector \
  -p '{"data":{"registrationToken":"<BASE64_TOKEN>"}}'
oc rollout restart statefulset/dsc-brs-ds-connector-chart -n ibm-brs-data-source-connector
```

Watch the pods with `oc get pods -n ibm-brs-data-source-connector -w`, and read a pod's log with `oc logs <pod> -n ibm-brs-data-source-connector`.

## Next steps

Remove the connector with `helm uninstall <RELEASE_NAME> -n ibm-brs-data-source-connector` when you no longer need it. Delete the instance when nothing else uses it, so that nothing is left to bill.

- [Install a Data Source Connector on an OpenShift Virtualization cluster](install-a-data-source-connector-on-a-rovs-cluster.md) shows the install tested on that cluster type.
- [Automate IBM Cloud Backup and Recovery](automate-ibm-cloud-backup-and-recovery.md) lists the Terraform module `terraform-ibm-modules/iks-ocp-backup-recovery/ibm`, which does this install in code.

## Where these come from

- Data source connection for Kubernetes and OpenShift: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-data-source-connector-iks-roks](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-data-source-connector-iks-roks)
- Deploy a Data Source Connector: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-deploy_data_source_connector](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-deploy_data_source_connector)
- Terraform module: [https://registry.terraform.io/modules/terraform-ibm-modules/iks-ocp-backup-recovery/ibm/latest](https://registry.terraform.io/modules/terraform-ibm-modules/iks-ocp-backup-recovery/ibm/latest)
