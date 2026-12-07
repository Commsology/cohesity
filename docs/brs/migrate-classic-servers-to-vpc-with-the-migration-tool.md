# Migrate Classic Linux files to VPC with IBM Cloud BRS

Copy the files of a Classic Linux server to a VPC server with IBM's migration tool, which runs one backup and one restore, then check the copy.

![A Tool server runs IBM migration tool, which backs up a Classic server through the instance and restores the files to a VPC server.](images/migrate-classic-servers-to-vpc-with-the-migration-tool.drawio.svg)

[Download the editable diagram](images/migrate-classic-servers-to-vpc-with-the-migration-tool.drawio.svg). Bold labels are what this page creates. Callout 1 is Classic source server. Callout 2 is tool server migration tool. Callout 3 is vPC server restored copy.

By the end of this tutorial you will have:

- a Tool server on Classic that runs IBM's migration tool, and a Classic source server with test data;
- a plan and a finished apply of the tool that copied 507 files from the Classic source to a VPC target server;
- a check of the copy against a list of SHA-256 checksums, file modes, owners and a hard-linked pair;
- the migration visible in the Backup and Recovery console, with its connections, protection group, run and recovery;
- the list of what the tool leaves behind after `terraform destroy`.

This tutorial moves Linux files only. [Migrate Classic Windows servers to VPC with IBM Cloud BRS](migrate-classic-windows-servers-to-vpc.md) moves Windows files. [Repeat or restart a Classic-to-VPC migration with BRS](repeat-and-restart-a-classic-to-vpc-migration.md) shows what a second run does.

## Before you begin

- You have an IBM Cloud Backup and Recovery instance. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) creates one.
- A VPC with a subnet, a security group and a VPC server (the target) exists, in the same region as the instance. A new 20 GB volume is attached to the target, formatted as ext4 and mounted on `/mnt/mig`. The tool does not format or mount anything.
- A Transit Gateway joins the Classic network and the VPC. It has a Classic connection and a connection to the VPC.
- A private endpoint (VPE) for the instance already exists in the VPC. [Reach IBM Cloud Backup and Recovery over a private endpoint](reach-the-service-over-a-private-endpoint.md) creates one.
- The `ibmcloud` CLI is signed in with the `infrastructure-service` and the Classic infrastructure plug-ins, and an API key is in the environment variable `IC_API_KEY`.
- You have the public IP address of your laptop, an SSH key registered in Classic, and a copy of the IBM tool at tag `v5.0.0`.

The steps use these placeholders. Replace each one once and keep the value.

- `<KEY_ID>` is the ID of your SSH key in Classic.
- `<LAPTOP_PUBLIC_IP>` is the public address of your laptop.
- `<CLASSIC_SUBNET>` is the private subnet of the Classic servers, for example `10.134.222.0/26`.
- `<TOOL_VSI_ID>` is the ID of the Tool server.
- `<TOOL_IP>`, `<SRC_IP>` and `<TGT_IP>` are the addresses of the Tool server, the source and the target.
- `<BRS_GUID>` is the GUID of the instance and `<TENANT_ID>` its tenant ID.

## Terms used in this tutorial

- **Migration tool:** the IBM repository `brs-classic-to-vpc-migration-releases`. It is a Terraform toolkit that moves the files and folders of a Classic server to a VPC server. It does not clone the operating system.
- **Tool server:** a small Classic Ubuntu server on which you run the tool. It holds the Terraform state and the variables file.
- **Source and target:** the Classic server that holds the files, and the VPC server that receives them.
- **Connector server:** a Data Source Connector, a virtual server that the tool creates in the VPC for each side. It carries data between the agents and the service.
- **Data source connection:** the object in the instance that groups a connector with the sources behind it. The tool makes one for the Classic side and one for the VPC side.
- **Backup agent:** software the tool installs on the source and on the target. It reads and writes the files.
- **Transit Gateway:** the IBM Cloud service that routes between Classic and the VPC. The tool does not create it here.
- **Private endpoint (VPE):** a private address in your VPC for the instance. The connector reaches the service through it.
- **Connector group:** in this tutorial, the security group of the connector servers. The tool gives them the default security group of the VPC.
- **Terraform plan and apply:** the plan lists what the tool will create. The apply creates it. The plan is saved to a file so that the apply runs exactly that plan.
- **SHA-256 checksum:** a fixed-length value computed from a file's content. Equal values mean equal content.
- **Hard link:** two names for one file on disk.

## Why the tool is a backup and a restore

The copy is a normal Backup and Recovery file backup of the source followed by a restore onto the target. The tool prepares what surrounds it: connectors, connections, a policy, agents and registrations. It runs one backup, once. It does not compare the copy with the source, so step 6 does.

## Step 1: Create the Tool server and the source on Classic

Create two Classic servers in the same data center. The Tool server has a public address so that you can reach it. The source has a private address only. A Classic security group limits public SSH on the Tool server to your laptop.

The Tool server and the source were `fra02` servers with 2 vCPU, 4 GB and Ubuntu 24.04. The source held 507 files (95 MB), a hard-linked pair, and files with mode 600 and 750 and another owner. Save a SHA-256 manifest and a mode list on the source before the run. The manifest is `/root/manifest-before.sha256`.

```bash
ibmcloud sl vs create -H mig-tool -D <DOMAIN> -c 2 -m 4096 -d fra02 -o UBUNTU_24_64 --billing hourly -k <KEY_ID> --disk 25 -f
ibmcloud sl vs create -H mig-src -D <DOMAIN> -c 2 -m 4096 -d fra02 -o UBUNTU_24_64 --billing hourly -k <KEY_ID> --disk 25 --private -f
ibmcloud sl securitygroup create -n mig-tool-laptop-only
ibmcloud sl securitygroup rule-add <SG> -d ingress -p tcp -m 22 -M 22 -r <LAPTOP_PUBLIC_IP>/32
ibmcloud sl securitygroup rule-add <SG> -d egress -e IPv4
ibmcloud sl securitygroup interface-add <SG> -s <TOOL_VSI_ID> -i public
```

`<DOMAIN>` is a domain name for the Classic servers. `<SG>` is the ID of the new security group. The CLI refuses to attach the group with the message "active transactions" until provisioning ends. Retry every 20 seconds. The attach worked about 4 minutes after the order. Until then the public SSH port is open to the internet, and only key login works.

When both servers are active, `ibmcloud sl vs list` shows them with their addresses.

## Step 2: Open the network ports

The tool's own document names only TCP 50051 as a port to open. A run needs more rules. Add them before the first apply. If you add them afterwards, the apply stops at the step that needs them, and a second apply is needed.

- On the VPC security group of the target (the lab group): TCP 22 and TCP 50051 from the Classic subnet, and TCP 50051 from the connector group.
- On the connector group: TCP 443 and TCP 22 from the Classic subnet, and TCP 443 from the VPC subnet.
- On the security group of the private endpoint: TCP 443 and TCP 29991 from the connector group.

TCP 50051 is the port of the backup agent. TCP 443 is the connector's own API. TCP 29991 is the data connection to the service. The tool gives the connector servers the default security group of the VPC, so that group is the connector group and you can add all the rules first.

```bash
ibmcloud is security-group-rule-add <TARGET_SG> inbound tcp --port-min 22 --port-max 22 --remote <CLASSIC_SUBNET>
ibmcloud is security-group-rule-add <TARGET_SG> inbound tcp --port-min 50051 --port-max 50051 --remote <CLASSIC_SUBNET>
```

`<TARGET_SG>` is the security group of the target. Repeat the command for each rule in the three bullets before it, with the matching group, port and source. The Tool server then reaches the target by SSH through the Transit Gateway.

## Step 3: Install the tool on the Tool server

Get the IBM repository `brs-classic-to-vpc-migration-releases` at tag `v5.0.0` from IBM. It is not published with these pages. On a computer that holds it, pack it with `tar -czf mig-repo.tgz brs-classic-to-vpc-migration-releases`. Copy the archive to the Tool server, unpack it and run the setup script. The Tool server could not fetch the tool directly, so the archive was copied over.

```bash
scp mig-repo.tgz root@<TOOL_IP>:/tmp/
ssh root@<TOOL_IP> 'mkdir -p /opt/migration && tar -xzf /tmp/mig-repo.tgz -C /opt/migration && git config --global --add safe.directory /opt/migration/brs-classic-to-vpc-migration-releases && cd /opt/migration/brs-classic-to-vpc-migration-releases && ./scripts/setup_classic_vsi.sh'
```

The script takes about 3 minutes. It installs Terraform 1.7.5 and the `ibmcloud` CLI with four plug-ins.

## Step 4: Write the variables file and plan

The tool reads its settings from `terraforminput.auto.tfvars.json`. Its helper `generate_tfvars.sh` asks questions at a terminal. The same JSON can be written by hand. The file names one source, one target, `vsi_mode` `existing`, a `volume_mappings` entry from `/data` to `/mnt/mig`, the existing VPC, subnet, security group, Transit Gateway with both connection IDs, and the existing instance.

Two settings matter:

- `brs_vpe_name` is the name of the private endpoint that your VPC already has. When it is empty, the tool tries to create one and fails with HTTP 409 "An endpoint gateway already exists for this service".
- `volume_mode` is `existing` by default. The destination must be mounted before you start. The tool's documents ask for a Secrets Manager secret, but no variable or script uses one, so none is needed.

The IBM Cloud API key goes in through the environment, never into a file. The plan is saved to a file.

```bash
printf '%s' "$IC_API_KEY" | ssh root@<TOOL_IP> 'read -r K; export TF_VAR_ibmcloud_api_key="$K"; cd /opt/migration/brs-classic-to-vpc-migration-releases/terraform && terraform init && terraform plan -var-file=../scripts/terraforminput.auto.tfvars.json -out=/root/mig.plan'
```

The output ends with the line `Plan: 29 to add, 0 to change, 0 to destroy.` The count was 30 on a run that also created the private endpoint.

## Step 5: Apply the plan

Apply the saved plan in the background, so that a dropped SSH session does not stop it. The apply creates the policy, two data source connections, two connector servers, agents on both servers, the registrations, the protection group, one backup and one restore.

```bash
cd /opt/migration/brs-classic-to-vpc-migration-releases/terraform
nohup terraform apply -no-color -auto-approve /root/mig.plan > /root/tf-apply.log 2>&1 < /dev/null &
```

Export `TF_VAR_ibmcloud_api_key` in the same shell first, as in step 4. Read `/root/tf-apply.log` until it ends with `Apply complete! Resources: 29 added, 0 changed, 0 destroyed.` The whole apply took about 15 minutes. Table 1 shows the parts.

| Part | Duration |
|---|---|
| Two connector servers created | 15 s |
| Agents installed on source and target | 41 s and 47 s |
| Connector registration and health check | 13 s and 12 s; about 1 min 46 s each |
| Backup | 1 min 39 s, 97,484,800 bytes read |
| Restore | 32 s |

Table 1. Durations of an apply that had all the rules of step 2 in place.

A first backup in an earlier run took 11 min 50 s for the same data. The tool waits a fixed 2 minutes after the target registers, and 1 minute for snapshot metadata.

If an apply stops, read the message. These stops were seen when a rule from step 2 was missing:

- `Process exited with status 1` at the connector registration, with the output hidden because it holds a secret: the connector's TCP 443 is closed to the Classic source.
- `WARNING: VPC connector health check timeout. Continuing...` followed by exit 1: the private endpoint's security group does not allow TCP 443 and 29991 from the connector group, so the connector never shows as connected.
- `Failed to connect to <TGT_IP> ... cannot be reached due to transport error` at the target: TCP 50051 from the connector group is closed.

Add the rule, then plan and apply again.

## Step 6: Check the copy

The tool never compares the copy with the source. Compare with the manifest made on the source. Run the commands from your laptop, jumping through the Tool server.

```bash
ssh -J root@<TOOL_IP> root@<SRC_IP> 'cat /root/manifest-before.sha256' > m.sha
scp -J root@<TOOL_IP> m.sha ubuntu@<TGT_IP>:/tmp/m.sha
ssh -J root@<TOOL_IP> ubuntu@<TGT_IP> 'sed "s#  /data/#  /mnt/mig/data/#" /tmp/m.sha | sudo sha256sum -c - | grep -vc ": OK$"'
```

The last command prints `0`. No file differs. To compare modes and owners, list them on both servers and compare:

```bash
ssh -J root@<TOOL_IP> ubuntu@<TGT_IP> 'sudo find /mnt/mig/data -type f -printf "%p %m %u\n" | sed "s#/mnt/mig##" | sort' > modes-tgt.txt
ssh -J root@<TOOL_IP> ubuntu@<TGT_IP> 'sudo find /mnt/mig/data -type f -links +1 -printf "%i %n %p\n"'
```

Compare `modes-tgt.txt` with the sorted mode list that you saved on the source. There is no difference. The second command lists the hard-linked pair with one inode and 2 links. Table 2 shows the result.

| Check | Source | Target | Result |
|---|---|---|---|
| Files | 507 | 507 | match |
| SHA-256 of every file | manifest | recomputed | 0 differences |
| Mode and owner of every file | list | list | 0 differences |
| Hard-linked pair `links/orig.bin` and `links/hard.bin` | one inode, 2 links | one inode, 2 links, 1 MiB each | kept, not empty |

Table 2. Comparison of source and target.

The file that another user owned kept its numeric owner, 1001. It shows as `1001` on the target because that user does not exist there.

## Step 7: See the migration in the console

The tool has no console of its own. The migration is a normal backup and restore, so the Backup and Recovery console shows it.

1. Open **System > Data Source Connections**. The tool's two connections, `migration-data_source_connection-classic-<time>` and `...-vpc-<time>`, each show 1 source and 1 connector, healthy.

   ![Data Source Connections: the tool's classic and vpc connections, each 1 source and 1 connector, healthy](../../ibm-brs/tutorials/images/M1-1-connections.png)

2. Open **Data Protection > Protection**. The group `classic-to-vpc-protection-group-<time>` has the type Physical Files and the policy `migration-policy-recovery-<time>`, which runs daily and keeps a backup one week. The group is not paused. It keeps backing up the Classic server every day until you pause or delete it.

   ![Protection: classic-to-vpc-protection-group, Physical Files, policy migration-policy-recovery, not paused](../../ibm-brs/tutorials/images/M1-2-group.png)

3. Open the group and its run. The run has one object, status Succeeded, 1 min 39 s, 93 MiB read, 512 of 512 entities (files and folders), and an expiry one week later.

   ![Run Details: Succeeded, 1 object, 1m 39s, 93 MiB read, 512 of 512 entities](../../ibm-brs/tutorials/images/M1-3-run.png)

4. Open **Data Protection > Recoveries**. The restore is listed as `classic-to-vpc-protection-group-recovery-<Classic server ID>-data`, Succeeded, 23 s.

   ![Recoveries: classic-to-vpc-protection-group-recovery, Succeeded, 23s](../../ibm-brs/tutorials/images/M1-4-recovery.png)

5. Open **System > Health**. Two critical alerts named `DataSourceConnectorUpgradeFailed`, one for each connector, repeat every 15 minutes. The tool builds the connectors from a fixed image, release 7.2.18. The service tries to upgrade them and fails with "Not enough free disk space ... Required: 4518 MB, Available: 3990 MB". The backup and the restore worked on 7.2.18.

   ![Health, Alerts: two critical DataSourceConnectorUpgradeFailed alerts](../../ibm-brs/tutorials/images/M1-5-upgrade-alerts.png)

## Step 8: Remove the tool's resources

Run `terraform destroy` on the Tool server, with the same variables. Then delete by hand what the tool did not create. First delete the variables file on the Tool server, because it holds an API key.

- `terraform destroy` destroyed 28 resources without an error.
- It does not delete the protection group's snapshot. The group stays in the instance, renamed `_DELETED_classic-to-vpc-protection-group-<time>`, with its snapshot until the snapshot expires, one week after the backup. It does not show on the **Protection** page. Deleting the instance removes it.
- It leaves the agents on the source and the target.
- Delete by hand: the Tool server and the source (cancel them; Classic reclaims them), the target and its volume, the Classic security group and SSH key, and the rules you added in step 2.

## Next steps

- [Migrate Classic Windows servers to VPC with IBM Cloud BRS](migrate-classic-windows-servers-to-vpc.md) runs the same tool for Windows files.
- [Repeat or restart a Classic-to-VPC migration with BRS](repeat-and-restart-a-classic-to-vpc-migration.md) shows what the tool does on a second run and after a crash.
- [Assess the Classic-to-VPC migration tool](assess-the-classic-to-vpc-migration-tool.md) lists what the tool supports and its limits.

## Where these come from

- IBM `brs-classic-to-vpc-migration-releases`, tag `v5.0.0`: its README, `Networking.md` and Terraform files.
- Getting started with IBM Cloud Backup and Recovery: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
