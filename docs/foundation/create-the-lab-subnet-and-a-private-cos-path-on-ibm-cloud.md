# Create the lab subnet and a private COS path on IBM Cloud

Add the lab subnet, a VPN route, a private endpoint to Cloud Object Storage, Key Protect, two archive buckets and context-based restriction rules.

By the end of this tutorial you will have:

- a lab subnet, `cohesity-lab` (`10.254.1.0/24`), and a security group, `cohesity-lab-sg`, that admits only lab members and your VPN range;
- a transit gateway connection that makes the lab VPC reachable from your VPN;
- a virtual private endpoint, `cohesity-lab-cos-vpe`, that reaches Cloud Object Storage in eu-de over the private network;
- a Key Protect instance and root key, and two encrypted archive buckets, one of them with object lock turned on and no default retention;
- context-based restriction (CBR) rules for the COS and Key Protect instances, in report mode.

![The lab VPC cohesity-lab-vpc gets the subnet cohesity-lab with the security group cohesity-lab-sg and the virtual private endpoint cohesity-lab-cos-vpe at 10.254.1.4. The endpoint reaches the COS instance cohesity-lab-cos, whose buckets cohesity-lab-archive-a and cohesity-lab-archive-b are encrypted with a root key in the Key Protect instance cohesity-lab-kp. A transit gateway connection links the VPC to your VPN.](images/create-the-lab-subnet-and-a-private-cos-path.drawio.svg)

[Download the editable diagram](images/create-the-lab-subnet-and-a-private-cos-path.drawio.svg). Bold labels are created in this tutorial. Grey labels were built before.

1. Step 1 creates the subnet and the security group.
2. Step 2 connects the VPC to the transit gateway.
3. Step 3 creates the virtual private endpoint.
4. Step 4 creates Key Protect and the root key.
5. Step 5 creates the archive buckets.
6. Step 6 creates the CBR rules.

## Before you begin

- The VPC `cohesity-lab-vpc`, the public gateway `cohesity-lab-pgw-1` and the COS instance `cohesity-lab-cos` exist. [Create a VPC and images bucket for the Cohesity lab](create-a-vpc-and-images-bucket-for-the-cohesity-lab.md) creates them.
- You reach IBM Cloud VPCs over a VPN, and the VPN's VPC is attached to a transit gateway in eu-de.
- You are signed in to `ibmcloud` in region eu-de, with the resource group `cohesity-lab-rg` as the target.
- You have your computer's public IPv4 and IPv6 addresses for step 6.

The steps use these placeholders:

- `<WORKSTATION_PUBLIC_IPV4>` and `<WORKSTATION_PUBLIC_IPV6>` are your computer's public addresses.
- `<COS_GUID>` and `<KP_GUID>` are the GUIDs of the COS and Key Protect instances.
- `<LAB_ZONE_ID>` and `<COS_SVC_ZONE_ID>` are the IDs of the two CBR zones that step 6 creates. The `zone-create` output shows each ID.

## Terms used in this tutorial

- **Security group:** a set of allow rules attached to a server's network interface. Here one group serves every lab member.
- **Transit gateway:** a service that connects VPCs to each other. A connection attaches one VPC.
- **OpenVPN `translate` action:** a VPN route setting where the VPN server replaces your client address with an address of its own subnet. Lab traffic from you then arrives from the VPN server's subnet, not from the client pool.
- **Virtual private endpoint (VPE):** a VPC resource with a private IP address that reaches an IBM Cloud service without the public internet.
- **Key Protect:** IBM Cloud's key management service. A root key wraps the keys that encrypt bucket data.
- **Object lock:** a COS feature that stops object versions from being deleted or overwritten for a retention period. It needs versioning.
- **Context-based restrictions (CBR):** rules that allow access to a service only from named network zones.
- **Report mode:** a CBR enforcement mode that logs what a rule would block and blocks nothing.

## Step 1: Create the lab subnet and the security group

Create the subnet with the public gateway, which gives outbound internet access. No instance gets a floating IP, so nothing reaches the lab from the internet. Create one security group for every lab member. It allows all traffic between members and from the VPN server's subnet. In the commands of this step, `<admin_vpn_subnet>` stands for that subnet, the address range of your admin VPN; put your own there.

```bash
ibmcloud is subnet-create cohesity-lab cohesity-lab-vpc --zone eu-de-1 \
  --ipv4-cidr-block 10.254.1.0/24 --pgw cohesity-lab-pgw-1 --resource-group-name cohesity-lab-rg

ibmcloud is security-group-create cohesity-lab-sg cohesity-lab-vpc --resource-group-name cohesity-lab-rg
ibmcloud is security-group-rule-add cohesity-lab-sg inbound all --remote cohesity-lab-sg --vpc cohesity-lab-vpc
ibmcloud is security-group-rule-add cohesity-lab-sg inbound all --remote <admin_vpn_subnet> --vpc cohesity-lab-vpc
ibmcloud is security-group-rule-add cohesity-lab-sg outbound all --vpc cohesity-lab-vpc
```

Add `--vpc` to every security group command, because group names are unique only inside one VPC. Check the subnet and the floating IPs:

```bash
ibmcloud is subnet cohesity-lab --output json | jq -r '.public_gateway.name'
ibmcloud is floating-ips --output json | jq -r '.[] | select(.target.resource_type!="public_gateway") | .name'
```

The first command prints `cohesity-lab-pgw-1`. The second prints nothing for the lab.

## Step 2: Make the lab VPC reachable from your VPN

Your VPN server must route to the lab range, and the lab VPC must join the transit gateway that the VPN's VPC uses. In the example environment the VPN server already pushed a route for `10.0.0.0/8` with the action `translate`, which covers `10.254.0.0/22`, so no VPN change was needed. The one change was one more connection on the transit gateway, for `cohesity-lab-vpc`.

```bash
TGW=$(ibmcloud tg gateways --output json | jq -r '.[]|select(.name=="<TGW_NAME>").id')
ibmcloud tg connection-create $TGW --name cohesity-lab-vpc --network-type vpc \
  --network-id $(ibmcloud is vpc cohesity-lab-vpc --output json | jq -r .crn)
```

`<TGW_NAME>` is the name of your transit gateway. The connection went from `pending` to `attached` in under 30 seconds. Every other VPC on the gateway can now route to the lab, and the lab security group admits only lab members and the VPN subnet. Once a server exists in the subnet, `ping` its IP from your computer over the VPN.

## Step 3: Create the virtual private endpoint to COS

Create the endpoint in the lab VPC for the COS direct endpoint in eu-de. List the COS targets first, then create the endpoint. The `--subnet` option alone did not give the endpoint an IP address (`ips` stayed empty). Reserve an IP address in the subnet and bind it to the endpoint.

```bash
ibmcloud is endpoint-gateway-targets --output json \
  | jq -r '.[] | select((.crn//"")|test("cloud-object-storage.*eu-de")) | .crn'
ibmcloud is endpoint-gateway-create --vpc cohesity-lab-vpc --name cohesity-lab-cos-vpe \
  --target crn:v1:bluemix:public:cloud-object-storage:global:::endpoint:s3.direct.eu-de.cloud-object-storage.appdomain.cloud \
  --sg cohesity-lab-sg --resource-group-name cohesity-lab-rg
SUB=$(ibmcloud is subnet cohesity-lab --vpc cohesity-lab-vpc --output json | jq -r .id)
ibmcloud is subnet-reserved-ip-create $SUB --name cohesity-lab-cos-vpe-ip --auto-delete false
ibmcloud is endpoint-gateway-reserved-ip-bind cohesity-lab-cos-vpe --rip cohesity-lab-cos-vpe-ip --subnet cohesity-lab --vpc cohesity-lab-vpc
```

The endpoint got the IP address `10.254.1.4`; it is `<ENDPOINT_IP>` in the next command, so use the address your endpoint received. From your computer over the VPN, send a request to the endpoint IP. An HTTP 403 and not a timeout proves that the path VPN, transit gateway, lab VPC and endpoint works.

```bash
curl -s -o /dev/null -w "%{http_code}\n" --resolve s3.direct.eu-de.cloud-object-storage.appdomain.cloud:443:<ENDPOINT_IP> \
  https://s3.direct.eu-de.cloud-object-storage.appdomain.cloud/
```

The command printed `403` in 0.26 seconds.

## Step 4: Create Key Protect and a root key

Create a Key Protect instance and a root key, and let COS use it. The authorization policy gives the COS instance the `Reader` role on the Key Protect instance.

```bash
ibmcloud resource service-instance-create cohesity-lab-kp kms tiered-pricing eu-de -g cohesity-lab-rg
ibmcloud iam authorization-policy-create cloud-object-storage kms Reader \
  --source-service-instance-name cohesity-lab-cos --target-service-instance-name cohesity-lab-kp
KP=$(ibmcloud resource service-instance cohesity-lab-kp --output json | jq -r '.[0].guid')
KEY=$(ibmcloud kp key create cohesity-lab-root -i $KP --output json | jq -r '.id')
KCRN=$(ibmcloud kp key show $KEY -i $KP --output json | jq -r '.crn')
```

Check that `KCRN` holds a CRN: `echo $KCRN`.

## Step 5: Create the encrypted archive buckets

Create two archive buckets in the Standard class, both encrypted with the root key. Bucket A is a plain bucket for the `IBM Cloud` target type in Cohesity. Bucket B has versioning and object lock, and no default retention rule, for the `S3 Compatible – Standard` target type. Object lock can be turned on after the bucket exists, once versioning is on.

```bash
for b in cohesity-lab-archive-a-<SUFFIX> cohesity-lab-archive-b-<SUFFIX>; do
  ibmcloud cos bucket-create --bucket $b --class standard --region eu-de \
    --kms-root-key-crn "$KCRN" --kms-encryption-algorithm AES256
done
ibmcloud cos bucket-versioning-put --bucket cohesity-lab-archive-b-<SUFFIX> --region eu-de \
  --versioning-configuration '{"Status":"Enabled"}'
ibmcloud cos object-lock-configuration-put --bucket cohesity-lab-archive-b-<SUFFIX> --region eu-de \
  --object-lock-configuration '{"ObjectLockEnabled":"Enabled"}'
```

`<SUFFIX>` is the bucket suffix from [Create a VPC and images bucket for the Cohesity lab](create-a-vpc-and-images-bucket-for-the-cohesity-lab.md). Bucket B reports versioning `Enabled`, `ObjectLockEnabled` `Enabled` and `"Rule": null`, which means no default retention.

## Step 6: Add CBR rules in report mode

Create two network zones, one for your computer and the lab VPC and one for the COS service, then a rule for each service instance. Report mode logs what each rule would block and blocks nothing. Switch a rule to `enabled` after you have read the log. The Key Protect rule must also allow the COS service zone. Otherwise COS cannot unwrap the bucket keys.

```bash
VPCCRN=$(ibmcloud is vpc cohesity-lab-vpc --output json | jq -r .crn)
ibmcloud cbr zone-create --name cohesity-lab-zone --vpc "$VPCCRN" --addresses "<WORKSTATION_PUBLIC_IPV4>,<WORKSTATION_PUBLIC_IPV6>"
ibmcloud cbr zone-create --name cohesity-lab-cos-svc --service-ref service_name=cloud-object-storage
ibmcloud cbr rule-create --description "cohesity-lab COS" --service-name cloud-object-storage \
  --service-instance <COS_GUID> --context-attributes networkZoneId=<LAB_ZONE_ID> --enforcement-mode report
ibmcloud cbr rule-create --description "cohesity-lab KP" --service-name kms --service-instance <KP_GUID> \
  --context-attributes networkZoneId=<LAB_ZONE_ID> --context-attributes networkZoneId=<COS_SVC_ZONE_ID> --enforcement-mode report
```

Check from a lab host that `curl -sI https://s3.direct.eu-de.cloud-object-storage.appdomain.cloud` returns HTTP 403 and not a timeout, which proves the endpoint path. After you switch the rules to `enabled`, a bucket request from outside the zone is denied.

## Next steps

Keep the COS instance, the Key Protect instance and its root key until every bucket that they encrypt is deleted. A bucket with object lock in compliance mode cannot be emptied before its retention date.

- [Create a RHEL server with test data for Cohesity backups](create-a-linux-server-with-test-data.md) uses the lab subnet and security group.
- [Prepare an IBM Cloud bare metal server as a KVM host](prepare-a-bare-metal-server-as-a-kvm-host.md) adds a bare metal host in the lab subnet.
- [Self-managed Cohesity tutorials](../self-managed/index.md) register the archive buckets as targets.

## Where these come from

- IBM Cloud VPC: [https://cloud.ibm.com/docs/vpc](https://cloud.ibm.com/docs/vpc)
- IBM Cloud Object Storage: [https://cloud.ibm.com/docs/cloud-object-storage](https://cloud.ibm.com/docs/cloud-object-storage)
