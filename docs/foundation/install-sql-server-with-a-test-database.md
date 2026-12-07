# Install SQL Server 2022 with a test database for backups

Install SQL Server 2022 Developer edition on the lab Windows server and create a database with a known row count and checksum for backup and restore tests.

By the end of this tutorial you will have:

- the SQL Server 2022 Developer ISO on the Windows server;
- a SQL Server instance, `MSSQLSERVER`, installed with the setup run as a task under `SYSTEM`;
- a database, `labdb`, with full recovery and 100,000 rows;
- the row count and checksum saved in `C:\sql\labdb-before.txt`;
- a sysadmin login for the account that a Cohesity agent runs as.

The server is the source for SQL Server backup tests.

![The Windows server cohesity-lab-win-src in the subnet cohesity-lab runs the SQL Server instance MSSQLSERVER with the database labdb, created in this tutorial by a setup task that runs as SYSTEM. Your computer connects over SSH.](images/install-sql-server.drawio.svg)

[Download the editable diagram](images/install-sql-server.drawio.svg). Bold labels are created in this tutorial. Grey labels were built before.

1. Steps 1 to 4 download the installer, run the setup as a task under `SYSTEM`, and create `labdb` and the sysadmin login.

## Before you begin

- The Windows server exists and accepts SSH. [Create a Windows Server with SSH and test data for backups](create-a-windows-server-with-ssh-and-test-data.md) creates it.
- The server has outbound internet access through the subnet's public gateway.
- You are logged in to the server over SSH as `Administrator`, in PowerShell.

## Terms used in this tutorial

- **SQL Server Developer edition:** a free edition of SQL Server for development and test use. IBM also has an image with SQL Server 2019 installed (`ibm-windows-server-2019-full-sqlsvr-2019-amd64-39`), but that image carries a paid licence and needs a second Windows server.
- **`SYSTEM`:** the built-in Windows account with the highest local rights. A scheduled task can run under it.
- **Scheduled task:** a Windows job that `schtasks` creates and runs. It has no screen.
- **Full recovery model:** a database setting that keeps the transaction log, so that backups can restore to a point in time.
- **Checksum:** a value computed from the rows. If a restore returns the same row count and checksum, the data matches.
- **sysadmin:** the SQL Server role with full control of the instance.

## Step 1: Download the installer

Download the ISO. Microsoft's small downloader program hung over SSH, with no output and no files after 10 minutes, so use the direct ISO link.

```powershell
New-Item -ItemType Directory -Force C:\sql | Out-Null
Invoke-WebRequest -UseBasicParsing -Uri 'https://download.microsoft.com/download/3/8/d/38de7036-2433-4207-8eae-06e247e17b25/SQLServer2022-x64-ENU-Dev.iso' -OutFile C:\sql\SQLServer2022-x64-ENU-Dev.iso
```

The download takes about 5 seconds. The file is 1,163,053,056 bytes. Its Authenticode status is `UnknownError`, because an ISO carries no signature, so check the size instead.

## Step 2: Save the setup script

SQL Server setup fails in an SSH session. It failed with exit code -2022834173 ("Access is denied" in the product update search), and again with `/UPDATEENABLED=0` and exit code -2068774911 (a `CryptographicException`, "Access is denied"). Setup works as a task under `SYSTEM`. Save this script as `C:\sql\inst4.ps1`. It mounts the ISO and installs the database engine with TCP enabled and the local Administrators group as sysadmin.

```powershell
$m = Mount-DiskImage -ImagePath C:\sql\SQLServer2022-x64-ENU-Dev.iso -PassThru
$dl = ($m | Get-Volume).DriveLetter
$p = Start-Process -FilePath "${dl}:\setup.exe" -ArgumentList '/Q','/ACTION=Install','/IACCEPTSQLSERVERLICENSETERMS','/UPDATEENABLED=0','/FEATURES=SQLENGINE','/INSTANCENAME=MSSQLSERVER','/TCPENABLED=1','/SQLSYSADMINACCOUNTS=BUILTIN\Administrators' -Wait -PassThru
$p.ExitCode
```

The flags mean: `/Q` quiet mode, `/UPDATEENABLED=0` skip the product update search, `/FEATURES=SQLENGINE` install only the database engine, `/INSTANCENAME=MSSQLSERVER` use the default instance, `/TCPENABLED=1` enable TCP/IP, and `/SQLSYSADMINACCOUNTS` name the sysadmin account. One account in `/SQLSYSADMINACCOUNTS` works. A quoted list of two accounts was not tested. The task has no screen, so add a line that writes `$p.ExitCode` to a log file.

## Step 3: Run the setup as a task under SYSTEM

Create a task that runs the script as `SYSTEM`, then start it.

```powershell
schtasks /Create /TN sqlinst /TR "powershell -NoProfile -ExecutionPolicy Bypass -File C:\sql\inst4.ps1" /SC ONCE /ST 00:00 /RU SYSTEM /RL HIGHEST /F
schtasks /Run /TN sqlinst
```

The setup takes about 5 minutes. It ends with exit code 3010, which means success with a reboot pending. The service `MSSQLSERVER` is `Running`. Check it:

```powershell
Get-Service MSSQLSERVER
```

## Step 4: Create the test database and the sysadmin login

Run these statements in a SQL client on the server. SQL command-line tools are not installed on the server, so the statements were run through a small PowerShell helper that sends each one with `System.Data.SqlClient`. They create `labdb` in full recovery mode, a table `dbo.items`, and 100,000 rows of random text, then print the row count and checksum.

```sql
CREATE DATABASE labdb;
ALTER DATABASE labdb SET RECOVERY FULL;
USE labdb; CREATE TABLE dbo.items(id int IDENTITY PRIMARY KEY, payload nvarchar(200) NOT NULL);
USE labdb; INSERT dbo.items(payload) SELECT TOP (100000) CONVERT(nvarchar(200), NEWID()) + REPLICATE('x',100) FROM sys.all_objects a CROSS JOIN sys.all_objects b;
USE labdb; SELECT COUNT(*), CHECKSUM_AGG(BINARY_CHECKSUM(id,payload)) FROM dbo.items;
```

The last statement printed `100000,1393371002`. The checksum differs on your server, because the rows hold random text. Save both values in `C:\sql\labdb-before.txt`.

The Cohesity agent runs as `LocalSystem`. Give that account the sysadmin role:

```sql
IF SUSER_ID('NT AUTHORITY\SYSTEM') IS NULL CREATE LOGIN [NT AUTHORITY\SYSTEM] FROM WINDOWS;
ALTER SERVER ROLE sysadmin ADD MEMBER [NT AUTHORITY\SYSTEM];
```

`IS_SRVROLEMEMBER('sysadmin','NT AUTHORITY\SYSTEM')` returns 1.

## Step 5: Check the service after a restart

After a reboot of the server, the service `MSSQLSERVER` did not start by itself. It stayed `Stopped`, and `Start-Service MSSQLSERVER` started it. The cause was not found. Check the service before a backup test that follows a restart.

```powershell
Get-Service MSSQLSERVER
```

## Next steps

To clean up, delete the Windows server, or drop the database with `DROP DATABASE labdb;`.

- The Windows server also holds the Windows file tests, and the two do not disturb each other.
- [IBM Cloud Backup and Recovery tutorials](../brs/index.md) back up this database.
- [Create a Windows Server with SSH and test data for backups](create-a-windows-server-with-ssh-and-test-data.md) is the base server.

## Where these come from

- IBM Cloud Backup and Recovery: [https://cloud.ibm.com/docs/backup-recovery](https://cloud.ibm.com/docs/backup-recovery)
