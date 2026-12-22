--- 
title: signal_notification_rules
hide_title: false
hide_table_of_contents: false
keywords:
  - signal_notification_rules
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the signal_notification_rules resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>signal_notification_rules</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="signal_notification_rules" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.signal_notification_rules" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_signal_notification_rule"
    values={[
        { label: 'get_signal_notification_rule', value: 'get_signal_notification_rule' },
        { label: 'get_signal_notification_rules', value: 'get_signal_notification_rules' }
    ]}
>
<TabItem value="get_signal_notification_rule">

Notification rule details.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>The ID of a notification rule. (example: aaa-bbb-ccc)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of the notification rule.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The rule type associated to notification rules. (notification_rules) (example: notification_rules)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="get_signal_notification_rules">

The list of notification rules.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>The ID of a notification rule. (example: aaa-bbb-ccc)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of the notification rule.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The rule type associated to notification rules. (notification_rules) (example: notification_rules)</td>
</tr>
</tbody>
</table>
</TabItem>
</Tabs>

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
    <td><a href="#get_signal_notification_rule"><CopyableCode code="get_signal_notification_rule" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Get the details of a notification rule for security signals.<br />Get the rule `id` from `GetSignalNotificationRules`.<br />Returns 404 when the rule's `trigger_source` is `security_findings`; read that rule with<br />`GetVulnerabilityNotificationRule` instead.</td>
</tr>
<tr>
    <td><a href="#get_signal_notification_rules"><CopyableCode code="get_signal_notification_rules" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Returns the list of notification rules for security signals.<br />A signal-based notification rule sends a notification to its `targets` when a security signal matches its<br />selectors (rule types, severities, and query), so you don't have to set up notifications on each detection rule.<br />Use the signal routes for rules whose `trigger_source` is `security_signals`. For rules on security findings,<br />such as vulnerabilities and misconfigurations (`trigger_source` `security_findings`), use<br />`GetVulnerabilityNotificationRules`.<br />This route only returns rules whose `trigger_source` is `security_signals`. The response isn't paginated: it<br />contains every such rule in the organization, and the route takes no paging parameters.</td>
</tr>
<tr>
    <td><a href="#create_signal_notification_rule"><CopyableCode code="create_signal_notification_rule" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td></td>
    <td></td>
    <td>Create a new notification rule for security signals and return the created rule.<br />Set `selectors.trigger_source` to `security_signals`. The signal routes only return rules with that trigger<br />source, so a rule with `security_findings` is read through `GetVulnerabilityNotificationRules` instead.<br />To notify on security findings, use `CreateVulnerabilityNotificationRule`.<br />`selectors.rule_types` accepts the signal rule types `application_security`, `log_detection`,<br />`workload_security`, and `signal_correlation`.<br />Give at least one; finding rule types are rejected.<br />`selectors.severities` accepts `critical`, `high`, `medium`, `low`, and `info`; `unknown` is rejected.<br />`selectors.query` is at most 6,000 characters.<br />Each entry in `targets` is a handle that starts with `@`, such as an email address<br />(`@john.doe@email.com`) or an integration handle (`@slack-&lt;VALUES&gt;`); see `targets`.<br />`time_aggregation` is only available for finding-based rules: omit it or set it to `0`.<br />Trial organizations can't use email address targets: the request returns 400.<br />Rule names must be unique in the organization (case-insensitive); a duplicate name returns 409.<br />An organization can have at most 1,000 signal-based rules; past that, the request returns 429.</td>
</tr>
<tr>
    <td><a href="#patch_signal_notification_rule"><CopyableCode code="patch_signal_notification_rule" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Partially update the notification rule. All fields except `version` are optional; if a field is not provided,<br />it is not updated. Give at least one field to change.<br />Get the rule `id` from `GetSignalNotificationRules`, then read the rule with `GetSignalNotificationRule`<br />and send its current `version`. The `version` is incremented each time the rule is modified.<br />A `version` that isn't the current one returns 409: fetch the rule again and retry.<br />A missing or `0` `version` is rejected.<br />If you send `selectors`, it must include `trigger_source`, and every entry in `selectors.rule_types` must<br />match that trigger source (give at least one). For `security_findings`, the rule types are<br />`application_code_vulnerability`, `application_library_vulnerability`, `attack_path`,<br />`container_image_vulnerability`, `identity_risk`, `misconfiguration`, `api_security`, `host_vulnerability`,<br />`iac_misconfiguration`, `sast_vulnerability`, `secret_vulnerability`, `workload_activity`, `sensitive_data`,<br />and `serverless_function_code_vulnerability`.<br />For `security_signals`, they are `application_security`, `log_detection`, `workload_security`, and<br />`signal_correlation`.<br />Changing `trigger_source` moves the rule to the other family's routes, and the change counts toward that<br />family's limit of 1,000 rules.<br />`selectors.severities` accepts `critical`, `high`, `medium`, `low`, and `info`; `unknown` is rejected.<br />`selectors.query` is at most 6,000 characters. Finding-based rules can't filter on attributes in the<br />`@workflow` or `@_dd` namespaces, on `@status`, or on `@compliance.evaluation`.<br />Each entry in `targets` is a handle that starts with `@`, such as an email address<br />(`@john.doe@email.com`) or an integration handle (`@slack-&lt;VALUES&gt;`); see `targets`.<br />Trial organizations can't use email address targets: the request returns 400.</td>
</tr>
<tr>
    <td><a href="#delete_signal_notification_rule"><CopyableCode code="delete_signal_notification_rule" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Delete a notification rule for security signals.<br />Get the rule `id` from `GetSignalNotificationRules`.<br />This route doesn't check the rule's `trigger_source`, so make sure the `id` belongs to a signal rule.<br />To stop notifications without deleting the rule, set `enabled` to `false` with<br />`PatchSignalNotificationRule` instead.</td>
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
<tr id="parameter-id">
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>ID of the notification rule, as returned in `data&#91;&#93;.id` by `GetSignalNotificationRules`.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_signal_notification_rule"
    values={[
        { label: 'get_signal_notification_rule', value: 'get_signal_notification_rule' },
        { label: 'get_signal_notification_rules', value: 'get_signal_notification_rules' }
    ]}
>
<TabItem value="get_signal_notification_rule">

Get the details of a notification rule for security signals.<br />Get the rule `id` from `GetSignalNotificationRules`.<br />Returns 404 when the rule's `trigger_source` is `security_findings`; read that rule with<br />`GetVulnerabilityNotificationRule` instead.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.signal_notification_rules
WHERE id = '{{ id }}' -- required
;
```
</TabItem>
<TabItem value="get_signal_notification_rules">

Returns the list of notification rules for security signals.<br />A signal-based notification rule sends a notification to its `targets` when a security signal matches its<br />selectors (rule types, severities, and query), so you don't have to set up notifications on each detection rule.<br />Use the signal routes for rules whose `trigger_source` is `security_signals`. For rules on security findings,<br />such as vulnerabilities and misconfigurations (`trigger_source` `security_findings`), use<br />`GetVulnerabilityNotificationRules`.<br />This route only returns rules whose `trigger_source` is `security_signals`. The response isn't paginated: it<br />contains every such rule in the organization, and the route takes no paging parameters.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.signal_notification_rules
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_signal_notification_rule"
    values={[
        { label: 'create_signal_notification_rule', value: 'create_signal_notification_rule' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_signal_notification_rule">

Create a new notification rule for security signals and return the created rule.<br />Set `selectors.trigger_source` to `security_signals`. The signal routes only return rules with that trigger<br />source, so a rule with `security_findings` is read through `GetVulnerabilityNotificationRules` instead.<br />To notify on security findings, use `CreateVulnerabilityNotificationRule`.<br />`selectors.rule_types` accepts the signal rule types `application_security`, `log_detection`,<br />`workload_security`, and `signal_correlation`.<br />Give at least one; finding rule types are rejected.<br />`selectors.severities` accepts `critical`, `high`, `medium`, `low`, and `info`; `unknown` is rejected.<br />`selectors.query` is at most 6,000 characters.<br />Each entry in `targets` is a handle that starts with `@`, such as an email address<br />(`@john.doe@email.com`) or an integration handle (`@slack-&lt;VALUES&gt;`); see `targets`.<br />`time_aggregation` is only available for finding-based rules: omit it or set it to `0`.<br />Trial organizations can't use email address targets: the request returns 400.<br />Rule names must be unique in the organization (case-insensitive); a duplicate name returns 409.<br />An organization can have at most 1,000 signal-based rules; past that, the request returns 429.

```sql
INSERT INTO datadog.security.signal_notification_rules (
data
)
SELECT 
'{{ data }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: signal_notification_rules
  props:
    - name: data
      description: |
        Data of the notification rule create request: the rule type, and the rule attributes. All fields are required.
      value:
        attributes:
          enabled: {{ enabled }}
          name: "{{ name }}"
          routing:
            mode: "{{ mode }}"
          selectors:
            query: "{{ query }}"
            rule_types:
              - "{{ rule_types }}"
            severities:
              - "{{ severities }}"
            trigger_source: "{{ trigger_source }}"
          targets:
            - "{{ targets }}"
          time_aggregation: {{ time_aggregation }}
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="patch_signal_notification_rule"
    values={[
        { label: 'patch_signal_notification_rule', value: 'patch_signal_notification_rule' }
    ]}
>
<TabItem value="patch_signal_notification_rule">

Partially update the notification rule. All fields except `version` are optional; if a field is not provided,<br />it is not updated. Give at least one field to change.<br />Get the rule `id` from `GetSignalNotificationRules`, then read the rule with `GetSignalNotificationRule`<br />and send its current `version`. The `version` is incremented each time the rule is modified.<br />A `version` that isn't the current one returns 409: fetch the rule again and retry.<br />A missing or `0` `version` is rejected.<br />If you send `selectors`, it must include `trigger_source`, and every entry in `selectors.rule_types` must<br />match that trigger source (give at least one). For `security_findings`, the rule types are<br />`application_code_vulnerability`, `application_library_vulnerability`, `attack_path`,<br />`container_image_vulnerability`, `identity_risk`, `misconfiguration`, `api_security`, `host_vulnerability`,<br />`iac_misconfiguration`, `sast_vulnerability`, `secret_vulnerability`, `workload_activity`, `sensitive_data`,<br />and `serverless_function_code_vulnerability`.<br />For `security_signals`, they are `application_security`, `log_detection`, `workload_security`, and<br />`signal_correlation`.<br />Changing `trigger_source` moves the rule to the other family's routes, and the change counts toward that<br />family's limit of 1,000 rules.<br />`selectors.severities` accepts `critical`, `high`, `medium`, `low`, and `info`; `unknown` is rejected.<br />`selectors.query` is at most 6,000 characters. Finding-based rules can't filter on attributes in the<br />`@workflow` or `@_dd` namespaces, on `@status`, or on `@compliance.evaluation`.<br />Each entry in `targets` is a handle that starts with `@`, such as an email address<br />(`@john.doe@email.com`) or an integration handle (`@slack-&lt;VALUES&gt;`); see `targets`.<br />Trial organizations can't use email address targets: the request returns 400.

```sql
UPDATE datadog.security.signal_notification_rules
SET 
data = '{{ data }}'
WHERE 
id = '{{ id }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_signal_notification_rule"
    values={[
        { label: 'delete_signal_notification_rule', value: 'delete_signal_notification_rule' }
    ]}
>
<TabItem value="delete_signal_notification_rule">

Delete a notification rule for security signals.<br />Get the rule `id` from `GetSignalNotificationRules`.<br />This route doesn't check the rule's `trigger_source`, so make sure the `id` belongs to a signal rule.<br />To stop notifications without deleting the rule, set `enabled` to `false` with<br />`PatchSignalNotificationRule` instead.

```sql
DELETE FROM datadog.security.signal_notification_rules
WHERE id = '{{ id }}' --required
;
```
</TabItem>
</Tabs>
