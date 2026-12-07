# Clean up a self-managed Cohesity DataProtect lab

Delete a self-managed Cohesity cluster and everything built around it, so that no server, volume, key or bucket stays on your bill.

![Order of deleting a self-managed Cohesity lab. The diagram shows: 1 Download worker and its key; 2 Cluster and source servers; 3 Archive buckets: check lock dates; 4 Empty and delete buckets; 5 Check what remains.](images/clean-up-a-self-managed-cohesity-lab.drawio.svg)

[Download the editable diagram](images/clean-up-a-self-managed-cohesity-lab.drawio.svg). Bold labels are the deletion steps, in order. Callout 1 is download worker and its key. Callout 2 is cluster and source servers. Callout 3 is archive buckets: check lock dates. Callout 4 is empty and delete buckets. Callout 5 is check what remains.

By the end of this tutorial you will have:

- a list of what each way of running a cluster leaves behind;
- the cluster, its source servers and the download worker deleted;
- the archive buckets emptied and deleted after their locks expire;
- a final check that nothing from the lab remains.

This tutorial removes nothing that you did not create for the lab. Do not run it until you have finished all the tests that use the lab.

## Before you begin

- You have finished with the lab. Deleted backups and archives cannot be restored.
- You know which of these ways of running a cluster you used. [Run a Cohesity DataProtect cluster on IBM Cloud](run-a-cohesity-cluster-on-ibm-cloud.md) lists them.
- The clean-up steps for the IBM-named product are in the [Defender set](../defender/index.md). The two products share one engine, and one clean-up can remove both labs together.

## Terms used in this tutorial

- **ROBO cluster:** a one-node cluster that runs as a KVM guest on a bare metal host.
- **Variant:** one way of running a cluster: on a bare metal KVM host, as a VM on ROVS, or on VPC servers.
- **ROVS:** Red Hat OpenShift Virtualization Service on IBM Cloud.
- **Source server:** a server that the cluster backs up.
- **DataLock and object lock:** write-once locks on backups and on archive objects. A locked object cannot be deleted before its lock date.
- **Compliance mode and governance mode:** the two object lock modes. A privileged key can bypass governance mode. Nobody can bypass compliance mode.
- **HMAC key:** an access key ID and secret key pair for Object Storage.
- **Key Protect:** the IBM Cloud key management service.

## What each variant leaves behind

| Variant | What to delete |
|---|---|
| ROBO cluster on a bare metal KVM host | The cluster is a KVM guest. Delete it on the host, then delete the host. |
| Virtual Edition as a VM on ROVS | The VM, its DataVolume and its PVCs, and the network objects you created for it. |
| A cluster on VPC servers (single node or three nodes) | The node servers. A cluster on VPC servers has no host to delete, so deleting the node servers deletes the cluster. |
| A load balancer in front of three nodes | The load balancer, its pool and its listeners. |
| OpenShift virtual machines that the cluster protected | The test VMs, their namespaces and the cluster role binding that you created for registration. |

Table 1. What each variant leaves behind.

For every variant that runs on VPC servers, check that each volume deletes with its server before you delete the server. A volume that does not delete with its server stays and bills. Look at the delete setting of each volume attachment.

## Step 1: Delete the download worker and its key

Delete the server that downloaded the images, and its HMAC key. [Stage Cohesity DataProtect images in Cloud Object Storage](stage-cohesity-images-in-cos.md) creates both.

```bash
ibmcloud is instance-delete cohesity-worker -f -q
ibmcloud resource service-key-delete cohesity-staging-hmac -f -q
```

After the commands, no server named `cohesity-worker` and no key named `cohesity-staging-hmac` exists.

## Step 2: Delete the cluster, the source servers and the other servers

Delete the node servers or the KVM guest, then the source servers and any bare metal host. Use the table in the previous section to find the objects of your variant. Delete a server with the same command as in step 1, with its own name.

```bash
ibmcloud is instance-delete <SERVER_NAME> -f -q
```

List the servers and volumes afterwards. None of the lab's servers or volumes remains.

## Step 3: Check the lock dates of the archive buckets

Read the real lock date of the newest archived object in each bucket before you delete it. Cohesity locks archived data for weeks, even with a retention of 1 day ([Archive Cohesity backups to IBM Cloud Object Storage](archive-cohesity-backups-to-ibm-cloud-object-storage.md)). A compliance-locked bucket, its Object Storage instance and its Key Protect key cannot be deleted before the latest lock date. A governance lock can be bypassed with a privileged key.

## Step 4: Empty and delete the archive buckets

Empty and delete each bucket when its locks have expired. In a lab with seven archive buckets, a single clean-up deleted all of them with HTTP 204 for each. By then the compliance locks on two buckets had expired, and the governance lock on one was bypassed. Each three-node test had its own archive bucket, and each needs the same.

## Step 5: Check what remains

List the servers, volumes, load balancers, buckets and keys of the resource group. Nothing from the lab remains.

If you registered the cluster with Helios, also remove its registration there. A cluster that was never registered with Helios has nothing to remove.

## Next steps

Nothing follows a clean-up. To build a lab again, start at the [foundation set](../foundation/index.md).

## Where these come from

- Cohesity DataProtect 7.4.1 documentation: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Platform/datalock.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/Dashboard/Platform/datalock.htm)
