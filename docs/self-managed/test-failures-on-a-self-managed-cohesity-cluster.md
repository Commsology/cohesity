# Test failures on a self-managed Cohesity DataProtect cluster

Results of three failure tests on a self-managed Cohesity 7.4.1 cluster: losing a node of three, upgrading from 7.3 to 7.4, and restoring on a second cluster.

![Three failure tests on a Cohesity cluster. The diagram shows: Lose one node of three; Upgrade 7.3 to 7.4; Restore on a second cluster.](images/test-failures-on-a-self-managed-cohesity-cluster.drawio.svg)

[Download the editable diagram](images/test-failures-on-a-self-managed-cohesity-cluster.drawio.svg). Bold labels are the three tests this page reports. Callout 1 is lose one node of three. Callout 2 is upgrade 7.3 to 7.4. Callout 3 is restore on a second cluster.

## Terms used in this page

- **Node loss:** stopping one node, or the zone that holds it, of a three-node cluster.
- **Upgrade:** moving a cluster from 7.3.2 to 7.4.1.
- **Restore to another cluster:** reading a backup on a cluster that did not make it, from a replica, from Object Storage or from a vault.
- **Replication:** copying backups from one cluster to another.
- **CloudRetrieve:** reading an archive on a cluster that has none of its blocks.
- **Vault:** an isolated, immutable copy of backups.

## Results

| Test | Result |
|---|---|
| Node loss on three nodes | Pass. With one of three nodes stopped, a new backup ran and old data restored with matching checksums. The API paused 4 to 6 minutes after a loss. A node that was started again rejoined about 2.5 minutes later, with no command. The tests lost a node and started it again on three kinds of three-node cluster. One kind also lost a whole zone. |
| Upgrade from 7.3 to 7.4 | Pass, on one node, from 7.3.2 to 7.4.1. It took 15 min 18 s, and the node was unreachable for 9 min 21 s. |
| Restore to another cluster | Pass, from Object Storage with a SHA-256 match, from a replica on a second cluster, and from the vault. Oracle on a second cluster did not pass. |

Table 1. Failure test results.

## What was not done

- The upgrade on a three-node cluster. The upgrade test used one node. A three-node upgrade needs a three-node cluster on 7.3.2, which means building three nodes.

## Next steps

- [Back up and restore four workloads with a Cohesity cluster](back-up-and-restore-four-workloads-with-a-cohesity-cluster.md) shows the backup and restore the tests build on.
- [Archive Cohesity backups to IBM Cloud Object Storage](archive-cohesity-backups-to-ibm-cloud-object-storage.md) describes the restore from Object Storage.
- The [Defender set](../defender/index.md) covers replication, the upgrade and the second-cluster restore under the IBM name. The [Cyber Vault set](../cyber-vault/index.md) covers the restore from the vault.

## Where these come from

- Cohesity DataProtect 7.4.1 upgrade notes: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/Upgrade.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/Upgrade.htm)
