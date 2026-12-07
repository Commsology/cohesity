# Create a RHEL server with test data for Cohesity backups

Create a Red Hat Enterprise Linux 9 server in the lab VPC, fill /data with 503 known files, and save a checksum list that proves a restore later.

By the end of this tutorial you will have:

- an SSH key for the lab, registered in the VPC;
- a RHEL 9.6 virtual server in the lab subnet, with the packages that a Cohesity agent and NFS-based backups need;
- 503 test files in `/data`, 94 MB in all;
- a checksum list, `/root/manifest-before.sha256`, to compare against after a restore.

The server is a backup source. The backup tutorials, for example [Back up Linux files with IBM Cloud Backup and Recovery](../brs/back-up-files-on-a-linux-server.md), protect `/data` on it.

![The virtual server cohesity-lab-linux-src is created in the subnet cohesity-lab of the VPC cohesity-lab-vpc, in zone eu-de-1. It uses the security group cohesity-lab-sg and the SSH key cohesity-lab. Your computer connects over SSH.](images/create-a-linux-server.drawio.svg)

[Download the editable diagram](images/create-a-linux-server.drawio.svg). Bold labels are created in this tutorial. Grey labels were built before.

1. Step 1 creates the SSH key `cohesity-lab`.
2. Step 2 creates the server `cohesity-lab-linux-src`.
3. Step 3 installs the packages.
4. Step 4 writes the test data and the checksum list.

## Before you begin

- The VPC, the subnet `cohesity-lab` and the security group `cohesity-lab-sg` exist. [Create the lab subnet and a private COS path on IBM Cloud](create-the-lab-subnet-and-a-private-cos-path-on-ibm-cloud.md), step 1, creates them, and [Create a VPC and images bucket for the Cohesity lab](create-a-vpc-and-images-bucket-for-the-cohesity-lab.md) creates the VPC.
- You are signed in to `ibmcloud` in region eu-de, with the resource group `cohesity-lab-rg` as the target.
- You can reach the subnet from your computer, for example over a VPN that routes to the VPC.

The steps use one placeholder:

- `<SERVER_IP>` is the private IP address of the new server. `ibmcloud is instance cohesity-lab-linux-src` shows it.

## Terms used in this tutorial

- **Virtual server instance:** a virtual server in a VPC.
- **Profile:** the vCPU and memory size of a server. `bx2-2x8` is 2 vCPU and 8 GB.
- **Manifest:** a list of every file with its SHA-256 checksum. After a restore, you compute the checksums again and compare.
- **`vpcuser`:** the login user of IBM's RHEL images. It has passwordless `sudo`. `root` does not accept logins.
- **Package repositories:** the `dnf` sources that the image enables a short time after the first boot.

## Step 1: Create an SSH key

Create an ed25519 key and register it in the VPC. Without `--key-type ed25519`, the command failed with "public key provided is not of type rsa".

```bash
[ -f ~/.ssh/cohesity-lab ] || ssh-keygen -q -t ed25519 -f ~/.ssh/cohesity-lab -N '' -C cohesity-lab
ibmcloud is key-create cohesity-lab @$HOME/.ssh/cohesity-lab.pub --key-type ed25519 --resource-group-name cohesity-lab-rg
```

The output ends with the key name `cohesity-lab` and the type `ed25519`.

## Step 2: Create the server

Create a 2 vCPU, 8 GB server from the RHEL 9.6 minimal image in zone eu-de-1.

```bash
ibmcloud is instance-create cohesity-lab-linux-src cohesity-lab-vpc eu-de-1 bx2-2x8 cohesity-lab \
  --image ibm-redhat-9-6-minimal-amd64-13 --keys cohesity-lab --sgs cohesity-lab-sg --resource-group-name cohesity-lab-rg
```

The server is `running` about 2 minutes after the command, and it answers SSH about 80 seconds after the create call returns. Test the login:

```bash
ssh -i ~/.ssh/cohesity-lab -o IdentitiesOnly=yes vpcuser@<SERVER_IP> hostname
```

`IdentitiesOnly=yes` makes SSH offer only this key. Without it, an SSH agent that holds several keys makes the server stop with "Too many authentication failures".

## Step 3: Install the packages

The agent and NFS-based backups need `nfs-utils`, `lvm2`, `lsof` and `wget`, and the minimal image has none of them. The package repositories appear 90 seconds to 4 minutes after the first SSH answer, so an install in the same script as the first login failed with `Error: There are no enabled repositories in "/etc/yum.repos.d"`. Run the install alone, in a loop that retries until it works.

```bash
ssh -i ~/.ssh/cohesity-lab -o IdentitiesOnly=yes vpcuser@<SERVER_IP> 'for i in $(seq 1 30); do sudo dnf -y install nfs-utils lvm2 lsof wget && break; sleep 10; done'
```

The output ends with `Complete!`.

## Step 4: Write the test data and the checksum list

Write 500 text files of about 4 KB into `/data/docs` and three 30 MB random files into `/data/big`. Then list the SHA-256 checksum of every file in `/root/manifest-before.sha256`. The files hold random data, so your checksums differ from anyone else's.

```bash
ssh -i ~/.ssh/cohesity-lab -o IdentitiesOnly=yes vpcuser@<SERVER_IP> 'sudo bash -s' <<'EOF2'
mkdir -p /data/docs /data/big; cd /data
for i in $(seq 1 500); do head -c 4096 /dev/urandom | base64 > docs/f$i.txt; done
for i in 1 2 3; do head -c 30M /dev/urandom > big/b$i.bin; done
find /data -type f | sort | xargs sha256sum > /root/manifest-before.sha256
EOF2
```

Count the files and the size:

```bash
ssh -i ~/.ssh/cohesity-lab -o IdentitiesOnly=yes vpcuser@<SERVER_IP> 'sudo find /data -type f | wc -l; sudo du -sh /data'
```

The count is 503 and `/data` is about 94 MB. To check files after a restore, run `sha256sum -c /root/manifest-before.sha256`. It prints `OK` for each file whose checksum matches.

## Next steps

Delete the server when you no longer need it: `ibmcloud is instance-delete cohesity-lab-linux-src`.

- [Back up Linux files with IBM Cloud Backup and Recovery](../brs/back-up-files-on-a-linux-server.md) protects `/data` on this server.
- [Create a Windows server with SSH and test data](create-a-windows-server-with-ssh-and-test-data.md) builds the Windows equivalent.
- [Self-managed Cohesity tutorials](../self-managed/index.md) use the same server.

## Where these come from

- IBM Cloud VPC: [https://cloud.ibm.com/docs/vpc](https://cloud.ibm.com/docs/vpc)
- IBM Cloud Backup and Recovery, supported sources: [https://cloud.ibm.com/docs/backup-recovery](https://cloud.ibm.com/docs/backup-recovery)
