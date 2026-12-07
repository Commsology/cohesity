# Archive Cohesity backups to IBM Cloud Object Storage

Register IBM Cloud Object Storage as a Cohesity 7.4.1 archive target, choose the storage type and lock mode, and restore from the archive on a second cluster.

![Archive from Cohesity to Object Storage. The diagram shows: Cohesity cluster protection group; COS bucket S3 Compatible target object lock; Second cluster restore from archive.](images/archive-cohesity-backups-to-ibm-cloud-object-storage.drawio.svg)

[Download the editable diagram](images/archive-cohesity-backups-to-ibm-cloud-object-storage.drawio.svg). Bold labels are what this page registers and restores. Callout 1 is Cohesity cluster protection group. Callout 2 is cOS bucket S3 Compatible target object lock. Callout 3 is second cluster restore from archive.

## Terms used in this page

- **External target:** object storage, NAS or tape that a cluster uses for archive or tiering.
- **CloudArchive:** a second copy of backups on the target, kept for the policy retention.
- **CloudArchive Direct:** backups written straight to the target, with no local copy.
- **CloudTier:** cold data moved out of a storage domain when the cluster fills up. The data is still part of the primary copy.
- **Incremental forever:** an archive format with one full copy followed by incrementals. It is the default since 7.2.2.
- **Incremental with periodic full:** an archive format that takes a full copy every 90 days.
- **Archive Object Lock:** Cohesity's use of S3 object lock on archived objects. It applies to CloudArchive only, is set when you register the target, and cannot be turned off later.
- **Governance mode and compliance mode:** the two object lock modes. A privileged key can bypass governance mode. Nobody can bypass compliance mode.
- **HMAC key:** an access key ID and secret key pair for S3-style access.
- **CloudRetrieve:** reading an archive on a different cluster, which has none of the blocks locally.
- **Storage domain:** a pool of storage on the cluster with its own deduplication.
- **`isWormCapable`:** the field in which Cohesity reports whether it can lock objects in the bucket.
- **Key Protect:** the IBM Cloud key management service.

## Three ways to use a target

| Use | What it does | Notes |
|---|---|---|
| CloudArchive | Keeps a second copy of backups on the target, under policy retention. | Two formats: incremental with periodic full, and incremental forever. |
| CloudArchive Direct | Writes backups straight to the target, with no local copy. | For on-premises clusters, object lock is not supported with this. |
| CloudTier | Moves cold data out of a storage domain when the cluster fills up, typically past 80% of HDD use. | Do not share a CloudTier-enabled storage domain between tenants. |

Table 1. The three uses of an external target.

## Archive formats

- Incremental forever has been the default since 7.2.2. The cluster falls back to periodic full only if the target cannot support incremental forever. Once the target supports it, you cannot switch back.
- Incremental with periodic full takes a full copy every 90 days, and you cannot change the 90 days. Old archives stay on the target while newer ones depend on them, so data can outlive its retention.
- Incremental forever deduplicates across the whole target. On S3-compatible and NAS targets, the cluster reclaims space by downloading parts of the data, compacting it and uploading it again, which uses network bandwidth. Cohesity [recommends](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Platform/ExternalTargetsArchive.htm) keeping S3-compatible targets in the same data centre or network as the cluster. You choose Storage Optimized or Network Optimized space reclamation.
- For incremental forever, the target must not have a default WORM or object-lock retention period set. A 7.4.1 cluster refused incremental with periodic full for an S3 Compatible target with the message "not supported anymore. Please try registering using incremental forever format."

## Which storage type to register

- IBM COS is listed as an S3-compatible Standard-tier target. The endpoint is `s3.private.<region>-<site>.cloud-object-storage.appdomain.cloud`, over HTTPS. Signature v4 is preferred and v2 also works. The cluster reaches COS on TCP 443.
- The registration form has a storage type called "Micrologic, Rackspace, Expedient, or IBM Cloud". For that type only the Standard storage class is supported, and archive object lock is not.
- The generic "S3 Compatible - Standard" type shows object lock as supported for both archive formats.
- IBM Storage Ceph is listed as a Standard-tier target. IBM Storage Protect (TCP 9000) is listed as a tape-based S3 target.
- Do not put an S3 lifecycle rule with an Expiration action on an S3-compatible archive bucket. Cohesity says it can lose data.
- Cohesity publishes an S3 compatibility tool. It checks whether a bucket and key can do periodic-full, incremental-forever, versioning and object-lock operations. It runs on any Linux host and needs no cluster.

In tests on 7.4.1, with the S3 Compatible type and HMAC keys, Cohesity reported a COS bucket as `isWormCapable: true`. With the native IBM type and IAM authentication, it reported `false` for a bucket that had versioning and object lock on. So a Cohesity-managed archive lock on COS needs the S3 Compatible type, which means HMAC keys, not IAM. That rests on one test of the IBM type.

## Immutability rules

- The lock expires when the archived snapshot expires. If you later change the snapshot's expiry, the lock does not follow.
- Cohesity sets the lock on each object. Cohesity advises against setting a default bucket retention, because it slows garbage collection and raises cost.
- With periodic full, an archive that misses its lock still counts as successful. With incremental forever, a missed lock fails the archive.
- AWS targets offer Governance (the default) or Compliance mode. This was added in 7.4.
- Data Movement in a policy cannot be used together with object lock on the same target.
- A target registered on 6.8 or earlier cannot have object lock added after an upgrade.
- On the cluster itself, views can use DataLock (WORM) or S3 Object Lock and legal hold.

The COS Cyber Vault deployable architecture sets a 1-year default retention when object lock is on. A COS bucket with a default retention conflicts with incremental forever on 7.4.1.

## Step 1: Register COS as an S3 Compatible target with object lock

Register through the API, using the request shape from Cohesity's Python SDK, branch `7.3` (`github.com/cohesity/cohesity_sdk`, `cohesity_sdk/cluster/models`). The `main` branch dates from 7.1.2 and lacks these fields. The bucket needs versioning and object lock on, and no default retention rule. The JSON registers the target:

```json
{"name":"<TARGET_NAME>","purposeType":"Archival","compression":"Low",
 "enableObjectLock":true,"wormLockInComplianceMode":false,
 "archivalParams":{"storageType":"S3Compatible",
   "encryption":{"encryptionLevel":"Strong","kmsServerId":0},
   "s3CompParams":{"bucketName":"<BUCKET>","accessKeyId":"<HMAC_ACCESS_KEY>","secretAccessKey":"<HMAC_SECRET_KEY>",
     "endPoint":"s3.direct.eu-de.cloud-object-storage.appdomain.cloud","region":"eu-de",
     "secureConnection":true,"signatureVersion":4,"storageClass":"S3CompatibleRegular",
     "isForeverIncrementalArchivalEnabled":true,"isIncrementalArchivalEnabled":true}}}
```

- `enableObjectLock` turns on Archive Object Lock. Without it the same bucket reports `isWormCapable: false`.
- `wormLockInComplianceMode: true` selects compliance mode. The JSON shows governance mode.
- `compression` takes `None`, `Low` or `High`. `archivalParams.encryption` is required, with `encryptionLevel` and `kmsServerId`. The internal key manager is ID 0 (see `GET /v2/kms`).
- `useRollingObjectLock` is another lock option.
- `endPoint` and `region` are the endpoint and region of your bucket.

The cluster accepted this request, and `isWormCapable` was `true`. A deleted target's name stays reserved, so registering the same name again gives "Duplicate vault name".
<!-- ev: register-s3 -->

## Step 2: Choose the lock mode

Object lock was tested directly against COS with a Writer HMAC key.

| Mode | COS accepted it | Early delete with `x-amz-bypass-governance-retention: true` |
|---|---|---|
| GOVERNANCE | Yes, and read back as GOVERNANCE | Allowed (HTTP 204) |
| COMPLIANCE | Yes, and read back as COMPLIANCE | Refused (HTTP 403 AccessDenied) |

Table 2. How COS handles each object lock mode.

With governance mode, a key with enough rights can delete locked backups. Compliance mode held through Cohesity as well. An early delete of one locked chunk version, with the Writer key, returned `403 AccessDenied` ("Access Denied because object protected by object lock") both without and with the bypass header, and the version was still there afterwards. For a cyber vault, register with `wormLockInComplianceMode: true`. Use governance mode only where test data must be cleaned up.
<!-- ev: lock-modes -->

## Step 3: Register COS as the native IBM type

The native type authenticates with IBM Cloud IAM, not HMAC. It reported `isWormCapable: false` with `enableObjectLock`, so use it only without a Cohesity-managed lock.

```json
{"name":"<TARGET_NAME>","purposeType":"Archival","compression":"Low",
 "archivalParams":{"storageType":"IBM",
   "encryption":{"encryptionLevel":"Strong","kmsServerId":0},
   "ibmParams":{"authenticationMethod":{"authenticationType":"kAPIKey","apiKeyParams":{"apiKey":"<IAM_API_KEY>"}},
     "bucketName":"<BUCKET>","location":"eu-de","endpointType":"Direct","storageClass":"IBMCOSStandard",
     "isForeverIncrementalArchivalEnabled":true,"isIncrementalArchivalEnabled":true}}}
```

- `authenticationType` is `kAPIKey`, `kTrustedProfile` (with `trustedProfileParams.trustedProfileId`) or `kTrustedProfileWithS2SPolicy`. The test used an API key from a service ID with Writer and Reader on the COS instance only.
- `endpointType` is `Direct`, `Private` or `Public`. The endpoint is built as `s3[.endpointType].<location>.cloud-object-storage.appdomain.cloud`, or you can give `endpoint` explicitly.
- `storageClass` is `IBMCOSStandard`, `IBMCOSSmartTier`, `IBMCOSVault` or `IBMCOSColdVault`.
- A separate `endpointForConnectors` field is "to be used by the data-source connector(s)". This is the same target type that data source connectors use, which suggests it is how IBM Cloud Backup and Recovery stores backups on COS. That is an inference.
- The v1 record shows `externalTargetType: kIBMCOS`.
- The cluster CLI also has `cluster update-ibm-keyprotect-config`, so IBM Key Protect can be the cluster's key manager.

## Step 4: Start an archive run

Start archive runs through the v1 API with the target named explicitly. Runs started through the v2 API never created an archive task, whether `targets.archivals` was given at run time, the archive was only in the policy, or `targets.usePolicyDefaults` was `true`. The backup part ran, no archive task appeared, and there was no error.

```bash
curl -sk -X POST https://<CLUSTER>/irisservices/api/v1/public/protectionJobs/run/<JOB_ID> -H "Authorization: Bearer $T" \
  -H 'Content-Type: application/json' \
  -d '{"runType":"kRegular","copyRunTargets":[{"type":"kArchival","archivalTarget":{"vaultId":<ID>,"vaultName":"<NAME>","vaultType":"kCloud"},"daysToKeep":1}]}'
```

`<CLUSTER>` is the cluster address, `$T` an access token, `<JOB_ID>` the v1 ID of the protection group, and `<ID>` and `<NAME>` the ID and name of the target. Whether scheduled runs honour the policy's archive was not checked. The test cluster had no licence applied.

`GET /v2/data-protect/external-targets` with no parameters returns `null`, even when targets exist. Use `?ids=<id>`, or `GET /irisservices/api/v1/public/vaults`, where the type is in `externalTargetType`.

## What Cohesity locks, and for how long

Two archives of random data on a small ROBO cluster ran at these speeds:

| Target | Speed | Objects in bucket |
|---|---|---|
| S3 Compatible, HMAC, governance | 80.7 MB/s (269.3 GB logical, 278.9 GB sent, 55.6 min) | 16,204, 279.7 GB |
| IBM type, IAM, no lock | 76.6 MB/s (269.3 GB logical, 278.8 GB sent, 58.6 min) | 16,209, 279.6 GB |

Table 3. Archive speed for two target types.

Every archive asked for a retention of 1 day. The lock on the data was longer. Read back from COS with `GET ?retention` (Cohesity writes to `cohesity/ad_<cluster>_<incarnation>_<vault>/`):

| Archive | Data chunks (`cloud_chunk_file/`) and snapshot-tree objects (`metadata/`) | `archive_metadata/` | `configs/` |
|---|---|---|---|
| 269 GB to the governance target | GOVERNANCE for about 28 days | GOVERNANCE, 1 day | no lock |
| 1 GiB to the governance target | GOVERNANCE for about 25 days for most chunks, and about 11 days for one | GOVERNANCE, 1 day | no lock |
| 1 GiB to a compliance target | COMPLIANCE for about 6 days, on all 69 objects | COMPLIANCE, 1 day | no lock |

Table 4. Lock periods that Cohesity set with a 1-day retention.

The data lock did not follow the archive retention and was not a fixed period. It ranged from about 6 to 28 days across three archives on one cluster with the same target settings (`useRollingObjectLock: false`). Cohesity does not document how it picks the date on the pages read. With incremental forever, later archives share chunks, so Cohesity may lock them to a horizon of its own. The retention on the snapshot and on `archive_metadata` stayed at the 1 day asked for.

Plan COS cost and clean-up for weeks of lock, even with a short retention, and read the real dates from COS. A compliance-locked bucket, its COS instance and its Key Protect key cannot be deleted before the latest lock date.

An archive of 1 GiB to a compliance target ended with 73 object versions and 1,115,690,351 bytes in the bucket. Of these, 70 versions (1,115,689,730 bytes) were locked in COMPLIANCE mode and 3 configuration versions (621 bytes) had no lock.

## Restore from the archive

A restore that names the COS archive is served from the local snapshot while one exists. Such a restore showed 0 MB/s received on the host. Expiring the local snapshot was not enough, because the restore still reads the blocks while they are on the cluster. They leave only when garbage collection frees them, and no documented way to force garbage collection was found.

- **Proof that a restore came from COS:** `GET /irisservices/api/v1/public/reports/dataTransferFromVaults?startTimeMsecs=<ms>&endTimeMsecs=<ms>&vaultIds=<vault id>` lists each restore task and its transferred bytes. Use the time-range total, because the per-task field read 0. Check it with the host's network receive counter.
- **The storage domain usage figure is refreshed by a background scan, not live.** `GET /v2/storage-domains?includeStats=true` gives `localTotalPhysicalUsageBytes` with a timestamp. A usage figure that does not drop may be old.
- **The documented way to restore directly from the archive is CloudRetrieve onto a different cluster.** That cluster has none of the blocks, so every byte comes from COS. With encryption on, it needs the target's key file from the source cluster.

### Plan the key before you archive

A target registered with Strong encryption and Cohesity-managed keys (`kmsServerId: 0`) cannot be retrieved onto another cluster unless the key file was saved at registration. The v1 key export, `GET /irisservices/api/v1/public/vaults/encryptionKey/<vault id>`, returned HTTP 500 with `{"errorCode":"KInternalError","message":"Cohesity is managing the keys."}`. The IBM Redbook SG24-8554, IBM Storage Defender with Storage Protect, says the key file can be downloaded only once, right after the bucket is registered. For a cluster-loss plan, do one of these:

- register the COS target with encryption None, which 7.4.1 accepted. COS still encrypts the bucket at rest, with Key Protect if you chose it, and no Cohesity key is needed;
- use a KMS that you control;
- save the key file at registration.

### Retrieve and restore on a second cluster

This sequence was run on 7.4.1 with an unencrypted target, from a one-node cluster that archived to a cluster that had never held the data.

1. On the source cluster, register the bucket with the Step 1 JSON, minus `enableObjectLock` and with `"encryption":{"encryptionLevel":"None","kmsServerId":0}`. Then back up a protection group, with a policy that archives to the target, and run it with the v1 call in Step 4. A 1 GiB archive sent 1.11 GB in 27 seconds.
2. On the second cluster, register the same bucket with the same JSON.
3. Search the archive: `POST /irisservices/api/v1/public/remoteVaults/searchJobs` with `{"searchJobName":"<NAME>","vaultId":<NEW_VAULT_ID>}`. Read it with `GET /irisservices/api/v1/public/remoteVaults/searchJobResults?searchJobId=<ID>&clusterId=<ID>&clusterIncarnationId=<INC>`. The search ended in `kJobSucceeded` in about 10 seconds and listed the protection group, its run and the run's `archiveTaskUid`.
4. Retrieve: `POST /irisservices/api/v1/public/remoteVaults/restoreTasks` with this body.

```json
{"taskName":"<NAME>","vaultId":<NEW_VAULT_ID>,
 "searchJobUid":{"id":<SEARCH_ID>,"clusterId":<NEW_CLUSTER_ID>,"clusterIncarnationId":<NEW_INC>},
 "restoreObjects":[{"archiveTaskUid":{"id":<ARCHIVE_TASK_ID>,"clusterId":<OLD_CLUSTER_ID>,"clusterIncarnationId":<OLD_INC>},
                    "remoteProtectionJobUid":{"id":<OLD_JOB_ID>,"clusterId":<OLD_CLUSTER_ID>,"clusterIncarnationId":<OLD_INC>},
                    "viewBoxId":2}]}
```

   Read the status with `GET .../remoteVaults/restoreTasks?restoreTaskIds=<ID>`. The fields are `currentIndexingStatus.indexingTaskStatus` and `currentSnapshotStatus.snapshotTaskStatus`. Both were `kJobSucceeded` within about 4 minutes. CloudRetrieve does not copy the data: the cluster received about 3.5 MB, which is the index and snapshot metadata. The data stays in COS until a restore reads it.
5. Restore by download. `GET /v2/data-protect/objects/<ID>/snapshots` returns two snapshots for the run. Use the one whose `externalTargetInfo.targetId` is the new target. Then `POST /v2/data-protect/recoveries/download-files-folders` with `{"name":"<NAME>","object":{"snapshotId":"<id>"},"filesAndFolders":[{"absolutePath":"<PATH>","isDirectory":false}]}`. Setting `recoveryAction: DownloadFilesAndFolders` inside `physicalParams` of `POST /v2/data-protect/recoveries` is refused. Fetch the result with `GET /v2/data-protect/recoveries/<id>/downloadFiles`, which returns a zip.

The restore of a 1 GiB file took 3 min 35 s, and the server fetched the zip in 12.3 s. The vault report showed 1.44 GB transferred, the cluster's receive counter rose by 1.47 GB within 17 seconds, and the SHA-256 of the downloaded file matched the source. A restore on a cluster that has none of the blocks reads the archive from COS, and the file is correct. Cohesity read 1.29 times the bytes held in the bucket, and the cause was not checked. A restore back to the source host from the second cluster, and CloudRetrieve of the native IBM type, were not tested.
<!-- ev: cloudretrieve -->

## From a customer's own data centre

The `s3.private` endpoint needs the IBM Cloud private network. From a VMware or bare metal cluster on IBM Cloud that works. From a customer's own data centre it needs Direct Link or a public endpoint.

## What is not answered

- Whether a COS bucket with a retention (immutability) policy counts as the default locking period that incremental forever forbids. Cohesity's docs and the tests agree that a default retention conflicts.

## Next steps

- [Set up a FortKnox Self-Managed vault](set-up-a-fortknox-self-managed-vault.md) covers the cluster-based vault.
- The [Cyber Vault set](../cyber-vault/index.md) covers the Beta COS vault.
- Delete the test bucket only after the latest lock date. [Clean up a self-managed Cohesity lab](clean-up-a-self-managed-cohesity-lab.md) lists the order.

## Where these come from

- Register external targets: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Platform/ExternalTargetsRegister.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Platform/ExternalTargetsRegister.htm)
- Archive to external targets: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Platform/ExternalTargetsArchive.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Platform/ExternalTargetsArchive.htm)
- Archive format: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Platform/archival-format.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Platform/archival-format.htm)
- DataLock and object lock: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Platform/datalock.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Platform/datalock.htm)
- Supported workflows: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/SupportedWorkflows.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/SupportedWorkflows.htm)
- CloudArchive and CloudTier for Organizations: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/CloudArchiveandCloudTierforOrg.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Admin/CloudArchiveandCloudTierforOrg.htm)
- Cohesity Python SDK, branch 7.3: [https://github.com/cohesity/cohesity_sdk](https://github.com/cohesity/cohesity_sdk)
- IBM Redbook SG24-8554, IBM Storage Defender with Storage Protect, chapter 6.
