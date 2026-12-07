# Create a Windows Server with SSH and test data for backups

Create a Windows Server 2022 server in the lab VPC with SSH enabled from the first boot, then fill it with 503 known files and a checksum list.

By the end of this tutorial you will have:

- an RSA SSH key, registered in the VPC, because Windows servers do not accept ed25519 keys;
- a Windows Server 2022 Standard server that accepts SSH logins as `Administrator` from the first boot;
- 503 test files in `C:\data`, 92 MB in all, and a checksum list, `C:\manifest-before.txt`;
- a script that compares the files against the list after a restore.

The server is a backup source for Windows file backups. [Install SQL Server 2022 with a test database for backups](install-sql-server-with-a-test-database.md) adds a database to it.

![The Windows server cohesity-lab-win-src is created in the subnet cohesity-lab of the VPC cohesity-lab-vpc, in zone eu-de-1, with the key cohesity-lab-rsa and user data that installs OpenSSH. Your computer connects over SSH.](images/create-a-windows-server.drawio.svg)

[Download the editable diagram](images/create-a-windows-server.drawio.svg). Bold labels are created in this tutorial. Grey labels were built before.

1. Step 1 creates the RSA key `cohesity-lab-rsa`.
2. Step 2 creates the server `cohesity-lab-win-src`, with its first-boot user data.
3. Step 3 writes the test data and the checksum list.

## Before you begin

- The VPC, the subnet `cohesity-lab` and the security group `cohesity-lab-sg` exist. [Create the lab subnet and a private COS path on IBM Cloud](create-the-lab-subnet-and-a-private-cos-path-on-ibm-cloud.md), step 1, creates the subnet and the group.
- The subnet has a public gateway. The OpenSSH install on the first boot downloads Windows components from the internet.
- You are signed in to `ibmcloud` in region eu-de, with the resource group `cohesity-lab-rg` as the target.
- You can reach the subnet from your computer, for example over a VPN.

The steps use these placeholders:

- `<PUBLIC_KEY>` is the content of `~/.ssh/cohesity-lab-rsa.pub`.
- `<WIN_IP>` is the private IP address of the new server.

## Terms used in this tutorial

- **User data:** a script that the server runs once, on its first boot. The Windows image runs it through Cloudbase-Init. The first line, `#ps1_sysnative`, tells Cloudbase-Init to run it as a 64-bit PowerShell script.
- **OpenSSH Server:** the Windows feature that provides `sshd`. The image does not include it.
- **`administrators_authorized_keys`:** the file that lists the public keys allowed to log in as a member of the Administrators group.
- **Manifest:** a list of every file with its SHA-256 checksum, used to compare files after a restore.

## Step 1: Create an RSA key

Create an RSA key for the lab and register it in the VPC. A Windows server rejects the lab's ed25519 key from [Create a RHEL server with test data for Cohesity backups](create-a-linux-server-with-test-data.md): the create command fails with "windows instance and ssh key type ed25519 is not supported".

```bash
ssh-keygen -q -t rsa -b 4096 -N "" -C cohesity-lab-rsa -f ~/.ssh/cohesity-lab-rsa
ibmcloud is key-create cohesity-lab-rsa @$HOME/.ssh/cohesity-lab-rsa.pub --resource-group-name cohesity-lab-rg
```

This key has no passphrase. Use it for the lab only.

## Step 2: Create the server with SSH from the first boot

The Windows image has no SSH. Save this script as `userdata.ps1`, with your public key in place of `<PUBLIC_KEY>`. On the first boot it installs the OpenSSH server, starts it automatically, sets PowerShell as the login shell, opens port 22 in the Windows firewall, and allows your key. `icacls` restricts the key file to Administrators and SYSTEM, which `sshd` requires.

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

Create the server from the Windows Server 2022 Standard image, 2 vCPU and 8 GB.

```bash
ibmcloud is instance-create cohesity-lab-win-src cohesity-lab-vpc eu-de-1 bx2-2x8 cohesity-lab \
  --image ibm-windows-server-2022-full-standard-amd64-41 --keys cohesity-lab-rsa --sgs cohesity-lab-sg \
  --user-data @userdata.ps1 --resource-group-name cohesity-lab-rg
```

SSH answers about 5 minutes after the create call. Log in with your key. The IBM-generated Administrator password is not needed.

```bash
ssh -i ~/.ssh/cohesity-lab-rsa -o IdentitiesOnly=yes Administrator@<WIN_IP> hostname
```

The command prints the server's host name. To copy files, use `scp`. To run a script, copy it to the server and run `powershell -NoProfile -File C:\<script>.ps1`. A command typed in your workstation shell loses `$_` and `{ }`, so keep PowerShell in a file.

A Windows server in a VPC bills a Windows licence by the hour on top of the server price. Look up the current price in the IBM Cloud catalog before you leave the server running.

## Step 3: Write the test data and the checksum list

Save this script as `testdata.ps1`, copy it to the server and run it. It writes 500 text files of about 4 KB into `C:\data\docs`, three 30 MB random files into `C:\data\big`, and the SHA-256 checksum of every file into `C:\manifest-before.txt`.

```powershell
New-Item -ItemType Directory -Force C:\data\docs,C:\data\big | Out-Null
$rng=[System.Security.Cryptography.RandomNumberGenerator]::Create()
1..500 | ForEach-Object { $b=New-Object byte[] 3072; $rng.GetBytes($b); [IO.File]::WriteAllText("C:\data\docs\f$_.txt",[Convert]::ToBase64String($b)) }
1..3 | ForEach-Object { $b=New-Object byte[] (30MB); $rng.GetBytes($b); [IO.File]::WriteAllBytes("C:\data\big\b$_.bin",$b) }
Get-ChildItem C:\data -Recurse -File | Sort-Object FullName | ForEach-Object { "{0}  {1}" -f (Get-FileHash $_.FullName -Algorithm SHA256).Hash,$_.FullName } | Set-Content C:\manifest-before.txt
```

```bash
scp -i ~/.ssh/cohesity-lab-rsa -o IdentitiesOnly=yes testdata.ps1 Administrator@<WIN_IP>:C:/testdata.ps1
ssh -i ~/.ssh/cohesity-lab-rsa -o IdentitiesOnly=yes Administrator@<WIN_IP> 'powershell -NoProfile -File C:\testdata.ps1'
```

The script runs in about 16 seconds. It leaves 503 files, 92 MB in all, in `C:\data`.

To check the files later, save this as `verify.ps1`. It reads `C:\manifest-before.txt` and compares each file's hash.

```powershell
$ok=0;$bad=0;$missing=0
Get-Content C:\manifest-before.txt | ForEach-Object {
  $h,$p = $_ -split '  ',2
  if (Test-Path $p) { if ((Get-FileHash $p -Algorithm SHA256).Hash -eq $h) {$ok++} else {$bad++} } else {$missing++}
}
"ok=$ok bad=$bad missing=$missing"
```

After a complete restore the output is `ok=503 bad=0 missing=0`.

## Next steps

Delete the server when you no longer need it: `ibmcloud is instance-delete cohesity-lab-win-src`.

- [Install SQL Server 2022 with a test database for backups](install-sql-server-with-a-test-database.md) adds a database to this server.
- [Self-managed Cohesity tutorials](../self-managed/index.md) and the [IBM Cloud Backup and Recovery tutorials](../brs/index.md) back up this server.

## Where these come from

- IBM Cloud VPC: [https://cloud.ibm.com/docs/vpc](https://cloud.ibm.com/docs/vpc)
- OpenSSH Server on Windows: [https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)
