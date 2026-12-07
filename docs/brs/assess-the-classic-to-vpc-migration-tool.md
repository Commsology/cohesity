# Assess the Classic-to-VPC migration tool for IBM Cloud BRS

IBM's migration tool copies files from a Classic server to a VPC server through Backup and Recovery. This page lists what it does, needs, supports and lacks.

![The migration tool backs up files from a Classic server through Backup and Recovery and restores them to a VPC server.](images/assess-the-classic-to-vpc-migration-tool.drawio.svg)

[Download the editable diagram](images/assess-the-classic-to-vpc-migration-tool.drawio.svg). Bold labels are what the tool creates. Callout 1 is migration tool on a Tool server. Callout 2 is vPC server copy.

Read this page before you decide to use the tool. The tool is IBM's `brs-classic-to-vpc-migration-releases` repository, tag `v5.0.0`. Facts here come from its documents and Terraform files and from runs of it for Linux and Windows files.

## Terms used in this page

- **Migration tool:** a Terraform toolkit that moves the files and folders of a Classic server to a VPC server. It does not clone the operating system.
- **Tool server:** a Classic Ubuntu server on which you run the tool.
- **Source and target:** the Classic server that holds the files, and the VPC server that receives them.
- **Connector server:** a Data Source Connector, a virtual server in the VPC that carries data between the agents and the service.
- **Data source connection:** the object in the instance that groups a connector with the sources behind it.
- **Backup agent:** software on the source and the target that reads and writes the files.
- **Transit Gateway:** the IBM Cloud service that routes between Classic and the VPC.
- **Private endpoint (VPE):** a private address in the VPC for the instance.
- **Terraform state:** the file in which Terraform records what it created.
- **ACL:** access control list. It lists who may read, change or run a file.

## What the tool is

The tool is a Terraform toolkit. It uses IBM Cloud Backup and Recovery for the copy, with the same engine as the backup and restore pages of this series. It does three things:

1. It installs the backup agent on the Classic source and on the VPC target.
2. It runs one on-demand file backup of the source.
3. It restores that backup onto volumes that are already attached to the VPC target.

The tool prepares everything around the backup and the restore. Terraform and a Transit Gateway are added to the steps of the other pages.

## What you do, in order

1. Make a Tool server: a Classic Ubuntu server (24.04 Minimal) with git, internet access and the Classic VPN.
2. Get the IBM repository `brs-classic-to-vpc-migration-releases` at tag `v5.0.0`, which is not published with these pages, put it on the Tool server, and run `scripts/setup_classic_vsi.sh`. It installs the IBM Cloud CLI with four plug-ins and Terraform 1.7.5.
3. Copy the SSH keys for the target servers to the Tool server. For Windows, run `windows-setup.ps1` on the Windows server. It opens WinRM over HTTPS.
4. Open the network ports in the next table.
5. Sign in with an API key and export it as `TF_VAR_ibmcloud_api_key`.
6. Run `scripts/generate_tfvars.sh`. It asks for the migration name, resource group, Transit Gateway, instance, a Secrets Manager secret, the source and target servers, and the source and destination paths.
7. Run `terraform init`, then `terraform/scripts/migrate_interactive.sh` inside `screen`.
8. Delete the variables file afterwards. It holds passwords.

[Migrate Classic Linux files to VPC with IBM Cloud BRS](migrate-classic-servers-to-vpc-with-the-migration-tool.md) and [Migrate Classic Windows files to VPC with IBM Cloud BRS](migrate-classic-windows-servers-to-vpc.md) run these steps.

## What must exist first

- A VPC with the target server and empty volumes already attached.
- A Transit Gateway joined to the Classic network and the VPC.
- An IBM Cloud Backup and Recovery instance.
- A Secrets Manager instance with a secret. The tool's README requires it, but no variable or script in the tool uses it.

The README says the tool creates none of these. The Terraform can create them, in modes that `generate_tfvars.sh` turns off.

## What the tool creates and removes

| Item | Detail |
|---|---|
| Connector servers | Two in the VPC, one for the Classic side and one for the VPC side. Profile `bx2-4x16` by default, from a catalog image. |
| Data source connections | Two, one for each side. |
| Private endpoint | One, if the VPC has none. |
| Policy and protection group | A policy, and a plain file group with an empty applications list. |
| Registrations, backup and restore | The source and target registrations, one backup run and one restore per volume. |
| Addresses | No floating IPs and no public gateway. All servers use private addresses. |

Table 1. What the tool creates.

At the end the tool removes only its working folder on the source and a temporary key file. The connectors, the group, the policy and the backups stay until `terraform destroy`. `terraform destroy` removes the connectors. It does not delete the group's snapshot, and it leaves the agents on the source and the target.

## Ports

| Port | Used for |
|---|---|
| TCP 50051 | The connector calls the agents. |
| TCP 443 and 29991 | The connector calls the service. |
| TCP 22 | The Tool server reaches the source and the target. |
| TCP 5986 | WinRM, for Windows. |

Table 2. Ports the tool needs.

With a Private Access Gateway there are extra rules, and `/tmp` on the source must allow execution. The tool's own document names only TCP 50051. A Linux run also needed TCP 443 on the connector group and TCP 443 and 29991 on the private endpoint's security group. A Windows run also needed TCP 135, 445, 5985 and 5986.

## What the tool supports

| Item | Supported |
|---|---|
| Linux | RHEL 8 and 9, Ubuntu 22.04, 24.04 and 26, CentOS |
| Windows | Server 2016, 2019 and 2022; whole drives such as `D:\` since v4.0.0 |
| Source | Classic virtual server or Classic bare metal server |
| Target | VPC virtual server or VPC bare metal server |
| Accounts | The same account, or two accounts since v2.0.0 |
| Size | IBM's documents state tested up to 1 TB and no limit |
| Permissions | v4.0.0 states that permissions and folder layout are kept; ACLs are not mentioned |

Table 3. Support, from the tool's documents.

Runs of the tool confirmed these on the supported list: Ubuntu 24.04 on Linux, Windows Server 2022, file modes, owners, a hard-linked pair and the ACL of one folder. Windows Server 2016 and 2019, bare metal, and two accounts were not run.

SQL Server and Oracle are not mentioned anywhere in the tool's documents. Application-consistent backups and OpenShift virtual machines are not mentioned either. The tool's protection group is a plain file group. The `/` root folder is skipped.

## Limits of the tool

- **No check that the copy is right.** The tool checks that a snapshot exists and that the restore ended `Succeeded` or `SucceededWithWarning`. The restore is set to continue on error, so some files can fail without a failed job. Compare the copy yourself, for example with SHA-256 checksums. Restores through Backup and Recovery have returned hard-linked files empty and still reported success. The tool's restore kept a hard-linked pair intact.
- **No cutover.** The tool makes one full copy. It has no final sync, no step for the changes since the copy, and no rollback. A second run copies none of the changes. [Repeat or restart a Classic-to-VPC migration with BRS](repeat-and-restart-a-classic-to-vpc-migration.md) shows this.
- **A stop during the restore gives a second restore.** The tool does not record the first one.
- **Secrets.** The IBM Cloud API key is written to the Terraform state in plain text (IBM rates this MEDIUM). Root and Windows passwords sit in a JSON file. SSH host checks are off. WinRM uses Basic authentication. A pre-warm call uses `admin/admin`. With a new security group, the tool opens TCP 1-65535 from 10.0.0.0/8.
- **The documents disagree.** The README says the tool creates no VPC, and the Terraform README says it can. The connector size is `bx2-2x8` in one file and `bx2-4x16` in the code. The clone URL differs between files. A manual named in the text is missing. Some files describe variables that are not in `main.tf`. The release notes still have placeholder issue links.
- **Connector upgrade alerts.** The connectors are built from a fixed image, release 7.2.18. The service tries to upgrade them and raises a critical `DataSourceConnectorUpgradeFailed` alert for each, because the disk is too small.
- **The group keeps running.** The protection group is not paused and backs up the Classic server daily until you pause or delete it.

## Cost and duration

The tool needs a Tool server, two connector servers, the source and the target, a Transit Gateway and Backup and Recovery storage. The tool's documents give no cost figure. A small data set took about 15 minutes to apply. Fixed waits of 1 to 2 minutes sit between steps. Global routing on a Transit Gateway costs more and is on by default.

## How it relates to IBM's connector page

IBM's public documents also describe moving a Classic server from the connector server to the Connector Agent as part of a Classic-to-VPC migration (`migrate-classic-vpc-connector-agent`). That is a different task: it changes how an already protected server is backed up. The tool on this page copies the data.

## Next steps

- [Migrate Classic Linux files to VPC with IBM Cloud BRS](migrate-classic-servers-to-vpc-with-the-migration-tool.md)
- [Migrate Classic Windows files to VPC with IBM Cloud BRS](migrate-classic-windows-servers-to-vpc.md)
- For SQL Server, back up and restore with the SQL Server pages instead: [Back up SQL Server with IBM Cloud Backup and Recovery](back-up-sql-server.md).

## Where these come from

- IBM `brs-classic-to-vpc-migration-releases`, tag `v5.0.0`: README, `Networking.md`, release notes and Terraform files.
- IBM Cloud Backup and Recovery documentation: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
