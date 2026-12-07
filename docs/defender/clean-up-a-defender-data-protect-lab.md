# Clean up a Defender Data Protect lab on IBM Cloud

Delete a Data Protect cluster, the servers it protected and the IBM Cloud services around it in an order that works, then check that nothing is left to bill.

By the end of this tutorial you will have:

- no source or helper servers, and no bare metal hosts, so no Data Protect cluster;
- the objects of the lab removed from a shared OpenShift cluster, with its access list put back as it was;
- emptied and deleted archive buckets, and the encryption keys that protected them;
- no lab services, VPC, subnets, gateways, security groups or SSH keys left;
- a check that lists what remains in the resource group.

![The lab is removed in five groups, in this order: servers, bare metal hosts with their clusters, buckets then keys, other services, and the network last.](images/clean-up-a-lab.drawio.svg)

[Download the editable diagram](images/clean-up-a-lab.drawio.svg). Bold labels with numbers are removed in this tutorial; the frame holds what earlier tutorials built.

1. Source and helper servers (step 2).
2. Bare metal hosts, and the clusters that run on them (step 3).
3. Buckets, then the keys that encrypt them (step 5).
4. Other services (step 6).
5. The network, last (step 7). Objects on a shared OpenShift cluster come between 2 and 3, in step 4.

## Before you begin

- You have finished with the lab and want it gone. Deletes in this tutorial cannot be undone.
- You are signed in with the IBM Cloud CLI to the account, region and resource group of the lab. `<LAB_RESOURCE_GROUP>` is its name and `<LAB_RESOURCE_GROUP_ID>` its ID.
- You wrote down what you keep. In the test, the Cloud Object Storage instance, the images bucket, the cyber vaults with their keys and service IDs, one context-based restriction (CBR) rule and zone for Object Storage, and the container registry namespace stayed. The Object Storage instance and the images bucket hold the installation images that [Download IBM Storage Defender Data Protect for KVM](download-ibm-storage-defender-data-protect.md) stages, so a new lab can start from them without downloading again. Delete them too if you build no more labs.
- Clusters from [Install Data Protect on a bare metal KVM server](install-data-protect-on-a-bare-metal-kvm-server.md) run as KVM guests on bare metal servers. Deleting the server deletes the guest, its groups, snapshots and target registrations. To keep the host, read the note after step 3.

## Terms used in this tutorial

- **Hard stop:** a stop of a bare metal server that does not wait for the operating system. IBM Cloud deletes a bare metal server only when it is `stopped`.
- **Object lock:** a bucket setting that blocks deletion of an object until a date. A governance lock can be bypassed by a user with the right role. A compliance lock cannot be bypassed, by anyone, before its date.
- **Delete marker and version:** a versioned bucket keeps old versions of an object and marks deletions. All of them must go before the bucket can be deleted.
- **Key Protect key:** an encryption key held in Key Protect. A bucket that uses it cannot be read once the key is deleted.
- **CBR zone and rule:** context-based restriction objects that limit which addresses reach a service.
- **Transit gateway connection:** the link between the lab VPC and a transit gateway that other networks share.

## Step 1: List what the lab owns

List the resource types in the lab's resource group so that you know what to delete. Some lab objects live outside it: a connection on a shared transit gateway, a private DNS zone, CBR zones and namespaces on a shared OpenShift cluster. Steps 4 to 7 cover them.

```bash
ibmcloud resource search 'resource_group_id:<LAB_RESOURCE_GROUP_ID>' --output json | jq -r '.items[].type' | sort | uniq -c
```

The command prints a count for each resource type.

## Step 2: Delete the servers

Delete every source and helper server. Each step of this tutorial frees something the next one needs. Replace the names with your servers.

```bash
for n in <SERVER_1> <SERVER_2> <SERVER_3>; do
  printf '%s: ' $n; ibmcloud is instance-delete $n -f 2>&1 | grep -E 'accepted|FAILED|not found' | head -1
done
ibmcloud is instances --resource-group-name <LAB_RESOURCE_GROUP> --output json | jq -r '.[].name'
```

Each delete printed "Deletion request for instance `<NAME>` has been accepted". Ten minutes later the list was empty. The data volumes were made with "delete with the server" set, so they went with the servers. For a server you did not build, check first:

```bash
ibmcloud is instance-volume-attachments <INSTANCE> --output json | jq -r '.[]|"\(.volume.name) \(.delete_volume_on_instance_delete)"'
```

A volume attached to nothing stays and bills. Delete it with `ibmcloud is volume-delete <VOLUME> -f`.

## Step 3: Stop and delete the bare metal hosts

A running bare metal server cannot be deleted. Stop it with a hard stop, then delete it. A hard stop gives the guest no clean shutdown, which does not matter here because the disks are deleted too.

```bash
ibmcloud is bare-metal-server-stop <BM_1> -f --type hard
ibmcloud is bare-metal-server-stop <BM_2> -f --type hard
ibmcloud is bare-metal-server-delete <BM_1> <BM_2> -f
ibmcloud is bare-metal-servers --resource-group-name <LAB_RESOURCE_GROUP> --output json | jq -r '.[].name'
```

Both servers were `stopped` 29 seconds after the stop, then `deleting` for about 3 minutes, and the last command printed nothing. The delete on a running server printed nothing and did nothing for ten minutes. Run on a server that was not `stopped`, it prints `server_status_conflict`: "The bare metal server is not in STOPPED status. Stop the server first and try again."

If you keep the host, clean up inside the cluster instead. Remove the archive copies and the target: set `daysToKeep` to 0 for the archive target with a `PUT` on the group's runs, then `DELETE /irisservices/api/v1/public/vaults/<TARGET_ID>`. The target shows "Unregistering" and then disappears. Data in a locked bucket stays. To remove only the guest, run `virsh destroy <GUEST_NAME>` and `virsh undefine <GUEST_NAME> --remove-all-storage` on the host, which removes the boot, metadata and data disks. A policy that archives on a schedule keeps adding locked data until you remove the archive from it.

## Step 4: Remove objects from a shared OpenShift cluster

Skip this step if the lab left nothing on a shared OpenShift cluster. Delete only what the lab made, because the cluster is shared and live. In the test, the cluster API sat behind a CBR zone that did not hold the workstation's address. The test added the address, did the work and put the zone back. `zone-update` replaces the whole zone, so save it first and send the whole definition back.

```bash
ibmcloud cbr zone <ZONE_ID> --output json > zone-original.json
ibmcloud cbr zone-update <ZONE_ID> --file zone-new.json
oc config current-context | cut -d/ -f1
oc delete clusterrolebinding <CLUSTER_ROLE_BINDING>
for n in <NAMESPACE_1> <NAMESPACE_2>; do oc delete namespace $n --wait=false; done
ibmcloud cbr zone-update <ZONE_ID> --file zone-restore.json
```

`zone-new.json` is the saved definition with one more entry, `{"type":"ipAddress","value":"<WORKSTATION_PUBLIC_IP>"}`. `zone-restore.json` is the saved definition with the same name, description and addresses. The `oc config` line must print the name of the shared cluster before you delete anything. The zone went from 6 addresses to 7 and back to 6. The namespaces took 5 running VMs and 11 volumes with them, and no volume was left. Leave alone what belongs to the cluster, such as the `openshift-adp` namespace and the Velero custom resource definitions.

## Step 5: Empty the buckets, delete them, then delete the keys

Read the object lock of each bucket and its object dates first. Archive data under a lock stays until its date, and the cluster's deletion does not remove it.

```bash
E=https://s3.<REGION>.cloud-object-storage.appdomain.cloud
curl -s -H "Authorization: Bearer <IAM_TOKEN>" "$E/<BUCKET>?object-lock"
curl -s -H "Authorization: Bearer <IAM_TOKEN>" "$E/<BUCKET>?max-keys=1000"
```

For the dates on objects, send a HEAD request for each object and read the headers `x-amz-object-lock-mode` and `x-amz-object-lock-retain-until-date`. In the test, two buckets had compliance locks that had expired and one had a governance lock that ended later.

To empty a bucket, delete every version and every delete marker, 1,000 at a time. A short script does this through the S3 API with an IAM token:

1. `GET /<BUCKET>?versions&max-keys=1000` lists up to 1,000 versions and delete markers.
2. `POST /<BUCKET>?delete` sends an XML list of `<Object><Key>…</Key><VersionId>…</VersionId></Object>`, a `Content-MD5` header and the header `x-amz-bypass-governance-retention: true`.
3. Repeat until the list is empty. A bucket without versioning lists no version IDs, so list with `GET /<BUCKET>?list-type=2` and delete by key.
4. `DELETE /<BUCKET>` answers HTTP 204.

The script emptied 7 buckets, 62,201 objects in the largest, and each bucket delete answered HTTP 204. Make the script check each bucket name against a fixed pattern before it deletes anything: a script aimed at the wrong name cannot be undone. For a bucket without versioning the CLI is enough: list the keys, split them into files of 1,000, run `ibmcloud cos objects-delete --delete file://<CHUNK>.json` for each, then `ibmcloud cos bucket-delete --bucket <BUCKET> --region <REGION> --force`.

Delete a Key Protect key only when no bucket uses it. Then delete the Key Protect instance.

```bash
curl -s -X DELETE -H "Authorization: Bearer <IAM_TOKEN>" -H "bluemix-instance: <KP_GUID>" "https://<REGION>.kms.cloud.ibm.com/api/v2/keys/<KEY_ID>?force=true"
ibmcloud resource service-instance-delete <KP_INSTANCE> -g <LAB_RESOURCE_GROUP> -f --recursive
```

Each key delete answered HTTP 204, and the instance reported "is deleted successfully".

## Step 6: Delete the other services

Delete the Backup and Recovery instances, the Cloud Logs instance and the service ID. Delete the Cloud Logs instance by name with `-g`: a delete by GUID or by CRN answered "Service instance … was not found".

```bash
ibmcloud resource service-instance-delete <BRS_INSTANCE> -g <LAB_RESOURCE_GROUP> -f
ibmcloud resource service-instance-delete <LOGS_INSTANCE_NAME> -g <LAB_RESOURCE_GROUP> -f
ibmcloud iam service-id-delete <SERVICE_ID> -f
```

Each answered "is deleted successfully" or "is deleted". Next, remove a private DNS zone. Unlink it from the VPC first: a zone that is still linked cannot be deleted, and the delete answers "Only allow deleting zones not in ACTIVE state."

```bash
ibmcloud dns permitted-network-remove <ZONE_ID> <VPC_ID> -i <DNS_INSTANCE_ID> -f
ibmcloud dns zone-delete <ZONE_ID> -i <DNS_INSTANCE_ID> -f
ibmcloud cbr rule-delete <RULE_ID>
ibmcloud cbr zone-delete <ZONE_ID>
```

Both DNS commands answered OK, as did each CBR delete. The CBR commands take the ID alone. With `-f`, `ibmcloud cbr rule-delete` printed the help text and deleted nothing.

## Step 7: Delete the network last

Everything that steps 2 to 6 delete sits in the network, so delete it last. On a shared transit gateway, delete only the lab's connection.

```bash
ibmcloud tg connection-delete <TGW_ID> <LAB_CONNECTION_ID> -f
ibmcloud is endpoint-gateway-delete <COS_ENDPOINT_GATEWAY> -f
ibmcloud is endpoint-gateway-delete <BRS_ENDPOINT_GATEWAY> -f
for s in <SUBNET_1> <SUBNET_2>; do ibmcloud is subnet-public-gateway-detach $s -f; done
for s in <SUBNET_1> <SUBNET_2>; do ibmcloud is subnet-delete $s -f; done
ibmcloud is public-gateway-delete <PUBLIC_GATEWAY> -f
ibmcloud is security-group-delete <SECURITY_GROUP> -f
ibmcloud is key-delete <SSH_KEY> -f
ibmcloud is vpc-delete <VPC_NAME> -f
```

The connection was gone in about 70 seconds. The public gateway's floating IP went with the gateway. Three security groups deleted, and the VPC delete reported "is deleted". The VPC's default security group cannot be deleted on its own: it goes with the VPC. A security group that something still uses fails to delete. Delete the servers, endpoint gateways and network interfaces first, then run the group deletes again.

## Step 8: Check that nothing is left

List what remains in the resource group, then the service instances in the account.

```bash
ibmcloud resource search 'resource_group_id:<LAB_RESOURCE_GROUP_ID>' --output json | jq -r '.items[].type' | sort | uniq -c
ibmcloud resource service-instances --all-resource-groups --output json | jq -r '.[].name' | grep <LAB_NAME_PREFIX>
```

The first command listed the resource instance, the namespace and the resource group that the test kept. Also check the objects outside the resource group: the transit gateway has no connection for the lab VPC, the DNS instance has no lab zone, and `ibmcloud cbr rules` lists only the rules you kept. Last, delete the scratch files that held tokens, HMAC keys and passwords.

## Next steps

A cluster that you rebuild starts again from the install tutorial.

- [Install Data Protect on a bare metal KVM server](install-data-protect-on-a-bare-metal-kvm-server.md) builds a new cluster.

## Where these come from

No vendor page is cited for this tutorial. Every command was run against IBM Cloud with the IBM Cloud CLI.
