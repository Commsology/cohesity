# Add the Cyber Vault Beta to IBM Storage Defender as a target

Register a Cyber Vault Beta in a Storage Defender Data Protect cluster as an S3 Compatible target with compliance object lock, then add an archive policy.

![Cyber Vault Beta registered as a target. The diagram shows: Cyber Vault Beta; Data Protect cluster S3 Compatible target compliance lock; Archive policy.](images/add-the-cyber-vault-beta-to-storage-defender-as-a-target.drawio.svg)

[Download the editable diagram](images/add-the-cyber-vault-beta-to-storage-defender-as-a-target.drawio.svg). Bold labels are what this page creates. Callout 1 is data Protect cluster S3 Compatible target compliance lock. Callout 2 is archive policy.

By the end of this tutorial you will have:

- an external target in the cluster that points at the vault, registered with compliance object lock and Cohesity encryption off;
- a check that the cluster reports the target as lock-capable;
- a protection policy that backs up daily, keeps the local copy 1 day, and archives every run to the vault for 1 day.

[Archive IBM Storage Defender backups to the Cyber Vault Beta](archive-storage-defender-backups-to-the-cyber-vault-beta.md) uses the policy.

![The Data Protect console page Register External Target, filled in for the vault: S3Compatible, Standard storage class, the vault as bucket name, the direct endpoint, port 443, region us-south.](../../cyber-vault/tutorials/images/V3-1-register-form.png)

## Before you begin

- A Data Protect cluster at version 7.4.1 is installed, and its address is `<CLUSTER>`. `<TOKEN>` is an API access token of the cluster. The cluster runs inside the VPC that the vault allows.
- The vault is `active`, and you hold its **write** key. [Create an IBM Cloud Object Storage Cyber Vault Beta](create-an-ibm-cloud-object-storage-cyber-vault-beta.md) creates both. `<VAULT_NAME>` is the vault's full name. Keep the write key in the shell variables `WRITE_ACCESS_KEY` and `WRITE_SECRET_KEY`, and never print it.
- The `jq` and `curl` commands are installed for the API route.

## Terms used in this tutorial

- **External target:** a place where the cluster keeps archive copies outside its own disks. The vault is one.
- **S3 Compatible:** the external target type for object storage that speaks the Amazon S3 protocol. Use it for the vault, because the type **IBM** does not offer archive object lock.
- **Compliance mode:** an object-lock mode in which nobody can shorten or remove a lock. **Governance mode** can be bypassed by a privileged key.
- **Incremental forever:** an archive method that copies the first backup in full and every later one as a change only. The S3 Compatible type in 7.4.1 allows only this method, which is why the vault bucket has no default retention.
- **Encryption None:** the cluster does not encrypt the archive with its own keys. The vault still encrypts the data at rest with IBM-managed keys. With cluster-managed keys, no other cluster can read the archive later.
- **DataLock:** a policy setting that stops the cluster itself from deleting a local backup before its lock ends. A target with object lock replaces it for the archive copy.
- **Policy:** the rules of a backup: how often it runs, how long it is kept, and where it is archived.

## Step 1: Register the vault

The cluster needs the vault's bucket, endpoint and write key. The request sets these fields:

- `purposeType` `Archival` makes the target an archive target.
- `enableObjectLock` and `wormLockInComplianceMode` set compliance object lock.
- `encryption.encryptionLevel` `None` leaves out the cluster's own encryption.
- `storageType` `S3Compatible` and `storageClass` `S3CompatibleRegular` select the S3 Compatible type with the regular class.
- `endPoint` is the direct us-south endpoint, with `region` `us-south`, HTTPS and signature version 4.
- `isForeverIncrementalArchivalEnabled` turns on incremental forever.

```bash
jq -n --arg a "$WRITE_ACCESS_KEY" --arg s "$WRITE_SECRET_KEY" --arg b "<VAULT_NAME>" \
 '{name:"cv-beta-vault",purposeType:"Archival",compression:"Low",enableObjectLock:true,wormLockInComplianceMode:true,
   archivalParams:{storageType:"S3Compatible",encryption:{encryptionLevel:"None",kmsServerId:0},
   s3CompParams:{bucketName:$b,accessKeyId:$a,secretAccessKey:$s,endPoint:"s3.direct.us-south.cloud-object-storage.appdomain.cloud",region:"us-south",
   secureConnection:true,signatureVersion:4,storageClass:"S3CompatibleRegular",isForeverIncrementalArchivalEnabled:true,isIncrementalArchivalEnabled:true}}}' > target.json
curl -sk -X POST https://<CLUSTER>/v2/data-protect/external-targets -H "Authorization: Bearer <TOKEN>" -H 'Content-Type: application/json' -d @target.json
rm target.json
```

The call returned HTTP 201. The new target showed the status `Registered`, `isWormCapable` `true`, `enableObjectLock` `true` and `wormLockInComplianceMode` `true`. The cluster accepted the key and the bucket and reports the vault as lock-capable. The `rm` removes the file, because it holds the key.
<!-- ev: register-api -->

In the console route, open **Infrastructure > External Targets** and click **Add External Target**. Keep **Purpose: Archival**, choose **Storage Type: S3Compatible** and **Storage Class: Standard**. Type the vault's name as **Bucket Name**, the us-south direct endpoint as **Endpoint**, **443** as **Port** and **us-south** as **Region**. Keep **Secure Connection (HTTPS)** and **AWS Signature Version 4**. Paste the write key into **Access Key ID** and **Secret Access Key**.

Type an **External Target Name** in the fields that follow the keys. Two defaults differ from what the vault needs: **Archive Object Lock** is off, and **Encryption** is on. Switch **Archive Object Lock** on. Its **Object Lock Mode** starts at **Governance**: choose **Compliance** and type `YES` in the box. A message says that once enabled, the option cannot be disabled. Switch **Encryption** off. Keep **Compression** on and click **Register**.

![Archive Object Lock on, with the note that once enabled it cannot be disabled; Object Lock Mode Compliance with YES typed; Encryption off; Compression on](../../cyber-vault/tutorials/images/V3-2-object-lock-compliance.png)
<!-- ev: register-console -->

## Step 2: Check the target

Open the target's page. It lists **Archive Object Lock** as **Enabled**, **Object Lock Mode** as **Compliance**, **Encryption** as **Not Configured** and **Compression** as **Low**. It also shows the **Access Key ID** in plain text, so keep this page off shared screens.

![The target page: Archive Object Lock Enabled, Compression Low, Encryption Not Configured, the direct endpoint on port 443, incremental-forever archival; the Access Key ID is blurred](../../cyber-vault/tutorials/images/V3-3-target-details.png)

![External Targets list: the target with Archive Object Lock Enabled, Archival, S3Compatible, Standard, Registered, Encryption Not Configured](../../cyber-vault/tutorials/images/V3-4-target-list.png)
<!-- ev: target-details -->

## Step 3: Create a policy that archives to the vault

The policy backs up once a day, keeps the local copy for 1 day, and archives every run for 1 day. The archive retention is 1 day on purpose. The vault locks each object for the archive retention, and a vault that holds locked data cannot be deleted until the lock ends. `<TARGET_ID>` is the `id` that step 1 returned.

```bash
curl -sk -X POST https://<CLUSTER>/v2/data-protect/policies -H "Authorization: Bearer <TOKEN>" -H 'Content-Type: application/json' -d '{
 "name":"daily-beta-vault","backupPolicy":{"regular":{"incremental":{"schedule":{"unit":"Days","daySchedule":{"frequency":1}}},
 "retention":{"unit":"Days","duration":1}}},
 "remoteTargetPolicy":{"archivalTargets":[{"schedule":{"unit":"Runs"},"retention":{"unit":"Days","duration":1},
 "copyOnRunSuccess":false,"targetId":<TARGET_ID>,"targetName":"cv-beta-vault","targetType":"Cloud"}]}}'
```

The call returned HTTP 201 with the new policy's ID. In the request, `schedule.unit` `Runs` archives every run, and `targetType` `Cloud` marks an archive target.
<!-- ev: policy-api -->

In the console route, open **Data Protection > Policies** and click **Create Policy**. The dialog opens with **Retain 2 Weeks** and **Lock 2 Weeks**. Type a name and set **Retain for** to 1 **Day**. Point at the **Lock** field and click the minus sign that appears. Click **More Options**.

![Create Protection Policy as it opens: Backup every 1 Day, Keep on Local, Retain 2 Weeks, Lock 2 Weeks](../../cyber-vault/tutorials/images/V3-5-policy-default-lock.png)

Click **Add Archive**. Do not use **Add Vault**, which is Cohesity's own vault service. The archive section fills in its own retention and a 14-day lock: with the dialog's defaults it showed **Retain 1 Month, Lock 14 Days**. After the primary copy was set to 1 day it showed 1 Week and 14 Days, and refused the lock with "Maximum value is 7". Pick the target in **Archive to**. For a target with object lock, the **Lock** field goes away and a note says that snapshots on this target cannot be deleted from Cohesity or from the storage provider interface. Set **Retain for** to 1 **Day**.

![Archive section as it opens: Archive to empty, Every Run, Retain 1 Month, Lock 14 Days](../../cyber-vault/tutorials/images/V3-6-archive-defaults.png)
<!-- ev: policy-console -->

## Step 4: Switch off DataLock in the policy builder

DataLock stays on at the top of the builder after the archive lock field is removed. **Create** then fails with the error "This Policy is incomplete. Please specify DataLock duration." Switch DataLock off, and click **Create**.

![Policy builder: Archive to the vault, every run, Retain 1 Day, the object-lock note; the error "This Policy is incomplete. Please specify DataLock duration."](../../cyber-vault/tutorials/images/V3-7-datalock-duration-error.png)

The console showed "Protection Policy created." The **Policies** list showed the policy with Backup 1d, Retain 1d and Archive, and no lock symbol.

![Policies list: the policy with Backup 1d, Retain 1d, Archive and no lock symbol](../../cyber-vault/tutorials/images/V3-8-policy-created.png)
<!-- ev: datalock -->

## Next steps

The target and the policy stay in the cluster until you delete them. The vault keeps its locked objects until their locks end, whatever you delete in the cluster.

- [Archive IBM Storage Defender backups to the Cyber Vault Beta](archive-storage-defender-backups-to-the-cyber-vault-beta.md) runs protection groups with this policy.

## Where these come from

- IBM Cloud Object Storage, Cyber Vault overview: [https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-cyber-vault-overview](https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-cyber-vault-overview)
