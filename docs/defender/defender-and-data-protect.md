# Understand IBM Storage Defender and Data Protect

IBM Storage Defender is a family of data protection products. Data Protect is the Cohesity backup cluster in it. This page names the parts and how they connect.

![IBM Storage Defender: the Data Management Service and the Data Resiliency Service run as IBM-run services. In your data centre, a Data Protect cluster backs up workloads and is claimed by the Data Management Service. A Connection Manager sends metadata to the Data Resiliency Service and coordinates VM recovery.](images/defender-family.drawio.svg)

The diagram shows the parts of Defender that this documentation set uses. The Data Protect cluster and the Connection Manager run in your data centre. The Data Management Service and the Data Resiliency Service are IBM-run services that you sign in to with an IBMid. [Download the editable diagram](images/defender-family.drawio.svg).

## Terms used on this page

- **IBM Storage:** the IBM business unit that sells Defender.
- **Defender:** a family of products sold under one licence.
- **Data Protect:** the Cohesity DataProtect scale-out backup cluster, resold in the Defender family. Version numbers such as 7.4.1 are Cohesity's.
- **Defender release number:** IBM's bundle version, such as 2.2.1. One Defender release ships one or more Data Protect versions.
- **Data Management Service (DMS):** an IBM-run service that manages Data Protect clusters from one place.
- **Data Resiliency Service (DRS):** an IBM-run service that adds governance, test recovery and threat detection for Data Protect and other IBM Storage products.
- **Connection Manager:** the on-premises agent that connects DRS to your systems.

## How the parts fit

- IBM Storage sells Data Protect as part of Defender. The cluster software is Cohesity's. The image that IBM ships for the KVM platform is byte-identical to Cohesity's file.
- Data Protect clusters are managed from DMS. A cluster that DMS manages is "claimed". [Understand the IBM Storage Defender Data Management Service](defender-data-management-service.md) describes claiming.
- DRS sits over Data Protect, FlashSystem, Storage Protect and other products. [Understand the IBM Storage Defender Data Resiliency Service](defender-data-resiliency-service.md) describes it.
- You buy Defender in Resource Units and spend them on any component. [Find IBM Storage Defender components and licences](defender-portfolio-and-licences.md) lists the components.

## Before you build a cluster

The tutorials in this set build a one-node Data Protect cluster as a KVM guest on an IBM Cloud VPC bare metal server. They need an IBM Cloud account with a VPC, a bare metal server in it, and a Cloud Object Storage bucket that holds the image. [Download IBM Storage Defender Data Protect for KVM](download-ibm-storage-defender-data-protect.md) is the first page in the tutorial order.

## Next steps

- [Find IBM Storage Defender components and licences](defender-portfolio-and-licences.md)
- [Check how IBM Storage Defender Data Protect uses IBM Cloud](data-protect-on-ibm-cloud.md)
- [Find IBM Storage Defender downloads and versions](defender-downloads-and-versions.md)
- [Download IBM Storage Defender Data Protect for KVM](download-ibm-storage-defender-data-protect.md)

## Where these come from

- IBM Storage Defender documentation: [https://www.ibm.com/docs/en/storage-defender](https://www.ibm.com/docs/en/storage-defender)
- Cohesity's downloads page for the byte-for-byte comparison of the KVM image, listed in [Find IBM Storage Defender downloads and versions](defender-downloads-and-versions.md).
