# Read and set up alerts in IBM Cloud Backup and Recovery

List the alerts that IBM Cloud Backup and Recovery raised, match them to failures, and see which failures raise none and what a notification rule offers.

![Some failures raise alerts in the Backup and Recovery instance. Notification rules in the instance offer a way to be told.](images/set-up-backup-alerts.drawio.svg)

[Download the editable diagram](images/set-up-backup-alerts.drawio.svg). Bold labels are what this page reads. Callout 1 is alerts in the instance. Callout 2 is notification rules.

By the end of this tutorial you will have:

- listed the alerts of an instance in the console and with the REST API;
- matched each alert to the failure behind it;
- the list of failures that raised no alert;
- opened the form for a notification rule and seen that its only delivery is a webhook.

This tutorial changes nothing in the service. It does not create a rule or prove delivery to a webhook.

## Before you begin

- An instance with some failures to read, such as a failed restore or an agent outage. [Check Backup and Recovery agents after a server reboot](back-up-a-server-after-a-reboot.md) and [Recover from a lost Connector Agent in Backup and Recovery](recover-from-a-lost-connector-agent.md) cause two.
- The CLI variable `T` from [Order an IBM Cloud Backup and Recovery instance](order-an-ibm-cloud-backup-and-recovery-instance.md).
- The plug-in's `service-url` is set to your instance's region. The plug-in keeps one value for the whole machine. When another session had set a different region, run commands failed with `KStatusUnauthorized`, "Neither session cookie nor token is present in the request."

The steps use these placeholders. Replace each one once and keep the value.

- `<GUID>` is the GUID of the instance.
- `<IAM_TOKEN>` is a bearer token from `ibmcloud iam oauth-tokens`.

## Terms used in this tutorial

- **Alert:** a record the service raises for an event, with a code, a severity and a state.
- **Severity:** Critical, Warning or Info.
- **Alert notification rule:** a rule that sends an alert to a delivery target when the alert matches the rule's category, severity and name.
- **Webhook:** a URL that the service calls with the alert. It is the only delivery the console offers.

## Step 1: Check the CLI for an alert command

Search the plug-in's help for an alert command.

```bash
ibmcloud backup-recovery --help | grep -iE "alert|notif|event|audit"
```

The command printed nothing. Plug-in version 1.5.0 has no alert command, so use the REST API or the console.

## Step 2: List the alerts

Call the alerts endpoint. It needs the tenant header. `GET /v2/alert-categories` lists the categories.

```bash
curl -s -H "Authorization: <IAM_TOKEN>" -H "X-IBM-Tenant-Id: $T" \
  "https://<GUID>.eu-de.backup-recovery.cloud.ibm.com/v2/alerts?maxAlerts=100"
```

The call returned 5 alerts in the CLI test. In the console, **Dashboard > Health** shows the active alerts of the last 24 hours by severity and by type: **Data Service**, **Hardware** and **Software**. The bell at the top right lists finished tasks, such as recoveries, not alerts. **System > Health > Alerts** lists the alerts, filtered to the active ones of the last week. **Export to CSV** is at the top right.

![Summary: Health, Active Alerts - Last 24 Hours, 1 Warning; the Notifications panel lists finished recovery tasks.](../../ibm-brs/tutorials/images/B7h-1-dashboard-health.png)

![Health, Alerts: ProtectionPolicyDeleted (warning) and ProtectionPolicyModified (info), both Active.](../../ibm-brs/tutorials/images/B7h-2-alerts.png)

## Step 3: Match alerts to failures

Compare the alerts with the failures that you know about. Table 1 shows what each failure raised.

| Failure | Alert | Severity |
|---|---|---|
| A Windows restore with a `C:\` path failed | `RestoreTaskFailed` (`CE00610034`), two alerts, "Restore for object ... failed" | Critical |
| A policy was deleted | `ProtectionPolicyDeleted` (`CE00610017`) | Warning |
| A policy was changed | `ProtectionPolicyModified` | Info |
| The Linux Connector Agent was down for 6 minutes after a reboot | none | |
| A run stuck in `Canceling` | none | |
| A backup that waited with 0 bytes for a lost agent | none | |
| A Connector Agent cut off by a missing port on a VPE | none | |

Table 1. Alerts raised by failures.

A failed restore raised a critical alert at once. A deleted policy raised a warning, which is an audit event. A run that hangs raised no alert, even after 4 hours. `DataSourceConnectorUnhealthy` (`CE04870002`) was raised for connector agents and later resolved with "is healthy". It did not match a real outage in the test: all agents showed "connected since" the same few seconds and nothing had been touched then.
<!-- ev: matches -->

## Step 4: Read the notification rules

List the rules with the v1 interface. The v2 paths returned 404.

```bash
curl -s -H "Authorization: <IAM_TOKEN>" -H "X-IBM-Tenant-Id: $T" \
  "https://<GUID>.eu-de.backup-recovery.cloud.ibm.com/irisservices/api/v1/public/alertNotificationRules"
```

The call returned `[]`. With no rule, no email or webhook is sent for any alert. In the console, **System > Health > Notification Settings** says "No Notification Rules." Click **Add Alert Notification Rule**. The form has a name, **When** (alert category, severity and name, each All by default) and **Send Alert Notification via**, whose only choice is **Webhook**. The form was opened and cancelled, so no rule was saved. The console cannot send mail.

![Add Alert Notification Rule: Rule Name; When: Alert Category, Alert Severities, Alert Name; Send Alert Notification via: Webhook only.](../../ibm-brs/tutorials/images/B7h-3-rule-webhook-only.png)
<!-- ev: rules -->

## Next steps

- Because an agent outage and a waiting run raise no alert, check `connector-agent list` and the run status yourself.
- Not covered: whether a rule delivers mail, a webhook or a script, resolving an alert by hand, and the Helios page for alerts. Delivery to a webhook needs an endpoint that the service can reach.
- [Clean up IBM Cloud Backup and Recovery](clean-up-ibm-cloud-backup-and-recovery.md) removes what the tutorials made.

## Where these come from

- Backup and Recovery documentation: [https://cloud.ibm.com/docs/backup-recovery](https://cloud.ibm.com/docs/backup-recovery)
