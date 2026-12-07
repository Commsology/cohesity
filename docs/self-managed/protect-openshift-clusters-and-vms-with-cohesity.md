# Protect OpenShift clusters and VMs with Cohesity DataProtect

What Cohesity 7.4.1 installs in an OpenShift cluster, how it protects namespaces and VMs, and why it cannot share a cluster with another OADP.

![What Cohesity installs in an OpenShift cluster. The diagram shows: OADP operator Cohesity installs; Datamover on each worker; Protected namespaces and VMs; Cohesity cluster VIPs, TCP 3000.](images/protect-openshift-clusters-and-vms-with-cohesity.drawio.svg)

[Download the editable diagram](images/protect-openshift-clusters-and-vms-with-cohesity.drawio.svg). Bold labels are what registration adds. Callout 1 is oADP operator Cohesity installs. Callout 2 is datamover on each worker. Callout 3 is protected namespaces and VMs. Callout 4 is Cohesity cluster VIPs, TCP 3000.

## Terms used in this page

- **Velero:** the open-source Kubernetes backup tool that Cohesity uses.
- **OADP:** the Red Hat OpenShift APIs for Data Protection operator. It deploys Velero on OpenShift. Cohesity installs its own copy.
- **CRD:** a custom resource definition. Velero's CRDs are cluster-wide.
- **Datamover:** the container on each worker that moves data to the Cohesity cluster.
- **DataProtect Plugin:** the Cohesity plugin that lets Cohesity select individual VMs.
- **KubeVirt and OpenShift Virtualization:** the virtual machine layer of OpenShift.
- **CSI snapshot:** a volume snapshot taken through the storage driver. It is crash-consistent.
- **QEMU guest agent:** a service inside a VM that lets the host run commands, for example for file-level recovery.
- **ROVS:** Red Hat OpenShift Virtualization Service on IBM Cloud, on VPC bare metal.
- **Regional DR:** OpenShift Data Foundation disaster recovery, which uses OADP and Velero objects.
- **SCC:** a security context constraint, OpenShift's pod permission rule.
- **NAD:** a NetworkAttachmentDefinition, the object that defines a secondary network.

Page names in the Source columns refer to the Cohesity 7.4.1 pages listed in "Where these come from". The OpenShift Virtualization pages disagree with each other in places. The plan page's list of considerations is older than some of the feature pages. It says there is no incremental backup, no file-level recovery inside VMs and no VM quiescing, while newer pages describe incremental runs and file-level recovery through the QEMU guest agent. Both are recorded where it matters.

## What Cohesity installs in the cluster

Plain Kubernetes gets a Velero that Cohesity deploys itself. Red Hat OpenShift gets the OADP operator, which Cohesity deploys into its own namespace.

| Item | Plain Kubernetes | Red Hat OpenShift | Source |
|---|---|---|---|
| Namespace | `cohesity-<cluster-id>` | `cohesity-<cluster-id>` | K8s register; OCP-V register |
| Velero | Deployed by Cohesity. 1.16.2 for Kubernetes 1.18 and later, and 1.8.1 for earlier versions. | Deployed by the OADP operator that Cohesity installs. | Supported Software; K8s upgrade; OCP-V register |
| Operator | None | `redhat-oadp-operator.<cohesity-namespace>`, channel stable-1.4. It needs OpenShift 4.17 or later. | OCP-V plan; OCP-V register |
| Datamover | A pod on each worker, with a Service per node. The clean-up workaround calls it a DaemonSet. | Same | K8s overview; K8s register |
| Plugins | Velero AWS plugin | Velero AWS, OpenShift and KubeVirt plugins (deployed by OADP), plus the Cohesity DataProtect Plugin, which is needed to select individual VMs. | K8s register; OCP-V register; OCP-V selected VMs |
| CRDs | Velero's, labelled `component=velero` | The OADP operator's, labelled `operators.coreos.com/redhat-oadp-operator.<cohesity-namespace>` | K8s upgrade; OCP-V register |
| Service account | You create one (Cohesity suggests `cohesity` in `default`) with cluster-admin, plus a long-lived token Secret. Custom roles are early access only. | Same | K8s plan; OCP-V plan |
| SCCs and ClusterRoles made by Cohesity | Not documented. | Not documented. | None |

Table 1. What registration installs.

- You register in the UI under Data Protection, Sources, with the API endpoint, the bearer token and the image locations.
- Optional settings are a PriorityClass, and labels and annotations for the pods and Services that Cohesity deploys. Changing them restarts the Velero and Datamover pods.
- Only user namespaces are protected. `kube-system` and other system namespaces are not.

## How the cluster and Cohesity talk

| From | To | Port | Purpose |
|---|---|---|---|
| Cohesity nodes | Kubernetes API | the API port (6443 in the examples) | Control and access to the Velero API |
| Cohesity nodes | Worker nodes | TCP 32000 to 32000 plus the number of workers | Cohesity to Datamover |
| Kubernetes cluster | Cohesity VIPs | TCP 3000 | Velero's S3 traffic for metadata backup and restore |

Table 2. Ports for Kubernetes protection.

- The Datamover can be exposed as NodePort (30000 to 32767) or LoadBalancer. This Service Type choice is early access, and so are Interface Groups, which pin the traffic to chosen Cohesity VLANs.
- After registration, list the per-node ports with `kubectl get services -n cohesity-<cluster-id>` and open them.
- Clusters behind NAT gateways (dynamic, static or PAT) are not supported.
- The Cohesity cluster needs a certificate with a SAN field.
- Velero's S3 access uses embedded S3 credentials by default. Replication targets must be 7.3 or later.
- If the OpenShift cluster has no external IP support, a configuration change may be needed. Ask Cohesity.

## Image registry and air-gapped clusters

- Push the Datamover image to a registry the cluster can reach. There is no fallback to a public image. The page shows `docker` or `podman` and `skopeo copy`.
- Push the DataProtect Plugin image the same way. The Docker commands must run on an amd64 machine.
- Velero, the Velero plugins and the OpenShift plugin come from public registries if their fields are blank. An air-gapped cluster must give a registry path for each. Cohesity publishes these images on its downloads page ([Download Cohesity DataProtect images for IBM Cloud](download-cohesity-dataprotect-images.md)).
- The OADP operator comes from Red Hat's operator catalogue with channel stable-1.4. The docs do not say how to supply it on a disconnected cluster.

## Storage

- Backup of a PVC in Filesystem or Block mode is supported.
- CSI snapshots are optional for namespaces and off by default (the "Leverage CSI snapshot" toggle). They are crash-consistent.
- When you select individual VMs, CSI snapshots are switched on and required.
- For VMs, Cohesity uses the KubeVirt VM snapshot API, which snapshots all of a VM's disks at once.
- The docs do not name a VolumeSnapshotClass requirement.
- With CSI snapshots on, a PVC holding very many files can time out while mounting. Turning CSI snapshots off is the workaround.
- Restores to another cluster need the same storage class, or a storage-class mapping in the restore dialog.
- App-consistent backup of containers uses quiesce rules run through Velero hooks.

## Upgrade and removal

- Upgrade on plain Kubernetes: stop jobs, run `kubectl delete crds -l component=velero`, then edit the source with the new image paths.
- Move from Velero to OADP on OpenShift: stop jobs, delete the Cohesity namespace, run `oc delete crds -l component=velero`, then edit the source.
- DataProtect Plugin upgrade: delete the Cohesity namespace, then edit the source. Registration redeploys the Datamover.
- Editing a source to change the Velero or plugin images looks successful but does not apply. The workaround is to delete the Velero deployment in the Cohesity namespace first.
- To unregister, delete the protection groups first. Manual clean-up on OpenShift deletes the Cohesity namespace, the CRDs labelled by the Cohesity OADP operator, and that operator.

## Why Cohesity cannot share a cluster with another OADP

Cohesity documents a second OADP or an existing Velero as not supported.

- If another OADP operator with a different stable channel is deployed, the Cohesity operator deployment is not supported.
- If Velero CRDs already exist, the OADP operator cannot be deployed by default. The documented fix is to delete the CRDs, then refresh the source.
- The upgrade steps delete every CRD labelled `component=velero`. That selector is not limited to Cohesity's own objects.

| Question | Answer | Source |
|---|---|---|
| Own namespace? | Yes, `cohesity-<cluster-id>` | OCP-V register |
| Installs velero.io CRDs? | Yes, through its OADP operator. Velero CRDs are cluster-wide. | OCP-V register; OCP-V plan |
| Overwrites existing CRDs? | No. It stops and tells you to delete them first. | OCP-V plan |
| Side by side with a customer OADP? | No, if the other OADP uses a different channel. The docs say nothing about a customer OADP on the same channel. | OCP-V plan |
| Can Cohesity use the customer's OADP? | Not documented. | None |

Table 3. Living alongside an existing Velero or OADP.

A ROVS cluster that runs OADP 1.5.8 has 13 `velero.io` CRDs, and Regional DR depends on them. OADP 1.5 is on Red Hat's 1.5 channel, not stable-1.4. By Cohesity's documents, registration would stop at the CRD check, and the documented way past it is to delete those CRDs. That removes the Velero objects that Regional DR relies on. This is an inference from the documents and was not tested. Do not register a cluster that already runs OADP.

## OpenShift Virtualization protection

| Item | Value | Source |
|---|---|---|
| OpenShift as a Kubernetes source | 4.4 to 4.22, x86_64 only | Supported Software |
| KubeVirt (VM) protection | OpenShift 4.17 to 4.22, x86_64 only | Supported Software |
| OADP operator deployment | 4.17 or later | OCP-V plan |
| Instant recovery | OpenShift 4.18 or later and DataProtect 7.3.1 or later | OCP-V plan |
| Where supported | "only in on-premise environments" | OCP-V plan |

Table 4. Versions. Whether Cohesity treats ROVS, which is IBM Cloud VPC bare metal managed by IBM, as on-premises is not answered.

| Capability | Status in the 7.4.1 docs | Source |
|---|---|---|
| Back up a whole namespace (VMs, PVCs, metadata) | Yes. Cohesity advises protecting whole namespaces with CSI snapshots. | OCP-V backup |
| Back up selected VMs | Yes. Needs the KubeVirt plugin and the DataProtect Plugin installed by OADP. CSI snapshots are forced on. | OCP-V selected VMs |
| Block-mode PVCs | Yes. Use the latest Datamover. | OCP-V backup; OCP-V plan |
| Incremental backup | The plan page says it is not supported. The backup pages say on-demand runs default to incremental and list an incremental SLA. | OCP-V plan; OCP-V backup |
| Source-side deduplication for VMs and PVCs | Controlled availability. A sparse filesystem PVC comes back thick. | OCP-V dedup |
| Consistency | Crash-consistent through CSI snapshots. The plan page says VM quiescing is not supported, but also says the guest agent needs permission to run `guest-fsfreeze` when SELinux is on. For sure consistency, power VMs off. | OCP-V plan |
| Paused VMs | A paused VM in the namespace makes the backup fail. | OCP-V plan |
| LVM or a file system over several disks | May corrupt data, because disk snapshots are not taken at the same instant. | OCP-V plan |
| Restore to the original location | Restores only objects that are missing. Existing ones are not overwritten, and the override option is not supported. | OCP-V recover; OCP-V plan |
| Restore to another namespace or cluster | Yes, to a registered OpenShift source. The namespace can be renamed and storage classes mapped. The same machine type must exist on the target. | OCP-V recover; OCP-V plan |
| Restore selected VMs | Yes. Only the metadata linked to those VMs is restored. | OCP-V recover VMs; OCP-V plan |
| Instant recovery | Yes. The VM runs from a Cohesity NFS view while data copies to the target volume, with lower performance during the copy. Cohesity suggests a copy restore for powered-off VMs. | OCP-V recover VMs |
| File-level recovery inside a VM | The plan page says it is not supported. The newer file restore pages describe it, to the original VM or another VM, Linux to Linux and Windows to Windows only. | OCP-V plan; OCP-V file restore |
| Download files from a VM backup | Yes (browse and download). | OCP-V download |
| File restore from a container PVC | Yes, for PVC volumes only. Archives support download only. | K8s file restore |

Table 5. OpenShift Virtualization capabilities in 7.4.1.

### File-level recovery requirements

- The QEMU guest agent must be installed and running, with `AgentConnected` True on the VMI.
- `guest-exec` and `guest-exec-status` must be enabled in the guest agent. They are off by default.
- On Linux with SELinux, the page tells you to make the guest agent's SELinux domain permissive. LVM tools must be present in the guest. rsync (Linux) or robocopy (Windows) does the copy.
- On OpenShift 4.19, file-level recovery can fail if a block-mode PVC is already hotplugged.
- The target file system must support extended attributes. NFS targets may fail.

### Other limits

- Restoring a VM with only some of its PVCs selected is not supported, and the VM does not start.
- A NetworkAttachmentDefinition in a different namespace from the VM is not backed up.
- A hotplugged disk is not seen inside a restored VM until the VM restarts.
- A restore fails if the storage class was deleted and does not exist on the target.
- Target data volumes are created without an explicit volume mode. Nothing else is documented about DataVolumes.
- No specific storage class is required or qualified. ODF RBD is not named. The class needs CSI snapshot support, and Block mode is supported.

## Before you register a ROVS cluster

- Use a cluster with no OADP and no Velero CRDs. It must run OpenShift 4.18 or later for instant recovery, and 4.17 is the minimum for VM protection.
- Push these images to a registry the cluster can reach: Datamover, DataProtect Plugin, Velero, and the Velero AWS, OpenShift and KubeVirt plugins. With private-only paths, fill in every field. The docs do not say how a private-only cluster reaches the OADP operator (Red Hat catalogue, stable-1.4). Check that OperatorHub on ROVS can install it.
- Open these ports: Cohesity to the API on 6443, Cohesity to the workers on TCP 32000 plus the number of workers, and the cluster to a Cohesity VIP on TCP 3000. No NAT may sit on the path.
- For file restore without an agent, enable `guest-exec` in the guest agent and set SELinux as the page says, before the backup. Do not use LVM spread across disks in the test VMs.
- Put the localnet NetworkAttachmentDefinition in the VM's own namespace, or it is not backed up.
- Ask Cohesity whether ROVS counts as on-premises under its support statement.
- Whether a VM backup runs incrementally in 7.4.1: record what the run reports, because the docs disagree.

A VE that runs on ROVS, covered in [Run Cohesity Virtual Edition on OpenShift](run-cohesity-virtual-edition-on-openshift.md), installs nothing into OpenShift's Velero, so the OADP conflict does not apply to it.

## What is not answered

- Which ClusterRoles, SCCs and service accounts Cohesity's OADP deployment creates.
- Whether Cohesity can reuse a customer's OADP, or run beside OADP 1.5 on its own channel.
- Whether a VolumeSnapshotClass is needed for ODF RBD, and which one.
- How a private-only cluster installs the OADP operator.
- Whether BRS can protect OpenShift Virtualization VMs: IBM Cloud Backup and Recovery offers it only as a test feature in one region. The [IBM Cloud Backup and Recovery set](../brs/index.md) covers the service.

## Next steps

- [Run Cohesity Virtual Edition on OpenShift](run-cohesity-virtual-edition-on-openshift.md) covers the cluster itself on OpenShift.
- [Check Cohesity CST before choosing it for OpenShift](check-cohesity-cst-before-choosing-it-for-openshift.md) covers the Storware route.

## Where these come from

All pages are under `https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/`.

- K8s overview: [Container/kubernetes-overview.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/kubernetes-overview.htm)
- K8s plan: [Container/plan-prepare.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/plan-prepare.htm)
- K8s register: [Container/register.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/register.htm)
- K8s upgrade: [Container/upgrade-velero.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/upgrade-velero.htm)
- K8s protect: [Container/protect.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/protect.htm)
- K8s quiesce: [Container/quiescing-kubernetes.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/quiescing-kubernetes.htm)
- K8s file restore: [Container/granular-recovery.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/granular-recovery.htm)
- OCP-V overview: [Container/rhov-overview.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/rhov-overview.htm)
- OCP-V plan: [Container/rhov-plan-prepare.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/rhov-plan-prepare.htm)
- OCP-V register: [Container/rhov-register.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/rhov-register.htm)
- OCP-V upgrade: [Container/rhovupgrade-velero.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/rhovupgrade-velero.htm)
- OCP-V backup: [Container/rhov-backup.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/rhov-backup.htm)
- OCP-V selected VMs: [Container/selectedvmsrhov-backup.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/selectedvmsrhov-backup.htm)
- OCP-V dedup: [Container/deduplicationvms-pvc.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/deduplicationvms-pvc.htm)
- OCP-V recover: [Container/rhov-recover.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/rhov-recover.htm)
- OCP-V recover VMs: [Container/selectedvmsrhov-recover.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/selectedvmsrhov-recover.htm)
- OCP-V file restore: [Container/recoverfilesfolvmsrhov.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/recoverfilesfolvmsrhov.htm)
- OCP-V download: [Container/download-filesrhov.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Container/download-filesrhov.htm)
- Supported Software: [ReleaseNotes/SupportedVersions.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/SupportedVersions.htm)
