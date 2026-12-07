# Review what changed in Cohesity DataProtect 7.4 and 7.4.1

List the DataProtect 7.4 and 7.4.1 changes that matter to a self-managed or IBM deployment, the deprecation and the upgrade notes. Defender 2.2.1 is 7.4.1.

![Changes in Cohesity 7.4 and 7.4.1. The diagram shows: 7.4.0 changes; 7.4.1 changes Defender 2.2.1; Deprecation and upgrade notes.](images/review-what-changed-in-cohesity-7-4.drawio.svg)

[Download the editable diagram](images/review-what-changed-in-cohesity-7-4.drawio.svg). Bold labels are the releases and notes this page covers. Callout 1 is 7.4.0 changes. Callout 2 is 7.4.1 changes Defender 2.2.1. Callout 3 is deprecation and upgrade notes.

## Terms used in this page

- **Controlled availability (CA):** production quality, but you must ask Cohesity to turn the feature on.
- **Early access (EA):** not for production.
- **Virtual Edition (VE):** a Cohesity cluster that runs as virtual machines.
- **FortKnox Self-Managed:** a second cluster that you turn into an isolated, immutable vault.
- **Data Source Connector:** a small VM in a tenant network that reaches sources whose IP addresses overlap or are not routable.
- **Hybrid Extender:** an older VM in a tenant network that serves the same purpose.
- **Datamover:** the container that moves data when Cohesity protects Kubernetes.
- **QEMU guest agent:** a service inside a virtual machine that lets the host run commands in it.

Defender 2.2.0 is DataProtect 7.4.0. Only the items that matter to self-managed or IBM deployments are listed.

## Changes in 7.4.1

| Area | Change |
|---|---|
| Virtual Edition | VE is qualified on Red Hat OpenShift, single-node and multi-node. It is aimed at customers moving off VMware. |
| OpenShift Virtualization as a source | File-level recovery without an agent, using the QEMU guest agent. Instant recovery to the original or another location. Source-side deduplication for VMs and PVCs (CA). |
| VMware | NFSv4.1 for recovery mounts. Protection for VCF Automation (EA). |
| FortKnox Self-Managed | A physical air-gap toggle. Vault retention can be shorter than the primary's. Several node IPs can be entered at once during pairing. Duplicate pairings are blocked. |
| Cluster | SSH to the secure shell works through VIPs and follows a VIP when it moves between nodes. |
| Security | A certificate inventory API. Venafi as a customer-managed CA. SNMPv3 with AES-256 and SHA-2. FIPS 140-3 OpenSSL for AIX agents. |
| Agents | Scheduled agent upgrades (CA). Automatic tuning for physical file backups. |
| SmartFiles | Indexing of S3 views. Chunked S3 uploads. An S3 server-log template. |
| Kubernetes | Pod labels and priority class. Diagnostics collection. An option to skip PVC data. Better namespace recovery. |
| Cloud Edition | More AWS, Azure and GCP database workloads. Down-tiering of the primary copy to cold or archive storage (CA). |

Table 1. Changes in 7.4.1.

## Changes in 7.4.0

| Area | Change |
|---|---|
| Multitenancy | Data Source Connectors can be used alongside the Hybrid Extender for tenants with overlapping IP ranges. They upgrade in place. |
| External targets | A choice of object lock mode, Governance or Compliance, for AWS incremental-forever archives. |
| FortKnox Self-Managed | A just-in-time replication UI, clearer vault status, retention checks and a paired-clusters report. |
| Cluster management | A web server certificates tab. SSH network isolation for the secure shell. |
| Cloud Edition | Cloud Edition on OCI. More Azure and GCP workloads. |
| NAS | The NetApp REST (ONTAP) API. More Nutanix Files support. |

Table 2. Changes in 7.4.0.

## Deprecation

7.4.1 is the last release whose Linux agent supports CentOS 6, RHEL 6 and OEL 6. After it, keep the 7.4.1 agent, or back those hosts up over NFS shares with the generic NAS connector.

## Upgrade notes

- You can upgrade directly to 7.4.1 from 7.1 or later. From 6.8.x, go to 7.1.2_u6 first.
- Rollback is not supported.
- Keep data and metadata use under 85% before the upgrade. Garbage collection takes 3 to 4 days to catch up afterwards.
- Since 7.2.2 the base OS is RHEL 9 and time sync uses chronyd. Windows NTP sources are not supported.
- SQL log backups need port 11117 on the bridge-node VIPs reachable from the SQL host. In a multitenant setup it must be reachable on the Hybrid Extender IPs.
- Upgrade the cluster first, then the agents.
- Hold off the 7.4.1 Windows agent on Japanese (Shift-JIS) Windows.
- If you replicate Microsoft 365 mailboxes, the remote cluster must also be on 7.4.1.
- On Cloud Edition, pause Marketplace apps during the upgrade, because Flannel moves to the etcd v3 API.

None of the release-note pages shows a date. The Supported Software page for 7.4.1 does show one, so the release is at least as recent as that page.

## Next steps

- [Choose a Cohesity cluster edition](choose-a-cohesity-cluster-edition.md) shows where each edition runs.
- [Download Cohesity DataProtect images for IBM Cloud](download-cohesity-dataprotect-images.md) lists the 7.4.1 files.

## Where these come from

- What's new in 7.4.1: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/WhatsNew741.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/WhatsNew741.htm)
- What's new in 7.4: [https://docs.cohesity.com/docs/dataprotect/7.4/Content/ReleaseNotes/WhatsNew74.htm](https://docs.cohesity.com/docs/dataprotect/7.4/Content/ReleaseNotes/WhatsNew74.htm)
- Feature deprecation: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/CohesityFeatureDeprecation.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/CohesityFeatureDeprecation.htm)
- Upgrade notes: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/Upgrade.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/Upgrade.htm)
