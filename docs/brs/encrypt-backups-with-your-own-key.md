# Encrypt IBM Cloud Backup and Recovery with your own key

Order an IBM Cloud Backup and Recovery instance that uses your own root key in Key Protect, and check that the key is tied to the instance.

![An authorization lets Backup and Recovery use Key Protect. A root key is created and the instance is ordered with it. Disabling the key stops API calls.](images/encrypt-backups-with-your-own-key.drawio.svg)

[Download the editable diagram](images/encrypt-backups-with-your-own-key.drawio.svg). Bold labels are what this page creates. Callout 1 is authorization: service may use key store. Callout 2 is root key in Key Protect. Callout 3 is backup and Recovery instance with key.

By the end of this tutorial you will have:

- an authorization that lets Backup and Recovery read your Key Protect instance;
- a root key in Key Protect;
- a new Backup and Recovery instance, `active`, that holds the key's CRN;
- a registration in Key Protect that lists the instance as a user of the key.

IBM takes the key only when the instance is created. You cannot change the key of an existing instance, so this tutorial orders a second instance.

## Before you begin

- A Key Protect instance in the same region as the new Backup and Recovery instance, and the IBM Cloud CLI with the `kp` plug-in (version 0.11.16 was used).
- A resource group for the new instance. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md) shows the order without a key.

The steps use these placeholders. Replace each one once and keep the value.

- `<KP_GUID>` is the GUID of the Key Protect instance.
- `<KEY_ID>` and `<KEY_CRN>` are the ID and CRN of the root key. Step 2 prints them.
- `<RESOURCE_GROUP>` is the resource group, and `<NEW_GUID>` the GUID of the new instance.
- `<IAM_TOKEN>` and `<TENANT_ID>` are a bearer token and the tenant ID of the new instance.

## Terms used in this tutorial

- **Key Protect:** the IBM Cloud service that stores root keys.
- **Root key:** a key in Key Protect that protects other keys. The instance's data is protected by this key.
- **CRN:** the cloud resource name, the unique identifier of an IBM Cloud resource.
- **Service-to-service authorization:** an IAM policy that lets one service use another. Here Backup and Recovery gets the role Reader on Key Protect.
- **Registration:** the record in Key Protect of a resource that uses a key.

## Step 1: Grant Backup and Recovery access to the key store

Create an authorization policy so that the service can read the key store. Reader is enough. Give it for one key store, not for all instances.

```bash
ibmcloud iam authorization-policy-create backup-recovery kms Reader --target-service-instance-id <KP_GUID>
```

The command creates the policy. In the console, the order form makes the same policy when you click **Authorize** in step 3.

## Step 2: Create the root key

Create the key and read its CRN.

```bash
ibmcloud kp key create brs-root -i <KP_GUID>
ibmcloud kp key show <KEY_ID> -i <KP_GUID> --output json | jq -r .crn
```

The second command prints the key's CRN. In the console, open the Key Protect instance, click **Add key**, keep **Create key** and **Root key**, type a name and click **Add**. The console shows "Key 'brs-root' has been created".

![Add key: Create key, Root key, key name.](../../ibm-brs/tutorials/images/B7g-1-create-key.png)

## Step 3: Order the instance with the key

Order the instance and pass the key CRN in `kms-root-key-crn`. The state was `provisioning` at once and `active` after about 70 seconds.

```bash
ibmcloud resource service-instance-create brs-byok backup-recovery premium eu-de -g <RESOURCE_GROUP> \
  -p '{"kms-root-key-crn":"<KEY_CRN>"}'
```

In the console, open the Backup and Recovery create page as in the order page. Choose the region, a name and the resource group. Under **Configure integration**, **Encryption** is on and may be filled in with another key. Click **Edit**. In **Configure encryption**, **Select KMS instance** lists the Key Protect instances of the account. Pick yours and click **Select**. Under **Associate key**, keep **Select existing key**, pick the root key and click **Select**.

![Configure encryption, Associate key: Select existing key, the root key chosen.](../../ibm-brs/tutorials/images/B7g-2-select-key.png)

**Review** shows **Service authorization required**: Backup and Recovery (source resource **All**) to Key Protect, role **Reader**, target the key. Click **Authorize**. The box changes to "Service to service authorization policy found". Click **Confirm**. The policy that was made covers the whole key store, not only the key that the dialog showed.

![Review: the key store and key; Service to service authorization policy found; Backup and Recovery, All, Key Protect, Reader.](../../ibm-brs/tutorials/images/B7g-3-authorize.png)

**Encryption** now says **Configured, authorized**. Tick the terms and click **Create**. The instance was created and `active` within a minute.

![Configure integration: Encryption on, Configured, authorized; the summary shows the region, Premium and the instance name.](../../ibm-brs/tutorials/images/B7g-4-encryption-set.png)

## Step 4: Check that the key is tied to the instance

List the registrations of the key. Key Protect lists the new instance as a user of the key.

```bash
ibmcloud kp registrations -i <KP_GUID> --key-id <KEY_ID>
```

The output shows a Resource CRN `crn:v1:bluemix:public:backup-recovery:eu-de:a/<ACCOUNT>:<NEW_GUID>::`. The new instance answers `GET /v2/data-protect/policies` with HTTP 200 and lists the four default policies. The key's entry in the Key Protect key list shows 1 resource. Check the tie with the CLI, not with the instance page. The instance page showed **Encryption: Provider managed** for this instance.
<!-- ev: tie -->

![The new instance's Details: Active, Premium, eu-de, Encryption "Provider managed".](../../ibm-brs/tutorials/images/B7g-5-instance-page.png)

## Step 5: Disable the key and call the API

Disable the key, call the configuration API for two minutes, then enable the key. In Key Protect the key's menu has **Disable** and **Enable**.

```bash
ibmcloud kp key disable <KEY_ID> -i <KP_GUID>
curl -s -H "Authorization: <IAM_TOKEN>" -H "X-IBM-Tenant-Id: <TENANT_ID>" https://<NEW_GUID>.eu-de.backup-recovery.cloud.ibm.com/v2/data-protect/policies
ibmcloud kp key enable <KEY_ID> -i <KP_GUID>
```

Run the `curl` call every 20 seconds while the key is disabled. It answered HTTP 200 every time, and after the key was enabled. The policy list is configuration. It is not the backup data in the object store, which IBM says the key protects. The instance held no backup, so this step does not show whether a disabled key stops a backup or a restore.
<!-- ev: disable -->

![Keys: the root key Disabled, with 1 associated resource.](../../ibm-brs/tutorials/images/B7g-6-key-disabled.png)

## Next steps

- Delete the test instance and the key when you no longer need them. A new Key Protect instance lists a regional charge of USD 122 a month.
- Not covered: a backup and a restore while the key is disabled, key rotation, deleting the key, and Hyper Protect Crypto Services.
- [Read and set up alerts in IBM Cloud Backup and Recovery](set-up-backup-alerts.md) is the next page.

## Where these come from

- Backup and Recovery documentation: [https://cloud.ibm.com/docs/backup-recovery](https://cloud.ibm.com/docs/backup-recovery)
