# Build the Cohesity lab environment on IBM Cloud

Build the servers, hosts and cluster access that the Cohesity tutorials protect: Linux, Windows, SQL Server and Oracle servers, a KVM host, and OpenShift VMs.

![Lab servers the Cohesity tutorials protect. The diagram shows: Linux server; Windows and SQL Server; Oracle server; KVM host; OpenShift VMs.](images/index.drawio.svg)

[Download the editable diagram](images/index.drawio.svg). Bold labels are the servers and hosts these pages build. Callout 1 is Linux server. Callout 2 is Windows and SQL Server. Callout 3 is Oracle server. Callout 4 is kVM host. Callout 5 is openShift VMs.

Every other tutorial set needs something from this set: a VPC, a server with test data, a bare metal KVM host, or an OpenShift Virtualization cluster with test VMs. Each page builds one piece and ends with checks that a later tutorial relies on.

## Pages

Do the first page before any other. The server pages need the lab subnet, which the third page creates.

| Page | What it builds |
|---|---|
| [Create a VPC and images bucket for the Cohesity lab](create-a-vpc-and-images-bucket-for-the-cohesity-lab.md) | The resource group, a Cloud Object Storage bucket for the Cohesity images, an upload key, and a VPC with outbound-only internet access |
| [Create the lab subnet and a private COS path on IBM Cloud](create-the-lab-subnet-and-a-private-cos-path-on-ibm-cloud.md) | The lab subnet and security group, a route from your VPN, a private endpoint to Cloud Object Storage, Key Protect, archive buckets and CBR rules |
| [Create a RHEL server with test data for Cohesity backups](create-a-linux-server-with-test-data.md) | A RHEL 9 server with 503 test files and a checksum list |
| [Create a Windows Server with SSH and test data for backups](create-a-windows-server-with-ssh-and-test-data.md) | A Windows Server 2022 server with SSH from the first boot, 503 test files and a checksum list |
| [Install SQL Server 2022 with a test database for backups](install-sql-server-with-a-test-database.md) | SQL Server 2022 Developer on the Windows server, with a 100,000-row database |
| [Install Oracle Database 23ai Free with a test database](install-oracle-database-free-with-a-test-database.md) | A RHEL 9 server with Oracle Database 23ai Free in archive log mode and a 100,000-row table |
| [Prepare an IBM Cloud bare metal server as a KVM host](prepare-a-bare-metal-server-as-a-kvm-host.md) | A bare metal server with a guest VLAN interface, KVM and mounted NVMe drives |
| [Reach an OpenShift Virtualization cluster from a jump server](reach-an-openshift-virtualization-cluster-from-a-jump-server.md) | A jump server with `oc`, `jq` and `virtctl` and a kubeconfig for the cluster's private endpoint |
| [Create RHEL and Windows test VMs on OpenShift Virtualization](create-test-vms-on-openshift-virtualization.md) | A RHEL VM and a Windows VM, each with 20 GiB of test data and a manifest |

Table 1. The pages of this set, in the order to do them.

## Which later tutorials use each page

- [IBM Cloud Backup and Recovery tutorials](../brs/index.md) use the Linux, Windows, SQL Server and Oracle servers and the OpenShift test VMs.
- [Self-managed Cohesity tutorials](../self-managed/index.md) download the images into the bucket from the first page, and use the KVM host and the OpenShift test VMs.
- [Defender tutorials](../defender/index.md) use the servers, the KVM host and the OpenShift test VMs.
- [Cyber vault tutorials](../cyber-vault/index.md) use the KVM host and the archive buckets.

## Cost

Servers bill every hour that they exist. The bare metal server is the largest cost: $4.26 per hour at the IBM list rate in eu-de, about $205 for two days. Delete each resource when its tutorials are done. Each page ends with the delete command.
