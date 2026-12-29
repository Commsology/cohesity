# Run self-managed Cohesity DataProtect on IBM Cloud

Find out whether a Cohesity cluster that you manage can run on IBM Cloud, then stage images, back up four workloads, archive to Object Storage and clean up.

![Self-managed Cohesity DataProtect guides. The diagram shows: Start here; Tutorials; Plan a cluster; Protect, archive and isolate; Reference.](images/index.drawio.svg)

[Download the editable diagram](images/index.drawio.svg). Bold labels are the sections of this page. Callout 1 is start here. Callout 2 is tutorials. Callout 3 is plan a cluster. Callout 4 is protect, archive and isolate. Callout 5 is reference.

Self-managed means that you, or IBM as a service provider, run the Cohesity software on your own infrastructure. IBM sells the same software as Defender Data Protect, which the [Defender set](../defender/index.md) covers. IBM Cloud Backup and Recovery, the service that IBM runs with Cohesity software inside, is in the [IBM Cloud Backup and Recovery set](../brs/index.md).

## Start here

- [Understand self-managed Cohesity DataProtect on IBM Cloud](understand-self-managed-cohesity-dataprotect.md) maps the offerings.
- [Run a Cohesity DataProtect cluster on IBM Cloud](run-a-cohesity-cluster-on-ibm-cloud.md) says which IBM Cloud servers can host a cluster.
- [Choose a Cohesity DataProtect cluster edition](choose-a-cohesity-cluster-edition.md) compares physical, VE, ROBO and Cloud Edition.
- The [foundation set](../foundation/index.md) builds the VPC, the source servers, the KVM host and the OpenShift Virtualization cluster that these tutorials use.

## Tutorials

Do them in this order.

1. [Stage Cohesity DataProtect images in Cloud Object Storage](stage-cohesity-images-in-cos.md) downloads the images inside IBM Cloud.
2. [Back up and restore four workloads with a Cohesity cluster](back-up-and-restore-four-workloads-with-a-cohesity-cluster.md) protects Linux files, Windows files, SQL Server and Oracle.
3. [Clean up a self-managed Cohesity DataProtect lab](clean-up-a-self-managed-cohesity-lab.md) removes the lab.

## Plan a cluster

- [Plan a Cohesity Virtual Edition install on RHEL KVM](plan-a-cohesity-virtual-edition-install-on-rhel-kvm.md) reads the KVM guides against VPC bare metal.
- [Run Cohesity Virtual Edition on Red Hat OpenShift](run-cohesity-virtual-edition-on-openshift.md) reads the OpenShift guides and records a single-node build on ROVS.
- [Open the ports and plan the network for a Cohesity cluster](open-the-ports-and-plan-the-network-for-a-cohesity-cluster.md) lists every port.
- [Download Cohesity DataProtect images for IBM Cloud](download-cohesity-dataprotect-images.md) lists the packages, links and checksums.

## Protect, archive and isolate

- [Protect OpenShift clusters and VMs with Cohesity DataProtect](protect-openshift-clusters-and-vms-with-cohesity.md) covers namespaces, VMs and the OADP conflict.
- [Archive Cohesity backups to IBM Cloud Object Storage](archive-cohesity-backups-to-ibm-cloud-object-storage.md) covers target types, object lock and restore.
- [Set up a FortKnox Self-Managed vault for Cohesity](set-up-a-fortknox-self-managed-vault.md) covers the on-premises vault.
- [Isolate tenants on a Cohesity cluster with Organizations](isolate-tenants-on-a-cohesity-cluster.md) covers multitenancy.
- The [Cyber Vault set](../cyber-vault/index.md) covers the IBM Cloud Cyber Vault, which is a Beta.

## Reference

- [Review what changed in Cohesity DataProtect 7.4 and 7.4.1](review-what-changed-in-cohesity-7-4.md) lists release changes and upgrade notes.
- [Host Helios and Gaia yourself with Cohesity Self-Managed](host-helios-and-gaia-yourself.md) covers the manager and the AI add-on.
- [Test failures on a self-managed Cohesity DataProtect cluster](test-failures-on-a-self-managed-cohesity-cluster.md) gives the node-loss, upgrade and second-cluster results.
- [Check Cohesity CST before choosing it for OpenShift](check-cohesity-cst-before-choosing-it-for-openshift.md) explains why CST is for OpenStack.
