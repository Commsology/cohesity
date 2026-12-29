# Cohesity on IBM Cloud: tested tutorials

This repository holds the pages of a guide to Cohesity on IBM Cloud. It explains what Cohesity is, how IBM sells and runs it, and gives step-by-step tutorials for backing up and restoring on IBM Cloud. There is no program to build or run. Everything is Markdown, with diagrams and screenshots.

The guide is also published as a website: <https://www.commsology.com/backup/cohesity/>. The site is easier to read than the raw files. Start with `docs/index.md` or `docs/findings.md` if you read the files here.

This is not an IBM or Cohesity product, and IBM and Cohesity do not support or endorse it. Product names belong to their owners.

## What it covers

| Folder | Topic |
|---|---|
| `docs/brs/` | IBM Cloud Backup and Recovery ("BRS"): an IBM-run backup service with Cohesity inside. Install agents and connectors, back up and restore Linux files, Windows files, SQL Server and ROVS VMs, and use the Classic-to-VPC migration tool. |
| `docs/defender/` | IBM Storage Defender Data Protect: the Cohesity software under the IBM name. Download, install on a bare metal KVM server, back up and restore, recover from failures, upgrade. |
| `docs/self-managed/` | Self-managed Cohesity DataProtect clusters on IBM Cloud: editions, networking, images, OpenShift protection, archive to Object Storage. |
| `docs/cyber-vault/` | IBM Cloud Object Storage Cyber Vault (closed Beta): a locked bucket that holds a safe copy of backups. |
| `docs/foundation/` | The shared test environment: VPC, subnet, Linux and Windows servers, SQL Server, Oracle, KVM host, OpenShift Virtualization. |
| `docs/findings.md` | What worked and what did not, for each product. |

## Status

The pages describe a lab that was run on IBM Cloud from September to November 2026. The lab's servers and clusters have since been deleted, and no new tests are being run (28 December 2026). Each command is tagged with the result it gave and the version it ran against, or marked untested. Trust a tested command for the version named in the page. Check an untested command before you use it. Product versions and IBM Cloud pages change, so check the vendor documentation for anything that matters to you.

## Requirements

To follow the tutorials you need an IBM Cloud account, the IBM Cloud CLI, and the Cohesity or IBM product the page covers. Replace every value in angle brackets, such as `<API_KEY>`, `<REGION>` or `<RESOURCE_GROUP>`, with your own. Do not store keys in files that go into version control.

## Licence

Apache License 2.0. See `LICENSE`.

## Contributions

This repository is published from a private source repository, and each publish replaces its files. Pull requests and issues are not accepted here. Contact details are on <https://www.commsology.com>.
