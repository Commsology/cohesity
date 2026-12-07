# Secure IBM Cloud Backup and Recovery access and data

Backup and Recovery uses IAM for access, IBM-managed or your own keys for encryption, DataLock for immutable snapshots, and IBM Cloud services for audit.

![The Backup and Recovery instance is controlled by IAM access, encrypted with a key, restricted by a private endpoint, protected by DataLock snapshots and audited.](images/security-and-compliance-of-ibm-cloud-backup-and-recovery.drawio.svg)

[Download the editable diagram](images/security-and-compliance-of-ibm-cloud-backup-and-recovery.drawio.svg). Bold labels are the six control areas on this page. Callout 1 is iAM sign-in and access. Callout 2 is your root key or IBM-managed key. Callout 3 is private endpoint network restriction. Callout 4 is dataLock immutable snapshots. Callout 5 is audit, logs and alerts.

This page states what IBM's documentation says. IBM and you share the work, and a table near the end splits it.

## Terms used on this page

- **IAM:** IBM Cloud Identity and Access Management. It decides who can do what in the account.
- **Platform role and service role:** a platform role (Viewer, Operator, Editor, Administrator) controls the instance as an IBM Cloud resource. A service role (Reader, Writer, Manager) controls what a user can do inside the dashboard.
- **BYOK:** bring your own key. You supply a root key held in Key Protect.
- **KYOK:** keep your own key. You supply a root key held in Hyper Protect Crypto Services (HPCS).
- **Root key CRN:** the IBM Cloud resource name of the root key. You give it when you create the instance.
- **DataLock:** write once, read many protection for snapshots and archives. A locked snapshot cannot be changed or deleted until the lock ends.
- **Context-based restrictions (CBR):** IBM Cloud rules that allow access to a service only from named networks.
- **Activity Tracker Event Routing:** the IBM Cloud service that carries audit events to a target such as IBM Cloud Logs.

## Sign-in and access control

IBM Cloud IAM controls access. Users open the instance dashboard from the IBM Cloud console with **Launch dashboard**. Single sign-on and multi-factor authentication most likely come from the IBM Cloud account, but no IBM page says how either works for this service.

IAM supports custom roles. Access can cover all instances or one instance.

### IAM roles

The service name is `backup-recovery`.

| Role | Type | What it allows |
|---|---|---|
| Viewer | Platform | See instances, plan and usage |
| Operator | Platform | One page says it is not used; another says it can view the dashboard |
| Editor | Platform | Create and delete instances |
| Administrator | Platform | All platform actions and assigning access |
| Reader | Service | View sources, protection groups, policies and recoveries |
| Writer | Service | Reader, plus change groups, policies and sources, run restores, manage connectors and agent upgrades |
| Manager | Service | Writer, plus privileged actions: change DataLock, delete snapshots and resources |

Table 1. IAM roles for the service.

The IAM action IDs are `backup-recovery.dashboard.view`, `backup-recovery.dashboard.edit` and `backup-recovery.dashboard.manage`. The last one covers DataLock changes and deletion.

IBM's two IAM pages describe Operator and Manager differently. One says Operator is not used and Manager can change DataLock. The other says Operator can view the dashboard and Manager manages sources, policies and groups.

## Encryption and keys

- IBM encrypts all data at rest and in transit by default.
- The default encryption uses random keys and an all-or-nothing transform. IBM writes the page in IBM Cloud Object Storage terms.
- Key Protect (BYOK) and Hyper Protect Crypto Services (KYOK) are both offered.
- You set the key when you create the instance, by giving the root key CRN in the catalog parameter `kms-root-key-crn`. The IAM authorization must exist first: source "Backup and Recovery Service", target Key Protect, role Reader. [Encrypt backups with your own key](encrypt-backups-with-your-own-key.md) walks through it.
- Changing the key or adding one later is not documented. The plan cannot be changed either.
- The Key Protect page describes key rotation, disabling a key and crypto-shredding. Deleting the root key makes the data unreadable in about 90 seconds. A key cannot be deleted while a bucket with a retention policy uses it. A deleted key can be restored within 30 days.
- IBM copied the key life-cycle text from the Object Storage documentation. It speaks of buckets that you do not see in this service, and it does not explain how it applies to backup data.
- The HPCS page is linked from the encryption overview but is not in the table of contents. Only the Key Protect steps are published.

Cohesity's own SaaS supports only AWS KMS and Azure Key Vault for customer keys. IBM uses Key Protect and HPCS.

## Immutability with DataLock

- DataLock is on by default in new policies, for backup, replication, archive and CloudSpin targets.
- The lock period must be less than or equal to the retention period. It counts from the time the snapshot was created.
- A user with the Data Security (DSO) role can change DataLock settings. Other users cannot change it on a policy once it is set.
- In IAM terms, the Manager role can modify DataLock.
- IBM's built-in policies are Bronze, Silver and Gold. The getting-started page gives Bronze a 30-day retention with a 90-day DataLock. Gold, Silver and Bronze also keep extended copies for 90 days to 3 years.
- The documentation does not say whether IBM or Cohesity operators can delete DataLocked data, or whether the underlying buckets use Object Storage object lock or retention policies.

The getting-started page's Bronze figures break the rule on the DataLock page, "the lock must be no longer than retention". A new instance does not follow the getting-started page: its Bronze policy kept and locked backups for 30 days, Gold for 1 week and Silver for 2 weeks, each lock equal to its retention. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) shows the policy list.

## Network restrictions

- Context-based restrictions are supported. The service name and `serviceRef` are both `backup-recovery`.
- A rule can cover the whole service, or specific resources and API groups.
- Rules apply to direct access and to access through the Backup and Recovery Manager.
- CBR covers only the Backup and Recovery API. It does not cover the resource controller, IAM policy, Global Search, tagging, CBR or Secrets Manager APIs.
- If other services' CBR rules protect resources that this service uses, such as Key Protect, add `backup-recovery` as a service reference in the network zone. Otherwise some operations can fail.
- Public and private endpoints cannot be turned off, so CBR is the way to limit access.

## Audit, logs and alerts

| Feature | What IBM provides |
|---|---|
| Audit | Activity Tracker Event Routing events. Platform events cover instance create, update, delete and keys. Management events cover each `/v2/...` call: policies, groups, runs, recoveries, sources, connections, agent download and upgrade. You view them in IBM Cloud Logs |
| Metrics | IBM Cloud Monitoring platform metrics, such as backup and recovery job counts (success, failed, running), consumed storage, and protected and registered objects |
| Alerts | Email, Syslog, SNMP and webhook rules, set in the instance dashboard. [Set up backup alerts](set-up-backup-alerts.md) builds one |
| CBR audit | CBR events come from the CBR service, not from this service |

Table 2. Audit, metrics and alert features.

Cohesity's SaaS offers CSV download, email and webhooks for audit. IBM adds Activity Tracker, which can send audit events to IBM Cloud Logs or any Event Routing target, IBM Cloud Monitoring, and Syslog and SNMP alert outputs.

## Compliance

- The catalog entry has no compliance tags such as `fs_ready` or `hipaa`.
- An IBM community blog says the service helps meet SOC 2, FS Cloud and DORA requirements with auditable logs. That is a marketing statement, not a list of certifications.
- No documentation page lists certifications such as SOC, ISO, FS Cloud Validated, HIPAA or C5.

## Shared responsibility

| IBM | You |
|---|---|
| Runs and scales the back end across the zones of the region | Deploy and scale connectors and agents |
| Upgrades the back end and the backup connectors | Upgrade backup agents |
| Creates tenants, endpoints, networking, storage and default policies | Create policies that fit your needs |
| Encrypts data at rest and in transit | Manage Key Protect or HPCS keys and authorizations |
| Keeps the service running if one zone fails | Restore workloads into another zone |

Table 3. Who does what.

## Questions the documentation does not answer

- Whether the service is FS Cloud Validated, or SOC 2 or ISO 27001 certified.
- How multi-factor authentication and identity provider federation are enforced for the dashboard.
- Whether IBM operators can delete DataLocked backups.
- Whether the root key can be rotated or changed after the instance is created, and what happens to backups if the key is disabled.

## Next steps

- [Encrypt backups with your own key](encrypt-backups-with-your-own-key.md) uses Key Protect with a new instance.
- [Reach IBM Cloud Backup and Recovery over a private endpoint](reach-the-service-over-a-private-endpoint.md) keeps API traffic off the public internet.
- [Architecture of IBM Cloud Backup and Recovery](architecture-of-ibm-cloud-backup-and-recovery.md) shows where data is stored.

## Where these come from

- IAM: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-iam](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-iam)
- IAM roles and actions: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-iam-docs-template](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-iam-docs-template)
- Responsibilities: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-responsibilities-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-responsibilities-backup-recovery)
- Key Protect: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-kp](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-kp)
- Encrypting your data: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-encrypting_your_data](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-encrypting_your_data)
- Instance creation: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-instance-creation](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-instance-creation)
- DataLock: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-datalock](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-datalock)
- Managing policies: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-manage-policies](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-manage-policies)
- Context-based restrictions: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-cbr](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-cbr)
- Service endpoints: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-service-endpoints](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-service-endpoints)
- Activity Tracker events: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-at_events](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-at_events)
- Monitoring: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-monitoring](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-monitoring)
- Alert settings: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-configure_alert_notification_settings](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-configure_alert_notification_settings)
- IBM community blog: [https://community.ibm.com/community/user/blogs/jacob-oleary/2025/09/30/ibm-cloud-backup-recovery-application-backup-now-g](https://community.ibm.com/community/user/blogs/jacob-oleary/2025/09/30/ibm-cloud-backup-recovery-application-backup-now-g)
