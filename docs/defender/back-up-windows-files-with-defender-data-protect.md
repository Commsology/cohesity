# Back up Windows files with Defender Data Protect

Create a Windows Server 2022 source with SSH, install the Data Protect agent, register the server, create a file group for `C:\data` and run the first backup.

By the end of this tutorial you will have:

- a Windows Server 2022 server with 503 test files (92 MB) in `C:\data` and a manifest of their hashes;
- the Data Protect agent running on the server, which has been restarted once;
- the server registered as a source, and a paused file group for `C:\data`;
- a finished first backup.

This tutorial uses a separate Windows server, so that the Data Protect agent does not meet another backup agent on the same server. It does not restore anything. [Restore Windows files with Defender Data Protect](restore-windows-files-with-defender-data-protect.md) does.

![A Windows source server with 503 files in C:\data (1) sends them, through the agent, to the file group d4b-win-data and the policy local-daily on the Data Protect cluster (2).](images/back-up-windows.drawio.svg)

[Download the editable diagram](images/back-up-windows.drawio.svg). The grey frame is the cluster built earlier. Bold labels are created in this tutorial.

1. The Windows server with its test data, agent and registration (steps 1 to 4).
2. The file group and the first run (steps 5 and 6).

## Before you begin

- You finished [Install Data Protect on a bare metal KVM server](install-data-protect-on-a-bare-metal-kvm-server.md) and [Back up Linux files with Defender Data Protect](back-up-linux-files-with-defender-data-protect.md). The cluster answers at `<CLUSTER>`, `T` holds an access token, and the policy `local-daily` from step 4 of the Linux tutorial exists. Its ID is `<POLICY_ID>`.
- The VPC has a subnet with a public gateway. The server installs a Windows feature from the internet when it first starts. The cluster's own subnet had no public gateway, so the server went in a different subnet. The cluster must be reachable from the server's subnet.
- The placeholders are `<VPC_NAME>`, `<ZONE>`, `<SUBNET_NAME>`, `<SG_NAME>` and `<RESOURCE_GROUP>`.
- A Windows server bills a Windows licence by the hour on top of the server. Look up the figure in the IBM Cloud catalog before you leave the server running.

## Terms used in this tutorial

- **Source:** a server that you register with the cluster. The agent on it reads the data.
- **Agent:** software on the source server. The cluster serves the Windows agent as an installer of about 22 MB.
- **OpenSSH server:** the Windows feature that lets you run commands over SSH instead of RDP or WinRM.
- **User data:** a script that runs when a server first starts.
- **SYSTEM scheduled task:** a Windows task that runs as the `SYSTEM` account. The agent installer needs this account's session.
- **File group:** a protection group that backs up the files under the paths you name. The Windows path `C:\data` is written `/C/data`.
- **Manifest:** a file that lists a SHA-256 hash for every file. The restore tutorial compares restored files with it.

## Step 1: Create the Windows server with SSH on

A Windows server does not accept an `ed25519` key, so make an RSA key. Then create the server with a user-data script. On first start the script installs the OpenSSH server, makes PowerShell its shell, opens port 22 and adds your public key for the `Administrator` account.

```bash
ssh-keygen -q -t rsa -b 4096 -N "" -C <KEY_NAME> -f ~/.ssh/<KEY_NAME>
ibmcloud is key-create <KEY_NAME> @$HOME/.ssh/<KEY_NAME>.pub --resource-group-name <RESOURCE_GROUP>
ibmcloud is instance-create <WIN_NAME> <VPC_NAME> <ZONE> bx2-2x8 <SUBNET_NAME> \
  --image <WINDOWS_IMAGE> --keys <KEY_NAME> --sgs <SG_NAME> --user-data @userdata.ps1 --resource-group-name <RESOURCE_GROUP>
```

`<WINDOWS_IMAGE>` is a Windows Server 2022 Standard image from `ibmcloud is images`. Save this as `userdata.ps1`, with your public key in place of `<PUBLIC_KEY>`:

```powershell
#ps1_sysnative
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Set-Service -Name sshd -StartupType Automatic
Start-Service sshd
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
New-NetFirewallRule -Name sshd -DisplayName OpenSSH -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22 -ErrorAction SilentlyContinue
Set-Content -Path C:\ProgramData\ssh\administrators_authorized_keys -Value '<PUBLIC_KEY>'
icacls C:\ProgramData\ssh\administrators_authorized_keys /inheritance:r /grant "Administrators:F" /grant "SYSTEM:F"
Restart-Service sshd
```

SSH answered about 5 minutes 38 seconds after the create. Check it with the `ssh` command in this step. The login is `Administrator` with your key: the IBM-generated password is not needed. Use `scp` to copy files and `powershell -NoProfile -File C:\<script>.ps1` to run scripts. Put PowerShell code in a file and copy it, because a command typed in your workstation shell loses `$_` and braces.

```bash
ssh -i ~/.ssh/<KEY_NAME> -o IdentitiesOnly=yes Administrator@<WIN_IP> hostname
```

The command printed the server's host name. `<WIN_IP>` is the server's address.

## Step 2: Create the test data

Run this script, `testdata.ps1`, on the server. It writes 500 files of 4 KB and 3 files of 30 MB, then a SHA-256 list.

```powershell
New-Item -ItemType Directory -Force C:\data\docs,C:\data\big | Out-Null
$rng=[System.Security.Cryptography.RandomNumberGenerator]::Create()
1..500 | ForEach-Object { $b=New-Object byte[] 3072; $rng.GetBytes($b); [IO.File]::WriteAllText("C:\data\docs\f$_.txt",[Convert]::ToBase64String($b)) }
1..3 | ForEach-Object { $b=New-Object byte[] (30MB); $rng.GetBytes($b); [IO.File]::WriteAllBytes("C:\data\big\b$_.bin",$b) }
Get-ChildItem C:\data -Recurse -File | Sort-Object FullName | ForEach-Object { "{0}  {1}" -f (Get-FileHash $_.FullName -Algorithm SHA256).Hash,$_.FullName } | Set-Content C:\manifest-before.txt
```

The script took 16 seconds. It made 503 files, 96,419,840 bytes (92 MB), and `C:\manifest-before.txt`.

## Step 3: Download and install the agent

The cluster serves the Windows installer, 21,896,312 bytes. Leave `pkgType` out of the URL: a request with `pkgType=kExe` failed with "Invalid Linux Package Type kExe". Check the size before you copy the file. One download stopped at 7,700,480 bytes with HTTP 200, and its installer hung without a log. Run the installer as a `SYSTEM` scheduled task. Run directly over SSH, the installer waited for a dialog that never appeared, with the `/?` option and with `/S`.

```bash
curl -sk -H "Authorization: Bearer $T" -o cohesity-win-agent.exe "https://<CLUSTER>/irisservices/api/v1/public/physicalAgents/download?hostType=kWindows"
scp cohesity-win-agent.exe Administrator@<WIN_IP>:C:/
```

Save this line as `C:\inst-da.ps1` on the server. It runs the installer silently (`/VERYSILENT`), without a restart (`/NORESTART`), writes a log to `C:\da-install.log` and waits for the installer to finish.

```powershell
Start-Process C:\cohesity-win-agent.exe -ArgumentList "/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /LOG=C:\da-install.log" -Wait
```

Then register the script as a task under `SYSTEM` and start it:

```powershell
Register-ScheduledTask -TaskName da-inst -Action (New-ScheduledTaskAction -Execute powershell.exe -Argument "-NoProfile -File C:\inst-da.ps1") -User SYSTEM -RunLevel Highest
Start-ScheduledTask -TaskName da-inst
```

After 16 seconds the exit code was 0, the service `CohesityAgent` was running and port 50051 was listening. The install log says "Need to restart Windows? Yes".

## Step 4: Register the server and restart it

Register the server as a `kPhysical` source. Then restart it, because the agent waits for a restart before it supports file backups. A group made before the restart failed with HTTP 403 and "Agent running on one or more following hosts does not support Windows file-based backups ... Please check for incomplete registration". The registration was complete. After the restart, refresh the source.

```bash
curl -sk -X POST "https://<CLUSTER>/irisservices/api/v1/public/protectionSources/register" -H "Authorization: Bearer $T" -H 'Content-Type: application/json' \
  -d '{"environment":"kPhysical","endpoint":"<WIN_IP>","hostType":"kWindows","physicalType":"kHost"}'
ssh -i ~/.ssh/<KEY_NAME> Administrator@<WIN_IP> "shutdown /r /t 5"
curl -sk -X POST "https://<CLUSTER>/irisservices/api/v1/public/protectionSources/refresh/<SOURCE_ID>" -H "Authorization: Bearer $T"
```

The registration returned a source ID, `<SOURCE_ID>`, and the name "Windows Server 2022 Standard". The agent service was back 72 seconds after the restart. Run the refresh after that. It returned HTTP 204.

## Step 5: Create the file group

Create a paused file group on `/C/data`, with the policy `local-daily` and the cluster's storage domain with ID 2, and indexing on.

```bash
curl -sk -X POST "https://<CLUSTER>/v2/data-protect/protection-groups" -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d '{
 "name":"d4b-win-data","policyId":"<POLICY_ID>","storageDomainId":2,"environment":"kPhysical","isPaused":true,
 "physicalParams":{"protectionType":"kFile","fileProtectionTypeParams":{"indexingPolicy":{"enableIndexing":true,"includePaths":["/C/data"],"excludePaths":[]},
 "objects":[{"id":<SOURCE_ID>,"filePaths":[{"includedPath":"/C/data","skipNestedVolumes":true}]}]}}}'
```

The reply carried the group ID in the form `<CLUSTER_ID>:<INCARNATION_ID>:<NUMBER>`, and the group was paused. Its last number is `<JOB_ID>` in step 6.

## Step 6: Run the first backup

Start the group with the v1 run call. The run is a normal backup, `kRegular`.

```bash
curl -sk -X POST "https://<CLUSTER>/irisservices/api/v1/public/protectionJobs/run/<JOB_ID>" -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d '{"runType":"kRegular"}'
```

The call returned HTTP 204. The run succeeded in 12 seconds. It read 96,419,840 bytes and wrote 96,163,435. The data is random, so it compresses little.

## Next steps

Keep the server and `C:\manifest-before.txt` for the restore tutorial. Delete the server when you no longer need it.

- [Restore Windows files with Defender Data Protect](restore-windows-files-with-defender-data-protect.md) removes files from this server and restores them from the backup.
- [Back up SQL Server with Defender Data Protect](back-up-sql-server-with-defender-data-protect.md) adds SQL Server to this server.

## Where these come from

- IBM Storage Defender Data Protect guide: [https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf](https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf)
