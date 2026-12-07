# Create a VPC and images bucket for the Cohesity lab

Create the resource group, a Cloud Object Storage bucket for Cohesity images, an upload key and an outbound-only VPC in IBM Cloud region eu-de.

By the end of this tutorial you will have:

- a resource group, `cohesity-lab-rg`, that holds every lab resource;
- a Cloud Object Storage instance, `cohesity-lab-cos`, with a bucket for the Cohesity images;
- an HMAC key and an `rclone` setup that can write to the bucket;
- a VPC, `cohesity-lab-vpc`, with one subnet, a public gateway for outbound traffic, and no inbound access from the internet.

This tutorial does not download the images. [Download and stage the Cohesity images](../self-managed/index.md) does.

![The resource group cohesity-lab-rg holds the Cloud Object Storage instance with its images bucket, the HMAC key, and the VPC cohesity-lab-vpc with the subnet cohesity-lab-staging and a public gateway. The workstation reaches the bucket with rclone.](images/create-a-vpc-and-images-bucket.drawio.svg)

[Download the editable diagram](images/create-a-vpc-and-images-bucket.drawio.svg). Bold labels are created in this tutorial. Grey labels are your computer, which exists already.

1. Step 2 creates the resource group that frames the picture.
2. Step 3 creates the Cloud Object Storage instance and the images bucket.
3. Step 4 creates the HMAC key for uploads.
4. Step 5 sets up `rclone` on your computer.
5. Step 6 creates the VPC, the subnet, the public gateway and the security group.

## Before you begin

- You have an IBM Cloud account with rights to create a resource group, a Cloud Object Storage instance, a VPC and virtual server instances.
- The `ibmcloud` CLI is installed with the `vpc-infrastructure` and `cloud-object-storage` plug-ins, and so is `jq`.
- A file named `.env` in your work folder holds your IBM Cloud API key in the variable `IC_API_KEY`. Keep the file out of version control.
- You can choose a bucket suffix. The steps write it as `<SUFFIX>`, a short random string, because bucket names are unique across all of IBM Cloud.

## Terms used in this tutorial

- **Resource group:** a named container for IBM Cloud resources. Access rights and billing follow it.
- **Cloud Object Storage (COS):** IBM's object storage service. A COS instance holds buckets.
- **Bucket:** a named container for objects in a COS instance. This bucket holds installers and images only.
- **Smart tier:** a COS storage class that moves objects between hot and cool pricing by how often they are read.
- **HMAC key:** an access key ID and a secret key pair that S3-compatible tools such as `rclone` use. A COS service key with `{"HMAC":true}` creates one.
- **`rclone`:** a command-line tool that copies files to and from object storage.
- **Address prefix:** a range of IP addresses that a VPC allows in one zone. With manual address prefix management, you create each range yourself.
- **Public gateway:** a VPC resource that gives the servers in a subnet outbound internet access. It allows no inbound connections.
- **Security group:** a set of allow rules attached to a server's network interface.

## Step 1: Sign in and select the region and resource group

Sign in with the API key from `.env` and target eu-de. The `-g` flag sets the resource group that later commands use. The first run of the next step creates it, so the login may report that the group does not exist yet. Run the login again after step 2.

```bash
set -a && . ./.env && set +a
ibmcloud login --apikey "$IC_API_KEY" -r eu-de -q
```

Make sure `.env` ends with a newline before you append to it. Without one, the next key you append joins the last line, and both variables break. Step 4 starts its append with `\n` for this reason.

## Step 2: Create the resource group

Every lab resource goes in one resource group, so that you can find and delete them together.

```bash
ibmcloud resource group cohesity-lab-rg >/dev/null 2>&1 || ibmcloud resource group-create cohesity-lab-rg
ibmcloud target -g cohesity-lab-rg
```

Check that `ibmcloud resource group cohesity-lab-rg` prints the group and no error.

## Step 3: Create the Cloud Object Storage instance and the images bucket

Create a COS instance and a bucket in the Smart tier. The Standard plan has two deployments in some accounts. Name the deployment, `premium-global-deployment-iam`, or the CLI stops to ask which one to use.

```bash
ibmcloud resource service-instance-create cohesity-lab-cos cloud-object-storage standard global \
  -g cohesity-lab-rg -d premium-global-deployment-iam

CRN=$(ibmcloud resource service-instance cohesity-lab-cos --output json | jq -r '.[0].id')
ibmcloud cos config crn --crn "$CRN" --force
ibmcloud cos config region --region eu-de
ibmcloud cos bucket-create --bucket cohesity-lab-images-<SUFFIX> --class smart --region eu-de
ibmcloud cos bucket-head --bucket cohesity-lab-images-<SUFFIX> --region eu-de
```

`ibmcloud cos config crn --force` overwrites the COS instance stored in your local CLI configuration. Set a private `IBMCLOUD_HOME` first if you need to keep your earlier setting. The `bucket-head` command prints the bucket's details when the bucket exists. This bucket holds images and installers only, and it has no lock, so you can empty and delete it at any time.

## Step 4: Create an HMAC key for uploads

`rclone` signs requests with an HMAC key. An upload with the IAM API key alone returned `403 AccessDenied`. Create a key with the `Writer` role and append it to `.env`.

```bash
ibmcloud resource service-key-create cohesity-lab-images-hmac Writer \
  --instance-name cohesity-lab-cos --parameters '{"HMAC":true}'
J=$(ibmcloud resource service-key cohesity-lab-images-hmac --output json)
printf '\nCOS_HMAC_ACCESS_KEY=%s\nCOS_HMAC_SECRET_KEY=%s\n' \
  "$(echo "$J" | jq -r '.[0].credentials.cos_hmac_keys.access_key_id')" \
  "$(echo "$J" | jq -r '.[0].credentials.cos_hmac_keys.secret_access_key')" >> .env
```

The command that lists service keys shows the key with the state `active`:

```bash
ibmcloud resource service-keys --instance-name cohesity-lab-cos | grep hmac
```

## Step 5: Set up rclone and test the bucket

Each image is about 43 GB, so no step stores an image on your computer. `rclone` streams or copies it straight to the bucket. Install `rclone` and describe the bucket in environment variables. `LABCOS` is the name of the remote.

```bash
brew install rclone
set -a && . ./.env && set +a
export RCLONE_CONFIG_LABCOS_TYPE=s3 \
       RCLONE_CONFIG_LABCOS_PROVIDER=IBMCOS \
       RCLONE_CONFIG_LABCOS_ENDPOINT=s3.eu-de.cloud-object-storage.appdomain.cloud \
       RCLONE_CONFIG_LABCOS_ACCESS_KEY_ID="$COS_HMAC_ACCESS_KEY" \
       RCLONE_CONFIG_LABCOS_SECRET_ACCESS_KEY="$COS_HMAC_SECRET_KEY"
```

Write a test object, list the bucket and delete the test object.

```bash
echo test | rclone rcat labcos:cohesity-lab-images-<SUFFIX>/_probe.txt
rclone ls labcos:cohesity-lab-images-<SUFFIX>
rclone deletefile labcos:cohesity-lab-images-<SUFFIX>/_probe.txt
```

The listing shows `_probe.txt` while it exists. A `403 AccessDenied` means that `rclone` is signing with the wrong key.

## Step 6: Create the lab VPC with outbound-only internet access

Create the VPC with manual address prefixes, one prefix in eu-de-1, a public gateway and one subnet. The range `10.254.0.0/22` does not overlap other VPC ranges in the example account or the VPN client pool. Choose a range that is free in your account. The security group has one outbound rule and no inbound rule, and no floating IP is attached to any instance, so nothing reaches the lab from the internet.

```bash
ibmcloud is vpc-create cohesity-lab-vpc --resource-group-name cohesity-lab-rg --address-prefix-management manual
ibmcloud is vpc-address-prefix-create cohesity-lab-eu-de-1 cohesity-lab-vpc eu-de-1 10.254.0.0/22
ibmcloud is public-gateway-create cohesity-lab-pgw-1 cohesity-lab-vpc eu-de-1 --resource-group-name cohesity-lab-rg
ibmcloud is subnet-create cohesity-lab-staging cohesity-lab-vpc --zone eu-de-1 \
  --ipv4-cidr-block 10.254.0.0/26 --pgw cohesity-lab-pgw-1 --resource-group-name cohesity-lab-rg
ibmcloud is security-group-create cohesity-lab-staging-sg cohesity-lab-vpc --resource-group-name cohesity-lab-rg
ibmcloud is security-group-rule-add cohesity-lab-staging-sg outbound all
```

Check the three results:

```bash
ibmcloud is vpc cohesity-lab-vpc
ibmcloud is subnets | grep cohesity-lab-staging
ibmcloud is sgs | grep staging
```

The VPC `Status` is `available`, and `Classic access` is `false`. The subnet `cohesity-lab-staging` has the range `10.254.0.0/26` in `eu-de-1` and the gateway `cohesity-lab-pgw-1`. The group `cohesity-lab-staging-sg` has one outbound rule and no inbound rule.

## Next steps

To delete the lab later, note these limits:

- A COS bucket with object lock in compliance mode cannot be emptied or deleted before its retention date. Nobody, including IBM support, can delete the object versions earlier. Read the retention date of an object again with `GET <object>?retention&versionId=<id>` before you plan the deletion.
- Until such a bucket is deleted, keep the COS instance, and the Key Protect instance and root key that encrypt it. [Create the lab subnet and a private COS path on IBM Cloud](create-the-lab-subnet-and-a-private-cos-path-on-ibm-cloud.md) creates them.
- Empty the images bucket with `rclone purge labcos:cohesity-lab-images-<SUFFIX>`.

Then go on to:

- [Download and stage the Cohesity images](../self-managed/index.md), which fills the bucket.
- [Create the lab subnet and a private COS path on IBM Cloud](create-the-lab-subnet-and-a-private-cos-path-on-ibm-cloud.md), which adds the lab subnet, the security group, the private COS path and Key Protect.
- [Create a Linux server with test data](create-a-linux-server-with-test-data.md).

## Where these come from

- Getting started with IBM Cloud Object Storage: [https://cloud.ibm.com/docs/cloud-object-storage](https://cloud.ibm.com/docs/cloud-object-storage)
- IBM Cloud VPC: [https://cloud.ibm.com/docs/vpc](https://cloud.ibm.com/docs/vpc)
