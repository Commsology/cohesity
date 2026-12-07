# Download Cohesity DataProtect images for IBM Cloud

Find the Cohesity DataProtect 7.4.1 packages, their public links and checksums, and which image fits a KVM host, an OpenShift cluster or a VPC server.

![Where the Cohesity images come from. The diagram shows: Cohesity public links and checksums; Download worker in the bucket region; KVM host, OpenShift or VPC server.](images/download-cohesity-dataprotect-images.drawio.svg)

[Download the editable diagram](images/download-cohesity-dataprotect-images.drawio.svg). Bold labels are where an image is pulled and where it goes. Callout 1 is Cohesity public links and checksums. Callout 2 is download worker in the bucket region. Callout 3 is kVM host, OpenShift or VPC server.

## Terms used in this page

- **Release series:** a Cohesity version line such as 7.4. LTS marks a long-term-support series.
- **Defender Data Protect:** the IBM name for DataProtect. Defender 2.2.1 ships DataProtect 7.4.1.
- **Virtual Robo:** a single-node virtual cluster for small or remote sites.
- **Cluster VE:** a virtual cluster of several nodes.
- **OCI image:** the qcow2 that Cohesity builds for Oracle Cloud.
- **Datamover:** the container image that moves data when Cohesity protects a Kubernetes or OpenShift cluster.
- **DataProtect Plugin:** the Cohesity plugin that lets OpenShift protect individual virtual machines.
- **ETag:** the value an S3 server returns for an object. For a single-part upload it is the MD5 of the file.

## Current releases

Cohesity lists these releases on its downloads page, tab "LTS/Major/Minor Releases".

| Series | Type | Current build |
|---|---|---|
| 7.4 | Minor | `7.4.1_release-20260723_91509e0b` |
| 7.3 | Minor | `7.3.2_release-20260123_529553a9` |
| 7.1 | LTS | `7.1.2_u6_release-20251008_44d20932` |
| 6.8 | LTS | `6.8.2_u1_release-20240509_a5da4644` |

Table 1. The current build of each release series.

Cohesity still lists 7.1 and 6.8 as LTS. IBM has ended support for Data Protect 7.1.2 and 7.2.x, so the two vendors' support dates differ. For Defender, the IBM dates apply. The build number of Defender 2.2.1 is the same as the Cohesity 7.4.1 build: `7.4.1_release-20260723_91509e0b`.

## Packages in 7.4.1

- Upgrade package and ISO, for physical nodes.
- Virtual Robo for ESXi (OVA, OVF, VMDK) and for Hyper-V, with an installer script.
- Cluster VE for ESXi, 8 TB and 16 TB (OVA, OVF, VMDK).
- Cluster VE and Virtual Robo for AHV and for KVM. The KVM files are a qcow2 and `kvm_install.sh`.
- Cloud Edition: a VHD and setup tools for Azure; a TAR, a cluster image and a control VM image for GCP; an OVA and AMIs in us-west-1 for AWS, with other regions on request.
- The OCI image, a qcow2.
- Hybrid Extender, an OVA.
- Datamover (the "Docker Linux Agent" image) and the DataProtect Plugin.
- Data Source Connector: an upgrade package, a VMware image and a Hyper-V image.
- "OpenStack Software Backup and Recovery", which is the CST package. [Check Cohesity CST before choosing it for OpenShift](check-cohesity-cst-before-choosing-it-for-openshift.md) explains it.
- Unified packages of DataProtect and Data Cloud for NetBackup, for C62xx and HPE DL380 Flex Scale hardware only.

The page has no image labelled OpenShift. Cohesity says 7.4.1 supports a virtual edition on Red Hat OpenShift. A single-node virtual edition on OpenShift Virtualization booted from the Virtual Robo KVM qcow2, which is also the Defender 2.2.1 file. [Run Cohesity Virtual Edition on OpenShift](run-cohesity-virtual-edition-on-openshift.md) describes that build.

## Verify a download

These SHA-256 values come from the Cohesity page.

| Image | SHA-256 |
|---|---|
| Virtual Robo KVM 7.4.1 | `57b8dec187b827b290713d307e62f75200eaad03d4e5e28d2d65f5fb3d3b4e38` |
| Cluster VE KVM 7.4.1 | `e50cf83b480e4f3a63da800eddea58ff4a222588ec4bb5965e5a4c06b11b6647` |
| OCI qcow2 7.4.1 | `69e8b01df8713e4cef1a21f151d0143a7f3cab91365ae2e42ae911549241d61c` |

Table 2. SHA-256 values of the 7.4.1 images.

The Defender ROBO KVM file from IBM has the Virtual Robo KVM value, so IBM and Cohesity ship the same file.

## Download links for OpenShift images

The file links answer a `HEAD` request with HTTP 200 and need no sign-in. Cohesity publishes no `.sha256` file beside them: a request for one returns HTTP 403. Copies that matched the server's size and its ETag were used. The link prefix is `https://www.downloads.cohesity.com/artifacts/7.4.1/20260723-171657/release_full/`.

| File | Path after the prefix | Bytes | MD5 (the ETag) | SHA-256 of the verified copy |
|---|---|---|---|---|
| Datamover | `docker_linux_agent/cohesity-datamover-7.4.1.tar` | 209,739,776 | `3bd84f483d66a7a9ce41c943f92f8ee3` | `bfc829db6442e9afc1632aa9ef96a42b404748e249b83343685749c00a744df8` |
| DataProtect Plugin | `cohesity-dataprotect-plugin/cohesity-dataprotect-plugin-7.4.1.tar` | 162,763,264 | `c18e715c4b512c63cb0896a6bf5c5cd5` | `00a4489907f8d67229aa638e6a13babfa4ac45d9ab5195af79345c8b28685807` |

Table 3. The Datamover and the DataProtect Plugin.

## Download links for the 7.3.2 image and the 7.4.1 upgrade package

The prefix is `https://www.downloads.cohesity.com/artifacts/`. The links answer without a sign-in. The 7.3.2 build folder is `20260129-222510`, not the build date `20260123`.

| File | Path after the prefix | Bytes | SHA-256 |
|---|---|---|---|
| 7.3.2 ROBO KVM image | `7.3.2/20260129-222510/release_full/vm_robo_image_kvm/cohesity-kvm-robo-7.3.2_release-20260123_529553a9.qcow2` | 43,028,381,696 | `cb635617c76a76d73b44dbbe80d0e48eef9130ec56c45a9be0ae90479b371796` (the downloaded copy) |
| 7.3.2 install script | `7.3.2/20260129-222510/release_full/vm_robo_image_kvm/kvm_install.sh` | 16,343 | `a621295d7a54f5e163a53df88a25b278db0146fed727ac76508c8253f91eba1e` (the same file as 7.4.1) |
| 7.4.1 upgrade package (IBM item `M16MTEN`) | `7.4.1/20260723-171657/release_full/tar/cohesity-7.4.1_release-20260723_91509e0b.tar.gz` | 12,894,914,873 | `974800eed9b26c7c3ce3b4cff52f1be6cac221edf8318b03f35df601da5a04ce` (the value on the Cohesity page) |

Table 4. The 7.3.2 image, the install script and the 7.4.1 upgrade package.

A smaller minimal 7.4.1 package, 4.0 GB, is at `7.4.1/20260723-171657/release_minimal_rigel/tar/`.

## Choose an image for a VPC server

Cohesity's OCI image boots as a cloud server, whereas the ROBO image is meant for a guest that `kvm_install.sh` prepares. The OCI image booted as a VPC server when imported as a custom image, but a cluster on a VPC virtual server is not supported. [Run a Cohesity cluster on IBM Cloud](run-a-cohesity-cluster-on-ibm-cloud.md) gives the details. `kvm_install.sh` has an `oci` size of 16 vCPU and 64 GB. OCI attaches volumes as virtio-scsi, and VPC uses virtio-blk.

## Next steps

- [Stage Cohesity DataProtect images in Cloud Object Storage](stage-cohesity-images-in-cos.md) downloads these files inside IBM Cloud.
- [Plan a Cohesity Virtual Edition install on RHEL KVM](plan-a-cohesity-virtual-edition-install-on-rhel-kvm.md) uses the KVM files.

## Where these come from

- Cohesity downloads, "LTS/Major/Minor Releases" tab: [https://downloads.cohesity.com/downloads](https://downloads.cohesity.com/downloads)
- IBM Storage Defender 2.2.x Data Protect download information: [https://www.ibm.com/support/pages/download-information-ibm-storage-defender-22x-data-protect](https://www.ibm.com/support/pages/download-information-ibm-storage-defender-22x-data-protect)
