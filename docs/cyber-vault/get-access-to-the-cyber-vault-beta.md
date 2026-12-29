# Get access to the IBM Cloud Object Storage Cyber Vault Beta

Ask IBM to add your account to the closed Cyber Vault Beta, grant two IAM roles, and prove with a test vault that the account can create vaults.

By the end of this tutorial you will have:

- a support case that asks IBM to add the account to the Beta;
- a user with the roles **Cyber Vault Reader** and **Cyber Vault Manager** on Cloud Object Storage;
- a list call that returns HTTP 200, which proves the roles work;
- a test vault that reached `active` and was deleted, which proves the account is on the allow list.

"Cyber vault" on this page means the IBM Cloud Object Storage Cyber Vault **Beta**. It is not the deployable architecture "COS Cyber Vault for Storage Defender", which is a separate product. The next page, [Create an IBM Cloud Object Storage Cyber Vault Beta](create-an-ibm-cloud-object-storage-cyber-vault-beta.md), creates the real vault.

![Architecture of this tutorial: in an IBM Cloud account on the Beta allow list, an IAM user policy with two Cyber Vault roles (1) lets the user list vaults on the Cyber Vault Beta service (2) and create a test vault (3). An existing Object Storage instance is shown in grey.](images/get-access-to-the-cyber-vault-beta.drawio.svg)

[Download the editable diagram](images/get-access-to-the-cyber-vault-beta.drawio.svg) to open it in draw.io. Bold labels are created in this tutorial. Grey labels exist before you start.

1. The IAM user policy with the two Cyber Vault roles (step 2).
2. The list call that proves the roles work (step 3).
3. The test vault that proves the account is on the allow list (step 4).

## Before you begin

- You can sign in to the IBM Cloud account and run the `ibmcloud` CLI, with `curl` and `jq` installed.
- The account has a Cloud Object Storage instance on the Standard plan.
- `<ACCOUNT_ID>` is the ID of the account. `<USER_EMAIL>` is the IBM Cloud user that creates the vaults.

## Terms used in this tutorial

- **Cyber Vault (Beta):** a Cloud Object Storage feature. One API call creates a locked bucket, two access keys and network rules. It runs in `us-south` only. The Beta has no SLA, no warranty and no support, and is not for production, according to [IBM's Cyber Vault overview](https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-cyber-vault-overview).
- **Allow list:** the list of accounts that IBM has enabled for the closed Beta. An account that is not on it can call the API, but every vault it creates ends in `failed`.
- **Cyber Vault Reader and Cyber Vault Manager:** two IAM roles on Cloud Object Storage. Reader lists vaults. Manager creates them. The "all IAM services" administrator policy does not include them.
- **IAM token:** a short-lived credential that the `ibmcloud` CLI prints. API calls send it in the `Authorization` header.

## Step 1: Ask IBM to add the account to the Beta

IBM's onboarding page says to open a support case. Open **Help**, then **Support center**, then **Create a case**. Choose the category **Cloud Object Storage**, the topic **Cloud Object Storage – Access/Security** and the subtopic **COS Cyber Vault**. Use this subject:

```text
Onboarding Request for IBM Cloud Cyber Vault Beta
```

In the description, give IBM's template fields: the account ID, the use case (an immutable archive target for backups) and the backup software (IBM Storage Defender Data Protect). IBM then sends an email that confirms access and lists any extra steps.

An account on Basic support cannot open this case. Ask your IBM representative to request access for the account instead.

<!-- ev: onboarding -->

## Step 2: Grant the two Cyber Vault roles

Give the user both roles on Cloud Object Storage at account level. `--service-name cloud-object-storage` limits each policy to that service.

```bash
ibmcloud iam user-policy-create <USER_EMAIL> --roles "Cyber Vault Reader" --service-name cloud-object-storage
ibmcloud iam user-policy-create <USER_EMAIL> --roles "Cyber Vault Manager" --service-name cloud-object-storage
```

The first command printed `policy created: <POLICY_ID> roles=Cyber Vault Reader`. A read-back showed one policy that holds both roles.
<!-- ev: roles -->

The user also needs the **Editor** or **Administrator** role on the Cloud Object Storage instance. Wait about 20 seconds after a grant before the next call.

## Step 3: Check that the roles work

Get an IAM token without its `Bearer ` prefix, then list the vaults in the account. The `sed` removes the prefix, because the call adds its own. A token that still starts with `Bearer ` makes the header read `Bearer Bearer <token>`, and a create call then failed with HTTP 500 and the message said that the token was malformed because it contained `bearer`.

```bash
TOK=$(ibmcloud iam oauth-tokens --output json | jq -r .iam_token | sed 's/^Bearer //')
curl -s -H "Authorization: Bearer $TOK" \
  "https://solutions.private.cloud-object-storage.cloud.ibm.com/v1/cyber_vaults?account_id=<ACCOUNT_ID>"
```

Before the Reader role, the call returned HTTP 403 with `forbidden: not authorized to list cyber vaults in account`. After the role, it returned HTTP 200 with `{"count":0,"vaults":[]}`.

A 200 answer proves only that the role works. It does not prove that the account is on the allow list.
<!-- ev: list-call -->

## Step 4: Check the allow list with a test vault

Only a create call shows whether the account is on the allow list. [Create an IBM Cloud Object Storage Cyber Vault Beta](create-an-ibm-cloud-object-storage-cyber-vault-beta.md) gives the create request. For this check, use the shortest retention (`minimum_days` 0, `default_days` 0, `maximum_days` 1) and store no data.

| Account state | What the create call returned |
|---|---|
| Not on the allow list | HTTP 202, then the status `failed` within 17 to 40 seconds, with no error text |
| On the allow list | HTTP 202, then the status `active` about 30 seconds later |

Table 1. The create result for an account that is not on the allow list and one that is.

Six create attempts with different retention values, network settings and Object Storage instances all failed the same way before the account was on the list. One create worked afterwards.

Delete the test vault with the delete call on the next page. The delete removes the vault from the vault list but left its two keys and two service IDs, `<VAULT_NAME>-read-key` and `<VAULT_NAME>-write-key`, for at least 4.5 minutes. Delete the keys by hand:

```bash
ibmcloud resource service-key-delete <VAULT_NAME>-read-key -f
ibmcloud resource service-key-delete <VAULT_NAME>-write-key -f
```

Each command printed that the key was deleted successfully.
<!-- ev: allow-list-check -->

Two other signs are weaker than a create. An allowed account sees a **Cyber Vault** page under **Cloud Object Storage** in the console. IBM sends an onboarding email.

## Next steps

Remove the user policy if you stop using the Beta: list the user's policies with `ibmcloud iam user-policies <USER_EMAIL>` and delete the one that holds the Cyber Vault roles.

- [Create an IBM Cloud Object Storage Cyber Vault Beta](create-an-ibm-cloud-object-storage-cyber-vault-beta.md) creates the vault that Storage Defender archives to.

## Where these come from

- IBM Cloud Object Storage, Cyber Vault overview: [https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-cyber-vault-overview](https://cloud.ibm.com/docs/cloud-object-storage?topic=cloud-object-storage-cyber-vault-overview)
- IBM Cloud docs source for the onboarding and provisioning topics: [https://github.com/ibm-cloud-docs/cloud-object-storage](https://github.com/ibm-cloud-docs/cloud-object-storage)
- IBM Cloud support case form: [https://cloud.ibm.com/unifiedsupport/cases/form](https://cloud.ibm.com/unifiedsupport/cases/form)
