# Understand the IBM Storage Defender Data Resiliency Service

The Data Resiliency Service (DRS) adds governance, test recovery and threat detection to Data Protect and other IBM Storage products via a Connection Manager.

![DRS runs as an IBM-managed service. In your data centre, a Connection Manager collects inventory from a Data Protect cluster, receives sensor alerts from VMs, runs test recovery on vCenter and ESXi hosts into an isolated clean room, and sends only metadata to DRS over TCP 443.](images/defender-data-resiliency-service.drawio.svg)

The diagram shows the parts of DRS and the direction of each flow. Only metadata leaves your data centre. [Download the editable diagram](images/defender-data-resiliency-service.drawio.svg).

## Terms used on this page

- **Connection Manager:** the on-premises agent, on RHEL, that inventories sources, runs test recovery and recovery, and forwards alerts to a SIEM.
- **Source:** a storage system, backup system or workload host, connected directly or through Copy Data Management (CDM).
- **Resource:** a volume from a storage system, or a data resource from a backup system or host.
- **Governance profile:** the required snapshot or backup frequency, retention, copies, locations, air gap, and test and scan frequency. DRS classifies resources into a profile and marks them Aligned or Misaligned.
- **Recovery group:** resources of one type that must be recovered together, for example the VMs of one application.
- **Recovery point:** a point in time that is valid for every resource in a recovery group.
- **Clean room:** an isolated place to recover and inspect test copies. A clean room profile holds the settings that link recovery groups to it.
- **Scan environment:** a scanner that checks recovered recovery points for malware.
- **Application, phase, root and branch application:** groups of recovery groups in recovery order, and dependency maps between applications.
- **Recovery plan:** a suggested recovery point for each group. It is informational only and does not run restores.
- **Trust Index:** an "AI-powered" score of how far each copy can be trusted. The guide mentions it once and does not describe how it is worked out.
- **Sensor and sensor control node:** a file-system malware sensor on a VM, and a RHEL 9 node that pushes and manages sensors with Ansible.
- **RU Calculator:** a tool that tracks Defender Resource Unit use against RUs entitled.

## What DRS is

- DRS is an IBM-managed service plus an on-premises agent, the Connection Manager. The agent sends only metadata to the service. Volumes, snapshots and backups stay in the customer's data centre.
- It works with storage systems and backup systems: FlashSystem, PowerMax and Pure FlashArray; Data Protect, Storage Protect and Fusion; and vCenter.
- It applies governance, builds recovery groups, runs test recoveries in a clean room, and raises threats from sensors and from FlashCore Modules.
- The DRS user guide calls the product "a single point of control". REDP-5744 calls it "an optional component" of Defender.

## What Data Protect contributes

- **Inventory.** Data Protect is a backup-system source. DRS collects VMware VMs, Oracle, SAP HANA, Db2 and Active Directory from it.
- **Clean-room recovery works for VMware VMs only.** The other workloads are inventory and governance only.
- The support matrix gives "2.0.12+" as the minimum version for Data Protect as a source. This appears to be the Defender release, not a Data Protect version.
- The Connection Manager coordinates the recovery of VMs that Data Protect protects. For VM control and data copy, the Data Protect cluster needs to reach ESXi hosts on TCP 902 and 903.
- Data Protect ingest anomaly alerts, which come from DMS, also appear in DRS.

## Connection Manager

| Item | Value |
|---|---|
| Form | A bootable ISO, for a VM on VMware or Hyper-V, or for bare metal |
| Hypervisor | VMware virtual hardware v19 or later; Hyper-V v9.0 or later with Secure Boot off |
| Size | 4 cores that support x86-64-v3, 16 GB RAM, 256 GB disk |
| First sign-in | User `defender`, with a default password that must be changed at first sign-in. The health check is `cmadm check`. |
| Outbound | TCP 443 to `*.storage-defender.ibm.com`, `demw09w5z99jx.cloudfront.net` and `cm-logbundle-us-east-2-prod.s3.us-east-2.amazonaws.com`. A web proxy is supported. |
| NTP | UDP 123 is required. Clock skew breaks the connection to DRS. |
| Built-in sensor control node | Yes. Add standalone nodes at more than about 3,000 to 5,000 sensors, or more than 1,000 when Storage Protect for VE is in use. |

Table 1. Connection Manager requirements.

IBM suggests one Connection Manager per site or zone, and more than one for high availability. All sign-in goes through IBM Security Verify, even when the customer uses its own identity provider.

## Sensors

- Supported guests: Linux on RHEL 9.6 or later, SLES 15 SP6 or later and Ubuntu 24.04 or later; Windows Server 2019, 2022 and 2025, and Windows 11.
- Each sensor needs 8 GB RAM on the guest.
- DRS pushes sensors over SSH. From Defender 2.2.1 it can also use WinRM.
- Sensors send heartbeats and alerts to the Connection Manager on TCP 443. A missed heartbeat is reported as an active threat.
- REDP-5744-02 still says sensors are installed on VMware VMs.

## Recovery

- Test recovery restores a recovery group into the clean room, using the clean room profile. You then validate it. The recovery point moves from "Awaiting validation" to Validated or Not valid.
- DRS "supports recovery to both production and non-production environments." The diagram in the guide shows recovery into a clean-room vCenter, then a manual step into the production vCenter.
- Design advice for a clean room, from REDP-5744-02: separate hardware, or in a cloud a separate cloud account. Also separate networks, with one VLAN per recovery group, a DMZ, and separate identities.

## Licensing

DRS has two tiers.

| Tier | What it gives |
|---|---|
| Trial | 60 days. The IBM SRE team provisions it. It goes back 60 days only. |
| Essential | Paid. It can recover from all recovery points. |

Table 2. DRS tiers.

The guide still says IBM "tentatively" plans a Standard tier, at about twice the price of Essential, priced per "number of SaaS instances". That text is out of date, and this page does not confirm that Standard shipped. The DRS metric is SaaS instances, which is separate from the Data Protect RUs. The RU Calculator lives inside DRS but covers the whole Defender RU pool.

## Differences from earlier releases

Notes written for Defender 2.0.x differ from the current documents.

| Earlier (Defender 2.0.x) | Current |
|---|---|
| The Connection Manager is an OVA | An ISO for VMware, Hyper-V or bare metal. REDP-5744-02 still says OVA or ISO. |
| Sensors run on RHEL 9 only | RHEL, SLES, Ubuntu and Windows |
| Protection levels Silver (1 day RPO, 90-day window, test every 7 days) and Bronze (7 days, 30-day window, test every 14 days) | Replaced by user-defined governance profiles. The words "Silver" and "Bronze" do not appear in the DRS user guide. |
| A "recovery profile" defines testing | A clean room profile |
| "Recovery to a production environment cannot be achieved using Defender" | Recovery to production is supported |
| Trust Index: sensor alerts lower it, clean tests raise it | One mention, as "AI-powered". The mechanism is not described. |
| Sensors are installed from the control node with Ansible | Ansible is still used on sensor control nodes. Push from the UI over SSH or WinRM is now the main route. |

Table 3. Differences between releases.

## What IBM does not state

- Where DRS is hosted. The outbound list names AWS CloudFront and an S3 bucket in AWS us-east-2, which points to AWS, but IBM does not say so. IBM does not say whether an EU instance exists.
- Whether a clean room can be a VMware on IBM Cloud vCenter. The documents require "vCenter" and name no cloud.
- Whether DRS can recover Data Protect VM backups into OpenShift Virtualization or IBM Cloud VPC. The support matrix lists VMware VMs only.
- Whether the Trust Index is still a scored feature.
- Whether the Standard tier shipped, and its price relative to Essential.

## Next steps

- [Check how IBM Storage Defender Data Protect uses IBM Cloud](data-protect-on-ibm-cloud.md)
- [Find IBM Redbooks about IBM Storage Defender Data Protect](defender-redbooks.md)

## Where these come from

- IBM Storage Defender Data Resiliency Service User's Guide: [https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_resil_guide.pdf](https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_resil_guide.pdf)
- IBM Redpaper REDP-5744-02, IBM Storage Defender Data Resiliency Service: [https://www.redbooks.ibm.com/redpapers/pdfs/redp5744.pdf](https://www.redbooks.ibm.com/redpapers/pdfs/redp5744.pdf)
- IBM support pages for the Connection Manager, sensor and sensor control node requirements, the resource support matrix and the network requirements, on [https://www.ibm.com/support/pages](https://www.ibm.com/support/pages)
