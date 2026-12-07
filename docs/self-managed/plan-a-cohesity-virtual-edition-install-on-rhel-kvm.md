# Plan a Cohesity Virtual Edition install on RHEL KVM

What Cohesity's RHEL KVM guides and `kvm_install.sh` require for a Virtual Edition, single-node or multi-node, and how each fits IBM Cloud VPC bare metal.

![Cohesity Virtual Edition on RHEL KVM. The diagram shows: VPC bare metal server RHEL host with KVM; Virtual Edition VMs kvm_install.sh; Multi-node network: VIPs and multicast.](images/plan-a-cohesity-virtual-edition-install-on-rhel-kvm.drawio.svg)

[Download the editable diagram](images/plan-a-cohesity-virtual-edition-install-on-rhel-kvm.drawio.svg). Bold labels are what this page plans. Callout 1 is vPC bare metal server RHEL host with KVM. Callout 2 is virtual Edition VMs kvm_install.sh. Callout 3 is multi-node network: VIPs and multicast.

## Terms used in this page

- **Virtual Edition (VE):** a Cohesity cluster that runs as virtual machines.
- **ROBO:** a single-node VE for small or remote sites.
- **KVM and libvirt:** the Linux hypervisor and the management layer around it. `virsh` and `virt-install` are its command-line tools.
- **macvtap:** a Linux network device that gives a guest its own interface directly on a host interface, in bridge mode, with no Linux bridge.
- **`kvm_install.sh`:** Cohesity's script that creates and starts a KVM guest from a qcow2 image.
- **VIP:** a virtual IP address that moves between nodes when a node fails.
- **mDNS:** multicast DNS on UDP 5353, used for node discovery.
- **VNI and VLAN interface:** the VPC objects that give a bare metal server extra interfaces, each with its own VPC MAC address and IP address.
- **Allow IP spoofing:** the VPC setting that lets an interface send from IP addresses it was not assigned. It is set when the interface is created.
- **Gratuitous ARP:** an announcement that an IP address has moved to a new interface.

The two guides, the Setup Guide for Virtual Edition on RHEL (single-node, 152 pages) and the Setup Guide for Clustered Virtual Edition on RHEL (154 pages), are almost the same text. The install steps are identical apart from the image name and the cluster-create command. The guides still show 6.4-era file names and screenshots. This page cites a guide as "RHEL p.7" or "Clustered p.39", where the number is the PDF page. The column "Source" says "Guide" when the guide states a fact, "Script" when `kvm_install.sh` does it, and "Inference" when it is a conclusion drawn here that Cohesity has not stated. Nothing on this page was run on a VPC host.

## Host requirements

| Item | What is required | Source |
|---|---|---|
| Host OS | RHEL Server 7.6 or later, kernel 3.10.0-957 or later. No other distribution is named, and AlmaLinux is not mentioned. | Guide: RHEL p.4, Clustered p.4 |
| Host tools | `qemu-img`, `virt-install`, `virsh`, `bc`, `rsync`, `sed`, `grep`. The script stops if any is missing. On RHEL 9 these are the `qemu-img`, `virt-install`, `libvirt-client`, `bc` and `rsync` packages, plus `qemu-kvm` and `libvirt` to run the VM. | Script; the package names are an inference |
| libvirt | `libvirtd` must be running. The installing user and root must be in the `qemu`, `kvm` and `libvirt` groups. | Guide: RHEL p.23 |
| File access | The image and script must sit where the `qemu` user can read them. | Guide: RHEL p.6, p.19 |
| Run as | root | Guide: RHEL p.6; Script |
| CPU | The guide asks for a vCPU with AVX. The script does not check it. The script passes the host CPU through (`--cpu host`). | Guide: RHEL p.20; Script |
| CPU error after a fresh install | "CPU mode 'custom' ... not supported": reboot the host. | Guide: RHEL p.23 |
| SELinux, BIOS, VT-x | Not mentioned. KVM needs hardware virtualisation on, which VPC bare metal has. | Inference |
| Host network | One host interface, passed with `-i`, that has an IPv4 address. The VM gets a macvtap interface on it in bridge mode (libvirt `type='direct'`). No Linux bridge, Open vSwitch or VLAN sub-interface is described. | Guide: RHEL p.8, p.20; Script |
| Multicast | The interface needs `trustGuestRxFilters='yes'`, which the guide marks mandatory. The script sets it. Only the Virtual Machine Manager path needs a manual `virsh edit`. | Guide: RHEL p.22; Script |
| Host storage | qcow2 files in directories on mounted file systems. No LVM, thin pool or raw block device is described. | Guide: RHEL pp.10 to 14 |
| Metadata disk | At least 500 GB, smaller than the data disk. The guide asks for SSD. | Guide: RHEL p.12 |
| Data disk | At least 1,000 GB. Several data disks are allowed from 6.4. | Guide: RHEL p.15 |
| Thin disks | `-t true` makes thin qcow2 files. Cohesity warns the software grows them to full size over time and never shrinks them. | Guide: RHEL p.15 |
| Disk bus | VirtIO or SCSI, with cache mode Hypervisor, on the manual path. The script uses SCSI with `cache=writethrough`. | Guide: RHEL p.22; Script |

Table 1. Host requirements.

| Size | vCPU | RAM | Boot disk (7.3.1 and later) |
|---|---|---|---|
| small | 4 | 32 GB | 250 GB |
| medium (script default) | 12 | 32 GB | 250 GB |
| large | 24 | 64 GB | 250 GB |

Table 2. VE sizes (RHEL p.19). The guide calls these minimums, and it raises only informational alerts if they are not met. Sizes are in binary units: 500 GB means about 500 GiB.

## Single-node install

The guide gives these steps:

1. Download the KVM installer and the ROBO qcow2 (`cohesity-kvm-robo-...qcow2`). Copy both to a path the `qemu` user can read.
2. As root, run `kvm_install.sh`. The script creates and starts the VM.
3. Open the console with `virsh -c qemu:///system console <node_name>` and log in as the `cohesity` user.
4. Find the IP address. With DHCP, `bond0` gets an address. Check it with `ip -br address show bond0`.
5. For a static IP, add `MTU=1500`, `IPADDR`, `GATEWAY` and `PREFIX` to `/etc/sysconfig/network-scripts/ifcfg-bond0`, then restart networking.
6. Create the cluster.
7. Log in to the web UI as `admin` with the default password, and change it.
8. In Settings, Summary, Configure, set the two required fields: the cluster subnet gateway and the domain names.

Table 3 lists the script flags.

| Flag | Meaning |
|---|---|
| `-n` | VM (node) name |
| `-i` | Host interface for the VM's macvtap NIC |
| `-b` | Path of the boot qcow2 to create (clone mode) or use (import mode) |
| `-c` | Template qcow2 to clone. Leave it out to import `-b` directly. |
| `-m`, `-x` | Metadata disk path and size in GB (minimum 500) |
| `-d`, `-y` | Data disk path and size in GB (minimum 1,000) |
| `-t` | `true` for thin, `false` for thick |
| `-l` | `small`, `medium` or `large`. The script also has `oci`. |

Table 3. `kvm_install.sh` flags (RHEL pp.7 to 15).

Two script facts matter on VPC. The script starts the VM immediately, with a random MAC address, and has no option to set the MAC. Its VNC console listens on the IPv4 address of the `-i` interface. If that interface has no IP, there is no VNC, only `virsh console`.

### Create the cluster

The guide has no UI steps for creating the cluster. The heading "Log In and Start Cluster Creation" is followed directly by the login step. The one documented way is the CLI, in the section for networks with promiscuous mode disabled (RHEL p.36 and 37): `cluster virtual-robo-create` with `name`, `apps-subnet`, `apps-subnet-mask`, `domain-names`, `node-ips`, `subnet-gateway`, `subnet-mask`, `hostname` (the FQDN), `ntp-servers`, `dns-server-ips`, `node-ids` and optionally `vips`. The default logins are `cohesity` on the node shell and `admin` in `iris_cli` and the UI. Change both.

### Addresses a single node needs

| Item | Needed? | Source |
|---|---|---|
| Node IP | Yes | RHEL p.37 |
| Subnet mask and gateway | Yes | RHEL p.25, p.37 |
| DNS server IPs | Yes | RHEL p.37 |
| NTP servers | Yes | RHEL p.37 |
| Domain names and cluster FQDN | Yes | RHEL p.25, p.37 |
| Apps subnet | Yes in the command. An unused private range, /12 to /24, that does not clash with any routed network. It becomes an internal overlay for apps. | RHEL p.31, p.37 |
| VIP | No. "vips are optional". | RHEL p.37 |

Table 4. Addresses for a single node.

A single node can run with no VIP, and clients then use the node IP. With one node there is nowhere for a VIP to fail over to, so it adds nothing (inference).

## Multi-node networking

| Question | Answer | Source |
|---|---|---|
| Node count | 3 to 24 nodes. | Clustered p.18, p.23 |
| Image | `cohesity-kvm-...qcow2`, not the `robo` image. Same script and flags. | Clustered p.6 |
| NICs per node | One. The script gives each VM one virtio NIC, which the guest shows as `eth0` under `bond0`. A "Secondary Network" can be added later with the CLI. | Script; Clustered p.4, p.16 |
| Bonding | Only inside the guest: `bond0` over one `eth0`. | Clustered p.16 |
| MTU | 1500 in the static-IP example. Nothing about jumbo frames. | Clustered p.17 |
| Same subnet | Not stated in words. The create command takes one `subnet-gateway` and one `subnet-mask` for all `node-ips` and `vips`. All nodes and VIPs must therefore be in one subnet. | Clustered p.39; the conclusion is an inference |
| VIPs | Optional in the create command. Incoming traffic uses VIPs. Outgoing and node-to-node traffic uses node IPs. VIPs "can failover to other nodes". | Clustered p.39, p.48 |
| VIP failover mechanism | Not described. No mention of gratuitous ARP, VRRP or keepalived. | Guide |
| Node discovery | mDNS on UDP 5353 is "used for node discovery during cluster creation" and node addition. | Clustered p.55, p.57, p.128 |
| Add nodes by IP | A manual path exists for networks with promiscuous mode disabled. Set each node's IP first (`configure_network.sh` or `iris_cli`), then run `iris_cli cluster create` with `node-ips` and `node-ids`. The same section covers adding a node to an existing cluster. The guide does not say how to read a node's ID. | Clustered p.38 and 39 |
| Internal traffic | Flannel VXLAN UDP 8472 and 8473, Flannel backend UDP 8285, OVN TCP 6641 and more. Allow all traffic between nodes. | Clustered p.129 to 134 |
| Fault tolerance | One node failure needs 3 or more nodes. Two failures need 5 or more. Not supported on a single-node VE. | Clustered p.30, RHEL p.28 |

Table 5. Multi-node networking.

## Fit with IBM Cloud VPC bare metal

VPC drops frames from MAC addresses and IPs it did not assign. A bare metal server can have VLAN interfaces, each with its own VPC MAC and IP. A VLAN interface can be allowed to float between servers. Allow IP spoofing must be set when the interface is created.

| Topic | Guide or script says | VPC fit (inference) | Severity |
|---|---|---|---|
| Guest MAC | The script picks a random MAC and starts the VM at once. | VPC drops the guest's frames. The guest's MAC must equal the VLAN interface's VPC MAC. Set it at creation, by adding `mac=` to the script's network parameter in a local copy, in case first boot records the random MAC. | High, single node |
| macvtap on a VLAN sub-interface | The guide expects macvtap on a host interface. | Pass the host's VLAN sub-interface as `-i`. No Linux bridge is needed. The host cannot reach its own guest, so test from another machine. | Medium |
| VNC console | Listens on the `-i` interface's IP. | A VLAN sub-interface with no host IP gives no VNC. Use `virsh console`. | Low |
| Guest IP | DHCP on `bond0`, or static. | VPC DHCP hands the VLAN interface's IP to the matching MAC. Use static as a fallback. | Low |
| Single-node VIP | Optional. | Leave it out. | None |
| Multicast (mDNS) | Mandatory for discovery and used node to node. | VPC does not carry multicast. Single node: no impact expected. Multi-node: discovery can be bypassed with the CLI create path, but steady-state mDNS is lost, and the effect is unknown. | High, multi-node |
| VIP failover | VIPs fail over between nodes. The mechanism is not described. | A VIP is an extra IP that moves to another node's MAC. VPC delivers traffic to an IP only on the interface it assigned it to, so a VIP claimed by gratuitous ARP does not receive traffic. Allow IP spoofing lets a guest send from the VIP but does not make VPC deliver to it. A floating VLAN interface moves a whole MAC and IP between servers, not an IP between guests. Fallbacks: no VIPs, or an external script that moves a VPC secondary IP by API. | High, multi-node |
| Same subnet | Implied. | All VLAN interfaces can sit in one VPC subnet across bare metal servers in one zone. | Low |
| Overlay ports | Flannel and OVN between nodes. | Security groups must allow them. A group whose members allow all traffic covers it. | Low |
| Apps subnet | An unused private range. | It must not overlap any VPC address prefix or connected network. | Low |

Table 6. How each requirement fits VPC bare metal.

## What is not answered

- How Cohesity moves a VIP between nodes: gratuitous ARP, a separate MAC per VIP, or something else. The answer decides whether a multi-node VE can work on VPC.
- Whether a cluster runs correctly once formed if mDNS multicast never arrives.
- Where the `node-ids` value comes from on a fresh node.
- Whether the ROBO image records its first-boot MAC (for example in `ifcfg-eth0`). If it does, the MAC must be right before the first boot.
- Whether 7.4.1 still offers a UI wizard for cluster creation on first login to a ROBO.
- Whether AlmaLinux is accepted as a host. The guide names only RHEL.
- SELinux behaviour. The guide gives no guidance.

## Next steps

- [Stage Cohesity DataProtect images in Cloud Object Storage](stage-cohesity-images-in-cos.md) downloads the qcow2 and the script.
- The [foundation set](../foundation/index.md) builds a bare metal KVM host.
- [Open the ports and plan the network for a Cohesity cluster](open-the-ports-and-plan-the-network-for-a-cohesity-cluster.md) lists the ports.

## Where these come from

- Cohesity setup guides for each hypervisor (Setup Guide Virtual Edition RHEL, Setup Guide Clustered VE RHEL): [https://docs.cohesity.com/docs/setup/Welcome/InitialClusterSetup.htm](https://docs.cohesity.com/docs/setup/Welcome/InitialClusterSetup.htm)
- Cohesity Virtual Edition: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Concepts/VirtualEdition.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Concepts/VirtualEdition.htm)
- Manage firewall ports: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Setup/OpenPorts.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Setup/OpenPorts.htm)
