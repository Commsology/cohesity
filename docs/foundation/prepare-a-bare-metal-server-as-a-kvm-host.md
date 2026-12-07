# Prepare an IBM Cloud bare metal server as a KVM host

Order a VPC bare metal server with local NVMe drives, give a guest its own VLAN interface, and prepare the server to run a Cohesity virtual edition on KVM.

By the end of this tutorial you will have:

- a bare metal server, `cohesity-lab-bm1`, running RHEL 9.6 in the lab VPC;
- a VLAN interface, `robo-vlan100`, with its own VPC IP address and MAC address for the guest;
- the KVM packages installed, and two NVMe drives mounted for the cluster's metadata and data;
- a VLAN 100 sub-interface on the server's network interface, which the guest attaches to.

The host runs Cohesity virtual edition. The self-managed, Defender and cyber vault tutorials use it.

![In the lab VPC, the bare metal server cohesity-lab-bm1 is created in a subnet in its zone. Its PCI interface carries the host IP. The VLAN interface robo-vlan100 carries the guest IP and MAC. On the host, the sub-interface eth0.100 carries the guest's macvtap, and two NVMe drives are mounted at /cohesity/meta and /cohesity/data.](images/prepare-a-bare-metal-server-as-a-kvm-host.drawio.svg)

[Download the editable diagram](images/prepare-a-bare-metal-server-as-a-kvm-host.drawio.svg). Bold labels are created in this tutorial. Grey labels were built before.

1. Step 1 orders the server.
2. Step 2 logs in and reads the hardware.
3. Step 3 creates the guest's VLAN interface.
4. Steps 4 to 6 install KVM, mount the drives and create the sub-interface.

## Before you begin

- The VPC, the lab subnet and the security group `cohesity-lab-sg` exist, and you reach the VPC over a VPN. [Create the lab subnet and a private COS path on IBM Cloud](create-the-lab-subnet-and-a-private-cos-path-on-ibm-cloud.md) creates them.
- The SSH key `cohesity-lab` is registered. [Create a RHEL server with test data for Cohesity backups](create-a-linux-server-with-test-data.md), step 1, creates it.
- You are signed in to `ibmcloud` in region eu-de, with the resource group `cohesity-lab-rg` as the target.
- The Cohesity images are in a COS bucket. [Create a VPC and images bucket for the Cohesity lab](create-a-vpc-and-images-bucket-for-the-cohesity-lab.md) creates the bucket.

The steps use these placeholders:

- `<HOST_IP>` is the private IP address of the bare metal server's PCI interface.
- `<SUBNET_IN_THE_SERVERS_ZONE>` is the subnet in the zone where the server landed.
- `GUEST_MAC` and `GUEST_IP` are the MAC and IP address of the VLAN interface. Step 3 prints them.

## Terms used in this tutorial

- **Bare metal server:** a dedicated physical server in a VPC. It cannot attach block volumes, so it uses its local NVMe drives.
- **KVM:** the Linux virtualization layer that `libvirtd` manages. The Cohesity virtual edition runs as a KVM guest.
- **PCI interface:** the bare metal server's main network attachment. It carries the host's IP address.
- **VLAN interface:** a second network attachment that rides on the PCI interface with a VLAN ID. In a VPC it gets its own virtual network interface, VPC IP address and MAC address.
- **`allowed-vlans`:** the list of VLAN IDs that the PCI interface lets through. Here it lists 100.
- **Virtual network interface (VNI):** the VPC resource that holds an IP address, a MAC address and a security group.
- **macvtap:** a Linux network device that gives a KVM guest its own MAC address on a physical or VLAN interface.
- **ROBO:** remote office and branch office, the single-node Cohesity virtual edition size.
- **NVMe:** the fast local drive type that the server's data drives use.

## Why this server profile

The smallest profile with data NVMe drives is `mx3d-metal-16x128`: 8 cores, 128 GB of RAM and four 7.68 TB NVMe drives, plus a boot drive. At the IBM pay-as-you-go list rate for eu-de it costs $4.26 per hour, about $205 for two days. Check the current price in the IBM Cloud catalog. The profile `mx3-metal-16x128` costs $2.50 per hour, but it has only a 480 GB boot disk, and a VPC bare metal server cannot attach block volumes. A small ROBO needs 4 vCPU, 32 GB of RAM and at least 1.5 TB of disk, according to Cohesity's guide.

The server bills every hour it exists, even when idle. Delete it as soon as you have finished with it.

## Step 1: Order the bare metal server

Order the server with a PCI interface on the lab subnet. `--pnac-allowed-vlans 100` lets a VLAN interface with ID 100 ride on the PCI interface.

```bash
ibmcloud is bare-metal-server-create --name cohesity-lab-bm1 --zone eu-de-1 \
  --profile mx3d-metal-16x128 --image ibm-redhat-9-6-minimal-amd64-13 --keys cohesity-lab \
  --pnac-name pci1 --pnac-vni-subnet cohesity-lab --pnac-vni-sgs cohesity-lab-sg \
  --pnac-allowed-vlans 100 --vpc cohesity-lab-vpc --resource-group-name cohesity-lab-rg
```

Provisioning takes 20 to 40 minutes. In testing, eu-de-1 and eu-de-2 returned `cannot_start_capacity` within about a minute for this profile. eu-de-3 worked and reached `running` 14 minutes after the order. If a zone returns `cannot_start_capacity`, order in the next zone before you change the profile. The server needs a subnet in the zone where it lands: create an address prefix and a subnet in that zone, as in step 1 of the lab subnet page. The example used the subnet `cohesity-lab-z3` with `10.254.8.0/24`. Every later lab resource then uses that zone.

## Step 2: Log in and read the hardware

When the server `status` is `running`, log in over the VPN. The login user is `vpcuser`, with passwordless sudo, and not `root`.

```bash
ssh -i ~/.ssh/cohesity-lab -o IdentitiesOnly=yes vpcuser@<HOST_IP>
```

The host runs RHEL 9.6 with 16 threads and 125 GB of RAM. It has one network interface, `eth0`, a 447 GB boot NVMe drive (`nvme0n1`) and four 7 TB data NVMe drives (`nvme1n1` to `nvme4n1`).

## Step 3: Create the guest's VLAN interface

Create a VLAN interface with ID 100 on the PCI interface. It gets its own VPC IP address and MAC address, and the guest must use both. Create it without floating and without IP spoofing, because both can be set only at creation, and a single node needs neither.

```bash
ibmcloud is bare-metal-server-network-attachment-create cohesity-lab-bm1 --interface-type vlan --vlan 100 \
  --vni-subnet <SUBNET_IN_THE_SERVERS_ZONE> --vpc cohesity-lab-vpc --vni-sgs cohesity-lab-sg \
  --vni-name cohesity-robo-vni --vni-ais false --vni-ein true --allow-to-float false --name robo-vlan100
ibmcloud is bare-metal-server-network-attachments cohesity-lab-bm1 --output json \
  | jq -r '.[] | select(.interface_type=="vlan") | .virtual_network_interface.id' \
  | xargs -I{} ibmcloud is virtual-network-interface {} --output json | jq '{mac:.mac_address, ip:.primary_ip.address}'
```

The second command prints a MAC address and an IP address. Write them down as `GUEST_MAC` and `GUEST_IP`. The example values were `02:00:02:D2:6B:7B` and `10.254.8.5`.

## Step 4: Install the KVM packages

On the host, install KVM, the libvirt tools, `bc` and `rsync`, and start `libvirtd`. Cohesity's guide lists these packages.

```bash
sudo dnf install -y qemu-kvm libvirt virt-install bc rsync
sudo systemctl enable --now libvirtd
grep -c -E 'vmx|svm' /proc/cpuinfo
```

The last command prints a number greater than 0, which means the CPU supports hardware virtualization. On the example host it printed 32.

## Step 5: Mount two NVMe drives for the cluster

Cohesity's guide asks for at least 500 GB of SSD for metadata and at least 1,000 GB for data. List the NVMe drives, then format two of the four data drives and mount them.

```bash
lsblk -d -o NAME,SIZE,MODEL | grep nvme
sudo mkfs.xfs /dev/nvme1n1 && sudo mkfs.xfs /dev/nvme2n1
sudo mkdir -p /cohesity/meta /cohesity/data /cohesity/images
sudo mount /dev/nvme1n1 /cohesity/meta && sudo mount /dev/nvme2n1 /cohesity/data
```

The first command lists the four 7.68 TB drives and the boot drive. Do not format the boot drive. Add both mounts to `/etc/fstab` so that they return after a restart. `df -h /cohesity/meta /cohesity/data` shows 7.0T for each.

## Step 6: Create the VLAN 100 sub-interface

Create a VLAN 100 sub-interface on the PCI interface with no IP address of its own. The guest's macvtap attaches to it. The command finds the PCI interface name from the default route.

```bash
PCI=$(ip -o -4 route show default | awk '{print $5}')
sudo nmcli con add type vlan con-name vlan100 ifname $PCI.100 dev $PCI id 100 ipv4.method disabled ipv6.method disabled
sudo nmcli con up vlan100
ip link show $PCI.100
```

On the example host the PCI interface is `eth0`, so the sub-interface is `eth0.100`. The last command shows `UP`. The installer script `kvm_install.sh` aborts if the interface is not up.

## Next steps

Delete the server when you finish: `ibmcloud is bare-metal-server-delete cohesity-lab-bm1`. It bills every hour that it exists.

- [Self-managed Cohesity tutorials](../self-managed/index.md) install the Cohesity virtual edition on this host.
- [Defender tutorials](../defender/index.md) and the [cyber vault tutorials](../cyber-vault/index.md) use the same host.

## Where these come from

- IBM Cloud VPC bare metal servers: [https://cloud.ibm.com/docs/vpc](https://cloud.ibm.com/docs/vpc)
- Cohesity virtual edition on KVM: see the self-managed set, [Self-managed Cohesity tutorials](../self-managed/index.md).
