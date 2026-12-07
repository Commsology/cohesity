# Check IBM Storage Defender Data Protect support dates

Data Protect 7.3.x and 7.4.x are the supported lines. This page lists end-of-support dates, Defender release support terms and IBM's compatibility documents.

![Data Protect support lines and dates. The diagram shows: Data Protect 7.3.x; Data Protect 7.4.x; End-of-support dates and compatibility documents.](images/data-protect-support-and-lifecycle.drawio.svg)

[Download the editable diagram](images/data-protect-support-and-lifecycle.drawio.svg). Bold labels are the supported lines and where their dates are. Callout 1 is data Protect 7.3.x. Callout 2 is data Protect 7.4.x. Callout 3 is end-of-support dates and compatibility documents.

## Terms used on this page

- **GA:** general availability, the date that IBM released the version.
- **EOS:** end of support, the date after which fixes need an upgrade.
- **LTS:** long-term support, a release line with a longer support period.
- **Support node:** the number in an IBM support page address, such as 7148177.
- **Third-Party Software Support Matrix:** IBM's table of the platforms and applications that each Data Protect version supports.

## Data Protect release lifecycle

| Data Protect | GA | Type | End of support |
|---|---|---|---|
| 7.4.1 | 27 Jul 2026 | Minor | 27 Oct 2027 |
| 7.4.0 | 30 Mar 2026 | Major | 30 Sep 2027 |
| 7.3.2 | 4 Feb 2026 | Minor | 29 Apr 2027 |
| 7.3.1 | 19 Dec 2025 | Minor | 29 Apr 2027 |
| 7.3.0 | 29 Oct 2025 | Major | 29 Apr 2027 |
| 7.2.2 | 4 Mar 2025 | Feature | 8 Jun 2026 (out of support) |
| 7.2.1 | 18 Nov 2024 | Feature | 8 Jun 2026 |
| 7.2.0 | 23 Jul 2024 | Feature | 8 Jun 2026 |
| 7.1.2 | 28 Mar 2024 | LTS | 8 Jun 2026 (out of support) |
| 7.1.1 | 4 Dec 2023 | Feature | 28 Jun 2024 |
| 7.1.0 | 29 Sep 2023 | Feature | 29 Jun 2024 |
| 7.0.1 | 30 Jun 2023 | Feature | 29 Feb 2024 |

Table 1. End-of-support dates from IBM's Data Protect support information page.

The policy took effect on 1 Aug 2025 and starts with 7.3:

- A major release is supported for about 18 months from GA.
- Minor and patch releases come out within the major release's support window.
- To get fixes, customers may need to move to the latest minor or patch release.
- Data Protect "includes third party software", so it follows the vendor's (Cohesity's) lifecycle.
- An EOS version can still open cases, but a fix may require an upgrade.

The 7.3 line ends on 29 Apr 2027. IBM shows no extended-support option for 7.1.2 or 7.2.x after 8 Jun 2026.

## Defender release support

- Defender 1.x and 2.0.x are out of support from 30 Jun 2026.
- IBM gives no end date for 2.1.x or 2.2.x.
- Defender 2.2.x (2.2.0 holds 7.4.0, posted 20 Jul 2026; 2.2.1 holds 7.4.1, posted 17 Aug 2026): a cluster on 7.3.x can upgrade straight to 7.4.0 or 7.4.1. Patch files do not disrupt service. CVE patches can trigger rolling reboots of more than 15 minutes per node, and cannot be reverted.
- Defender 2.1.5, posted 24 Jun 2026, still shipped 7.1.2 and 7.2.2 after their end of support.

## Compatibility documents

IBM lists these on its Featured Documents page.

| Document | Support node | What it covers |
|---|---|---|
| Data Protect: Support information | 7148177 | The lifecycle table |
| Data Protect: Third-Party Software Support Matrix | 6983476 | vSphere 6.5 to 9.1; Hyper-V 2012 R2 to 2025; Kubernetes 1.14 to 1.36; OpenShift 4.4 to 4.22; OCI; AIX; Linux PowerPC; Linux on Z from 7.3.1. [Check how IBM Storage Defender Data Protect uses IBM Cloud](data-protect-on-ibm-cloud.md) covers the OpenShift and COS rows. |
| Data Protect: Third-Party Hardware Support Matrix | 6985577 | Physical node vendors (Dell, Cisco, HPE and others). SG24-8554 says it needs an IBMid sign-in. |
| Data Protect: IBM Storage Ready Nodes requirements | 7168821 | IBM's own node hardware |
| Data Protect: IBM Storage FlashSystem requirements | 7051517 | SAN snapshot integration |
| Data Protect: Supported external targets | 7232490 | IBM COS is a Standard tier target with the `s3.private.<region>...` endpoint. Storage Protect is a tape-based S3 target. |
| Data Protect: Support for integrations and applications | none shown | ServiceNow and Splunk (IBM and Cohesity built, no extra licence); Cortex XSOAR and CyberArk PAM (third party). IBM gives "reasonable effort" help with third-party apps. |
| DRS: CM, sensor and sensor control node requirements | 7166694 | [Understand the IBM Storage Defender Data Resiliency Service](defender-data-resiliency-service.md) |
| DRS: Resource support matrix | 7177054 | Data Protect as a source: VMware VMs, Oracle, SAP HANA, Db2 and AD. Clean room for VMware VMs only. |
| DRS: Network requirements | 7245394 | Outbound 443 to `*.storage-defender.ibm.com` and AWS endpoints |
| DRS: Resource requirements, Source requirements | 7177987, 7178369 | Not summarised here |
| Data Protect release notes and user guides, 7.2.0 to 7.4.1 | `usea-prod-artifacts.storage-defender.ibm.com` | Cohesity's guides under IBM hosting. They need an IBM Security Verify sign-in. |
| Software lifecycle search | `ibm.com/support/pages/lifecycle` | IBM's general lifecycle lookup |

Table 2. IBM compatibility documents.

## Security bulletins and known issues

- IBM publishes security bulletins titled "Multiple vulnerabilities in IBM Storage Defender - Data Protect" on ibm.com/support/pages.
- The DMS guide lists one known issue: a cluster can wrongly be treated as inside the DMS network because of DNS. [Understand the IBM Storage Defender Data Management Service](defender-data-management-service.md) describes it.
- IBM says alerts are in the release notes, which need a sign-in. No separate urgent-alert notice for Data Protect was found.

## Where IBM's pages differ

| Item | Other page | IBM support page |
|---|---|---|
| 7.1.2 as the long-term line | The downloads page calls 7.1.2 "the long-term support line". | 7.1.2 was LTS but reached end of support on 8 Jun 2026. |
| Clusters on Data Protect 7.2.1 with Defender 2.0.13 | n/a | Both are out of support: 7.2.1 since 8 Jun 2026, and Defender 2.0.x since 30 Jun 2026. |

Table 3. Differences between IBM pages.

## What IBM does not state

- The end-of-support dates for Defender 2.1.x and 2.2.x as a bundle.
- Which Data Protect versions are qualified with IBM COS object lock. The external-targets page does not say.
- The content of the hardware matrix and the release notes, which need an IBMid or a Defender tenant sign-in.

## Next steps

- [Find IBM Storage Defender downloads and versions](defender-downloads-and-versions.md)
- [Upgrade Defender Data Protect from 7.3.2 to 7.4.1](upgrade-ibm-storage-defender-data-protect.md)

## Where these come from

- IBM Storage Defender Data Protect: Support information: [https://www.ibm.com/support/pages/ibm-storage-defender-data-protect-support-information](https://www.ibm.com/support/pages/ibm-storage-defender-data-protect-support-information)
- IBM support pages "Download Information: IBM Storage Defender software components and capabilities" and "Download Information: IBM Storage Defender 2.2.x Data Protect", on [https://www.ibm.com/support/pages](https://www.ibm.com/support/pages)
- IBM software lifecycle search: [https://www.ibm.com/support/pages/lifecycle](https://www.ibm.com/support/pages/lifecycle)
