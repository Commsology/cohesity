# Clean up IBM Cloud Backup and Recovery resources

Delete the protection groups, sources, connectors, servers and the instance in the right order, and check that nothing is left to bill.

![Resources are deleted in order: protection groups, sources, connectors and policies, servers, then the instance. A final check confirms nothing is left to bill.](images/clean-up-ibm-cloud-backup-and-recovery.drawio.svg)

[Download the editable diagram](images/clean-up-ibm-cloud-backup-and-recovery.drawio.svg). Bold labels are what is deleted, in order, 1 to 5. Callout 1 is protection groups and backups. Callout 2 is sources. Callout 3 is connectors and policies. Callout 4 is servers. Callout 5 is instance. Callout 6 is check nothing is left to bill.

By the end of this tutorial you will have:

- deleted every protection group together with its backups;
- unregistered every source and removed its connector;
- deleted the test servers and the instance, and purged the instance from the reclamation list if you used your own key;
- a check that no server, volume or instance with the test name remains.

## Before you begin

- You have finished with the backups. Deleting a protection group with its snapshots removes the data for good, so run this only when you have no use for it.
- The CLI variable `T` holds the tenant ID with its trailing slash, as set by [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md).
- The test used the backup pages in this series, for example [Back up Linux files](back-up-files-on-a-linux-server.md). The backups had no data lock. A backup with a data lock cannot be deleted before the lock ends.

The steps use these placeholders. Replace each one once and keep the value.

- `<GROUP_ID>`, `<SOURCE_ID>`, `<POLICY_ID>` are the IDs of a protection group, a registered source and a protection policy you made.
- `<CONNECTOR_ID>` is the ID of a Data Source Connector. `<CONNECTION_ID>` is the ID of a data source connection.
- `<CONNECTOR_SERVER_NAME>` and `<SOURCE_SERVER_NAME>` are the names of the connector server and the protected server.
- `<INSTANCE_NAME>` is the name of the instance.

## Terms used in this tutorial

- **Protection group, source, protection policy:** the group of objects that one policy protects, the registered server or cluster, and the backup rules. [Back up Linux files](back-up-files-on-a-linux-server.md) explains them.
- **Data Source Connector and data source connection:** the connector is the virtual server (or the pods) that carries data to the service. The connection is the service's record of it.
- **Connector Agent:** a small service on the host itself that carries data without a connector server. Deleting its connection also removes the agent.
- **Delete Snapshots:** the choice that makes a group delete its backups. Without it the backups stay and are billed until they expire.
- **Reclamation list:** IBM Cloud's holding list for deleted instances. An instance in it can be restored until it is purged.
- **Key Protect:** the IBM Cloud service that holds an encryption key you own. [Encrypt backups with your own key](encrypt-backups-with-your-own-key.md) uses it.

## Step 1: Delete the protection groups and their backups

Delete each group with its snapshots, so that no billed data remains. Each delete asks for a yes unless you add `--force`. Without a terminal it stops at the question `Could not resolve confirmation.: Could not read from input: EOF`.

In the CLI route:

```bash
ibmcloud backup-recovery protection-group delete --id <GROUP_ID> --xibm-tenant-id $T --delete-snapshots --force
```

In the console route, open **Data Protection > Protection**. On each group, open the menu at the end of the row and click **Delete**. Turn on **Delete Snapshots**, type `YES` and click **Delete Group**. The switch is off by default. With it off, the snapshots stay and are billed until they expire.

![Delete Protection Group: Delete Snapshots switched on, YES typed.](../../ibm-brs/tutorials/images/B6-1-delete-group.png)

After the last group, **Protection** shows "No Protection Groups found".

![Protection: No Protection Groups found.](../../ibm-brs/tutorials/images/B6-2-no-groups.png)

## Step 2: Unregister the sources

Unregister each source, so that the service stops reading the server or cluster.

In the CLI route:

```bash
ibmcloud backup-recovery protection-source registration-delete --id <SOURCE_ID> --xibm-tenant-id $T --force
```

In the console route, open **Data Protection > Sources**. On each source, open the row menu and click **Unregister**. For a server registered through the Connector Agent, the dialog has **Unregister connector agent**, on by default. It does not remove the agent software from the server.

![Unregister: Unregister connector agent switched on.](../../ibm-brs/tutorials/images/B6-3-unregister.png)

A Windows server that held both the file source and the SQL Server source was removed from both when it was unregistered from the SQL Server row. A Kubernetes source asks only for a yes. Unregistering a Kubernetes source also removes the service's own agent namespace from the cluster. After the last source, **Sources** shows "No Source has been registered yet".

![Sources: No Source has been registered yet.](../../ibm-brs/tutorials/images/B6-4-no-sources.png)

## Step 3: Remove the connectors and the policies

Delete the connector route you used. Deleting the instance in step 5 also removes policies and connections, so this step is needed only when you keep the instance.

```bash
ibmcloud backup-recovery data-source-connector delete --connector-id <CONNECTOR_ID> --xibm-tenant-id $T --force
ibmcloud backup-recovery data-source-connection delete --connection-id <CONNECTION_ID> --xibm-tenant-id $T --force
ibmcloud backup-recovery protection-policy delete --id <POLICY_ID> --xibm-tenant-id $T --force
```

The first command is for the connector server route. The second is for the connector server route and the Connector Agent route. For a Connector Agent, it also removed the agent, and `connector-agent list` then showed `{}`. The four built-in policies stay.

## Step 4: Delete the servers

Delete the connector server first, then the protected server. A server was gone with its boot volume within 40 seconds. The connector server exists only on the connector server route.

```bash
ibmcloud is instance-delete <CONNECTOR_SERVER_NAME> -f
ibmcloud is instance-delete <SOURCE_SERVER_NAME> -f
```

The connector agent software was not uninstalled before the servers were deleted. To uninstall it first, the installer has `connector_agent_installer -- --full-uninstall`; this was not run.

## Step 5: Delete the instance

Delete the instance. Its policies and data source connections go with it.

```bash
ibmcloud resource service-instance-delete <INSTANCE_NAME> -f
```

The command printed `deleted successfully`. Instances deleted in the later console runs went to the reclamation list in the state `SCHEDULED`. The second delete answered `504 upstream request timeout`, but the instance was deleted all the same.

If the instance used your own key, purge the reclamation first. While the instance sat in the reclamation list, Key Protect refused to delete the key with `PROTECTED_RESOURCE_ERR, Key is protecting one or more cloud resources`. Purge the reclamation, then delete the authorization and the key.

```bash
ibmcloud resource reclamations
ibmcloud resource reclamation-delete <RECLAMATION_ID> -f
ibmcloud iam authorization-policy-delete <POLICY_ID> -f
ibmcloud kp key delete <KEY_ID> -i <KEY_PROTECT_INSTANCE_ID>
```

`<RECLAMATION_ID>` is the ID of the instance in the output of the first command. The last command printed `Deleted Key`.

## Step 6: Check that nothing is left to bill

List the servers, the volumes and the instances. None may carry the test name.

```bash
ibmcloud is instances
ibmcloud is volumes
ibmcloud resource service-instances --service-name backup-recovery
```

The first two list nothing with the test name. The third shows no instance (or shows it only in the reclamation list, which `ibmcloud resource reclamations` reads). Delete the temporary files that held the claim token and the IAM token.

On an OpenShift cluster, the connector's Helm release and namespace, the backup service account and its `cluster-admin` binding, and the namespaces of the test VMs and their restore copies stay until you delete them. Also delete the private endpoint and its security group ([Reach the service over a private endpoint](reach-the-service-over-a-private-endpoint.md)), the lab network and its Transit Gateway connection. A search of the resource group afterwards found only the Object Storage instance and the registry namespace that were meant to stay.

## Next steps

This is the last page of the series. To start again, [order a new instance](order-an-ibm-cloud-backup-and-recovery-instance.md).

## Where these come from

- IBM Cloud Backup and Recovery documentation: [https://cloud.ibm.com/docs/backup-recovery](https://cloud.ibm.com/docs/backup-recovery)
