# Understand the IBM Storage Defender Data Management Service

The Data Management Service (DMS) is an IBM-run service that manages Data Protect clusters. This page covers its features, claiming a cluster and DMS Private.

![Data Management Service and Data Protect. The diagram shows: Data Protect cluster claimed by DMS; Data Management Service (DMS) IBM-run; DMS Private.](images/defender-data-management-service.drawio.svg)

[Download the editable diagram](images/defender-data-management-service.drawio.svg). Bold labels are the parts this page describes. Callout 1 is data Protect cluster claimed by DMS. Callout 2 is data Management Service (DMS) IBM-run. Callout 3 is dMS Private.

## Terms used on this page

- **Claim:** IBM's word for connecting a Data Protect cluster to DMS.
- **Claim token:** a value that you create in DMS and paste into the cluster to claim it.
- **DMS Private:** DMS deployed on premises, for customers with strict data sovereignty or compliance limits.
- **Helios:** Cohesity's management service. DMS is IBM's instance of it.
- **Cloud Edition (CE):** Data Protect delivered as a cluster in a public cloud. Next-Gen Cloud Edition (NGCE) is its newer form.
- **Quorum approval:** a rule that destructive operations need approval from two or three people.

## What DMS is

- DMS gives one view of all Data Protect clusters, "whether on-premises, cloud or Virtual Edition". You sign in with an IBMid.
- It also manages IBM Storage Protect servers, through a Docker-based connection agent (`dcli`, "eagle agent").
- It is IBM's instance of Cohesity Helios. The claim token example in the user guide carries the issuer "Helios" and Helios URL fields. The production URL in the guide's example output is `https://usea-prod.storage-defender.ibm.com`.
- Changes that you make directly on a cluster can take 15 minutes to show in DMS.

| Feature | What it does |
|---|---|
| Multi-cluster management | Dashboards, alerts and reports across clusters. You can start cluster upgrades from DMS. |
| Global actionable search | Searches every cluster, then acts on the results, for example protects all unprotected VMs. |
| Smart Assist | Capacity prediction, field messages and "what-if" simulations. |
| Ransomware detection | Machine learning on each cluster's ingest rate. It needs indexing on the protection group and a supported cluster version. |
| Quorum approvals | Two- or three-person approval for destructive operations. |
| Security Advisor | Scores each cluster's security settings against rules. |
| Audit logs, reports, alert rules, webhooks | Standard operations functions. |
| Cloud Edition deployment | Deploys Data Protect Cloud Edition and Next-Gen Cloud Edition clusters into AWS, Azure and GCP only. |
| Organizations (multitenancy) | A service-provider model with tenants, tenant users, SSO per tenant, and clusters assigned to organizations. Clusters must run 6.6.0c or later. |

Table 1. DMS features.

## How you claim a Data Protect cluster

There are two methods, chosen by the cluster's Data Protect version.

| Data Protect version | Method | Steps |
|---|---|---|
| 7.1.1 and later | Token | In DMS, open All Clusters, Settings, Clusters, Tokens and click Create, with type "Data Protect". Copy the token. On the cluster UI, paste it and click Connect. Before 7.2 only, first enable a feature flag with `iris_cli`. From 7.2 the flag step is not needed. |
| Older than 7.1.1 | Script | Download `claim_to_ibm.tar` from IBM Docs and run `./claim_to_ibm.sh -s=<cluster>`. Open the cluster URL, choose "Manage in Data Management Service SaaS", and sign in on the IBM Support Portal page. |

Table 2. Claim methods.

- The account that you claim with must be the cluster management account first registered with Defender. No other credentials work.
- Known issue: DMS can decide from DNS that an external cluster is inside the DMS network. It then sets up an internal connection by mistake. IBM gives a script as the workaround and does not name it.
- A single-node cluster drops off DMS while it upgrades and reconnects afterwards.
- To disconnect, turn off the toggle in the cluster UI under Manage Connection. To unregister, use DMS, Settings, Clusters, Unregister.
- SG24-8554-00 documents the same token flow for Storage Protect servers, using `dcli claim register`.

### Differences between releases

The claim steps changed between Data Protect 7.2.1 with Defender 2.0.13 and the current guide.

| Item | Data Protect 7.2.1, Defender 2.0.13 | Current DMS User's Guide |
|---|---|---|
| Feature flag name | `heliosTokenClaimEnabled` | `datamanagementserviceTokenClaimEnabled` |
| Token type | "Cohesity" | "Data Protect" |
| Flag needed on 7.2.1? | Yes | Not needed from 7.2 |
| Claim command | `cluster register token=...` in the cluster CLI | Paste the token in the cluster web UI |

Table 3. Claim differences between releases.

The guide is newer. The guide does not say why the labels changed. Both routes were valid for their releases.

## Licensing through DMS

[Find IBM Storage Defender components and licences](defender-portfolio-and-licences.md) lists the three licensing modes and their deadlines. A dark site can run Data Protect without DMS. It then needs a manual licence file cycle every 180 days, or a licensing-only outbound connection.

## DMS Private

| Question | Answer |
|---|---|
| What is it? | DMS deployed on premises. |
| Who can get it? | "Special approval only", for "a limited set of customers" with strict data sovereignty or compliance limits. It is not publicly downloadable. You ask sales and fill in a form. |
| Where to get it | Passport Advantage, after approval. eAssembly `G0JM9EN`, DMS Private 2.0.0, 47 GB. It first shipped with Defender 2.1.3. |
| Install guide | "DMS Private user guide (restricted access)" at `usea-prod-artifacts.storage-defender.ibm.com/cohesity-docs/dms-private-index.html`. It redirects to an IBM Security Verify sign-in. |
| What it runs on | Not stated in any public IBM page. |

Table 4. DMS Private.

The Cohesity equivalent is Helios Self-Managed. It runs on a VMware VE (4 to 6 VMs) or on 4 or more physical nodes. The 47 GB download size is consistent with an appliance image, but IBM does not confirm that.

## Where DMS runs

DMS is reached at `*.storage-defender.ibm.com`, and the example host is `usea-prod`. No IBM document lists DMS regions, the hosting cloud or data residency options. The DRS network requirements include AWS endpoints, which suggests that the Defender services run on AWS. That is an inference, not an IBM statement.

## What IBM does not state

- Which platform DMS Private runs on, and its sizing and high availability options.
- Whether DMS has a non-US region, and where cluster metadata is stored.
- Which script fixes the DNS issue in the claim section.
- Whether DMS can deploy a Cloud Edition cluster into IBM Cloud. The guide covers AWS, Azure and GCP only.

## Next steps

- [Understand the IBM Storage Defender Data Resiliency Service](defender-data-resiliency-service.md)
- [Check how IBM Storage Defender Data Protect uses IBM Cloud](data-protect-on-ibm-cloud.md)

## Where these come from

- IBM Storage Defender Data Management Service User's Guide: [https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf](https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf)
- IBM Redbooks SG24-8554-00, IBM Data Management Service and IBM Data Protect: [https://www.redbooks.ibm.com/redbooks/pdfs/sg248554.pdf](https://www.redbooks.ibm.com/redbooks/pdfs/sg248554.pdf)
- IBM support page "Download Information: IBM Storage Defender software components and capabilities", on [https://www.ibm.com/support/pages](https://www.ibm.com/support/pages)
