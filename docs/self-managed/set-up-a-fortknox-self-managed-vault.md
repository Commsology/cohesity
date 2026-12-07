# Set up a FortKnox Self-Managed vault for Cohesity

Turn a second Cohesity cluster into an isolated, immutable vault on your own premises: platform rules, prerequisites, network and operating limits.

![FortKnox Self-Managed vault. The diagram shows: Primary cluster; Second cluster as isolated vault; Helios Self-Managed.](images/set-up-a-fortknox-self-managed-vault.drawio.svg)

[Download the editable diagram](images/set-up-a-fortknox-self-managed-vault.drawio.svg). Bold labels are the vault and what connects to it. Callout 1 is primary cluster. Callout 2 is second cluster as isolated vault. Callout 3 is Helios Self-Managed.

## Terms used in this page

- **FortKnox Self-Managed:** a second Cohesity cluster, converted into a vault cluster. FortKnox without "Self-Managed" is Cohesity's SaaS vault.
- **Vault cluster:** the cluster that holds an isolated, immutable (WORM) copy of backups from the primary cluster.
- **Vaulting window:** the period in which the vault opens outbound connections to the primary and pulls data.
- **Pairing:** the link between the primary and the vault, set up with node IPs or VIPs.
- **Physical air-gap toggle:** a 7.4.1 setting. When it is on, the vaulting interface cannot be used for restores or replication outside the window.
- **Recovery zone:** a cluster in a trusted network where you check vault data before restoring to production.
- **Quorum approval:** approval by more than one administrator for critical actions. Helios Self-Managed provides it.
- **Vault Admin:** the role of the local user that sets up the vault on both clusters.

## What the vault does

- The vault holds an isolated, immutable (WORM) copy of backups from the primary cluster.
- The vault pulls data. It opens outbound-only connections to the primary during a vaulting window. When the window closes, it drops the connections and pauses jobs.
- You cannot vault from Self-Managed into the SaaS FortKnox.

## Platform rules

- Production vaults must run on physical hardware. Any physical hardware supported for DataProtect is allowed. Virtual Edition is allowed only for a proof of concept.
- Cloud Edition is not supported as a vault.
- Cohesity's [best practices](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/best-practices.htm) call for physical isolation: a separate locked cage, no shared hardware and IPMI ports physically disconnected.
- The primary cluster must run 7.2.2_u2 or later.

## Prerequisites to convert a cluster

- Encryption at cluster level (set only when the cluster is created) or on every storage domain. Unencrypted storage domains must be deleted.
- Node-to-node encryption turned on. It is on by default for physical clusters from 7.1.
- The firewall set to deny everything except Management, and Management limited to one trusted IP.
- MFA turned on, including for the support user.
- No archive or replication policies, and the cluster must not be anyone's archive or replication target.
- The support channel turned off.
- A local user with the Vault Admin role on both clusters.

## Network

- The vault needs only outbound TCP 23335 and 23336 to the primary. Block all other inbound traffic except to a jump host.
- Use separate interfaces for management and vaulting.
- Do not share NTP, DNS, AD/LDAP or MFA services between the vault, production and recovery zones.
- Some restores need inbound rules on the vault: NFS for vCenter VM restores, and Data Protection for MongoDB.
- In 7.4.1, the physical air-gap toggle is available.

## Operation

- If vaulting does not finish inside the window, the paused task keeps its replication slot, and other vaulting and replication tasks can starve. Cohesity says to make the window long enough to finish.
- When nodes are added to or removed from the primary, update the pairing with the new node IPs or VIPs. If a node is removed from the vault, vaulting hangs and needs Support.
- A vault cannot be a replication target, and CloudArchive is not supported from a vault.
- Cohesity's [best practices](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/best-practices.htm) advise against restoring straight from the vault. They advise replicating to a cluster in a trusted recovery zone, checking that the data is clean, then restoring to production.
- Helios Self-Managed is optional. It adds quorum approval for critical actions. The same best practices advise a dedicated instance in the vault network and never registering the vault with SaaS Helios.
- Turning an existing replica cluster into a vault does not need a new full copy.
- 7.4.1 lets vault retention be shorter than primary retention.

## Supported workloads

The docs list these as qualified for vaulting:

- VMware VMs and vCloud Director
- physical servers and physical files
- NAS: NetApp NFS, Isilon NFS and SMB, and generic NAS
- SQL (file-based and VDI)
- Cohesity S3 views
- Oracle
- Azure VMs
- Microsoft 365
- Nutanix AHV
- MongoDB
- Cassandra

## Tenants

Organizations must be on in both clusters. For each tenant, the service provider:

1. creates storage domains on both clusters;
2. maps them during pairing;
3. creates the vaulting policy and assigns it to the tenant.

Tenants cannot change their own vaulting window.

## Fit with IBM Cloud

The rule that production vaults run on physical hardware is the main problem. An IBM Cloud bare metal server is not Cohesity-qualified hardware. A vault on IBM Cloud would be a VE, which is proof of concept only, or unsupported. Cohesity's documented answer to whether a vault on IBM Cloud bare metal running RHEL KVM VE counts as production is no.

The COS Cyber Vault deployable architecture reaches a similar goal with an immutable object bucket instead of a second cluster. [Archive Cohesity backups to IBM Cloud Object Storage](archive-cohesity-backups-to-ibm-cloud-object-storage.md) covers that route, and the [Cyber Vault set](../cyber-vault/index.md) covers the Beta vault.

## Next steps

- [Host Helios and Gaia yourself with Cohesity Self-Managed](host-helios-and-gaia-yourself.md) describes the manager that adds quorum approval.
- [Archive Cohesity backups to IBM Cloud Object Storage](archive-cohesity-backups-to-ibm-cloud-object-storage.md) covers an object-lock bucket as a vault.

## Where these come from

- FortKnox Self-Managed: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/fortknox-self.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/fortknox-self.htm)
- Key concepts: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/key-concepts.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/key-concepts.htm)
- FAQ: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/fk-sm-faq.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/fk-sm-faq.htm)
- Get started: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/get-started.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/get-started.htm)
- Best practices: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/best-practices.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/best-practices.htm)
- Vault considerations: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/vault-considerations.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/vault-considerations.htm)
- Supported workloads: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/supported-workloads-fksm.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/supported-workloads-fksm.htm)
- Vaulting for Organizations: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/vaulting-org.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/fortknox/self-managed/vaulting-org.htm)
- What's new in 7.4.1: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/WhatsNew741.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/WhatsNew741.htm)
