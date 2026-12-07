# Reach IBM Cloud Backup and Recovery over a private endpoint

Create a VPE gateway for an IBM Cloud Backup and Recovery instance, open its ports, and check that servers in the VPC reach the API at a private address.

![Servers in a VPC reach the Backup and Recovery API through a VPE gateway at a private address instead of the public endpoint.](images/reach-the-service-over-a-private-endpoint.drawio.svg)

[Download the editable diagram](images/reach-the-service-over-a-private-endpoint.drawio.svg). Bold labels are what this page creates. Callout 1 is vPE gateway private address.

By the end of this tutorial you will have:

- a VPE gateway for the instance, with a reserved IP address in a VPC subnet;
- a security group on the gateway that accepts TCP 443 and TCP 29991 from your servers;
- the private service name resolving to the gateway's address;
- an API call that answers HTTP 200 at that address and a backup that succeeded afterwards.

## Before you begin

- A Backup and Recovery instance and a protected Linux server in a VPC, which connects through a Connector Agent. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) and [Install a Connector Agent on a Linux server](install-a-connector-agent-on-a-linux-server.md) make them.
- The IBM Cloud CLI `is` plug-in, the `backup-recovery` plug-in, and a security group for your servers.

The steps use these placeholders. Replace each one once and keep the value.

- `<GUID>` and `<CRN>` are the GUID and the CRN of the instance.
- `<VPC>`, `<SUBNET>` and `<RESOURCE_GROUP>` are the names of your VPC, subnet and resource group.
- `<SERVERS_SG>` is the security group of your servers.
- `<VPE_ID>` is the ID of the gateway. Step 2 prints it.
- `<TENANT_ID>` is the tenant ID. `<IAM_TOKEN>` is a bearer token from `ibmcloud iam oauth-tokens`.

## Terms used in this tutorial

- **Virtual private endpoint (VPE) gateway:** a reserved IP address in your VPC that connects to an IBM Cloud service over the private network.
- **Reserved IP:** an address in a subnet that the gateway owns.
- **DNS resolution binding mode:** whether the VPC resolves the service's private name to the gateway. `primary` makes it do so.
- **Security group:** a set of rules that allow traffic to and from the resources that are members of it.
- **Private service endpoint:** the service's own address on IBM's private network. The private name resolved to addresses beginning `166.9` before the gateway existed.

## Step 1: Check the name resolution before the gateway

From the Linux server, resolve the private name and the public name. The private name already resolves, to the service's private addresses. The public name resolves to public addresses.

```bash
getent hosts <GUID>.private.eu-de.backup-recovery.cloud.ibm.com
getent hosts <GUID>.eu-de.backup-recovery.cloud.ibm.com
```

The first command printed three `166.9.x.x` addresses. The second printed public IPv6 addresses beginning `2606:4700`. The Connector Agent's only connection was to a `166.9` address on port 29991. Use the region of your instance instead of `eu-de`.
<!-- ev: before -->

## Step 2: Create the gateway

Create the gateway with the instance as its target. `--new-reserved-ip` takes JSON. A value written as `subnet=<name>` was refused with "Unable to unmarshal new reserved IP json".

```bash
ibmcloud is endpoint-gateway-create --vpc <VPC> --target <CRN> --name brs-vpe \
  --new-reserved-ip '{"subnet":{"name":"<SUBNET>"},"name":"brs-vpe-ip"}' \
  --resource-group-name <RESOURCE_GROUP> --dns-resolution-binding-mode primary
```

The gateway showed `pending`, then `stable` after about 20 seconds, with one address in the subnet. The private name then resolved to that address within 6 seconds. The public name did not change.
<!-- ev: create -->

In the console, go to **Infrastructure > Network > Virtual private endpoint gateways** and click **Create**. Pick the region, a name, the resource group and the VPC. The **Summary** shows USD 0.010 an hour for the gateway and USD 0.01 a GB transferred, USD 7.30 a month before data.

The form ticks the VPC default security group by itself. That group accepts traffic only from its own members, and it blocked the servers. Create the group in step 3 first, tick it and untick the default group. Under **Request connection to a service**, keep **IBM Cloud service** and **Select a service**, set **Cloud services** to **Backup and Recovery** and pick the region and the instance. Keep **DNS resolution binding mode** at **Primary** and **Reserved IP** at **Select for me**, and click **Create virtual private endpoint gateway**.

![Create VPE: resource group, VPC, the default group unticked and the new group ticked; the summary shows USD 7.30 a month.](../../ibm-brs/tutorials/images/B7f-1-security-group.png)

![Request connection to a service: Backup and Recovery, Frankfurt (eu-de), the instance chosen.](../../ibm-brs/tutorials/images/B7f-2-service.png)

![Share DNS: Primary; Reserved IP: Select for me.](../../ibm-brs/tutorials/images/B7f-3-dns-ip.png)

## Step 3: Open the ports

Give the gateway a security group of its own that accepts TCP 443 from your servers. A call to the private name timed out after 15 seconds while the gateway had only the default group. The target of `security-group-target-add` is the gateway ID. The gateway name is refused.

```bash
ibmcloud is security-group-create brs-vpe-sg <VPC> --resource-group-name <RESOURCE_GROUP>
ibmcloud is security-group-rule-add brs-vpe-sg inbound tcp --port-min 443 --port-max 443 --remote <SERVERS_SG>
ibmcloud is security-group-target-add brs-vpe-sg <VPE_ID>
ibmcloud is security-group-target-remove <DEFAULT_SG> <VPE_ID> -f
```

`<DEFAULT_SG>` is the VPC default security group. Add TCP 29991 as well. The Connector Agent uses port 29991, and after a restart it connects to the gateway on that port. With only 443 open, its connection stayed at `SYN-SENT` and `connector-agent list` showed `isConnected: false` without a message. With 29991 open, the agent connected within 15 seconds.

```bash
ibmcloud is security-group-rule-add brs-vpe-sg inbound tcp --port-min 29991 --port-max 29991 --remote <SERVERS_SG>
```

The instance's record lists the ports that a VPE serves. The `jq` command in this step printed 443, 29991 and 11117. What uses 11117 was not tested.

```bash
ibmcloud resource service-instance <INSTANCE_NAME> --output json | jq '.[0].extensions.virtual_private_endpoints.ports'
```
<!-- ev: ports -->

## Step 4: Call the API over the gateway

From the server, call the API at the private name. Without a token the call answered HTTP 401. With a token it answered HTTP 200 from the gateway's address.

```bash
curl -s -H "Authorization: <IAM_TOKEN>" -H "X-IBM-Tenant-Id: <TENANT_ID>" \
  https://<GUID>.private.eu-de.backup-recovery.cloud.ibm.com/v2/alert-categories
```
<!-- ev: api -->

## Step 5: Run a backup and read the agent's connection

Start a backup, then list the established connections on the server during the run. `ss` shows the connections, and `grep` keeps the service and gateway addresses.

```bash
ibmcloud backup-recovery protection-group-run create --id <GROUP_ID> --run-type kRegular --xibm-tenant-id $T
ss -tn state established | grep -E '166\.9|<GATEWAY_IP>'
```

`<GROUP_ID>` is the protection group's ID and `<GATEWAY_IP>` is the gateway's address. The 20 MB test backup succeeded in about 40 seconds. A Connector Agent that had not restarted kept its connection to the `166.9` address. A Connector Agent that had restarted, and a server that was rebooted, connected to the gateway on port 29991. After step 3 the backup succeeded with the agent's only connection on the gateway.
<!-- ev: backup -->

## Next steps

- Delete the gateway, which costs USD 7.30 a month before data, when you no longer need it. It was not deleted in the test.
- Not covered: the agent's behaviour after a re-claim, and a route with no public path at all.
- [Encrypt IBM Cloud Backup and Recovery with your own key](encrypt-backups-with-your-own-key.md) is the next page.

## Where these come from

- Backup and Recovery documentation: [https://cloud.ibm.com/docs/backup-recovery](https://cloud.ibm.com/docs/backup-recovery)
