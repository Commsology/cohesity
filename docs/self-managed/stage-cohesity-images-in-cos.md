# Stage Cohesity DataProtect images in Cloud Object Storage

Download Cohesity DataProtect 7.4.1 images and the Defender build on a server in IBM Cloud, check their checksums and keep them in an Object Storage bucket.

By the end of this tutorial you will have:

- a worker server in your VPC that downloads the images at 7 to 25 MiB/s and deletes itself from your bill when you remove it;
- the Cohesity images, the install script and the Defender image in your images bucket, each with a `.sha256` file;
- the checksum of each file, compared with the value that Cohesity publishes;
- a list of the objects in the bucket with their sizes.

![The worker server in the staging subnet downloads from the Cohesity links and the IBM link, then uploads the files and their checksums to the images bucket. An HMAC key with the Writer role gives it access to the bucket.](images/stage-cohesity-images-in-cos.drawio.svg)

[Download the editable diagram](images/stage-cohesity-images-in-cos.drawio.svg) to open it in draw.io. Grey items exist before this tutorial. Bold items are created here. The numbers are the callouts:

1. The worker server, an Ubuntu server with 8 vCPU and 32 GB (profile `bx2-8x32`) and a 120 GB boot volume.
2. The HMAC key with the Writer role on the Object Storage instance.
3. The downloads, with `aria2c`.
4. The upload to the images bucket, with `rclone`.

## Before you begin

- You have a resource group, an Object Storage instance, an images bucket, a VPC with a staging subnet and a security group, and `rclone` on your workstation with a remote that points at the bucket. The foundation set builds them. Start at the [foundation set](../foundation/index.md).
- You can reach the Cohesity downloads page with a Cohesity support sign-in. The file links on that page need no sign-in.
- For the IBM image, you have a download link from Cohesity or your IBM representative. The link carries a session ticket and expires.

The steps use these placeholders. Replace each one once and keep the value.

- `<RESOURCE_GROUP>`, `<VPC>`, `<ZONE>`, `<SUBNET>` and `<SECURITY_GROUP>` are the names of the resource group, VPC, zone, staging subnet and security group.
- `<COS_INSTANCE>` and `<IMAGES_BUCKET>` are the Object Storage instance and the images bucket.
- `<RCLONE_REMOTE>` is the name of your `rclone` remote for the bucket.
- `<DSW_DOWNLOAD_URL>` is the IBM download link.
- `<HMAC_ACCESS_KEY>` and `<HMAC_SECRET_KEY>` are the two values of the HMAC key from step 2.

## Terms used in this tutorial

- **Cohesity DataProtect:** Cohesity's backup software. IBM sells the same software as IBM Storage Defender Data Protect.
- **Defender Data Protect:** the IBM name for DataProtect. Defender 2.2.1 is DataProtect 7.4.1.
- **qcow2:** a disk image format for KVM. Cohesity ships its virtual cluster as a qcow2 file of about 45 GB.
- **Virtual Robo KVM image:** the qcow2 for a single-node cluster on a KVM host.
- **Cluster VE KVM image:** the qcow2 for a cluster of several virtual nodes on KVM hosts.
- **OCI image:** the qcow2 that Cohesity builds for Oracle Cloud. It boots as a cloud server.
- **`kvm_install.sh`:** Cohesity's script that creates a KVM guest from a qcow2.
- **HMAC key:** an access key ID and secret key pair that Object Storage accepts for S3-style tools such as `rclone`.
- **SHA-256:** a checksum of a file. Two files with the same SHA-256 are the same file.
- **DSW:** IBM's software download site. A DSW link carries a session ticket.
- **`aria2c`:** a download tool that opens many connections to one server.

## Why you download inside IBM Cloud

The IBM download server gave a single connection 55 to 115 KB/s to a workstation on a home connection, and eight connections together 380 KB/s. At that rate a 45 GB file takes about 33 hours. One upload from the same workstation to Object Storage gave about 0.57 MB/s, which is about 20 hours for 42 GB. A server inside IBM Cloud with a public gateway reached the same servers at 7 to 25 MiB/s over the whole transfer.

The IBM link works from any IP address, including an IBM Cloud server. Only the page that creates the link needs an IBM sign-in. The Cohesity links are public Amazon CloudFront addresses served from Frankfurt.

## Step 1: Collect the file links and checksums

Each Cohesity file has a public link in the pattern `https://www.downloads.cohesity.com/artifacts/7.4.1/20260723-171657/release_full/<folder>/<file>`. Table 1 lists the files, their sizes and the SHA-256 values from the Cohesity downloads page.

| Image | Folder and file | Bytes | SHA-256 |
|---|---|---|---|
| Virtual Robo KVM | `vm_robo_image_kvm/cohesity-kvm-robo-7.4.1_release-20260723_91509e0b.qcow2` | 45,257,654,272 | `57b8dec187b827b290713d307e62f75200eaad03d4e5e28d2d65f5fb3d3b4e38` |
| Cluster VE KVM | `vm_edition_image_kvm/cohesity-kvm-7.4.1_release-20260723_91509e0b.qcow2` | 45,268,533,248 | `e50cf83b480e4f3a63da800eddea58ff4a222588ec4bb5965e5a4c06b11b6647` |
| OCI qcow2 | `oci-image/cohesity-oci-7.4.1_release-20260723_91509e0b.qcow2` | 45,181,370,368 | `69e8b01df8713e4cef1a21f151d0143a7f3cab91365ae2e42ae911549241d61c` |
| KVM install script | `vm_robo_image_kvm/kvm_install.sh` | 16,343 | The page lists none. `a621295d7a54f5e163a53df88a25b278db0146fed727ac76508c8253f91eba1e` is the value of the copy that was downloaded. |

Table 1. The 7.4.1 files, their sizes and their SHA-256 values.

The IBM image is item `M16N2EN`, a file named `cohesity-kvm-robo-7.4.1_xx.qcow2` of 45,257,654,272 bytes. Its SHA-256 is the Virtual Robo KVM value in Table 1, so IBM ships Cohesity's image unchanged. Rename it `cohesity-kvm-robo-7.4.1_release-20260723_91509e0b.qcow2` when you upload it.
<!-- ev: links -->

The Cohesity page also lists a 7.4.1 upgrade package, the Hybrid Extender OVA, the Data Source Connector images and the Datamover and DataProtect Plugin images for OpenShift. [Download Cohesity images](download-cohesity-dataprotect-images.md) lists their links.

## Step 2: Create an HMAC key for the worker

Give the worker its own HMAC key with the Writer role, so that you can delete the key when the download ends.

```bash
ibmcloud resource service-key-create cohesity-staging-hmac Writer --instance-name <COS_INSTANCE> --parameters '{"HMAC":true}'
J=$(ibmcloud resource service-key cohesity-staging-hmac --output json)
export SAK=$(echo "$J" | jq -r '.[0].credentials.cos_hmac_keys.access_key_id') \
       SSK=$(echo "$J" | jq -r '.[0].credentials.cos_hmac_keys.secret_access_key')
```

The first command creates the key. The other commands put its two values into the variables `SAK` and `SSK`. Never write the key or the IBM link into a file that you commit.

## Step 3: Write the user-data script

A user-data script runs once when the server first boots. This one installs the tools, downloads each file, calculates its SHA-256 and uploads the file and its checksum. Write it to a scratch folder outside any repository. Replace the placeholders and the key values, and replace the file list with the links you need from step 1.

```bash
#!/bin/bash
exec > /var/log/stage.log 2>&1
apt-get update -q && DEBIAN_FRONTEND=noninteractive apt-get install -y -q aria2 rclone
export RCLONE_CONFIG_COS_TYPE=s3 RCLONE_CONFIG_COS_PROVIDER=IBMCOS \
       RCLONE_CONFIG_COS_ENDPOINT=s3.eu-de.cloud-object-storage.appdomain.cloud \
       RCLONE_CONFIG_COS_ACCESS_KEY_ID=<HMAC_ACCESS_KEY> RCLONE_CONFIG_COS_SECRET_ACCESS_KEY=<HMAC_SECRET_KEY>
curl -s -o /dev/null -r 0-1023 -w "dsw range test: %{http_code}\n" '<DSW_DOWNLOAD_URL>'
aria2c -x16 -s16 -k 64M --file-allocation=none --summary-interval=60 -o robo.qcow2 '<DSW_DOWNLOAD_URL>'
sha256sum robo.qcow2 | tee robo.sha256
rclone copyto --s3-chunk-size 128M --s3-upload-concurrency 16 robo.qcow2 \
  cos:<IMAGES_BUCKET>/defender-2.2.1/cohesity-kvm-robo-7.4.1_release-20260723_91509e0b.qcow2
rclone copyto robo.sha256 cos:<IMAGES_BUCKET>/defender-2.2.1/cohesity-kvm-robo-7.4.1_release-20260723_91509e0b.qcow2.sha256
```

The script has no `set -x`. A script that runs with `set -x` writes every command, including the key and the link, to its log. The endpoint `s3.eu-de.cloud-object-storage.appdomain.cloud` is the one for a bucket in `eu-de`. Use the endpoint of your bucket's region.

The 120 GB boot volume holds one 45 GB image at a time. For a second file, repeat the `aria2c`, `sha256sum` and `rclone` lines with `rm` of the earlier file in between.
<!-- ev: userdata -->

## Step 4: Create the worker server

Create an Ubuntu server in the staging subnet. The boot volume deletes with the server, so nothing stays on your bill after step 7. Empty the user-data file at once, because it holds the key.

```bash
IMG=$(ibmcloud is images --visibility public --output json | jq -r '.[] | select(.name=="ibm-ubuntu-24-04-5-minimal-amd64-1") | .id')
ibmcloud is instance-create cohesity-worker <VPC> <ZONE> bx2-8x32 <SUBNET> --image $IMG \
  --boot-volume '{"volume":{"name":"cohesity-worker-boot","capacity":120,"profile":{"name":"general-purpose"}},"delete_volume_on_instance_delete":true}' \
  --pnac-vni-sgs <SECURITY_GROUP> --user-data @<SCRATCH_DIR>/userdata.sh --resource-group-name <RESOURCE_GROUP> -q
: > <SCRATCH_DIR>/userdata.sh
```

`<SCRATCH_DIR>` is the folder outside any repository where you wrote the script. The server needs a public gateway on its subnet to reach the download servers. The server starts the script when it boots.

## Step 5: Wait for the download

Check the bucket every few minutes. The object and its `.sha256` file appear when the upload ends.

```bash
rclone ls <RCLONE_REMOTE>:<IMAGES_BUCKET>
```

In a run of the one-file script, the first request to the IBM link returned `dsw range test: 206`, which shows that the link works from an IBM Cloud server. `aria2c` began at 370 KiB/s and reached 3.0 MiB/s and then 9.1 MiB/s within minutes. A 45 GB Cohesity file took 45 minutes to download and upload.
<!-- ev: speed -->

## Step 6: Check the staged images

Compare the size of each object with Table 1 and the content of each `.sha256` file with the SHA-256 column.

```bash
rclone ls <RCLONE_REMOTE>:<IMAGES_BUCKET>
rclone cat <RCLONE_REMOTE>:<IMAGES_BUCKET>/defender-2.2.1/cohesity-kvm-robo-7.4.1_release-20260723_91509e0b.qcow2.sha256
```

The sizes match Table 1. The checksum of the Defender file matches the Virtual Robo KVM value, so IBM's file and Cohesity's file are the same. The `.sha256` file records the value that the worker calculated before the upload. It does not prove the object again after the upload. To check the object again, copy it from inside the VPC and run `sha256sum`.
<!-- ev: checks -->

## Step 7: Delete the worker and its key

Delete the server and the HMAC key when the files are in the bucket. The key then does not exist, and you create a new one for the next download.

```bash
ibmcloud is instance-delete cohesity-worker -f -q
ibmcloud resource service-key-delete cohesity-staging-hmac -f -q
```

List the servers and keys to check. No server named `cohesity-worker` exists after the first command, and no key named `cohesity-staging-hmac` exists after the second.

## Next steps

Keep the bucket for the install tutorials. Delete the bucket when you finish with the lab: [Clean up a self-managed Cohesity lab](clean-up-a-self-managed-cohesity-lab.md).

- [Download Cohesity images](download-cohesity-dataprotect-images.md) lists the other Cohesity and IBM files and their links.
- [Plan a Cohesity Virtual Edition install on RHEL KVM](plan-a-cohesity-virtual-edition-install-on-rhel-kvm.md) explains what the install script does with these images.
- [Run a Cohesity cluster on IBM Cloud](run-a-cohesity-cluster-on-ibm-cloud.md) says which IBM Cloud servers can host a cluster.

## Where these come from

- Cohesity downloads page, "LTS/Major/Minor Releases" tab, release 7.4.1: [https://downloads.cohesity.com/downloads](https://downloads.cohesity.com/downloads)
- IBM Storage Defender 2.2.x Data Protect download information: [https://www.ibm.com/support/pages/download-information-ibm-storage-defender-22x-data-protect](https://www.ibm.com/support/pages/download-information-ibm-storage-defender-22x-data-protect)
