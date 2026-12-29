# Create an IBM Cloud Object Storage Cyber Vault Beta

Create a Cyber Vault Beta in us-south from the console or the API, read its two access keys, and check that your private network can reach its endpoint.

![Cyber Vault Beta created in us-south. The diagram shows: Write key and read key; Cyber Vault object lock, no default retention; VPC that may reach the vault.](images/create-an-ibm-cloud-object-storage-cyber-vault-beta.drawio.svg)

[Download the editable diagram](images/create-an-ibm-cloud-object-storage-cyber-vault-beta.drawio.svg). Bold labels are what this page creates. Callout 1 is write key and read key. Callout 2 is Cyber Vault object lock, no default retention.

By the end of this tutorial you will have:

- an `active` Cyber Vault with object lock on, no default retention, and access limited to your VPC;
- a write key and a read key, both stored as service keys on your Object Storage instance;
- a check that the vault's direct endpoint answers from inside the VPC;
- the commands that delete the vault and its keys.

The vault is a Beta. It runs in `us-south` only, with no SLA and no support. [Get access to the IBM Cloud Object Storage Cyber Vault Beta](get-access-to-the-cyber-vault-beta.md) puts your account on the allow list first.

## Before you begin

- The account is on the Beta allow list, and your user has the roles **Cyber Vault Reader** and **Cyber Vault Manager**, as the page [Get access to the IBM Cloud Object Storage Cyber Vault Beta](get-access-to-the-cyber-vault-beta.md) sets up.
- You have a Cloud Object Storage instance on the Standard plan and the **Editor** or **Administrator** role on it.
- You have the CRN of a VPC that holds the backup cluster. The vault accepts requests only from the VPCs and private IP ranges that you name.
- The API route needs `ibmcloud`, `curl` and `jq`, and an IBM Cloud API key in the variable `IC_API_KEY`.

The steps use these placeholders. Replace each one once.

- `<ACCOUNT_ID>` is the ID of the IBM Cloud account.
- `<COS_INSTANCE_CRN>` is the CRN of the Object Storage instance.
- `<VPC_CRN>` is the CRN of the VPC that may use the vault. `<VPC_CIDR>` is its address range, for example `10.254.0.0/20`.
- `<VAULT_ID>` and `<VAULT_NAME>` are the ID and the name that the service returns.

## Terms used in this tutorial

- **Object lock:** a Cloud Object Storage setting that stops anyone deleting or changing an object until its lock date. In **compliance** mode, nobody can shorten the lock, not even an administrator.
- **Default retention:** a lock that Cloud Object Storage puts on every new object in the bucket. A value of 0 means that there is none, and the backup software sets the lock on each object. Data Protect needs this.
- **Write key and read key:** two HMAC service keys that the vault creates. HMAC keys are an access key ID and a secret access key that work like Amazon S3 keys. The write key can write archive data. The read key can only read.
- **Context-based restrictions (CBR):** network rules that limit which VPCs and IP ranges can reach the vault.
- **Direct endpoint:** the address `s3.direct.us-south.cloud-object-storage.appdomain.cloud`, which a VPC reaches over IBM's private network.
- **`provider_managed` encryption:** IBM creates and rotates the encryption keys of the vault. You cannot choose other keys.

## Step 1: Open a session in us-south

Sign in with the IBM Cloud CLI, targeting `us-south` and the resource group of your Object Storage instance, and get an IAM token for the API. The `sed` removes the `Bearer ` prefix that the API call adds again.

```bash
ibmcloud login --apikey "$IC_API_KEY" -r us-south -g <RESOURCE_GROUP> -q
TOK=$(ibmcloud iam oauth-tokens --output json | jq -r .iam_token | sed 's/^Bearer //')
```

In the console route, open **Cloud Object Storage > Overview**, then **Cyber Vault** in the left menu. Open the page from the menu: opening its address (`/objectstorage/cyberVault`) directly left a blank page with no Cyber Vault menu item. The list shows each vault's Object Storage instance, status, location, encryption, **Retention** and creation date. **Retention** is the default retention, not a maximum lock. The next screenshot shows three active vaults because it was taken on a later visit to an account that held vaults from earlier tests. The six vaults that failed before the account was on the allow list are not in it.

![Cyber Vaults: three vaults, all Active, us-south, Provider-managed, Retention 0 days](../../cyber-vault/tutorials/images/V2-1-cyber-vault-list.png)

The console page is marked **Beta** and has a banner that says the Beta is offered for evaluation and testing, with no warranties, SLAs or support.

## Step 2: Create the vault

A vault takes a name, an Object Storage instance, a retention setting and a network limit. The request in this step asks for no default retention (`default_days` 0) and a maximum lock of 3 days, and names the VPC and the address range that may use the vault. The vault cannot be changed after it is created. The maximum of 3 days did not limit what Data Protect later set: the vault accepted data locks of 9 to 15 days (see [Archive IBM Storage Defender backups to the Cyber Vault Beta](archive-storage-defender-backups-to-the-cyber-vault-beta.md)). IBM's [provisioning page](https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-cyber-vault-provisioning) calls `maximum_days` the maximum retention period and lists no exception.

```bash
cat > cv-create.json <<'EOF2'
{
  "name": "<VAULT_PREFIX>",
  "description": "Archive target for Data Protect",
  "region": "us-south",
  "existing_cos_instance_id": "<COS_INSTANCE_CRN>",
  "retention_config": {"minimum_days": 0, "default_days": 0, "maximum_days": 3},
  "encryption_config": {"type": "provider_managed"},
  "network_isolation_config": {
    "allowed_vpc_crns": ["<VPC_CRN>"],
    "allowed_ip_ranges": ["<VPC_CIDR>"]
  }
}
EOF2
curl -s -w '\nHTTP %{http_code}\n' -X POST https://solutions.private.cloud-object-storage.cloud.ibm.com/v1/cyber_vaults \
  -H "Authorization: Bearer $TOK" -H 'Content-Type: application/json' -d @cv-create.json
```

The call returned HTTP 202 with the status `provisioning`. The service adds `-vault-` and the first 8 characters of the vault ID to the name you give, so `<VAULT_NAME>` differs from `<VAULT_PREFIX>`.
<!-- ev: create-call -->

These fields have rules:

- `existing_cos_instance_id` is required, because the request has no `credential_mode` and the default is `auto_hmac`.
- `minimum_days` 0 gives a default of 0. With `minimum_days` 1, the service raised `default_days` from 0 to 1 and stored 1, 1 and 3.
- At least one of `allowed_vpc_crns` and `allowed_ip_ranges` is required. The IP ranges must be private (RFC 1918).

In the console route, click **Create Cyber Vault**. A warning says that the configuration cannot be modified once created. Type a **Vault name prefix** and pick the **COS instance**. **Location** offers only **Dallas (us-south)**.

The form fills in **Default retention (days)** with 30. Every object would then be locked for a month. Set it to **0**, so that Data Protect sets each object's lock from its archive retention. The form has no field for a maximum lock.

![Create Cyber Vault: Location Dallas (us-south); Object lock retention period, Default retention (days) 30; Time-based write restrictions Disabled](../../cyber-vault/tutorials/images/V2-2-create-default-retention.png)

Leave **Time-based write restrictions** off. Under **Context-based restrictions**, click **Add Context-based restrictions**, keep **VPC**, pick the VPC that holds the Data Protect cluster, and click **Save**. The other choices are **Cross-account VPC** and **IP address**.

![Add Context-based restrictions: VPC chosen](../../cyber-vault/tutorials/images/V2-3-create-network-vpc.png)

**Encryption** has no choice: IBM creates and rotates FIPS 140-2 Level 3 certified keys. Tick the licence agreement and click **Create**. The console showed "now provisioning".
<!-- ev: console-create -->

## Step 3: Wait until the vault is active

Poll the status. The first answers are `provisioning`.

```bash
curl -s -H "Authorization: Bearer $TOK" https://solutions.private.cloud-object-storage.cloud.ibm.com/v1/cyber_vaults/<VAULT_ID>/status
```

The status read `provisioning` at 8 and 19 seconds after the request and `active` at about 30 seconds. The console showed **Active** on the next refresh, about 20 seconds after the create. A status of `failed` within 17 to 40 seconds, with no error text, means that the account is not on the allow list. [Get access to the IBM Cloud Object Storage Cyber Vault Beta](get-access-to-the-cyber-vault-beta.md) covers it.
<!-- ev: active -->

## Step 4: Read the vault's endpoints and keys

Read the vault's record. It lists the endpoints, the retention and the network limits.

```bash
curl -s -H "Authorization: Bearer $TOK" https://solutions.private.cloud-object-storage.cloud.ibm.com/v1/cyber_vaults/<VAULT_ID>
```

The active vault had `credential_mode` `auto_hmac`, a private endpoint `https://<VAULT_NAME>.s3.private.us-south.cloud-object-storage.appdomain.cloud` and a direct endpoint on `s3.direct.us-south`. Its retention was stored as asked, 0, 0 and 1 days in that run, and its network limits were the VPC and the IP range that the request named. A `bucket-head` request from a workstation outside the allowed network returned HTTP 403, which is the expected result.
<!-- ev: active-vault -->

The vault creates two service keys on the Object Storage instance, named `<VAULT_NAME>-write-key` and `<VAULT_NAME>-read-key`. Read them with `ibmcloud resource service-key <VAULT_NAME>-write-key` and never print them in a shared place. In the console, click the vault's name. The page shows the endpoints, **Object lock default retention period**, **CBR Enabled**, the network restrictions and the two **Access Credentials**, each behind **View credential**. Give the write key to the backup cluster and keep the read key apart.

![Vault details: Active, Provider Managed Key Protect Keys, private and direct us-south endpoints, Object lock default retention period 0 days, CBR Enabled; the write key listed](../../cyber-vault/tutorials/images/V2-4-vault-details.png)

## Step 5: Check the path from the VPC

Send a header-only request to the direct endpoint from a server inside the VPC. No data is sent. A 405 or 403 answer means that the endpoint resolved and answered.

```bash
curl -sI -o /dev/null -m 10 -w '%{http_code} %{time_total}s\n' https://s3.direct.us-south.cloud-object-storage.appdomain.cloud
```

| From | Generic direct endpoint | `<VAULT_NAME>` direct endpoint | Generic private endpoint |
|---|---|---|---|
| Linux server in the VPC | 405 in 0.63 s | 403 in 0.79 s | timeout |
| Bare metal server in the VPC | 405 in 0.62 s | 403 in 0.97 s | timeout |
| Workstation over a VPN | timeout | timeout | timeout |

Table 1. Header-only requests to the us-south endpoints.

Use the direct endpoint from the VPC. A TCP connect from the VPC to `us-south` took about 125 ms. The vault name in the second column was that of a vault that was never made active, so its 403 shows only that the name resolves.
<!-- ev: reach -->

## Next steps

Delete a vault that you no longer need. IBM says that a vault with locked objects cannot be deleted. A delete request on a vault that held locked data was accepted and left the vault in `deleting`, so read the real lock dates before you plan a delete (see [Archive IBM Storage Defender backups to the Cyber Vault Beta](archive-storage-defender-backups-to-the-cyber-vault-beta.md)).

```bash
curl -s -X DELETE -H "Authorization: Bearer $TOK" https://solutions.private.cloud-object-storage.cloud.ibm.com/v1/cyber_vaults/<VAULT_ID>
ibmcloud resource service-key-delete <VAULT_NAME>-read-key -f
ibmcloud resource service-key-delete <VAULT_NAME>-write-key -f
```

The delete call returned HTTP 202 with `Vault deletion initiated`, and the list showed no vaults 30 seconds later. The list leaves out a vault that is still `deleting`, so an empty list does not show that the vault is gone; read the vault by its ID to check. In a run on 26 December 2026, two vaults were still `deleting` 59 minutes after the delete call. The two keys and their service IDs stayed until the key delete commands ran.

- [Add the Cyber Vault Beta to IBM Storage Defender as a target](add-the-cyber-vault-beta-to-storage-defender-as-a-target.md) registers this vault in a Data Protect cluster.

## Where these come from

- IBM Cloud Object Storage, Cyber Vault overview: [https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-cyber-vault-overview](https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-cyber-vault-overview)
- IBM Cloud docs source for the provisioning topic: [https://github.com/ibm-cloud-docs/cloud-object-storage](https://github.com/ibm-cloud-docs/cloud-object-storage)
