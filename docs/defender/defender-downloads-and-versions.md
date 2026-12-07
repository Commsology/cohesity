# Find IBM Storage Defender downloads and versions

IBM ships Defender as eAssemblies. This page lists the 2.2.1 images, maps Defender releases to Data Protect versions, and explains the file naming rules.

![Defender downloads and versions. The diagram shows: Defender 2.2.1 eAssemblies; Data Protect 7.4.1 images; Cohesity file identical bytes.](images/defender-downloads-and-versions.drawio.svg)

[Download the editable diagram](images/defender-downloads-and-versions.drawio.svg). Bold labels are the downloads this page maps. Callout 1 is Defender 2.2.1 eAssemblies. Callout 2 is data Protect 7.4.1 images. Callout 3 is Cohesity file identical bytes.

## Terms used on this page

- **eAssembly:** one bundle of download images with a part number such as `G0JLSEN`. Each Defender release has an eAssembly for each component.
- **Passport Advantage:** IBM's route for downloading licensed software. Customers get the same packages there as from Cohesity or an IBM representative.
- **Virtual Robo Edition:** a single-node Data Protect virtual image for remote and branch offices (ROBO).
- **Cluster Virtual Edition:** a multi-node Data Protect virtual image.
- **Hybrid Extender:** a Data Protect component, delivered as an OVA.
- **Cloud Edition:** Data Protect as a cluster in a public cloud. IBM ships tools for Azure, GCP and AWS only.
- **Java agent:** a Data Protect agent written in Java, used on AIX and on Linux for Power and for IBM Z. It is not the full x86 agent.

## Latest release: Defender 2.2.1 with Data Protect 7.4.1

eAssembly `G0JLSEN`, "IBM Storage Defender Data Protect 7.4.1 for IBM Storage Defender 2.2.1", was posted on 17/08/2026. It has 18 images, 375 GB in total.

| Image | What it is | Size (MB) |
|---|---|---|
| M16MPEN | Virtual Robo Edition (single node), ESXi | 33,943 |
| M16MQEN | Virtual Robo Edition, Hyper-V | 43,859 |
| M16MREN | Cluster Virtual Edition, ESXi, 8 TB | 33,940 |
| M16MSEN | Cluster Virtual Edition, ESXi, 16 TB | 33,943 |
| M16MTEN | Upgrade package | 12,298 |
| M16MVEN | ISO for physical, qualified hardware | 13,014 |
| M16MWEN | Cluster Virtual Edition, Nutanix AHV | 33,553 |
| M16MXEN | Cluster Virtual Edition, KVM on RHEL | 43,171 |
| M16MYEN | Virtual Robo, AHV | 33,549 |
| M16N2EN | Virtual Robo, KVM | 43,161 |
| M16MZEN | Hyper-V installation script | 0.5 |
| M16N0EN | Hybrid Extender | 6,400 |
| M16N1EN | Cloud Edition: Azure VHD image | 43,855 |
| M16N3EN | Cloud Edition: Azure setup tools | 156 |
| M16N4EN | Cloud Edition: GCP control VM | 183 |
| M16N5EN | Cloud Edition: AWS control VM | 162 |
| M16N6EN | 7.4.1 cluster software guide | 0.5 |
| M16N7EN | 7.4.1 licence (EULA) | 240 |

Table 1. Images in eAssembly G0JLSEN.

The related eAssemblies for the same release are:

- `G0JM3EN`: Data Protect Extension Packages 7.4.1 (49 images, 5.3 GB). These are the agents and database connectors.
- `G0JM9EN`: Data Management Service Private 2.0.0 (47 GB).
- `G0JMGEN`: Defender Sentinel 2.3.1.

### What this means for IBM Cloud

- IBM ships no image labelled for Red Hat OpenShift or OCI. Cohesity's OpenShift VE guide uses a generic "Virtual Edition qcow2", imported as a DataVolume, so the KVM image in this bundle may be the one to use. IBM does not confirm it. Whether IBM supports Defender Data Protect as a VE on OpenShift is a question for IBM Storage.
- The KVM on RHEL image `M16MXEN` is the one for a VPC bare metal server.
- There is no IBM Cloud image of any kind. This matches Cohesity's answer: a cluster on VPC virtual servers is not supported.

## Defender release to Data Protect version

Posting dates are from the download site, day/month/year. Where a Defender release ships more than one Data Protect version, the newest is listed first.

| Defender | Posted | Data Protect versions shipped |
|---|---|---|
| 2.2.1 | 17/08/2026 | 7.4.1 |
| 2.2.0 | 20/07/2026 | 7.4.0 |
| 2.1.5 | 24/06/2026 | 7.4.0, 7.3.2, 7.2.2, 7.1.2 |
| 2.1.4 | 18/05/2026 | 7.4.0, 7.3.2, 7.2.2, 7.1.2 |
| 2.1.3 | 20/04/2026 | 7.3.2, 7.2.2, 7.1.2 |
| 2.1.2 | 23/03/2026 | 7.3.2, 7.2.2, 7.1.2 |
| 2.1.1 | 16/02/2026 | 7.3.1, 7.2.2, 7.1.2 |
| 2.1.0 | 11/12/2025 | 7.3.0, 7.1.2 |
| 2.0.18 | 27/10/2025 | 7.2.2, 7.1.2 |
| 2.0.17 | 29/09/2025 | 7.2.2, 7.1.2 |
| 2.0.16 | 18/08/2025 | 7.2.2, 7.1.2 |
| 2.0.15 | 21/07/2025 | 7.2.2, 7.1.2 |
| 2.0.14 | 23/06/2025 | 7.2.1, 7.1.2 |
| 2.0.13 | 22/04/2025 | 7.2.1, 7.1.2 |
| 2.0.11 | 24/02/2025 | 7.2.1, 7.1.2 |
| 2.0.10 | 17/12/2024 | 7.2.1, 7.1.2 |
| 2.0.9 | 30/10/2024 | 7.2.0, 7.1.2 |

Table 2. Defender releases and the Data Protect versions that they ship.

Earlier releases were single "IBM Storage Defender" eAssemblies, with Data Protect inside and no separate version shown: 1.0.0 (Jul 2023), 1.0.1 (Jul 2023), 1.4.0 (Sep 2023), 2.0.0 (Dec 2023), 2.0.3 (Apr 2024) and 2.0.6 (Jul 2024).

Defender shipped 7.1.2 with every release from 2.0.9 up to 2.1.5. It was the long-term support line, but 7.1.2 and all of 7.2.x reached end of support on 8 Jun 2026. [Check IBM Storage Defender Data Protect support dates](data-protect-support-and-lifecycle.md) has the dates. Data Protect 7.4.0 first shipped in Defender 2.1.4, before 2.2.0.

## Other products in the Defender bundle

Defender is a licence bundle. As well as Data Protect (Cohesity), the eAssemblies include:

- IBM Storage Protect: Extended Edition, and the modules for Databases, Mail, ERP, SAN, Space Management and Virtual Environments. From Defender 2.1.0 these come as "Storage Protect Suite" 8.2.x.
- Storage Protect Plus 10.1.x, and Storage Protect Snapshot.
- Storage Defender Sentinel. It was 1.1.x and is 2.3.x from Defender 2.1.4.
- Copy Data Management and Copy Services Manager.
- Fusion Backup and Restore, and Storage Archive.
- Data Management Service Private, from Defender 2.1.3. It looks like a self-hosted version of the Defender management service. [Understand the IBM Storage Defender Data Management Service](defender-data-management-service.md) describes it.
- Early releases only: Storage Virtualize for Public Cloud and SAN Volume Controller.

## File guidance for 2.2.1

The "Cluster SW Guide" (image `M16N6EN`) is a short text file that lists the files. It is not an install guide.

- **Rename the files before an upgrade, or the upgrade fails.** Passport Advantage shortens file names. Replace `xx` with `release-20260723_91509e0b` and `in-co` with `installer-cohesity`. Agent files have their own renames, and the guide lists all 31 of them.
- The build is `7.4.1_release-20260723_91509e0b`, and the licence is `L-UYCZ-Q6CKHZ`.
- The ISO for physical nodes is built on RHEL 9 (`cohesity-7.4.1_xx-redhat9.iso`).
- File names by platform:
  - ESXi: `cohesity-esx-*.ova`
  - KVM: `cohesity-kvm-*.qcow2`
  - AHV: `cohesity-ahv-*.vmdk`
  - Hyper-V: `cohesity-hyperv-*.vhd`
  - Hybrid Extender: `cohesity-hyx-7.4.1_release.ova`
- The guide says Defender cluster software provides two components, "Data Protect" and "Replica".

### Agents for IBM platforms

| Platform | File |
|---|---|
| AIX | `cohesity_agent_7.4.1_aix_java.bff` |
| Linux on Power (ppc64le) | `co-java-agent-7.4.1-1.ppc64le.rpm` |
| Linux on IBM Z (s390x) | `co-java-agent-7.4.1-1.s390x.rpm` |
| Db2 | `co-db2-connector-7.4.1-1.x86_64.rpm` |
| SAP HANA, Oracle, MaxDB (backint) | `co-*-backint` packages |
| OpenShift Virtualization VMs | `co_kubevirt_velero_plugin_v0.6.0.tar` |
| OpenShift | `co_openshift_velero_plugin_latest.tar` |

Table 3. Agent files for IBM platforms.

These agents are the Java agent, not the full agent that runs on x86. A self-managed Data Protect cluster can therefore protect AIX and Linux on PowerVS through an agent. The IBM Cloud Backup and Recovery documents do not mention Power. Which features the Java agent supports was not checked.

Other agents and connectors in the list are:

- Windows, Linux (RPM, DEB, SUSE), HP-UX, and Solaris 10 and 11 (SPARC and x86)
- MongoDB, Postgres, MySQL, CockroachDB, Couchbase, SAP ASE, SAP IQ
- The Universal Data Adapter
- The VMware VAIO filter 1.0.3 and 1.0.4
- Velero plugins for Kubernetes and AWS

## IBM ships Cohesity's file unchanged

IBM's Defender 2.2.1 image `M16N2EN` (`cohesity-kvm-robo-7.4.1_xx.qcow2`) was downloaded to a staging virtual server.

- Size: 45,257,654,272 bytes.
- SHA-256: `57b8dec187b827b290713d307e62f75200eaad03d4e5e28d2d65f5fb3d3b4e38`.

Both match Cohesity's own "Virtual Robo KVM" 7.4.1 file on the Cohesity downloads page. Defender Data Protect images are Cohesity's images, byte for byte, with only the file name shortened.

## What IBM does not state

- Whether IBM supports Defender Data Protect as a VE on OpenShift. Cohesity qualifies it in 7.4.1, but IBM's 2.2.1 eAssembly has no image for it.

## Next steps

- [Download IBM Storage Defender Data Protect for KVM](download-ibm-storage-defender-data-protect.md) stages the KVM image and checks its hash.
- [Check IBM Storage Defender Data Protect support dates](data-protect-support-and-lifecycle.md)

## Where these come from

- IBM support page "Download Information: IBM Storage Defender software components and capabilities" and the 2.2.x Data Protect download page, on [https://www.ibm.com/support/pages](https://www.ibm.com/support/pages)
- IBM Storage Defender Cluster SW Guide, image `M16N6EN`, in eAssembly `G0JLSEN`, from Passport Advantage: [https://www.ibm.com/software/passportadvantage](https://www.ibm.com/software/passportadvantage)
