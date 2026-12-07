# Repeat or restart a Classic-to-VPC migration with BRS

Change the source after a migration, run IBM's migration tool again, stop the tool during the restore, and see what each does to the copy and to the service.

![The Classic source is changed, the migration tool is planned and applied again, and the tool is stopped during the restore and started again.](images/repeat-and-restart-a-classic-to-vpc-migration.drawio.svg)

[Download the editable diagram](images/repeat-and-restart-a-classic-to-vpc-migration.drawio.svg). Bold labels are what this page does. Callout 1 is Classic source changed. Callout 2 is migration tool planned again. Callout 3 is vPC copy forced second copy. Callout 4 is tool stopped during the restore, then restarted.

By the end of this tutorial you will have:

- changed a source Linux server after a finished migration: 5 files edited, 3 added, 2 deleted and 1 MB changed inside a big file;
- planned a second run of the tool, forced it, and seen that it copies none of the changes;
- stopped the tool during the restore, started it again, and seen the second restore that results;
- the answers to what a repeat, a final sync and a crash do.

This tutorial uses the finished Linux migration of [Migrate Classic Linux files to VPC with IBM Cloud BRS](migrate-classic-servers-to-vpc-with-the-migration-tool.md). It was run on Linux only.

## Before you begin

- The Linux migration is finished: 507 files copied from the source to the target, and the Terraform state is in the `default` workspace on the Tool server.
- You can sign in to the Tool server and the source. The IBM Cloud API key is in the environment variable `TF_VAR_ibmcloud_api_key` on the Tool server. It is never written to a file.
- You have the instance GUID and tenant ID, and you can make an IAM token from your API key.

The steps use these placeholders. Replace each one once and keep the value.

- `<VSI_ID>` is the Classic ID of the source server, as it appears in the names of the tool's Terraform resources.
- `<BRS_GUID>` and `<TENANT_ID>` are the GUID and tenant ID of the instance.
- `<IAM_TOKEN>` is a bearer token made from your API key.
- `<MICROSECONDS>` is a start time in microseconds since 1 January 1970.

## Terms used in this tutorial

- **Tool server:** the Classic server on which the migration tool runs. Its Terraform state records what the tool created.
- **Terraform state:** the file in which Terraform records the resources it created. A resource that is not in the state is not known to Terraform.
- **`-replace`:** the Terraform option that destroys and creates one named resource again in a plan.
- **Plan and apply:** a plan lists the changes. An apply performs them.
- **Snapshot:** the backup that a run creates in the service.
- **Run request:** the Terraform resource that asks the service to start the backup run.
- **Lock file:** `.terraform.tfstate.lock.info`, a file that Terraform writes while it holds the state.
- **`kill -9`:** the hardest stop of a process. The process gets no chance to clean up.

## Step 1: Change the source

Change the source after the first copy so that a second copy would have something to carry. The commands edit 5 files, add 3, delete 2 and change 1 MB inside a big file, and then write a new checksum list.

```bash
cd /data
for i in 1 2 3 4 5; do echo "changed on repeat test" >> docs/f$i.txt; done
for i in 1 2 3; do head -c 3000 /dev/urandom | base64 > docs/new$i.txt; done
rm -f docs/f100.txt docs/f101.txt
dd if=/dev/urandom of=big/b1.bin bs=1M count=1 seek=5 conv=notrunc status=none
find /data -type f | sort | xargs sha256sum > /root/manifest-after.sha256
```

The new list holds 508 files. The old list, `manifest-before.sha256`, holds 507. They differ in 17 lines of `diff`.

## Step 2: Plan the tool again

Plan with the same variables file. The plan shows whether the tool sees anything to do.

```bash
terraform workspace select default
terraform plan -var-file=../scripts/terraforminput.auto.tfvars.json
```

The plan ends with `Plan: 1 to add, 0 to change, 0 to destroy.` The one item is a local file that holds the API key. No backup and no restore is planned. The tool treats the first copy as final.

## Step 3: Force a second copy

The tool has no step for a repeat. Terraform's `-replace` can force its parts to run again. This is not IBM's documented use. The command names the seven parts of one copy and saves the plan.

```bash
terraform plan -out=repeat.plan -var-file=../scripts/terraforminput.auto.tfvars.json \
  -replace=ibm_backup_recovery_protection_group_run_request.run_backup \
  -replace='null_resource.monitor_backup_progress["<VSI_ID>"]' -replace=null_resource.wait_for_snapshot_sync \
  -replace='null_resource.validate_snapshots["<VSI_ID>"]' -replace='ibm_backup_recovery.recover["<VSI_ID>-data"]' \
  -replace='null_resource.wait_recovery["<VSI_ID>-data"]' -replace='null_resource.cleanup_connector_files_linux["<VSI_ID>"]'
terraform apply repeat.plan
```

The plan reads `Plan: 8 to add, 0 to change, 7 to destroy.` The apply completes, but it copies nothing new. The new run request has the same ID as the first. The backup monitor prints `SUCCESS 100%` after 2 seconds, because it reads the first backup. The restore then runs on the first snapshot.

Check the target at `/mnt/mig/data` against both lists, as in step 6 of the Linux page. Table 1 shows what the check finds.

| Check on the target | Result |
|---|---|
| SHA-256 against the old list (507 files) | all match |
| SHA-256 against the new list (508 files) | 6 differ (the 5 edited files and the big file); 3 new files are missing |
| Files deleted on the source | still on the target |

Table 1. The target after the forced second run.

A second run neither copies the changes nor reports that it did not. A real second copy needs a new on-demand backup made in the Backup and Recovery console or API, and a restore. That path is not the tool and was not tested. For a real move, run the tool once, at the moment of the switch.

## Step 4: Stop the tool during the restore

Run the forced plan again. When the log shows `ibm_backup_recovery.recover[...]: Creating...`, stop the tool at once with the hardest stop. This is the worst case: the restore request has left, and the tool never records it.

```bash
pkill -9 -x terraform
```

The stop came one second after the restore request. Table 2 shows what was left.

| Where | State after the stop |
|---|---|
| Backup and Recovery | a restore started, status `Succeeded` |
| Terraform state | no record of that restore |
| `.terraform.tfstate.lock.info` | still on disk; it did not block the next plan, because Terraform releases its real lock when the process dies |
| Plug-in process | one `terraform-provider-null` process stayed running and did no harm |

Table 2. What a stop during the restore leaves.

## Step 5: Start the tool again

Plan and apply with the same variables.

```bash
terraform plan -var-file=../scripts/terraforminput.auto.tfvars.json -out=restart.plan
terraform apply restart.plan
```

The plan reads `Plan: 3 to add` (the restore, its wait and the key file). The apply ends with `Apply complete! Resources: 3 added`. The service then lists a second restore, also `Succeeded`. The tool did not find the first one. The data was not harmed, because both restores wrote the same snapshot over the same files. A restore of a very large data set would run twice.

List the recoveries before you start again. Call the API with the IAM token and the tenant header:

```bash
curl -s -H "Authorization: Bearer <IAM_TOKEN>" -H "X-IBM-Tenant-Id: <TENANT_ID>/" \
  "https://<BRS_GUID>.eu-de.backup-recovery.cloud.ibm.com/v2/data-protect/recoveries?startTimeUsecs=<MICROSECONDS>"
```

The tenant ID ends with a slash. The path `/v2/data-protect/recoveries` returns the list. The path `/v2/recoveries` returned an empty body.

## What this means

| Question | Answer |
|---|---|
| Can I run the tool again to catch up the changes? | No. |
| Is there a final sync? | No. The tool makes one full copy. |
| Can I restart after a crash? | Yes, for steps before the restore. A crash during the restore gives a second restore. |
| Is data lost after a crash? | Not in this test. |
| Do deletions on the source reach the target? | No. |

Table 3. Answers on repeat and restart.

These cases were not tested: the same steps on a Windows run, a stop during the backup, the agent install or the connector steps, and a run with a new migration name.

## Next steps

Remove the tool's resources as in [Migrate Classic Linux files to VPC with IBM Cloud BRS](migrate-classic-servers-to-vpc-with-the-migration-tool.md).

- [Assess the Classic-to-VPC migration tool](assess-the-classic-to-vpc-migration-tool.md) lists what the tool supports and its limits.

## Where these come from

- IBM `brs-classic-to-vpc-migration-releases`, tag `v5.0.0`: Terraform files and README.
- Terraform `-replace` option: [https://developer.hashicorp.com/terraform/cli/commands/plan#replace-address](https://developer.hashicorp.com/terraform/cli/commands/plan#replace-address)
