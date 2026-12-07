# Check Cohesity CST before choosing it for OpenShift

Cohesity CST 7.5.0 is Cohesity's packaging of Storware and protects OpenStack, not OpenShift. This page lists what the package contains and what it protects.

![Cohesity CST and what it protects. The diagram shows: Cohesity CST 7.5.0 Storware package; OpenStack protected; OpenShift not protected.](images/check-cohesity-cst-before-choosing-it-for-openshift.drawio.svg)

[Download the editable diagram](images/check-cohesity-cst-before-choosing-it-for-openshift.drawio.svg). Bold labels are what CST is and what it protects. Callout 1 is Cohesity CST 7.5.0 Storware package. Callout 2 is openStack protected. Callout 3 is openShift not protected.

## Terms used in this page

- **CST:** the Cohesity package name for Storware, a separate backup product.
- **Storware:** a backup product that Cohesity distributes under the path `storware` on its download site.
- **`cst-server` and `cst-node`:** the management server and the part that moves data.
- **MariaDB:** the database that the installer adds.

## What CST is

Cohesity's Supported Software page for DataProtect 7.4.1 names CST/Storware as its route for OpenStack protection. It is not a route for OpenShift. The package is at `https://www.downloads.cohesity.com/artifacts/storware/cst-7.5.0.tgz` and is about 1 GB. Nothing here comes from an installation: the facts come from the file list, the README and the API documents inside the package.

- It is a separate backup product that Cohesity distributes from its download site.
- It has two packages, `cst-server` and `cst-node`. They come as RPM for RHEL and CentOS 9 and as DEB for Debian and Ubuntu, with an installer script, `cst-local-install.sh`.
- Its API documents are titled "Cohesity REST API Documentation". They describe backup, restore and clone of workloads "by Cohesity Data Protect".
- The README gives a minimum install: a RHEL 9 or Debian VM with 2 vCPU and 8 GB of RAM, a second disk of 200 GB to 1 TB for staging or as a backup destination, and an active RHEL subscription on RHEL 9.
- It uses MariaDB. The installer adds the MariaDB repository by default.

## What it protects

The platform names in the API documents are:

- OpenShift, with the disk types `OPENSHIFT_LUN` and `OPENSHIFT_UNSNAPSHOTTABLE_DISK`
- Kubernetes
- OpenStack (Nova, Cinder, Glance)
- Nutanix, including volume groups
- Proxmox
- Hyper-V
- Citrix/Xen
- Huawei FusionCompute

It also restores single files from Windows guests, which needs `ntfs-3g`.

## What is not known

- Whether CST is licensed as part of Data Protect or separately, and whether IBM resells it. It is not in the IBM Defender 2.2.1 bundle, and no IBM Defender or Backup and Recovery document mentions it.
- How CST backs up an OpenShift Virtualization VM: through the OpenShift API with CSI snapshots, through an agent, or through something installed in the cluster.
- Whether it writes to a Data Protect cluster or only to its own destinations.
- Where its documentation is. The README gives install steps only.

For protecting OpenShift virtual machines with a DataProtect cluster, read [Protect OpenShift clusters and VMs with Cohesity](protect-openshift-clusters-and-vms-with-cohesity.md).

## Next steps

- [Protect OpenShift clusters and VMs with Cohesity](protect-openshift-clusters-and-vms-with-cohesity.md) covers the supported route.
- [Understand self-managed Cohesity DataProtect](understand-self-managed-cohesity-dataprotect.md) maps the offerings.

## Where these come from

- Cohesity CST package: [https://www.downloads.cohesity.com/artifacts/storware/cst-7.5.0.tgz](https://www.downloads.cohesity.com/artifacts/storware/cst-7.5.0.tgz)
- Cohesity DataProtect 7.4.1, Supported Software: [https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/SupportedVersions.htm](https://docs.cohesity.com/docs/dataprotect/7.4.1/Content/ReleaseNotes/SupportedVersions.htm)
