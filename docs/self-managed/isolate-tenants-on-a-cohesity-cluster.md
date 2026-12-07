# Isolate tenants on a Cohesity cluster with Organizations

Serve many tenants from one Cohesity DataProtect cluster with Organizations: roles, isolation layers, limits, and the Hybrid Extender and Data Source Connector.

![Tenants on one Cohesity cluster. The diagram shows: Organization A; One Cohesity cluster isolation layers; Organization B.](images/isolate-tenants-on-a-cohesity-cluster.drawio.svg)

[Download the editable diagram](images/isolate-tenants-on-a-cohesity-cluster.drawio.svg). Bold labels are the tenants and the cluster they share. Callout 1 is organization A. Callout 2 is one Cohesity cluster isolation layers. Callout 3 is organization B.

## Terms used in this page

- **Organization:** Cohesity's name for a tenant. One cluster can serve many.
- **Service provider admin:** the user who creates Organizations.
- **Storage domain:** a pool of storage with its own deduplication domain and keys.
- **Impersonation:** the service provider acting as a tenant. Every action is audit-logged.
- **KMS:** a key management service. Each tenant needs its own external KMS server and vault.
- **VLAN:** a virtual LAN. Each tenant can have its own, with cluster VIPs on it.
- **Hybrid Extender:** a VM in the tenant's network that serves NFS, SMB, SQL and agent traffic to tenant hosts.
- **Data Source Connector:** a VM in the tenant's network that reaches sources whose IP ranges overlap. The IBM Cloud Backup and Recovery service uses the same connector type.
- **Realm:** a term that appears in a Cohesity supportability matrix for "Hybrid Extender Realms". Cohesity does not define it in the pages read.
- **CloudTier and CloudRetrieve:** moving cold data to an external target, and restoring from an archive on another cluster.

This matters to IBM because a service provider runs one cluster for many customers.

## The model

- A tenant is an Organization. Cohesity names three service-provider offers built on it: Backup as a Service, Disaster Recovery as a Service and Filer as a Service. Solution-guide PDFs exist for BaaS and DRaaS.
- **Once you turn Organizations on, you cannot turn it off.** An Organization ID can never be reused, even after deletion.

## Roles

- The service provider admin creates Organizations. It gives each one storage domains, views, identity sources (AD, LDAP, SSO or Keystone), users, sources, policies, protection groups and VLANs.
- Tenant users log in to the same cluster UI. They see only their own assets and cannot use cluster-level admin functions or the Dashboard.
- A tenant admin can only create users with the roles the service provider gave that tenant.
- The service provider can impersonate a tenant. Both sides can see the audit log.

## Isolation layers

| Layer | How |
|---|---|
| Storage and deduplication | Give each tenant its own storage domain. This creates a separate deduplication domain and separate keys. Tenants can share a storage domain for better deduplication, and access stays separate. |
| Keys | Each tenant must have its own external KMS server and vault. Sharing one KMS server across tenants is not supported. This applies to cloud KMS too. |
| Network | Give each tenant a VLAN, with cluster VIPs on that VLAN. If a tenant has no VLAN, its views may be visible to other tenants, though not accessible. |
| Network, overlapping IPs | Use a Hybrid Extender, or from 7.4 a Data Source Connector, inside each tenant's network. |
| NAT | Record the public NAT addresses in front of the nodes, so tenants reach the cluster through NAT. |

Table 1. How Organizations isolate tenants.

Three network set-ups appear in the Cohesity docs: a default subnet, a VLAN per tenant and a Hybrid Extender per tenant.

## Limits

- There is no DNS per tenant. The global DNS needs stub zones for every tenant's DNS.
- Marketplace apps do not support multitenancy.
- View names must be unique across the whole cluster.
- Replication fails if the source or target cluster has multitenancy on and a VLAN assigned to the tenant. Cohesity points to a knowledge-base article about 6.4.1c and later.
- For replication and CloudRetrieve, the same Organization ID and matching storage domains must exist on both clusters.
- With CloudTier, do not share a storage domain between tenants. Map each storage domain to one tenant.
- Storage domains and protection groups cannot be unassigned from a tenant once assigned.
- A whole vCloud Director instance cannot be assigned to a tenant that uses a Hybrid Extender. Sub-trees can be.

## Cohesity's advice

Cohesity's [best practices for Organizations](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/BestPracticesforOrganizations.htm) say:

- Keep Organization IDs to 10 characters and use the same ID on every cluster.
- For hosted backup on a shared hypervisor, turn on "Enable For All Organizations" for the backup VLAN.
- Use a separate VPN per remote tenant.
- On the source cluster, keep replication traffic separate from backup traffic.

## Hybrid Extender, Data Source Connector and realms

Cohesity has no concept page for these. The facts come from port tables, release notes and supportability pages.

- A Hybrid Extender talks to the cluster on TCP 29991, and on 11117 for Oracle SBT. It serves NFS, SMB, SQL and agent traffic to tenant hosts. It takes its configuration upload on TCP 29994.
- Agents behind a Hybrid Extender use node IPs, or VLAN VIPs if VLANs are set.
- From 7.2, SQL log backups need port 11117 on the Hybrid Extender IPs reachable from the SQL source.
- New in 7.4: Data Source Connectors can be used alongside the Hybrid Extender for tenants whose IP ranges overlap. Connectors upgrade in place.
- A connector reaches the cluster on TCP 443 (claim and certificates), 29991 and 11117.

Table 2 lists the workloads with a published multitenancy support matrix in 7.4.1.

| Network model | Workloads covered |
|---|---|
| Standard (no Hybrid Extender) | Hyper-V, AHV, ESXi, vCD, HyperFlex, physical, SQL (all modes), Oracle, SAP HANA, Sybase ASE, NetApp, Isilon, generic NAS, views, remote adapter, AD, Exchange, Office 365, AWS, external targets |
| Hybrid Extender | ESXi, physical, SQL (all modes), Oracle, SAP HANA, Sybase ASE, generic NAS, Isilon, external targets |
| Hybrid Extender realms | ESXi, physical, SQL (VM, volume, file and native), Oracle |

Table 2. Multitenancy support by network model.

## Multitenancy in Helios Self-Managed

- Helios Self-Managed can manage tenants across several multitenant clusters and give tenants one view. Cohesity says to contact Support before turning it on.
- Turning off Organization management in Helios does not turn off Organizations on the clusters.
- Tenant admins can add their own identity provider for SSO, run searches and run anti-ransomware scans.

For FortKnox Self-Managed with tenants, see [Set up a FortKnox Self-Managed vault](set-up-a-fortknox-self-managed-vault.md).

## What is not answered

- What a Hybrid Extender realm is. It looks like a narrower or newer mode with fewer supported workloads.
- Whether Helios multitenancy supports 7.3 or 7.4 clusters. Its page lists "7.1.2_u2 or later, 7.2.2".
- Whether the per-tenant KMS rule applies only to an external KMS, or also forbids tenants from using the internal KMS.

## Next steps

- [Open the ports and plan the network for a Cohesity cluster](open-the-ports-and-plan-the-network-for-a-cohesity-cluster.md) lists the Hybrid Extender and connector ports.
- [Host Helios and Gaia yourself with Cohesity Self-Managed](host-helios-and-gaia-yourself.md) covers the manager.

## Where these come from

- Multitenancy on a Cohesity cluster: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/MultitenancyOnCohesityCluster.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/MultitenancyOnCohesityCluster.htm)
- Plan and prepare Organizations: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/PlanandPrepareOrganizations.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/PlanandPrepareOrganizations.htm)
- Organizations features: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/Organizations_Multitenancy_Features.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/Organizations_Multitenancy_Features.htm)
- KMS in multitenancy: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/kms-in-multitenancy.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/kms-in-multitenancy.htm)
- Best practices for Organizations: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/BestPracticesforOrganizations.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/BestPracticesforOrganizations.htm)
- Supported multitenancy workflows: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/SupportedMultitenancyWorkflows.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/SupportedMultitenancyWorkflows.htm)
- Helios Self-Managed multitenancy: [https://docs.cohesity.com/docs/helios/2.0.0/self-managed/multitenancy/overview.htm](https://docs.cohesity.com/docs/helios/2.0.0/self-managed/multitenancy/overview.htm)
