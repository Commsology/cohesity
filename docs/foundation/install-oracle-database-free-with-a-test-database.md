# Install Oracle Database 23ai Free with a test database

Create a RHEL 9 server, install Oracle Database 23ai Free, turn on archive log mode and create a test table with a known row count and checksum.

By the end of this tutorial you will have:

- a RHEL 9.6 server in the lab VPC;
- Oracle Database 23ai Free, with the container database `FREE`, the pluggable database `FREEPDB1`, and a listener on port 1521;
- archive log mode on, which backups of Oracle databases need;
- a table `items` with 100,000 rows, and its row count and checksum saved in a file.

IBM's supported-software page for Backup and Recovery lists Oracle 19c, 21c and 23ai on RHEL 8 and 9, on physical and virtual servers. The same page lists RHEL up to 9.4, and this server runs RHEL 9.6.

![The virtual server cohesity-lab-oracle-src is created in the subnet cohesity-lab of the VPC cohesity-lab-vpc. It runs Oracle Database 23ai Free with the container database FREE and the pluggable database FREEPDB1. Your computer connects over SSH.](images/install-oracle-database-free.drawio.svg)

[Download the editable diagram](images/install-oracle-database-free.drawio.svg). Bold labels are created in this tutorial. Grey labels were built before.

1. Step 1 creates the server `cohesity-lab-oracle-src`.
2. Steps 2 to 4 install Oracle Database Free, create the database, turn on archive log mode and create the test table.

## Before you begin

- The VPC, the subnet `cohesity-lab`, the security group `cohesity-lab-sg` and the SSH key `cohesity-lab` exist. [Create a RHEL server with test data for Cohesity backups](create-a-linux-server-with-test-data.md), step 1, creates the key, and the page's prerequisites list the rest.
- You are signed in to `ibmcloud` in region eu-de, with the resource group `cohesity-lab-rg` as the target.
- The server can reach the internet through the subnet's public gateway.

The steps use these placeholders:

- `<SERVER_IP>` is the private IP address of the new server.
- `<ORACLE_PASSWORD>` is a password that you choose for the database. Keep it in a local file, not in a repository.

## Terms used in this tutorial

- **Oracle Database 23ai Free:** a free edition of Oracle Database for development and test. It is limited to 2 CPU threads, 2 GB of RAM and 12 GB of user data, and it is not a licence for production.
- **Container database (CDB) and pluggable database (PDB):** `FREE` is the container database. `FREEPDB1` is a pluggable database inside it, and the one that holds your data.
- **Archive log mode:** an Oracle mode that keeps the redo logs after they fill. Backup and Recovery needs it. A new database starts in `NOARCHIVELOG`.
- **`/etc/oratab`:** the file that lists the Oracle homes and databases on a server. Backup and Recovery discovers a single-instance database from it.
- **Preinstall package:** an Oracle package that sets the operating system settings, users and groups that the database needs.
- **GPG key:** the key that signs RPM packages. `dnf` refuses a package whose key it does not have.

## Step 1: Create the server

Create the server the same way as the Linux source server, with a 2 vCPU, 8 GB profile.

```bash
ibmcloud is instance-create cohesity-lab-oracle-src cohesity-lab-vpc eu-de-1 bx2-2x8 cohesity-lab \
  --image ibm-redhat-9-6-minimal-amd64-13 --keys cohesity-lab --sgs cohesity-lab-sg --resource-group-name cohesity-lab-rg
```

SSH answers about 83 seconds after the create call. Log in with `ssh -i ~/.ssh/cohesity-lab -o IdentitiesOnly=yes vpcuser@<SERVER_IP>`.

## Step 2: Install the packages

The package repositories appear 90 to 100 seconds after the first SSH answer. A `dnf` command at 85 seconds failed with `Error: There are no enabled repositories in "/etc/yum.repos.d"`. Wait, then install the packages that the agent needs. Import Oracle's GPG key before the preinstall package. Without it, the install failed with "Error: GPG check FAILED".

```bash
sudo dnf -y install nfs-utils lvm2 lsof wget
sudo rpm --import https://yum.oracle.com/RPM-GPG-KEY-oracle-ol9
sudo dnf -y install https://yum.oracle.com/repo/OracleLinux/OL9/appstream/x86_64/getPackage/oracle-database-preinstall-23ai-1.0-2.el9.x86_64.rpm
```

The preinstall package is 35 KB. The installs took about 5 minutes.

## Step 3: Install Oracle Database Free and create the database

Download the database package (1.39 GB, about 17 seconds), install it, and run the configuration script. The script creates the database and takes about 5 minutes. It asks for the password twice.

```bash
curl -sS -L -o /tmp/ora.rpm https://download.oracle.com/otn-pub/otn_software/db-free/oracle-database-free-23ai-1.0-1.el9.x86_64.rpm
sudo dnf -y localinstall /tmp/ora.rpm
(echo '<ORACLE_PASSWORD>'; echo '<ORACLE_PASSWORD>') | sudo /etc/init.d/oracle-free-23ai configure
```

The result is the container database `FREE`, the pluggable database `FREEPDB1`, a listener on port 1521, and the line `FREE:/opt/oracle/product/23ai/dbhomeFree:N` in `/etc/oratab`.

## Step 4: Turn on archive log mode and create the test table

Run the commands as the `oracle` user, with `ORACLE_HOME=/opt/oracle/product/23ai/dbhomeFree` and `ORACLE_SID=FREE` in its environment. The first block restarts the database in mount mode, turns on archive log mode, and opens the database and all pluggable databases. The restart takes about 20 seconds. The user and table follow in the pluggable database.

```bash
sudo -u oracle bash -c 'sqlplus -s / as sysdba' <<'SQL'
shutdown immediate
startup mount
alter database archivelog;
alter database open;
alter pluggable database all open;
select name, log_mode from v$database;
SQL
```

The query prints `FREE` and `ARCHIVELOG`.

```bash
sudo -u oracle bash -c 'sqlplus -s / as sysdba' <<'SQL'
alter session set container=FREEPDB1;
create user labuser identified by "<ORACLE_PASSWORD>" quota unlimited on users;
grant create session, create table to labuser;
SQL
sudo -u oracle bash -c 'sqlplus -s labuser/"<ORACLE_PASSWORD>"@localhost:1521/FREEPDB1' <<'SQL'
create table items(id number primary key, payload varchar2(200));
insert into items select level, dbms_random.string('x',100) from dual connect by level <= 100000;
commit;
select count(*)||','||to_char(sum(ora_hash(id||payload)),'TM9') from items;
SQL
```

The last query prints the row count and a checksum, for example `100000,213964425348808`. The checksum differs on your server, because the rows are random. Save the line in a file.

## Step 5: Unmask rpcbind before an NFS-based backup

On the minimal RHEL image, `rpcbind` is masked. An Oracle backup that mounts an NFS view from the backup cluster then waits for ever with "View not mounted on any host". Unmask and start it before the first Oracle backup. This fix was confirmed on an Oracle host that a Defender cluster backed up.

```bash
sudo systemctl unmask rpcbind.socket rpcbind && sudo systemctl enable --now rpcbind.socket rpcbind && sudo systemctl start rpc-statd
```

Check that `systemctl is-active rpcbind` prints `active`.

## Next steps

Delete the server when you no longer need it: `ibmcloud is instance-delete cohesity-lab-oracle-src`.

- [IBM Cloud Backup and Recovery tutorials](../brs/index.md) back up this database.
- [Self-managed Cohesity tutorials](../self-managed/index.md) and [Defender tutorials](../defender/index.md) can use it too.

## Where these come from

- IBM Cloud Backup and Recovery, supported software: [https://cloud.ibm.com/docs/backup-recovery](https://cloud.ibm.com/docs/backup-recovery)
- Oracle package repository: [https://yum.oracle.com](https://yum.oracle.com)
