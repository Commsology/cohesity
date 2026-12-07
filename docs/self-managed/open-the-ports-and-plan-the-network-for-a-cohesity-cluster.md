# Open the ports and plan the network for a Cohesity cluster

List the IP address rules and the TCP and UDP ports that a Cohesity DataProtect 7.4.1 cluster uses, and the requirements that may not fit IBM Cloud VPC.

![Ports and addresses for a Cohesity cluster. The diagram shows: Clients and agents; Cohesity cluster node and VIP addresses; Replication partner and Helios.](images/open-the-ports-and-plan-the-network-for-a-cohesity-cluster.drawio.svg)

[Download the editable diagram](images/open-the-ports-and-plan-the-network-for-a-cohesity-cluster.drawio.svg). Bold labels are who talks to the cluster. Callout 1 is clients and agents. Callout 2 is Cohesity cluster node and VIP addresses. Callout 3 is replication partner and Helios.

## Terms used in this page

- **VIP:** a virtual IP address. Clients, agents, NFS mounts and replication partners connect to VIPs, and a VIP moves to another node when a node fails.
- **Interface group:** a set of node interfaces to which VIPs are assigned.
- **VLAN:** a virtual LAN. A cluster supports up to 4094 VLAN IDs.
- **mDNS:** multicast DNS on UDP 5353. Nodes use it to find each other.
- **Gratuitous ARP:** an announcement that tells a network that an IP address has moved to a new interface.
- **`iris_cli` and `configure_network.sh`:** the cluster command line and the script that set node IPs, bonding, VLAN interfaces and static routes.
- **Hybrid Extender and Data Source Connector:** VMs in a tenant network that reach sources on the tenant's behalf.
- **Helios:** Cohesity's multi-cluster manager.
- **Flannel and OVN:** the overlay networks inside the cluster.
- **KMIP:** the protocol the cluster uses to reach an external key manager.

## How a cluster uses IP addresses

- Incoming traffic arrives on VIPs. Outgoing traffic and node-to-node traffic use each node's own IP.
- If a node goes down, its VIP fails over to another node. This is why Cohesity advises pointing replication partners at VIPs rather than node IPs. In 7.4.1, SSH access follows a VIP when it moves.
- VIPs are set per interface group and per VLAN. If the number of VIPs on a VLAN equals the number of nodes, add new IPs before you remove old ones, so every node always holds a VIP.
- Node IPs, bonding, VLAN interfaces and static routes are set with `iris_cli` or `configure_network.sh`. Cohesity advises using the script only at first setup. After that, IP changes go through Cohesity Support.
- The source IP of outgoing traffic follows the static route that matches, or the default route if none matches.
- VLANs extend on-premises VLANs into the cluster. They are also the main tool for tenant isolation ([Isolate tenants on a Cohesity cluster](isolate-tenants-on-a-cohesity-cluster.md)).
- Cohesity publishes two PDFs with detailed network designs: the Networking Quick Start for a Cohesity cluster, and Optimal Network Designs with Cohesity.

## Requirements that may not fit IBM Cloud VPC

These are Cohesity requirements. Each is a question to answer before building a cluster on VPC. [Plan a Cohesity Virtual Edition install on RHEL KVM](plan-a-cohesity-virtual-edition-install-on-rhel-kvm.md) analyses the KVM case.

| Cohesity needs | VPC question |
|---|---|
| Floating VIPs that move between nodes when a node fails. | Can a VPC network interface take over an IP address from another node without an API call? The usual Linux method is a gratuitous ARP. If the VPC does not honour one, would a VPC reserved IP or a load balancer work in place of a VIP? |
| mDNS multicast on UDP 5353, node to node and to DNS, also used for node discovery when a cluster is created or a node is added. | VPC does not generally carry multicast. Does cluster creation fail, or is there a manual way to add nodes by IP? |
| VLAN-tagged interfaces for tenant isolation and VLAN VIPs. | A VPC bare metal server can have VLAN-tagged interfaces. Can a Cohesity VE inside a KVM guest see those tags? |
| Overlay traffic between nodes: Flannel VXLAN on UDP 8472 and 8473, Flannel backend UDP 8285, and OVN database ports TCP 6641 to 6644. | VPC security groups must allow it. If VE runs on OpenShift, it could clash with OpenShift's own overlay. |
| Nodes on the same subnet. | Cohesity does not state this on the pages read. VIP failover implies it. |

Table 1. Cohesity requirements and the VPC question each raises.

## Port summary for 7.4.1

The agent port is TCP 50051. TCP 21213 is an early-access alternative that Cohesity has registered with IANA. Only one of the two is active.

| Traffic | Direction | Ports |
|---|---|---|
| UI and REST API | into the cluster | TCP 80, 443 |
| Agents (physical servers, SQL, Oracle, Hyper-V, RHV/OLVM, PostgreSQL) | cluster to agent | TCP 50051 |
| Agent-side self-monitoring | local only, on the agent host | TCP 59999 |
| SQL, Oracle and SAP HANA data paths (secure gRPC, source-side deduplication) | host to cluster | TCP 11113, 11117 |
| NFS and SMB (views, restores, instant recovery) | host to the cluster's VIPs | TCP 111, 2049, 445 |
| VMware backup | cluster to vCenter or ESXi | TCP 443, 902 |
| Kubernetes | Velero into cluster VIPs; cluster to the API server; cluster to the data mover | TCP 3000, 6443, 32000 |
| S3 views (SmartFiles) | client to cluster | TCP 3000 |
| Swift views | client to cluster | TCP 3001 |
| IBM Cloud Object Storage target | cluster to COS | TCP 443 |
| Archive service between nodes | node to node | TCP 29999 |
| Replication between clusters | cluster to cluster | TCP 443, 11111, 20000, 23335, 23336 (TLS), 24444 (health check) |
| Hybrid Extender to cluster | both ways | TCP 29991 |
| Hybrid Extender configuration upload | tenant network | TCP 29994 |
| Data Source Connector to cluster | connector to cluster | TCP 443, 29991, 11117 |
| Helios SaaS | cluster outbound | TCP 443 to `helios.cohesity.com` and `helios-data.cohesity.com` |
| Helios Self-Managed | cluster to appliance | TCP 30005 |
| Support channel | cluster outbound | TCP 443 to `support-connect-v1` and `support-connect-trust-v1.cohesity.com`; TCP 3022 to 3025 and 3080 between nodes |
| Support shell | node to node | TCP 2222 (host shell), 22 |
| Upgrades | cluster outbound | TCP 443 to `downloads.cohesity.com`, an AWS S3 bucket and a CloudFront address |
| NTP, DNS, mDNS | both ways | UDP 123, TCP and UDP 53, UDP 5353 |
| External KMS (KMIP) | cluster outbound | TCP 5696 |
| Marketplace apps | into the cluster | TCP 61001 to 63786 |

Table 2. Ports used by a 7.4.1 cluster.

- Cohesity says not to enable deep packet inspection on replication or support-channel traffic, and to turn off TLS inspection for the support-channel hosts.
- The internal node-to-node list is long. It includes an embedded Kubernetes (API ports 26440 to 26448, etcd 25687, 25688 and 25805), Flannel and OVN, and many service ports from 11111 to 64005. On VPC, a security group that allows all traffic between cluster members covers it.
- Firewall rules on the cluster itself are managed with `firewall-profile` and `firewall-ipset` in `iris_cli`.

## Helios Self-Managed appliance ports

- The appliance uses mDNS (UDP 5353) for node discovery.
- It uses VXLAN on UDP 8472 and 8473 between its nodes.
- Clusters reach it on TCP 30005.

## What is not answered

- Whether Cohesity requires all nodes on one layer 2 subnet. The Networking Quick Start PDF may say. It was not read.
- Whether VIP failover can work without a gratuitous ARP, for example by moving a secondary IP through an API. No Cohesity document says so.

## Next steps

- [Isolate tenants on a Cohesity cluster](isolate-tenants-on-a-cohesity-cluster.md) uses VLANs and VIPs for tenants.
- [Run a Cohesity cluster on IBM Cloud](run-a-cohesity-cluster-on-ibm-cloud.md) gives the supported routes.

## Where these come from

- Manage firewall ports: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Setup/OpenPorts.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Setup/OpenPorts.htm)
- Manage VLANs: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/ManageVLANs.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/ManageVLANs.htm)
- Networking: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/Networking.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/Networking.htm)
- What's new in 7.4.1: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/WhatsNew741.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/WhatsNew741.htm)
- Helios Self-Managed firewall ports: [https://docs.cohesity.com/docs/helios/2.0.0/self-managed/appliance/firewall-ports.htm](https://docs.cohesity.com/docs/helios/2.0.0/self-managed/appliance/firewall-ports.htm)
