--- 
title: monitoring_notification_rules
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_notification_rules
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_notification_rules resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_notification_rules</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_notification_rules" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_notification_rules" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

`SELECT` not supported for this resource, use `SHOW METHODS` to view available operations for the resource.


## Methods

The following methods are available for this resource:

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
    <th>Optional Params</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><a href="#send_security_monitoring_notification_preview"><CopyableCode code="send_security_monitoring_notification_preview" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td></td>
    <td></td>
    <td>Send a notification preview to test that a notification rule's targets are properly configured.&lt;br /&gt;The request body has the same shape as the body of `CreateSignalNotificationRule` and `CreateVulnerabilityNotificationRule`.&lt;br /&gt;The preview sends test notifications to the targets but doesn't save a notification rule. To save the rule, use&lt;br /&gt;`CreateSignalNotificationRule` or `CreateVulnerabilityNotificationRule`.&lt;br /&gt;&lt;br /&gt;Fields to set in `data.attributes`:&lt;br /&gt;- `selectors.trigger_source`: `security_signals` for a signal-based rule, or `security_findings` for a rule on security findings and vulnerabilities.&lt;br /&gt;- `selectors.rule_types`: with `security_signals`, any of `application_security`, `log_detection`, `workload_security`&lt;br /&gt;  and `signal_correlation`. With `security_findings`, any of&lt;br /&gt;  `application_code_vulnerability`, `application_library_vulnerability`, `attack_path`, `container_image_vulnerability`,&lt;br /&gt;  `identity_risk`, `misconfiguration`, `api_security`, `host_vulnerability`, `iac_misconfiguration`, `sast_vulnerability`,&lt;br /&gt;  `secret_vulnerability`, `workload_activity`, `sensitive_data` and `serverless_function_code_vulnerability`.&lt;br /&gt;  Set at least one rule type. An empty list, or a rule type that doesn't match `selectors.trigger_source`, is rejected with HTTP 400.&lt;br /&gt;  The preview runs once for each rule type in this list.&lt;br /&gt;- `selectors.severities`: any of `critical`, `high`, `medium`, `low` and `info`. The value `unknown` is rejected with HTTP 400.&lt;br /&gt;- `selectors.query`: one or several `key:value` pairs on tags and attributes, for example `env:prod`, up to 6,000 characters.&lt;br /&gt;- `targets`: a list of 1 to 20 notification handles, each starting with `@` and up to 500 characters. Use `@&lt;EMAIL&gt;` for an email address,&lt;br /&gt;  `@slack-&lt;CHANNEL&gt;` or `@slack-&lt;ACCOUNT&gt;-&lt;CHANNEL&gt;` for a Slack channel, `@pagerduty-&lt;SERVICE_NAME&gt;` for a PagerDuty service,&lt;br /&gt;  and `@webhook-&lt;WEBHOOK_NAME&gt;` for a webhook. Other integrations use `@&lt;INTEGRATION_NAME&gt;-&lt;VALUES&gt;`, such as `@teams-` or `@jira-`.&lt;br /&gt;  Handles that contain parentheses `()` are not supported. In HIPAA-compliant organizations, webhook targets are rejected with a 403.&lt;br /&gt;  With `security_findings`, `@case-`, `@incident-`, `@jira-` and `@linear-` targets are rejected with HTTP 400.&lt;br /&gt;- `time_aggregation`: with `security_signals`, leave it out or set it to `0`. With `security_findings`, leave it out, set it to `0`,&lt;br /&gt;  or set it between 1,800 and 2,592,000 seconds (30 minutes to 30 days). `@workflow-` targets are rejected when it's greater than `0`.&lt;br /&gt;&lt;br /&gt;The integration behind each target (Slack, PagerDuty, and so on) must already be configured in Datadog.&lt;br /&gt;The response has one result per rule type. `SUCCESS` means a matching event was found and the test notification was queued.&lt;br /&gt;`DEFAULT` means no matching event was found and a placeholder test notification was queued instead.&lt;br /&gt;`ERROR` means the test notification couldn't be built or queued. A queued notification can still fail to reach its target later,&lt;br /&gt;for example when the target's integration isn't configured or a target team doesn't exist, and the response doesn't report it.</td>
</tr>
</tbody>
</table>

## Parameters

Parameters can be passed in the `WHERE` clause of a query. Check the [Methods](#methods) section to see which parameters are required or optional for each operation.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="send_security_monitoring_notification_preview"
    values={[
        { label: 'send_security_monitoring_notification_preview', value: 'send_security_monitoring_notification_preview' }
    ]}
>
<TabItem value="send_security_monitoring_notification_preview">

Send a notification preview to test that a notification rule's targets are properly configured.&lt;br /&gt;The request body has the same shape as the body of `CreateSignalNotificationRule` and `CreateVulnerabilityNotificationRule`.&lt;br /&gt;The preview sends test notifications to the targets but doesn't save a notification rule. To save the rule, use&lt;br /&gt;`CreateSignalNotificationRule` or `CreateVulnerabilityNotificationRule`.&lt;br /&gt;&lt;br /&gt;Fields to set in `data.attributes`:&lt;br /&gt;- `selectors.trigger_source`: `security_signals` for a signal-based rule, or `security_findings` for a rule on security findings and vulnerabilities.&lt;br /&gt;- `selectors.rule_types`: with `security_signals`, any of `application_security`, `log_detection`, `workload_security`&lt;br /&gt;  and `signal_correlation`. With `security_findings`, any of&lt;br /&gt;  `application_code_vulnerability`, `application_library_vulnerability`, `attack_path`, `container_image_vulnerability`,&lt;br /&gt;  `identity_risk`, `misconfiguration`, `api_security`, `host_vulnerability`, `iac_misconfiguration`, `sast_vulnerability`,&lt;br /&gt;  `secret_vulnerability`, `workload_activity`, `sensitive_data` and `serverless_function_code_vulnerability`.&lt;br /&gt;  Set at least one rule type. An empty list, or a rule type that doesn't match `selectors.trigger_source`, is rejected with HTTP 400.&lt;br /&gt;  The preview runs once for each rule type in this list.&lt;br /&gt;- `selectors.severities`: any of `critical`, `high`, `medium`, `low` and `info`. The value `unknown` is rejected with HTTP 400.&lt;br /&gt;- `selectors.query`: one or several `key:value` pairs on tags and attributes, for example `env:prod`, up to 6,000 characters.&lt;br /&gt;- `targets`: a list of 1 to 20 notification handles, each starting with `@` and up to 500 characters. Use `@&lt;EMAIL&gt;` for an email address,&lt;br /&gt;  `@slack-&lt;CHANNEL&gt;` or `@slack-&lt;ACCOUNT&gt;-&lt;CHANNEL&gt;` for a Slack channel, `@pagerduty-&lt;SERVICE_NAME&gt;` for a PagerDuty service,&lt;br /&gt;  and `@webhook-&lt;WEBHOOK_NAME&gt;` for a webhook. Other integrations use `@&lt;INTEGRATION_NAME&gt;-&lt;VALUES&gt;`, such as `@teams-` or `@jira-`.&lt;br /&gt;  Handles that contain parentheses `()` are not supported. In HIPAA-compliant organizations, webhook targets are rejected with a 403.&lt;br /&gt;  With `security_findings`, `@case-`, `@incident-`, `@jira-` and `@linear-` targets are rejected with HTTP 400.&lt;br /&gt;- `time_aggregation`: with `security_signals`, leave it out or set it to `0`. With `security_findings`, leave it out, set it to `0`,&lt;br /&gt;  or set it between 1,800 and 2,592,000 seconds (30 minutes to 30 days). `@workflow-` targets are rejected when it's greater than `0`.&lt;br /&gt;&lt;br /&gt;The integration behind each target (Slack, PagerDuty, and so on) must already be configured in Datadog.&lt;br /&gt;The response has one result per rule type. `SUCCESS` means a matching event was found and the test notification was queued.&lt;br /&gt;`DEFAULT` means no matching event was found and a placeholder test notification was queued instead.&lt;br /&gt;`ERROR` means the test notification couldn't be built or queued. A queued notification can still fail to reach its target later,&lt;br /&gt;for example when the target's integration isn't configured or a target team doesn't exist, and the response doesn't report it.

```sql
EXEC datadog.security.monitoring_notification_rules.send_security_monitoring_notification_preview 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
