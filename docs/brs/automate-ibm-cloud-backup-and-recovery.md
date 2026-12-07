# Automate IBM Cloud Backup and Recovery with the API and CLI

Automate IBM Cloud Backup and Recovery with its REST API, the `backup-recovery` CLI plug-in, the Go SDK, Terraform or a Helm chart for Kubernetes.

![The CLI plug-in, the Go SDK and Terraform use the REST API of a Backup and Recovery instance. A Helm chart installs the connector on Kubernetes.](images/automate-ibm-cloud-backup-and-recovery.drawio.svg)

[Download the editable diagram](images/automate-ibm-cloud-backup-and-recovery.drawio.svg). Bold labels are the five automation routes. Callout 1 is backup-recovery CLI plug-in. Callout 2 is rEST API of the instance. Callout 3 is go SDK. Callout 4 is helm chart for Kubernetes. Callout 5 is Terraform.

This page is reference. It lists what each route offers and the settings each one needs.

## Terms used on this page

- **REST API:** the interface that the dashboard, CLI and SDK all call. It is the Cohesity v2 API on an IBM host name.
- **IAM token:** a short-lived credential that IBM Cloud IAM issues for an API key. Each API call carries one.
- **Tenant ID:** the identifier of your tenant in the instance. Every call sends it in the `X-IBM-Tenant-Id` header, and its value ends in `/`.
- **Plug-in:** an add-on to the IBM Cloud CLI. The `backup-recovery` plug-in adds the `ibmcloud backup-recovery` commands.
- **Go SDK:** a Go library that wraps the API.
- **Terraform provider:** `IBM-Cloud/ibm`, the plug-in that lets Terraform manage IBM Cloud resources.
- **Helm chart:** a package that installs software on a Kubernetes or OpenShift cluster.

## REST API

- The API is Cohesity's v2 API on the instance's IBM host name. Paths are `/v2/data-protect/...`, `/v2/data-source-connections`, `/v2/data-source-connectors` and `/v2/connector-agents`.
- The base URL is `https://<instance_ID>.<region>.backup-recovery.cloud.ibm.com/v2`. The private form adds `.private` after the instance ID.
- Authentication uses an IBM Cloud IAM token. Each call also sends the `X-IBM-Tenant-Id` header.
- The IBM catalog lists two API specifications: "Backup and Recovery API" (`backup-recovery.json`) and "Backup and Recovery (Helios) Reporting service" (`ibm_reporting_api.json`).
- The reporting API of the Manager is at `https://manager.backup-recovery.cloud.ibm.com/heliosreporting/api/v1`.
- The API reference is at [https://cloud.ibm.com/apidocs/backup-recovery](https://cloud.ibm.com/apidocs/backup-recovery).

The v2 paths are the same as in Cohesity's own service. IBM uses IAM tokens in place of Cohesity access tokens and adds the tenant header.

## CLI plug-in

Install the plug-in. It runs on Linux (x86_64 and arm64), Windows x64 and macOS.

```bash
ibmcloud plugin install backup-recovery
```

Point it at your instance. `<instance_ID>` and `<region>` are the instance GUID and its region. A separate setting holds the Manager reporting URL.

```bash
ibmcloud backup-recovery config set service-url https://<instance_ID>.<region>.backup-recovery.cloud.ibm.com/v2
```

[Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) runs these steps with a real instance.

The command groups are `protection-source`, `protection-policy`, `protection-group`, `protection-group-run`, `recovery`, `data-source-connection`, `data-source-connector`, `connector-agent`, `agent-upgrade-task`, `agent-download`, the search and download commands, and `management-console`. The CLI reference ends with a full Kubernetes backup and restore example.

IBM's private endpoint page says to install the plug-in with `ibmcloud plugin install baas`. No plug-in named `baas` exists in the IBM Cloud plug-in repository: that command fails with "Plug-in 'baas' was not found". Use `backup-recovery`, whose short name is `br`.

## Go SDK

- The SDK is Go only. The module is `github.com/IBM/ibm-backup-recovery-sdk-go` and the package is `backuprecoveryv1`.
- It covers data protection, connectors and Connector Agents.
- IBM marks Java, Python and Node.js as not available.

## Terraform

The provider is `IBM-Cloud/ibm`. The resource and data source lists come from the provider's documentation folder on GitHub.

- Create the instance with the standard `ibm_resource_instance` resource. Use the service `backup-recovery`, the plan `premium`, and the optional parameter `kms-root-key-crn` for your own key.
- Set the endpoint in one of three ways: the `BACKUP_RECOVERY_ENDPOINT` environment variable, an endpoints JSON file, or `instance_id` plus `region` on each resource. The last one wins. `endpoint_type` chooses public or private. For a virtual private endpoint, set `IBMCLOUD_BACKUP_RECOVERY_API_ENDPOINT` to the private host name.
- Every resource takes `x_ibm_tenant_id`.

The provider has 21 resources named `ibm_backup_recovery_*`.

| Area | Resources |
|---|---|
| Connections and connectors | `data_source_connection`, `connection_registration_token`, `connector_registration`, `connector_access_token`, `connector_update_user`, `data_source_connector_patch`, `connector_agent_registration` |
| Sources and agents | `source_registration`, `protection_source_refresh`, `agent_upgrade_task` |
| Policies and groups | `protection_policy`, `protection_group` |
| Runs | `protection_group_run_request`, `update_protection_group_run_request`, `perform_action_on_protection_group_run_request` |
| Recovery | `ibm_backup_recovery` (a recovery), `download_files_folders`, `restore_points` |
| Manager | `manager_create_cluster_upgrades`, `manager_update_cluster_upgrades`, `manager_cancel_cluster_upgrades` |

Table 1. Terraform resources by area.

It also has 35 data sources. They include `protection_groups`, `protection_policies`, `protection_sources`, `source_registrations`, `data_source_connections`, `data_source_connectors`, `connector_agents`, `connector_status`, `connector_logs`, `download_agent`, `object_snapshots`, `search_objects`, `search_protected_objects`, and Manager alerts, cluster and upgrade information.

Two Terraform IBM Modules cover set-up:

- `terraform-ibm-modules/backup-recovery/ibm` creates the instance, the IAM set-up and the rest of the base set-up.
- `terraform-ibm-modules/iks-ocp-backup-recovery/ibm` sets up an IKS or ROKS cluster with the connector.

## Helm chart for Kubernetes

The Kubernetes connector installs from `oci://icr.io/brs-charts/brs-ds-connector-chart`. The chart needs no registry login. The namespace is usually `ibm-brs-data-source-connector`. The registration token goes in as `secrets.registrationToken`, and an upgrade needs a fresh token. [Install Backup and Recovery on an OpenShift or IKS cluster](install-backup-and-recovery-on-an-openshift-cluster.md) has the steps.

## What the documentation does not cover

- An official Python or Ansible path. None is published.
- The full endpoint list and any rate limits, which the API reference would hold.

## Next steps

- [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) shows the CLI set-up end to end.
- [Back up Linux files with IBM Cloud Backup and Recovery](back-up-files-on-a-linux-server.md) drives a backup from the CLI.

## Where these come from

- CLI introduction: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-backup-recovery-cli-intro](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-backup-recovery-cli-intro)
- Endpoints: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-endpoints](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-endpoints)
- SDK getting started: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-sdk-gs](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-sdk-gs)
- SDK overview: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-baas-overview-sdks](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-baas-overview-sdks)
- Terraform: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-terraform-using](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-terraform-using)
- VPE connection: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-vpe-connection](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-vpe-connection)
- Deploy a Data Source Connector: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-deploy_data_source_connector](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-deploy_data_source_connector)
- Audit events: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-at_events](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-at_events)
- Terraform provider: [https://github.com/IBM-Cloud/terraform-provider-ibm](https://github.com/IBM-Cloud/terraform-provider-ibm)
