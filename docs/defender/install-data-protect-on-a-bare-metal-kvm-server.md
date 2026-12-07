# Install Data Protect on a bare metal KVM server

Build a one-node IBM Storage Defender Data Protect cluster as a KVM guest on an IBM Cloud VPC bare metal server, and create the cluster with the setup API.

Time: about 90 minutes, most of it waiting for the server and the disks. By the end of this tutorial you will have:

- a VPC bare metal server running Red Hat Enterprise Linux 9.6 with KVM and the two data disks formatted;
- a VLAN interface that gives the guest its own VPC address and MAC address;
- a Data Protect 7.4.1 guest that answers on HTTPS;
- a one-node cluster of type `kVirtualRobo` with its admin password set.

The cluster is not licensed and has no backup targets yet. [Configure IBM Storage Defender Data Protect](configure-ibm-storage-defender-data-protect.md) sets its security options.

![The bare metal server (1) in a zone and subnet of the VPC carries the VLAN 100 interface (2), which gives the Data Protect guest (3) its own address. The guest image comes from an Object Storage bucket.](images/install-defender-kvm.drawio.svg)

[Download the editable diagram](images/install-defender-kvm.drawio.svg). Grey labels were created earlier. Bold labels are created in this tutorial.

1. The bare metal server (steps 1 and 3).
2. The VLAN interface on the server, with its own virtual network interface and address (step 2).
3. The Data Protect guest, which becomes a one-node cluster (steps 5 to 8). Step 4 pulls its image from the bucket.

## Before you begin

- You finished [Download IBM Storage Defender Data Protect for KVM](download-ibm-storage-defender-data-protect.md). The image and `kvm_install.sh` are in the bucket `<IMAGES_BUCKET>`, and you have a read key for it. Step 4 uses an HMAC key (an access key ID and a secret) as `<AK>` and `<SK>`.
- A VPC, a resource group, an SSH key and a security group exist. This tutorial writes them as `<VPC_NAME>`, `<RESOURCE_GROUP>`, `<SSH_KEY>` and `<SG_NAME>`.
- You can reach the subnet's addresses from your workstation, for example over a VPN.
- You are signed in to the IBM Cloud CLI with the VPC plug-in.
- The bare metal profile `mx3d-metal-16x128` costs about $4.26 an hour. Delete the server when you finish.

## Terms used in this tutorial

- **Bare metal server:** a physical server that you rent in a VPC. VPC virtual servers cannot host a Data Protect cluster, so this tutorial uses bare metal.
- **KVM and libvirt:** the Linux hypervisor and the service that manages its virtual machines.
- **Virtual Robo Edition:** the single-node Data Protect image. The cluster type it creates is `kVirtualRobo`.
- **Address prefix:** the range of addresses that a zone of a VPC owns. A subnet must fit inside one.
- **Primary network attachment:** the server's first connection to the VPC. It is created with the server.
- **VLAN interface:** a second attachment with a VLAN ID. Here it carries the guest's traffic with its own virtual network interface and VPC address.
- **VLAN 100:** the VLAN ID that this tutorial uses for the guest. The server's primary attachment must allow it.
- **macvtap:** a libvirt network type that attaches a guest straight to a host interface. The guest then uses its own MAC address.
- **NVMe disk:** a local solid state disk of the bare metal server. The cluster keeps its metadata and data on two of them.
- **Access token:** a short-lived credential that the cluster returns for a user name and password. Calls to the cluster API carry it in the `Authorization` header.
- **Free node:** a Data Protect node that has started but does not belong to a cluster yet.

## Step 1: Order the bare metal server

Order the server in a zone that has capacity. An order in two zones failed at once with status `cannot_start_capacity`, and a third zone accepted it. If a zone fails the same way, delete the failed server and try another zone. A zone that has no subnet needs an address prefix and a subnet first.

```bash
ibmcloud is vpc-address-prefix-create <PREFIX_NAME> <VPC_NAME> <ZONE> <PREFIX_CIDR>
ibmcloud is subnet-create <SUBNET_NAME> <VPC_NAME> --zone <ZONE> --ipv4-cidr-block <SUBNET_CIDR> --resource-group-name <RESOURCE_GROUP>
ibmcloud is bare-metal-server-create --name <BM_NAME> --zone <ZONE> \
  --profile mx3d-metal-16x128 --image <RHEL_IMAGE> --keys <SSH_KEY> \
  --pnac-name pci1 --pnac-vni-subnet <SUBNET_NAME> --pnac-vni-sgs <SG_NAME> \
  --pnac-allowed-vlans 100 --vpc <VPC_NAME> --resource-group-name <RESOURCE_GROUP>
```

`<RHEL_IMAGE>` is a Red Hat Enterprise Linux 9.6 minimal image. IBM retires image versions, so list them with `ibmcloud is images` and use the current one. `<PREFIX_CIDR>` must contain `<SUBNET_CIDR>`. `--pnac-allowed-vlans 100` lets the primary attachment carry VLAN 100.

The server took 18 to 19 minutes to reach `running`. Run `ibmcloud is bare-metal-server <BM_NAME>` and check that `Status` is `running`, then sign in with `ssh vpcuser@<BM_IP>`. The host reported RHEL 9.6 and 32 threads, and `vmx` appeared in its CPU flags.

## Step 2: Create the guest's VLAN interface

The guest needs its own address in the VPC. A VLAN interface on the server creates a virtual network interface and reserves an address and a MAC address for it. `--allow-to-float false` ties the interface to this server.

```bash
ibmcloud is bare-metal-server-network-attachment-create <BM_NAME> --interface-type vlan --vlan 100 \
  --vni-subnet <SUBNET_NAME> --vpc <VPC_NAME> --vni-sgs <SG_NAME> \
  --vni-name <GUEST_VNI_NAME> --vni-ais false --vni-ein true --allow-to-float false --name robo-vlan100
```

The output lists the interface's MAC address and its primary IP address. Note both: they are `<GUEST_MAC>` and `<GUEST_IP>` in the later steps. The API printed the MAC in upper case, so write it in lower case in the next steps. `--vni-ais false` and `--vni-ein true` are the values this tutorial used.

## Step 3: Prepare the host

Install the virtualisation packages, format the two data disks, mount them and add a VLAN device for the guest. The boot disk is not always the same NVMe device: it was `nvme3n1` on one server and `nvme0n1` on another. Check it first and format only the other two.

```bash
findmnt -n -o SOURCE /
sudo dnf install -y qemu-kvm libvirt virt-install bc rsync && sudo systemctl enable --now libvirtd
sudo mkfs.xfs -f /dev/<DATA_DISK_1> && sudo mkfs.xfs -f /dev/<DATA_DISK_2>
sudo mkdir -p /cohesity/meta /cohesity/data /cohesity/images
sudo mount /dev/<DATA_DISK_1> /cohesity/meta && sudo mount /dev/<DATA_DISK_2> /cohesity/data
sudo nmcli con add type vlan con-name vlan100 ifname eth0.100 dev eth0 id 100 ipv4.method disabled ipv6.method disabled
sudo nmcli con up vlan100
```

`findmnt` prints the device that holds `/`, for example `/dev/nvme3n1p4`. Format the two other NVMe disks, which are `<DATA_DISK_1>` and `<DATA_DISK_2>`. Add both mounts to `/etc/fstab` with the `nofail` option so that a missing disk does not stop the boot. The VLAN device takes the interface name `eth0` of the host. Do not read the name from the default route: that gave two names.

`eth0.100` was `UP`, `/cohesity/meta` and `/cohesity/data` were 7.0 TB each, `libvirtd` was active and the CPU flags counted 32 `vmx` entries.

## Step 4: Pull the image and check its hash

Download the image and the script from the bucket to `/cohesity/images`, using the bucket's direct endpoint, then check the hash. The script needs the execute bit, which the download does not keep.

```bash
B=https://s3.direct.<REGION>.cloud-object-storage.appdomain.cloud/<IMAGES_BUCKET>
for f in cohesity-7.4.1/kvm_install.sh defender-2.2.1/cohesity-kvm-robo-7.4.1_release-20260723_91509e0b.qcow2; do
  sudo curl -sf --aws-sigv4 "aws:amz:<REGION>:s3" --user "$AK:$SK" -o /cohesity/images/$(basename $f) "$B/$f"; done
sudo chmod +x /cohesity/images/kvm_install.sh
sha256sum /cohesity/images/cohesity-kvm-robo-7.4.1_release-20260723_91509e0b.qcow2
```

`$AK` and `$SK` hold the HMAC key. Keep them in a file that only root can read and delete the file after the pull. The pull moved 45,257,654,272 bytes in 6.6 minutes (about 114 MB a second) once and in 8 minutes 16 seconds another time. The hash was `57b8dec187b827b290713d307e62f75200eaad03d4e5e28d2d65f5fb3d3b4e38`, as in the previous tutorial. A run without `chmod +x` stopped at once with `Permission denied` (exit code 126).

## Step 5: Create the guest

`kvm_install.sh` makes the guest. Copy it and change the copy so that the guest's network adapter gets the MAC address of the VLAN interface from step 2. The VPC only passes traffic that carries that MAC address.

```bash
cd /cohesity/images && cp kvm_install.sh kvm_install_vpcmac.sh
sed -i 's|paramNet="type=direct,source="$argIface",source_mode=bridge,model=virtio,trustGuestRxFilters=yes"|paramNet="type=direct,source="$argIface",source_mode=bridge,model=virtio,trustGuestRxFilters=yes,mac=<GUEST_MAC>"|' kvm_install_vpcmac.sh
printf 'false\n' | ./kvm_install_vpcmac.sh -n <GUEST_NAME> -i eth0.100 \
  -c /cohesity/images/cohesity-kvm-robo-7.4.1_release-20260723_91509e0b.qcow2 -b /cohesity/images/<GUEST_NAME>-boot.qcow2 \
  -m /cohesity/meta/<GUEST_NAME>-meta.qcow2 -x 500 -d /cohesity/data/<GUEST_NAME>-data.qcow2 -y 1000 -t false -l small
```

`-n` names the guest, `-i` names the host interface to attach it to, `-c` is the cluster image, and `-b`, `-m` and `-d` are the files for the boot, metadata and data disks. `-x` and `-y` set the sizes of the metadata and data disks, and `-t false` and `-l small` are the values this tutorial used. The `printf` answers the script's one question with `false`.

The boot disk was cloned at 600 MB a second and the thick disks took about 15 minutes. After that the guest was running with a `macvtap0` interface of type `direct` on `eth0.100`, model `virtio`, with the MAC address from step 2. Ping `<GUEST_IP>` from your workstation: it answered about 2 minutes after the guest started, and HTTPS answered 2 minutes after that.

## Step 6: Get a token and the free node ID

The guest starts as a free node with the default user `admin` and password `admin`. Ask for a token, then read the node's ID. The node answers HTTP before its services are ready: the node list returned `KGandalfNotInit[10]` for about 3 minutes. Repeat the `NID` command until it returns an ID.

```bash
T=$(curl -sk -X POST https://<GUEST_IP>/irisservices/api/v1/public/accessTokens -H 'Content-Type: application/json' \
  -d '{"domain":"LOCAL","username":"admin","password":"admin"}' | jq -r .accessToken)
NID=$(curl -sk -H "Authorization: Bearer $T" https://<GUEST_IP>/irisservices/api/v1/public/freeNodes | jq -r '.[0].id')
```

`NID` holds a numeric node ID.

## Step 7: Create the cluster

Create the cluster with the call that the setup wizard in the web console makes. The node allows no SSH password login after its first start, and this call needs none.

```bash
curl -sk -X POST -H "Authorization: Bearer $T" -H 'Content-Type: application/json' \
  https://<GUEST_IP>/irisservices/api/v1/nexus/cluster/virtual_robo_create -d '{
 "clusterName":"<CLUSTER_NAME>","hostname":"<CLUSTER_HOST_NAME>","ntpServers":["<NTP_IP>"],"dnsServers":["<DNS_IP_1>","<DNS_IP_2>"],
 "domainNames":["<DOMAIN>"],"clusterDomain":"<DOMAIN>","clusterGateway":"<SUBNET_GATEWAY>","clusterSubnetCidrLen":"24",
 "enableSoftwareEncryption":true,"enableFipsMode":true,"enableHardwareEncryption":false,"metadataFaultTolerance":0,"rotationalPolicy":90,
 "ipPreference":1,"ntpAuthenticationEnabled":false,"vips":[],"nodeIp":"<GUEST_IP>",
 "appsSubnet":"172.31.253.0","appsSubnetMask":"255.255.255.0","nodes":[{"id":'"$NID"',"ip":"<GUEST_IP>","ipmiIp":""}]}'
```

Fill in the placeholders. `clusterName` is the cluster's name. `hostname` is the cluster's host name: set it now, because a cluster built without it cannot back up OpenShift virtual machines, and the name cannot be changed later. `ntpServers` and `dnsServers` are your time and name servers, `domainNames` and `clusterDomain` the DNS domain, and `clusterGateway` the subnet's gateway address. `enableSoftwareEncryption` and `enableFipsMode` turn on software encryption and FIPS mode. `metadataFaultTolerance` is `0` because the cluster has one node, and `vips` is empty because one node needs no virtual IP addresses. `appsSubnet` and `appsSubnetMask` give the range for the cluster's internal applications, and `nodes` lists the free node from step 6.

The call returned HTTP 202 and a JSON body with `clusterId`, `incarnationId` and `clusterName`. The cluster was ready 6 to 6.5 minutes later: `basicClusterInfo` returned the cluster's name and `"clusterType":"kVirtualRobo"`. To check, run the following until it returns that.

```bash
curl -sk https://<GUEST_IP>/irisservices/api/v1/public/basicClusterInfo
```

## Step 8: Set the admin password

The first sign-in with the default password requires a new one. Sign in with the web console's login call to get a session ID, then change the password with a PUT on the user. The password comes from the variable `COHESITY_ADMIN_PASSWORD`, so that it does not appear in your shell history.

```bash
curl -sk -c cj -X POST https://<GUEST_IP>/login -H 'Content-Type: application/json' -d '{"domain":"LOCAL","username":"admin","password":"admin"}' | jq -c '.user|{sid,forcePasswordChange}'
jq -n --arg p "$COHESITY_ADMIN_PASSWORD" --arg sid "<SID>" '{domain:"LOCAL",username:"admin",sid:$sid,roles:["COHESITY_ADMIN"],currentPassword:"admin",password:$p}' \
  | curl -sk -b cj -X PUT https://<GUEST_IP>/irisservices/api/v1/public/users -H 'Content-Type: application/json' -d @-
```

`<SID>` is the `sid` value from the first command. The PUT returned HTTP 200 and a token requested with the new password worked. The cluster reported its version as `7.4.1_release-20260723_91509e0b`, one node, type `kVirtualRobo` and `encryptionEnabled` true. One alert stayed open: `LowReplicationFactor`. It is expected on a one-node cluster. The `cohesity` password of the node itself stays unchanged, because no login to the node is made.

## Next steps

Delete the bare metal server when you no longer need it. A bare metal server bills by the hour.

- [Configure IBM Storage Defender Data Protect](configure-ibm-storage-defender-data-protect.md) reads the cluster's security settings and adds a Security Officer.

## Where these come from

- IBM Storage Defender Data Protect support information: [https://www.ibm.com/support/pages/ibm-storage-defender-data-protect-support-information](https://www.ibm.com/support/pages/ibm-storage-defender-data-protect-support-information)
- IBM Storage Defender Data Protect guide: [https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf](https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf)
