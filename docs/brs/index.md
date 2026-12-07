# IBM Cloud Backup and Recovery guides in reading order

Read these IBM Cloud Backup and Recovery guides in order: what the service is, setup, backup and restore for each workload, operation and clean-up.

![Six groups of guides in reading order: understand, order and connect, register and protect, back up and restore, operate, and move Classic servers to VPC.](images/index.drawio.svg)

[Download the editable diagram](images/index.drawio.svg). Bold labels are the guide sections, in reading order. Callout 1 is understand what the service is. Callout 2 is order the service, connect servers. Callout 3 is register sources, create protection. Callout 4 is back up and restore. Callout 5 is operate the service. Callout 6 is move Classic servers to VPC.

## Understand the service

1. [Understand what IBM Cloud Backup and Recovery does](what-is-ibm-cloud-backup-and-recovery.md): what the service is, its names, and where to read next.
2. [Architecture of IBM Cloud Backup and Recovery](architecture-of-ibm-cloud-backup-and-recovery.md): the parts IBM runs and the parts you deploy.
3. [Secure IBM Cloud Backup and Recovery access and data](security-and-compliance-of-ibm-cloud-backup-and-recovery.md): IAM, encryption keys, DataLock and compliance.
4. [Automate IBM Cloud Backup and Recovery with the API and CLI](automate-ibm-cloud-backup-and-recovery.md): the REST API, CLI plug-in, SDK and Terraform.

## Order the service and connect servers

5. [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md): create the instance and point the CLI at it.
6. [Install a Backup and Recovery Data Source Connector on VPC](install-a-data-source-connector-on-vpc.md): one connector server for many hosts.
7. [Install a Backup and Recovery Connector Agent on Linux](install-a-connector-agent-on-a-linux-server.md): connect one Linux server without a connector server.
8. [Install a Backup and Recovery Connector Agent on Windows](install-a-connector-agent-on-a-windows-server.md): the same for a Windows server.
9. [Install a Backup and Recovery Data Source Connector on ROVS](install-a-data-source-connector-on-a-rovs-cluster.md): connect a ROVS cluster.
10. [Install Backup and Recovery on an OpenShift or IKS cluster](install-backup-and-recovery-on-an-openshift-cluster.md): connect an OpenShift or IKS cluster.

## Register sources and create protection

11. [Set up IBM Cloud Backup and Recovery for Linux files](set-up-protection-for-linux-files.md)
12. [Set up IBM Cloud Backup and Recovery for Windows files](set-up-protection-for-windows-files.md)
13. [Set up IBM Cloud Backup and Recovery for SQL Server](set-up-protection-for-sql-server.md)
14. [Set up IBM Cloud Backup and Recovery for an Oracle database](set-up-protection-for-oracle.md): registration and the group only; no Oracle backup finished in testing.
15. [Protect ROVS VMs with IBM Cloud Backup and Recovery](register-a-rovs-cluster-and-protect-its-vms.md)

## Back up and restore

16. [Back up Linux files with IBM Cloud Backup and Recovery](back-up-files-on-a-linux-server.md)
17. [Restore Linux files with IBM Cloud Backup and Recovery](restore-files-to-a-linux-server.md)
18. [Back up Windows files with IBM Cloud Backup and Recovery](back-up-files-on-a-windows-server.md)
19. [Restore Windows files with IBM Cloud Backup and Recovery](restore-files-to-a-windows-server.md)
20. [Back up SQL Server with IBM Cloud Backup and Recovery](back-up-sql-server.md)
21. [Restore SQL Server with IBM Cloud Backup and Recovery](restore-sql-server.md)
22. [Back up ROVS cluster VMs with IBM Cloud Backup and Recovery](back-up-vms-on-a-rovs-cluster.md)
23. [Restore ROVS cluster VMs with IBM Cloud Backup and Recovery](restore-vms-on-a-rovs-cluster.md)
24. [Restore files to another server with Backup and Recovery](restore-files-to-a-different-server.md)

## Operate the service

25. [Run backups on a schedule with IBM Cloud Backup and Recovery](run-backups-on-a-schedule.md)
26. [Check Backup and Recovery agents after a server reboot](back-up-a-server-after-a-reboot.md)
27. [Recover from a lost Connector Agent in Backup and Recovery](recover-from-a-lost-connector-agent.md)
28. [Upgrade the backup agent in IBM Cloud Backup and Recovery](upgrade-the-backup-agent.md)
29. [Read and set up alerts in IBM Cloud Backup and Recovery](set-up-backup-alerts.md)
30. [Reach IBM Cloud Backup and Recovery over a private endpoint](reach-the-service-over-a-private-endpoint.md)
31. [Encrypt IBM Cloud Backup and Recovery with your own key](encrypt-backups-with-your-own-key.md)

## Move Classic servers to VPC

32. [Assess the Classic-to-VPC migration tool for IBM Cloud BRS](assess-the-classic-to-vpc-migration-tool.md)
33. [Migrate Classic Linux files to VPC with IBM Cloud BRS](migrate-classic-servers-to-vpc-with-the-migration-tool.md)
34. [Migrate Classic Windows files to VPC with IBM Cloud BRS](migrate-classic-windows-servers-to-vpc.md)
35. [Repeat or restart a Classic-to-VPC migration with BRS](repeat-and-restart-a-classic-to-vpc-migration.md)

## Finish

36. [Clean up IBM Cloud Backup and Recovery resources](clean-up-ibm-cloud-backup-and-recovery.md): delete everything in the right order.
