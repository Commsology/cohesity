# Understand what IBM Cloud Backup and Recovery does

IBM Cloud Backup and Recovery is an IBM-run, agent-based backup service. This page covers what it is, its names, its plan and how it differs from Cohesity SaaS.

![A server with a backup agent sends data to an IBM Cloud Backup and Recovery instance, which stores snapshots in the region.](images/what-is-ibm-cloud-backup-and-recovery.drawio.svg)

[Download the editable diagram](images/what-is-ibm-cloud-backup-and-recovery.drawio.svg). Bold labels are what the service consists of. Callout 1 is your server or cluster with a backup agent. Callout 2 is IBM Cloud Backup and Recovery instance (Cohesity engine, run by IBM). Callout 3 is snapshot storage in the region.

IBM runs the backup infrastructure. You create an instance, install agents and connectors next to your workloads, and the service does the rest. This page is background. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) is the first hands-on page.

## Terms used on this page

- **Instance:** one copy of the service that you order from the IBM Cloud catalog in a region and a resource group. It has its own dashboard, policies and storage.
- **Agent-based:** the service reads data through software that you install on each protected server, called a backup agent.
- **Application-consistent:** a backup of a database or application that the application can restore without repair, because the agent coordinates with it while it reads.
- **Data Source Connector:** the component in your network that carries data between your sources and the service. IBM's FAQ says it was formerly called the SaaS connector.
- **Connector Agent:** a small service on the source host that talks straight to the service, so that host needs no connector server.
- **Multizone region (MZR):** an IBM Cloud region that has several zones, each with its own data centre.
- **BYOK and KYOK:** bring your own key and keep your own key. The service supports both: BYOK with Key Protect and KYOK with Hyper Protect Crypto Services.
- **Context-based restrictions (CBR):** IBM Cloud rules that limit which networks can reach a service.

## What the service is

The service is agent-based and application-consistent. You buy it as a normal IBM Cloud service: you create an instance in a region and a resource group, and each instance has its own dashboard. The dashboard is the Cohesity interface under an IBM name.

The catalog calls the service "Backup and Recovery". The service name in IAM, the CLI and CBR is `backup-recovery`.

## Names the service goes by

| Name | Where it appears |
|---|---|
| IBM Cloud Backup and Recovery | The documentation title and the catalog |
| `backup-recovery` | The service name in IAM, CBR, the CLI, Terraform and endpoint host names |
| BRS (Backup and Recovery Service) | IAM documentation, Terraform module names, catalog tags and Helm chart names such as `brs-ds-connector-chart` |
| baas | Documentation file names, the Go SDK package and one CLI install line, `ibmcloud plugin install baas` |
| Data Source Connector | IBM's name for the Cohesity SaaS connector |
| Backup and Recovery Manager | IBM's name for the console that spans several instances (Cohesity's Helios global view) |

Table 1. Names for the service and where each appears.

## How it relates to Cohesity

The IBM documentation does not name Cohesity in its prose. The name shows in file names and paths: the agent installer is `cohesity_agent_<version>_linux_x64_installer`, and Windows agent logs sit under `C:\ProgramData\Cohesity\`.

- The API is the Cohesity v2 API (`/v2/data-protect/...`) behind an IBM host name. Each call needs an `X-IBM-Tenant-Id` header.
- Agent and connector version numbers match Cohesity releases. The documentation in use for these pages names version 7.3.12.
- Several IBM pages mirror Cohesity pages with the name changed, for example external targets, NAS protection groups and Hyper-V agents. The IBM documentation does not say whether each of these features works in the IBM service.

## What IBM changes compared with Cohesity's own SaaS

| Area | IBM Cloud Backup and Recovery |
|---|---|
| Buying and tenancy | An IBM Cloud resource instance per region, billed on the IBM Cloud bill |
| Identity | IBM Cloud IAM roles, not MyCohesity sign-in |
| Where the service runs | IBM Cloud multizone regions, not AWS, Azure or Google regions |
| Keys | Key Protect (BYOK) and Hyper Protect Crypto Services (KYOK) |
| Network | Private endpoints, virtual private endpoints for VPC, and context-based restrictions |
| Audit and metrics | IBM Cloud Activity Tracker events and IBM Cloud Monitoring metrics |
| Connector for VPC | A virtual server built from an IBM catalog image, not an OVA |
| Connector for IKS and ROKS | A Helm chart from IBM Container Registry |
| Connector Agent | A small agent on the source host with no connector VM; generally available in all regions |
| Automation | The IBM Cloud CLI plug-in, a Go SDK and Terraform resources named `ibm_backup_recovery_*` |

Table 2. What IBM adds or changes.

## Plans

The service has one plan, Premium. It is billed per GB-hour, so the price scales in a straight line with backup size. The plan cannot be changed after the instance is created.

## What IBM announced and when

| Date | Announcement |
|---|---|
| October 2024 | Service introduced |
| March 2025 | Files, folders and Microsoft SQL Server on VMware and VPC virtual servers |
| June 2025 | SAP HANA |
| July 2025 | us-east, us-south, eu-de, eu-gb and jp-tok for allow-listed customers |
| August 2025 | eu-es (Madrid) |
| September 2025 | ca-tor, br-sao, jp-osa and au-syd; Oracle; general availability in multiple regions and workloads on 30 September |
| December 2025 | Context-based restrictions; Backup and Recovery Manager for central monitoring, reports and alerts |

Table 3. Release notes up to December 2025.

Later release notes added these, in this order:

- Db2 on IBM Cloud virtual servers.
- General availability for Kubernetes and OpenShift on IKS and ROKS.
- OpenShift Virtualization virtual machines on ROKS, as a test and proof-of-concept feature that is not generally available, in au-syd only. The Connector Agent arrived in the same release.
- The Connector Agent in all regions.

An IBM community blog said PowerVS workloads and IBM Cloud Databases were "coming soon". No documentation page covers them.

## Other IBM backup offerings

- **Backup policies for VPC** is a different service. It takes snapshots of block volumes and file shares. Backup and Recovery backs up applications instead.
- **IBM Cloud Backup for Classic** is an older, separate Classic offering.

## What to read next

- [Architecture of IBM Cloud Backup and Recovery](architecture-of-ibm-cloud-backup-and-recovery.md) shows how the parts fit.
- [Security and compliance of IBM Cloud Backup and Recovery](security-and-compliance-of-ibm-cloud-backup-and-recovery.md) covers access, keys and immutability.
- [Automate IBM Cloud Backup and Recovery](automate-ibm-cloud-backup-and-recovery.md) covers the API, CLI, SDK and Terraform.
- [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) starts the hands-on path.

The tutorials in this folder run in this order for Linux files: order the instance, install a connector or Connector Agent, set up protection, back up, restore, clean up. The OpenShift Virtualization route has its own connector, registration, backup and restore pages.

## Where these come from

- About IBM Cloud Backup and Recovery: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-about-baas](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-about-baas)
- Creating an instance: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-instance-creation](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-instance-creation)
- IAM: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-iam](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-iam)
- Service availability: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-service-availability](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-service-availability)
- Release notes: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-updates](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-updates)
- FAQ: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-faq](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-faq)
- Comparison with backup policies for VPC: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-baas_comp_chart](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-baas_comp_chart)
- IBM community blog on general availability: [https://community.ibm.com/community/user/blogs/jacob-oleary/2025/09/30/ibm-cloud-backup-recovery-application-backup-now-g](https://community.ibm.com/community/user/blogs/jacob-oleary/2025/09/30/ibm-cloud-backup-recovery-application-backup-now-g)
