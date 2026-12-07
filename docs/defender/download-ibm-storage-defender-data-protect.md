# Download IBM Storage Defender Data Protect for KVM

Find the Defender Data Protect 7.4.1 KVM image, stage it in Object Storage, check its SHA-256 hash and learn what the licence covers before you build a cluster.

By the end of this tutorial you will have:

- the part number of the KVM image that matches your cluster type;
- the image and the `kvm_install.sh` script in an IBM Cloud Object Storage bucket;
- a SHA-256 hash of the image that matches the hash of Cohesity's copy;
- the licence model and the source of the agent installers.

This tutorial downloads nothing from IBM itself. Your IBM representative or Passport Advantage supplies the image. The next page, [Install Data Protect on a bare metal KVM server](install-data-protect-on-a-bare-metal-kvm-server.md), builds a cluster from it.

![Data flow of this tutorial: IBM or Cohesity supplies the image, you stage it in an Object Storage bucket (1), and you check its SHA-256 hash after you pull it to a machine (2).](images/download-defender.drawio.svg)

[Download the editable diagram](images/download-defender.drawio.svg). Grey labels are the source of the image. Bold labels are created in this tutorial.

1. The Object Storage bucket that holds the image and `kvm_install.sh` (step 2).
2. The image on the machine that builds the cluster, with its hash checked (step 3).

## Before you begin

- You have an IBM Cloud account, a resource group, and an Object Storage instance with a bucket. Tutorials in the Defender series use the placeholder `<IMAGES_BUCKET>` for this bucket, and `<REGION>` for its region.
- You have a copy of the image from IBM or Cohesity. The cluster image is about 43 GB.
- The IBM Cloud CLI is installed with the Object Storage plug-in and you are signed in.

## Terms used in this tutorial

- **IBM Storage Defender:** the IBM product family that includes Data Protect.
- **Data Protect:** the Cohesity DataProtect product that IBM resells inside Defender. Defender 2.2.1 contains Data Protect 7.4.1.
- **eAssembly:** one IBM download bundle with a part number such as `G0JLSEN`. It holds several download images.
- **Passport Advantage:** IBM's site where customers download purchased software.
- **KVM image:** a disk image in `qcow2` format that runs as a virtual machine under the Linux Kernel-based Virtual Machine (KVM) hypervisor.
- **SHA-256 hash:** a 64-character fingerprint of a file. Two copies of a file with the same hash are identical.
- **Resource Unit:** the unit in which Defender is licensed. A customer buys a pool of Resource Units and spends it on any Defender component.
- **Agent:** software installed on a server so that Data Protect can read its data.

## Step 1: Find the download

Get the software from Cohesity or your IBM representative. Customers get the same packages through Passport Advantage. The eAssembly `G0JLSEN` is "IBM Storage Defender Data Protect 7.4.1 for IBM Storage Defender 2.2.1" and holds 18 images, 375 GB in all. The related eAssembly `G0JM3EN` holds the agents and database connectors.

Two images in `G0JLSEN` are KVM images:

| Part number | What it is |
|---|---|
| `M16MXEN` | Cluster Virtual Edition, KVM on RHEL |
| `M16N2EN` | Virtual Robo Edition (single node), KVM |

On IBM Cloud VPC, run the image on a bare metal server that hosts KVM. IBM ships no image for VPC virtual servers, for OpenShift or for Oracle Cloud Infrastructure, and Cohesity does not support a cluster on VPC virtual servers. Only Data Protect 7.3.x and 7.4.x are supported: IBM support for 7.2.x has ended, as [Data Protect support, lifecycle and compatibility](data-protect-support-and-lifecycle.md) shows.

Look at the eAssembly page for `G0JLSEN` and confirm the part number of the image you need. [Defender downloads and versions](defender-downloads-and-versions.md) maps each Defender release to its Data Protect version.

## Step 2: Stage the image in Object Storage

Keep the image and `kvm_install.sh` in a bucket so that the bare metal server can pull them over IBM's network instead of the public internet. Upload both files to the bucket, then confirm the image is there with `object-head`, which returns the object's size and last-modified time without downloading it.

```bash
ibmcloud cos object-head --bucket <IMAGES_BUCKET> --key defender-2.2.1/cohesity-kvm-robo-7.4.1_release-20260723_91509e0b.qcow2 --region <REGION>
```

The command found the image. Its size was 42.15 GiB (45,257,654,272 bytes).

## Step 3: Check the SHA-256 hash

Compute the hash of the image on the machine that holds it and compare it with Cohesity's published value. IBM and Cohesity ship the same file, so the hashes are equal.

```bash
sha256sum cohesity-kvm-robo-7.4.1_release-20260723_91509e0b.qcow2
```

```text
57b8dec187b827b290713d307e62f75200eaad03d4e5e28d2d65f5fb3d3b4e38  cohesity-kvm-robo-7.4.1_release-20260723_91509e0b.qcow2
```

The hash was identical to the one for Cohesity's own file.

## Step 4: Check the licence

Defender is licensed in Resource Units. A cluster ran backups and archives with no licence applied. Check with your IBM representative what the console says on an unlicensed cluster and whether features stop after a period: the lab did not check either.

## Step 5: Know where the agents come from

The cluster serves its own Linux agent: a file of 92,672,654 bytes under `/files/bin/installers/` on the cluster. No separate download is needed for Linux. The Windows agent and the database connectors come from the eAssembly `G0JM3EN`, or from the cluster, as the Windows tutorial shows.

## Next steps

Keep the image in the bucket. Delete the bucket and the Object Storage instance when you no longer need them, so that nothing is left to bill.

- [Install Data Protect on a bare metal KVM server](install-data-protect-on-a-bare-metal-kvm-server.md) builds a one-node cluster from this image.

## Where these come from

- IBM Storage Defender Data Protect support information: [https://www.ibm.com/support/pages/ibm-storage-defender-data-protect-support-information](https://www.ibm.com/support/pages/ibm-storage-defender-data-protect-support-information)
- IBM Storage Defender Data Protect guide: [https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf](https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf)
