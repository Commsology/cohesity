# Architecture of IBM Cloud Backup and Recovery

IBM runs the service side of Backup and Recovery; you deploy the connectors and agents. This page lists the parts, regions, endpoints, network paths and ports.

![Source server with backup agent and Data Source Connector in your VPC, connected over ports 443 and 29991 to the Backup and Recovery instance, which writes to backup storage; an optional Key Protect or HPCS key protects the storage.](images/brs-architecture.drawio.svg)

[Download the diagram](images/brs-architecture.drawio.svg). Every part in the diagram is bold except the key, which is optional. The numbers match the key under the picture:

1. The backup agent on each protected server.
2. The Data Source Connector in your VPC, or a Connector Agent on the host.
3. The instance, which holds policies, the dashboard and the API.
4. Backup storage that IBM holds.
5. Your own root key in Key Protect or Hyper Protect Crypto Services.

## Terms used on this page

- **Data Source Connection:** a logical object in the instance. It groups one or more connectors. The documentation calls it a tunnel.
- **Data Source Connector:** the component that carries data between sources and the service. On VPC it is a virtual server, on VMware a virtual machine, on IKS and ROKS a StatefulSet.
- **Connector Agent:** a small service on the source host that replaces the connector for that host.
- **Backup agent:** software on each protected server or database host.
- **Backup and Recovery Manager:** the global console that spans instances.
- **Multizone region (MZR):** an IBM Cloud region with several zones.
- **Virtual private endpoint (VPE):** a private address inside your VPC that reaches an IBM Cloud service without the public internet.
- **Private service endpoint:** an IBM Cloud network path that stays on IBM's private network.
- **VRF:** virtual routing and forwarding, the IBM Cloud account setting that private service endpoints need on Classic.
- **Transit Gateway:** an IBM Cloud service that links VPCs to each other.
- **Ingestion API:** the private interface that receives backup data. It cannot be reached from the internet.

## The parts

| Part | Runs where | Who runs it |
|---|---|---|
| Service instance (control plane, dashboard, API, policies) | An IBM Cloud multizone region that you pick | IBM |
| Backup storage | Regionally durable storage in the same region | IBM |
| Data Source Connection | A logical object in the instance | You create it |
| Data Source Connector on VPC | A virtual server in your VPC, built from an IBM catalog image | You deploy it. IBM patches the operating system and upgrades it afterwards |
| Data Source Connector on VMware | A virtual machine from an OVA on your vCenter or ESXi host | You deploy it |
| Data Source Connector on IKS or ROKS | A StatefulSet in your cluster, from a Helm chart | You deploy and upgrade it |
| Connector Agent | A small service on the source host | You install it |
| Backup agent | Each protected server or database host | You install and upgrade it |
| Backup and Recovery Manager | A global console. Reports are per region; totals across regions are not supported | IBM |

Table 1. The parts, where each runs and who runs it.

## Regions

The public region table lists ten multizone regions. All workloads are marked available in all ten.

| Geography | Regions |
|---|---|
| North America | `us-east` (Washington DC), `us-south` (Dallas), `ca-tor` (Toronto) |
| South America | `br-sao` (São Paulo) |
| Europe | `eu-de` (Frankfurt), `eu-gb` (London), `eu-es` (Madrid) |
| Asia Pacific | `jp-tok` (Tokyo), `jp-osa` (Osaka), `au-syd` (Sydney) |

Table 2. Regions where the service is available.

- IBM's catalog lists `eu-fr2` as a deployment region for the Premium plan. No documentation page names it, and the documentation does not show it as generally orderable.
- IBM advises putting the instance in the same region as the workloads.
- A VPC connector must be created in the same location as the instance.

## Where the backup data is stored

- IBM says it stores backups in regionally durable storage and spreads the service across the zones of the region.
- The encryption pages describe the store as IBM Cloud Object Storage buckets, encrypted with Key Protect or Hyper Protect Crypto Services root keys.
- The connector port table has a separate row for IBM Cloud Object Storage on TCP 443.
- You never create a bucket. The documentation does not say which account owns the buckets.
- No copy to another region is documented. The pricing lists a separate backup copy metric.

Cohesity's own SaaS stores data in AWS, Azure or Google Cloud regions. IBM stores it in IBM Cloud regions.

## Availability and disaster recovery

- IBM runs the service across the zones of the region. If one zone fails, the service stays up, with possible short gaps for some operations.
- You restore your own workloads into another zone.
- No failover of the whole region, for the service or for the backups, is documented.
- The high availability page has an empty service level objective table.
- IBM releases the service monthly.

## Endpoints

Each instance has its own host names. They are in the `extensions.endpoints` field of the instance, which `ibmcloud resource service-instance <name> --output json` returns, where `<name>` is the instance name.

| Type | Host name | Ports |
|---|---|---|
| Public | `<instance_ID>.<region>.backup-recovery.cloud.ibm.com` | 443 (API) |
| Private | `<instance_ID>.private.<region>.backup-recovery.cloud.ibm.com` | 443 (API), 29991 (backup data) |

Table 3. Endpoint types, host names and ports. `<instance_ID>` is the instance GUID and `<region>` is its region.

- Public and private endpoints are both on by default. Neither can be turned off.
- The ingestion API is private only.
- The dashboard must be reached over the public network. A virtual private endpoint works for the API and the CLI only.
- The private endpoint table in the documentation lists only `us-east`. The host name pattern suggests every region works the same way; the documentation does not confirm it.
- The API URL takes a `/v2` suffix. The Manager's reporting API is at `https://manager.backup-recovery.cloud.ibm.com/heliosreporting/api/v1`.

## How your networks reach the service

| Path | What the documentation says |
|---|---|
| Virtual private endpoint (VPC) | Create an endpoint gateway with the instance CRN as target. IBM recommends it for the connector virtual server for better performance. It is optional. [Reach IBM Cloud Backup and Recovery over a private endpoint](reach-the-service-over-a-private-endpoint.md) builds one |
| Private service endpoints | Work from VPC, where VRF is always on, and from Classic once VRF and service endpoints are on for the account |
| Transit Gateway | Needed only when sources and connectors are in different VPCs |
| Direct Link from on premises | Not documented |
| Public internet | The connector needs an outbound internet connection. The VPC set-up also uses a floating IP to reach the connector UI, for non-production use |
| HTTP proxy | Not documented. No proxy setting appears for connectors or Connector Agents |

Table 4. Network paths to the service.

## Connector sizing and placement

- A connector virtual machine or server needs 4 vCPU, 16 GB RAM and a 171 GB disk, with outbound internet access.
- IBM advises at least two connectors per connection, for reliability and for upgrades without an outage. Its rule of thumb is one connector for every 5 to 10 sources. For databases over 1 TB, one pair is enough. Add connectors one at a time while their CPU stays near 100% in the backup window. ([IBM performance factors](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-performance-factors))
- A VPC connector goes in the same VPC as the workloads.
- The VMware OVA has two networks, DataNetwork and SecondaryNetwork. You cannot switch between one network and two later. Both must use static IP addresses or both must use DHCP.
- The IKS and ROKS connector uses 2 CPU and 5 GiB per replica. The documentation gives two default replica counts, 2 and 3, on the same page. IBM suggests a dedicated, tainted worker pool.
- A Connector Agent needs 1 vCPU and 512 MB for about 100 MB/s.
- Leave Microsoft SQL Server backup streams at 3 unless IBM Support agrees. A higher value can crash a connector.

## Where the connector images come from

| Platform | Source |
|---|---|
| VPC | The IBM catalog tile "Backup and Recovery Data Source Connector", a custom virtual server image. The account administrator may first need to accept an invitation, which appears at `cloud.ibm.com/notifications` |
| VMware | "Copy OVA URL" in the instance dashboard. The URL points to a public IBM Cloud Object Storage bucket |
| IKS and ROKS | The Helm chart `oci://icr.io/brs-charts/brs-ds-connector-chart`. `ibmcloud cr images --restrict ext/brs/brs-ds-connector` lists the images |
| Agents | The instance dashboard: Sources, then Download Agent |

Table 5. Where each connector or agent comes from.

## Ports

| From | To | Port | Purpose |
|---|---|---|---|
| Connector | Backup service | TCP 443, 29991 | Control and data |
| Connector | IBM Cloud Object Storage | TCP 443 | Data |
| Connector | NTP (time.google.com or an internal server) | UDP 123, 323 | Time |
| Connector | DNS | TCP and UDP 53 | Names |
| Connector | Physical, SQL Server or Oracle host (agent) | TCP 50051 | Backup and restore |
| Host | Itself | TCP 59999 | Agent self-monitoring |
| SQL Server host, Windows Oracle host | Connector | TCP 11113, 11117 | Backup and restore |
| Linux Oracle host | Connector | TCP 111, 2049 | NFS |
| Connector on Kubernetes | Worker node | TCP 33769 (HostPort, default) | Reach the backup agent pods |
| Connector Agent host | Backup service | TCP 443, 29991 (broker), 11117 (bridge) | Direct path |
| Connector Agent | localhost | TCP 8080 | Local registration call |
| Client | Connector | TCP 80, 443 | Agent upgrade from the dashboard |

Table 6. Ports from the IBM documentation.

Cohesity's SaaS list uses `helios.cohesity.com` and AWS host names on 443. IBM uses the instance host names and adds TCP 29991. IBM publishes no host list for upgrades, telemetry or support tunnels.

## Contradictions in IBM's documentation

- **Purpose of the DataNetwork.** The connector page says the Data Network is used for communication with the data source, and the Secondary Network for communication with the data sources. The sentence names the sources twice. Cohesity's guide says DataNetwork faces the service and SecondaryNetwork faces the sources.
- **Who upgrades connectors.** The responsibilities page says IBM upgrades the backup connectors. The connector page says IBM patches and upgrades the VPC connector virtual server, and that Kubernetes connector upgrades are manual and done by you with Helm.

## Questions the documentation does not answer

- Which IBM account holds the buckets, and which storage class and resiliency they use.
- Whether any copy exists in another region, and how to restore after the loss of a whole region.
- Whether Direct Link from on premises is supported, and which address ranges must be reached.
- Whether the connector reaches anything outside `*.backup-recovery.cloud.ibm.com` and IBM Cloud Object Storage.
- Whether a connector can work through an HTTP proxy.

## Next steps

- [Install a Data Source Connector on VPC](install-a-data-source-connector-on-vpc.md) builds the VPC connector.
- [Install a Connector Agent on a Linux server](install-a-connector-agent-on-a-linux-server.md) builds the route with no connector server.
- [Security and compliance of IBM Cloud Backup and Recovery](security-and-compliance-of-ibm-cloud-backup-and-recovery.md) covers keys, access and immutability.

## Where these come from

- Instance creation: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-instance-creation](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-instance-creation)
- Instance set-up: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-instance-setup](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-instance-setup)
- Responsibilities: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-responsibilities-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-responsibilities-backup-recovery)
- Service availability: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-service-availability](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-service-availability)
- Endpoints: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-endpoints](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-endpoints)
- Service endpoints: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-service-endpoints](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-service-endpoints)
- VPE connection: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-vpe-connection](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-vpe-connection)
- Deploy a Data Source Connector: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-deploy_data_source_connector](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-deploy_data_source_connector)
- Connector Agent setup: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-connector-agent-setup-tutorial)
- Performance factors: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-performance-factors](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-performance-factors)
- Encryption: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-kp](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-kp)
- High availability: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-ha](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-ha)
