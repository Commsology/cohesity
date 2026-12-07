# Configure IBM Storage Defender Data Protect security

Read the security settings of a Defender Data Protect 7.4.1 cluster, add a Security Officer user, create a policy with DataLock and turn on source indexing.

By the end of this tutorial you will have:

- the cluster's security settings and the list of its user roles, read through the API that the console uses;
- a user with the Security Officer role `COHESITY_DATA_SECURITY`;
- a protection policy that locks each backup for 1 day in `Compliance` mode;
- a file group definition with source indexing turned on.

The tutorial changes only those three things and leaves the other security settings as they are. The cluster is managed from its own console and API.

![The Data Protect cluster holds three things created here: a Security Officer user (1), a policy with DataLock in Compliance mode for 1 day (2) and a file group with indexing on the folder /data (3).](images/configure-defender.drawio.svg)

[Download the editable diagram](images/configure-defender.drawio.svg). The grey frame is the cluster built earlier. Bold labels are created in this tutorial.

1. The user with the Security Officer role (step 3).
2. The policy with DataLock (step 4).
3. Source indexing on the file group (step 5).

## Before you begin

- You finished [Install Data Protect on a bare metal KVM server](install-data-protect-on-a-bare-metal-kvm-server.md). The cluster answers at `<CLUSTER>`, its address.
- `T` holds an access token for the `admin` user. Get one with a POST to `/irisservices/api/v1/public/accessTokens` and the body `{"domain":"LOCAL","username":"admin","password":"<ADMIN_PASSWORD>"}`, as step 6 of that tutorial does.
- `SO_PASSWORD` is an environment variable that holds the password for the new Security Officer user.

## Terms used in this tutorial

- **Security Officer:** a user whose role is `COHESITY_DATA_SECURITY`. The role can shorten the expiry of a locked backup, can read the cluster audit and can view settings. It has no rights to change settings.
- **Role:** a set of rights that a user receives. Data Protect 7.4.1 ships with a fixed list of roles.
- **DataLock:** a lock that stops anyone from deleting a backup before its lock period ends. `Compliance` mode cannot be shortened by an administrator. `Administrative` mode can.
- **Protection policy:** the rules of a backup: its schedule, how long each backup is kept and its DataLock setting.
- **Protection group:** the objects and paths that one policy protects.
- **Source indexing:** a scan of the files in a source, so that you can search for a file in the console when you restore.
- **Storage domain:** the place on the cluster where backups are stored.

## Step 1: Read the cluster's security settings

The console reads its security page from one API call. Make the call yourself to see every setting before you change anything.

```bash
curl -sk -H "Authorization: Bearer $T" https://<CLUSTER>/v2/security-config
```

The reply covers: password strength (minimum length 8, nothing else required), password reuse (5 passwords), password lifetime (a maximum of 60 days), account lockout (3 failures, 15 minutes), session timeouts (inactivity 1,800 seconds, absolute 86,400 seconds), the SSH timeout (5 minutes), certificate-based sign-in, a data classification banner and session limits. This tutorial changes none of them.

## Step 2: List the user roles

Read the roles to find the one for a Security Officer.

```bash
curl -sk -H "Authorization: Bearer $T" https://<CLUSTER>/irisservices/api/v1/public/roles
```

The reply lists these roles: `COHESITY_ADMIN`, `COHESITY_DATA_SECURITY`, `COHESITY_FORTKNOX_ONPREM_VAULT_ADMIN`, `COHESITY_REPLICATION_USER`, `COHESITY_SELF_SERVICE`, `COHESITY_SMB`, `COHESITY_SMB_BACKUP_OPERATOR`, `COHESITY_USER` and `COHESITY_VIEWER`. `COHESITY_DATA_SECURITY` is the Security Officer role. Its rights include `DATALOCK_EXPIRY_TIME_DECREASE` and `CLUSTER_AUDIT`, plus view rights.

## Step 3: Create the Security Officer user

Create a local user with the role `COHESITY_DATA_SECURITY`. The password comes from `SO_PASSWORD`, so that it does not appear in the command.

```bash
jq -n --arg p "$SO_PASSWORD" '{username:"security-officer",domain:"LOCAL",roles:["COHESITY_DATA_SECURITY"],password:$p,emailAddress:"<SO_EMAIL>"}' \
  | curl -sk -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -X POST https://<CLUSTER>/irisservices/api/v1/public/users -d @-
```

The call returned HTTP 201. `<SO_EMAIL>` is the user's email address.

## Step 4: Create a policy with DataLock

Create a policy that runs daily, keeps each backup for 1 day and locks it in `Compliance` mode for 1 day. `enableWormOnExternalTarget` is `false` because this policy has no archive target.

```bash
curl -sk -X POST https://<CLUSTER>/v2/data-protect/policies -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d '{"name":"local-daily","backupPolicy":{"regular":{"incremental":{"schedule":{"unit":"Days","daySchedule":{"frequency":1}}},"retention":{"unit":"Days","duration":1,"dataLockConfig":{"mode":"Compliance","unit":"Days","duration":1,"enableWormOnExternalTarget":false}}}}}'
```

The call returned HTTP 201. The policy was accepted with no Security Officer in place. The reply carries the policy ID in the form `<CLUSTER_ID>:<INCARNATION_ID>:<NUMBER>`. A DataLock setting has `mode` (`Compliance` or `Administrative`), `unit`, `duration` and `enableWormOnExternalTarget`.

## Step 5: Turn on source indexing in the file group

Source indexing is a block in the file group definition. It names the paths to index. The block below indexes the folder `/data`. [Back up Linux files with Data Protect](back-up-linux-files-with-defender-data-protect.md) creates the group with this block.

```json
"indexingPolicy":{"enableIndexing":true,"includePaths":["/data"],"excludePaths":[]}
```

The group accepted `enableIndexing: true` with the path `/data`.

Check the lock before you rely on it: a run record showed `dataLock` as `null` on the snapshot object of a group that used a 1-day DataLock policy. Whether a 1-day DataLock refuses an early expiry of the local snapshot was not tested.

## Next steps

Delete the cluster and its bare metal server when you no longer need them.

- [Back up Linux files with Data Protect](back-up-linux-files-with-defender-data-protect.md) protects a Linux server with the policy from step 4.

## Where these come from

- IBM Storage Defender Data Protect guide: [https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf](https://www.ibm.com/docs/en/SSDR5G6_prod/pdf/b_isd_guide.pdf)
