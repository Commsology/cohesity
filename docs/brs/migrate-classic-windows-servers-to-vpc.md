# Migrate Classic Windows files to VPC with IBM Cloud BRS

Copy the files and a folder ACL of a Classic Windows server to a VPC Windows server with IBM's migration tool, then check every file by SHA-256 and the ACL.

By the end of this tutorial you will have:

- a Classic Windows source with 504 test files (92 MB) on its `D:` drive, and a VPC Windows target with a new `E:` drive;
- a finished apply of the migration tool that copied the files to `E:\data`;
- a check that every file matches by SHA-256 and that the access control list (ACL) of one folder matches;
- the hand fix for a backup agent install that hangs on Windows.

This tutorial changes the Linux run only where Windows differs. [Migrate Classic Linux files to VPC with IBM Cloud BRS](migrate-classic-servers-to-vpc-with-the-migration-tool.md) holds the Tool server, the network rules and the clean-up. [Repeat or restart a Classic-to-VPC migration with BRS](repeat-and-restart-a-classic-to-vpc-migration.md) shows what a second run does.

![Diagram of the Windows migration: a Windows source on Classic reaches a Classic connector server, which reaches a VPC connector server, which reaches the instance. The instance restores to the Windows target in the VPC. The Tool server on Classic starts the run.](images/migrate-windows.drawio.svg)

[Download the editable diagram](images/migrate-windows.drawio.svg). Bold items are created by the tool. The grey Tool server is built before the tool starts. Callout 1 is the Windows source and its `D:` drive (steps 1 and 2). Callout 2 is the Classic connector server and callout 3 the VPC connector server (steps 3 and 4). Callout 4 is the Windows target and its `E:` drive (steps 1 and 4). Callout 5 is the instance, which runs one backup and one restore (step 4).
<!-- ev: diagram -->

## Before you begin

- You finished the setup of the Linux page: the Tool server, the Transit Gateway, the instance, the private endpoint and the security groups, and the tool at tag `v5.0.0`.
- The rules of the Linux page are in place: TCP 443 and 22 from the Classic subnet and TCP 443 from the VPC subnet on the connector group, and TCP 443 and 29991 from the connector group on the private endpoint's group.
- You have the IBM Cloud API key in `IC_API_KEY`, and an SSH key for the target.

The steps use these placeholders. Replace each one once and keep the value.

- `<VLAN_ID>` is the ID of the private VLAN of the Classic servers.
- `<KEY_ID>` is the ID of your SSH key in Classic.
- `<CLASSIC_SUBNET>` is the private subnet of the Classic servers.
- `<TARGET_SG>` is the security group of the target.
- `<DOMAIN>` is a domain name for the Classic server.

## Terms used in this tutorial

- **Tool server, connector server, source, target:** as in the Linux page. The tool runs on the Tool server and creates the connector servers.
- **ACL:** access control list. It lists who may read, change or run a file or folder.
- **WinRM:** Windows Remote Management. The tool and the connector run commands on Windows servers through it, over HTTPS on port 5986.
- **Terraform workspace:** a separate state inside one Terraform folder. A second run in its own workspace leaves the first run's state alone.
- **`icacls`:** the Windows command that shows and sets ACLs.
- **Mount point:** the place the tool reads from or writes to. For Windows it is a whole drive, written `/D/` for `D:`.

## Step 1: Create the Windows source and target

Create the Windows source on Classic with a private address only, on the same VLAN as the Linux source. Create the target in the VPC with the user data that installs OpenSSH, sets the Administrator password and runs IBM's `windows-setup.ps1`. That script opens WinRM over HTTPS on port 5986 and sets up an SMB share. Windows servers bill a licence by the hour on top of the server. The figure was not checked.

```bash
ibmcloud sl vs create -H mig-win-src -D <DOMAIN> -c 2 -m 8192 -d fra02 -o WIN_2022-STD_64 --billing hourly --private --vlan-private <VLAN_ID> --disk 100 -k <KEY_ID> -f
ibmcloud is instance-create mig-win-tgt <VPC> eu-de-1 bx2-2x8 <SUBNET> \
  --image ibm-windows-server-2022-full-standard-amd64-41 --keys <VPC_KEY> --sgs <TARGET_SG> \
  --user-data @userdata-tgt.ps1 --resource-group-name <RESOURCE_GROUP>
```

`<VPC>`, `<SUBNET>`, `<VPC_KEY>` and `<RESOURCE_GROUP>` are the names of your VPC, its subnet, the VPC SSH key and the resource group. The source was Windows Server 2022 Standard with 2 vCPU, 8 GB and a 100 GB boot disk. It held its data on `D:`, a 2 GB drive. WinRM over HTTPS on port 5986 was already open with Basic login. The Administrator password comes from `ibmcloud sl vs credentials <ID>`. The target answered SSH and WinRM about 5 minutes after creation.

Attach a 20 GB volume to the target. The drive letter `D:` is taken by the configuration disk, so the new volume becomes `E:`.

```bash
ibmcloud is volume-create mig-win-tgt-data general-purpose eu-de-1 --capacity 20 --resource-group-name <RESOURCE_GROUP>
ibmcloud is instance-volume-attachment-add data mig-win-tgt mig-win-tgt-data --auto-delete false
```

Format it on the target with PowerShell. `<N>` is the disk number that `Get-Disk` shows for the new disk (it was 3).

```powershell
New-Partition -DiskNumber <N> -DriveLetter E -UseMaximumSize | Out-Null
Format-Volume -DriveLetter E -FileSystem NTFS -NewFileSystemLabel migdata -Confirm:$false
New-Item -ItemType Directory -Force E:\data | Out-Null
```

`Get-Volume -DriveLetter E` shows the drive. Initialising the disk and then creating the partition with `New-Partition -DriveLetter D` failed with "StorageWMI 42002" and left a 16 MB reserved partition. The `New-Partition` call in this step, without `Initialize-Disk`, worked.

## Step 2: Create the test data and the check files

Put test data on the source, then save the checksums and the ACLs before the run. The tool moves whole drives, so the data goes on `D:`. A folder on `C:` was not tested. Run the commands on the source through WinRM.

```powershell
New-Item -ItemType Directory -Force D:\data\docs,D:\data\big,D:\data\restricted | Out-Null
icacls D:\data\restricted /inheritance:r /grant "Administrators:(OI)(CI)F" /grant "SYSTEM:(OI)(CI)F" /grant "BUILTIN\Users:(OI)(CI)R"
Get-ChildItem D:\data -Recurse -File | Sort-Object FullName | ForEach-Object { "{0}  {1}" -f (Get-FileHash $_.FullName -Algorithm SHA256).Hash,$_.FullName } | Set-Content C:\manifest-before.txt
icacls D:\data /save C:\acl-before.txt /t /c
```

Create 500 files of 4 KB in `D:\data\docs`, 3 files of 30 MB of random bytes in `D:\data\big`, and one small file in `D:\data\restricted`, before the third command. The `icacls` command on `restricted` removes inheritance and grants Administrators and SYSTEM full control and Users read access. The set held 504 files, 92 MB.

## Step 3: Open the Windows ports and write the variables

Windows needs more ports than Linux. On the target's security group, allow TCP 135, 445, 5985 and 5986 from the Classic subnet. Also add TCP 443 and 29991 on the private endpoint's group and TCP 443 and 50051 on the target's group from the VPC subnet, so the connectors reach them.

```bash
for p in 135 445 5985 5986; do ibmcloud is security-group-rule-add <TARGET_SG> inbound tcp --port-min $p --port-max $p --remote <CLASSIC_SUBNET>; done
```

Use a new Terraform workspace and a new migration name for the Windows run. The workspace keeps the Linux state as it is. The new name makes the tool create new connectors for this run.

```bash
terraform workspace new windows
```

Copy the Linux variables file and set these values: `migration_id` to a new name, `classic_os_type` and `target_os_type` to `windows`, `classic_vsi_username` and `target_vsi_username` to `Administrator`, and the passwords in the file only, with mode 600 and never in a repository. Write the mount points as `/D/` for the source and `/E/` for the target. A path such as `E:\` makes the plan fail with `All mount points must be absolute paths starting with '/'`. The source `/D/` means the whole drive.

`terraform plan` with the file ends with a `Plan:` line that lists the resources to add. Save the plan and apply it as in the Linux page.

## Step 4: Apply, and install the agent by hand if it hangs

Apply the plan. The Windows run created the connectors, installed the agent on the source, registered both servers, made the protection group, ran one backup and ran one restore. The apply ended with `Apply complete! Resources: 11 added, 0 changed, 0 destroyed.` The restore step took 1 min 1 s.

The agent install on the source can hang. The apply then reports it as passed, and the source registration fails with `Cohesity agent on host <SRC_IP> cannot be reached ... ports tried: 50051,21213`. Check on the source:

```powershell
Get-Content C:\Windows\Temp\vpc-migration-helper.log
```

The helper log ends with "Installer still running after 5 minutes - continuing anyway" and then "Service not found yet" twelve times. No `CohesityAgent` service exists. Install the agent by hand from the file the tool copied, then restart the server:

```powershell
Start-Process C:\Windows\Temp\cohesity-agent.exe -ArgumentList '/VERYSILENT','/SUPPRESSMSGBOXES','/NORESTART','/LOG=C:\Windows\Temp\cohesity-inno.log' -Wait
Get-Service CohesityAgent
Restart-Computer -Force
```

`Get-Service` shows `Running`. After the restart, apply the plan again. The second apply passed.

An apply can also fail at the agent install with `failed to get IAM access token ... context deadline exceeded`. A test a few minutes later reached the same address in 0.6 s, so apply again.

## Step 5: Check the data

The tool does not compare the copy. Compare it with the manifest. The restore puts the top-level folders of `D:` under `E:\`, so the data is in `E:\data`. Run on the target:

```powershell
$ok=0;$bad=0;$missing=0
Get-Content C:\manifest-before.txt | ForEach-Object {
  $h,$p = $_ -split '  ',2; $p = $p -replace '^D:\\','E:\'
  if (Test-Path $p) { if ((Get-FileHash $p -Algorithm SHA256).Hash -eq $h) {$ok++} else {$bad++} } else {$missing++}
}
"ok=$ok bad=$bad missing=$missing"
icacls E:\data\restricted
```

Copy `C:\manifest-before.txt` from the source to `C:\` on the target first. The output line is `ok=504 bad=0 missing=0`. Table 1 shows the result.

| Check | Source | Target | Result |
|---|---|---|---|
| Files | 504 | 504 | match |
| SHA-256 of every file | manifest | recomputed | 0 differences |
| ACL on `restricted` | Administrators full, SYSTEM full, Users read, no inheritance | same | same |

Table 1. Comparison of source and target.

## Next steps

Remove the tool's resources as in the Linux page. The clean-up of a Windows run, and what `terraform destroy` removes in it, was not tested. Delete the Windows source, the target and its volume, the two connector servers, the extra security group rules, and the variables file, which holds both Windows passwords.

- [Repeat or restart a Classic-to-VPC migration with BRS](repeat-and-restart-a-classic-to-vpc-migration.md) shows what the tool does on a second run.
- [Assess the Classic-to-VPC migration tool](assess-the-classic-to-vpc-migration-tool.md) lists the supported Windows versions and the limits.

## Where these come from

- IBM `brs-classic-to-vpc-migration-releases`, tag `v5.0.0`: its README, `windows-setup.ps1` and Terraform files.
- Getting started with IBM Cloud Backup and Recovery: [https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery](https://cloud.ibm.com/docs/backup-recovery?topic=backup-recovery-getting-started-backup-recovery)
