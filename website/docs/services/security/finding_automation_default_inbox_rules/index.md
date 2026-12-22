--- 
title: finding_automation_default_inbox_rules
hide_title: false
hide_table_of_contents: false
keywords:
  - finding_automation_default_inbox_rules
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the finding_automation_default_inbox_rules resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>finding_automation_default_inbox_rules</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="finding_automation_default_inbox_rules" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.finding_automation_default_inbox_rules" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_security_findings_automation_default_inbox_rule"
    values={[
        { label: 'get_security_findings_automation_default_inbox_rule', value: 'get_security_findings_automation_default_inbox_rule' },
        { label: 'list_security_findings_automation_default_inbox_rules', value: 'list_security_findings_automation_default_inbox_rules' }
    ]}
>
<TabItem value="get_security_findings_automation_default_inbox_rule">

Successfully retrieved the default inbox rule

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
    <td>The ID of the default inbox rule. Known default rule IDs include: `identity_risk_default_rule`, `secret_default_rule`, `library_vulnerability_default_rule`, `attack_path_default_rule`, `host_and_container_vulnerability_default_rule`, `runtime_code_vulnerability_default_rule`, `iac_misconfiguration_default_rule`, and `misconfiguration_default_rule`. Datadog can add new default rules over time. (example: secret_default_rule)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a default inbox rule returned by the API.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API type for default inbox rules. (default_inbox_rules) (example: default_inbox_rules)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_security_findings_automation_default_inbox_rules">

Successfully retrieved the list of default inbox rules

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
    <td>The ID of the default inbox rule. Known default rule IDs include: `identity_risk_default_rule`, `secret_default_rule`, `library_vulnerability_default_rule`, `attack_path_default_rule`, `host_and_container_vulnerability_default_rule`, `runtime_code_vulnerability_default_rule`, `iac_misconfiguration_default_rule`, and `misconfiguration_default_rule`. Datadog can add new default rules over time. (example: secret_default_rule)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a default inbox rule returned by the API.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API type for default inbox rules. (default_inbox_rules) (example: default_inbox_rules)</td>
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
    <td><a href="#get_security_findings_automation_default_inbox_rule"><CopyableCode code="get_security_findings_automation_default_inbox_rule" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-rule_id"><code>rule_id</code></a></td>
    <td></td>
    <td>Get the details of a default inbox rule by ID.&lt;br /&gt;Datadog manages default inbox rules. Their name, rule, and action are&lt;br /&gt;read-only, and each organization can change only whether they are enabled.</td>
</tr>
<tr>
    <td><a href="#list_security_findings_automation_default_inbox_rules"><CopyableCode code="list_security_findings_automation_default_inbox_rules" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Get all default inbox rules for the current organization.&lt;br /&gt;Datadog manages default inbox rules. Their name, rule, and action are&lt;br /&gt;read-only, and each organization can change only whether they are enabled.</td>
</tr>
<tr>
    <td><a href="#disable_security_findings_automation_default_inbox_rule"><CopyableCode code="disable_security_findings_automation_default_inbox_rule" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-rule_id"><code>rule_id</code></a></td>
    <td></td>
    <td>Disable a default inbox rule for the current organization.&lt;br /&gt;A disabled default rule stops adding the findings that match its `rule` to the Security&lt;br /&gt;Inbox, and Datadog removes findings it added from the inbox unless another inbox rule matches them.&lt;br /&gt;Disable a default rule when it doesn't fit how your organization reviews findings. To add your own&lt;br /&gt;rules, use `CreateSecurityFindingsAutomationInboxRule`. Only `enabled`&lt;br /&gt;changes. Existing findings can take up to two hours to update. To turn it back on, use `EnableSecurityFindingsAutomationDefaultInboxRule`.</td>
</tr>
<tr>
    <td><a href="#enable_security_findings_automation_default_inbox_rule"><CopyableCode code="enable_security_findings_automation_default_inbox_rule" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-rule_id"><code>rule_id</code></a></td>
    <td></td>
    <td>Enable a default inbox rule for the current organization.&lt;br /&gt;An enabled default rule adds the findings that match its `rule` to the Security Inbox.&lt;br /&gt;Default rules are enabled unless the organization disabled them. Only `enabled` changes;&lt;br /&gt;the rule's `name`, `rule`, and `action` stay managed by Datadog. Existing findings can take up to two hours to update.&lt;br /&gt;To turn it off again, use&lt;br /&gt;`DisableSecurityFindingsAutomationDefaultInboxRule`.</td>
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
<tr id="parameter-rule_id">
    <td><CopyableCode code="rule_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the default inbox rule. Known default rule IDs include: `identity_risk_default_rule`, `secret_default_rule`, `library_vulnerability_default_rule`, `attack_path_default_rule`, `host_and_container_vulnerability_default_rule`, `runtime_code_vulnerability_default_rule`, `iac_misconfiguration_default_rule`, and `misconfiguration_default_rule`. Datadog can add new default rules over time.</td>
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
    defaultValue="get_security_findings_automation_default_inbox_rule"
    values={[
        { label: 'get_security_findings_automation_default_inbox_rule', value: 'get_security_findings_automation_default_inbox_rule' },
        { label: 'list_security_findings_automation_default_inbox_rules', value: 'list_security_findings_automation_default_inbox_rules' }
    ]}
>
<TabItem value="get_security_findings_automation_default_inbox_rule">

Get the details of a default inbox rule by ID.&lt;br /&gt;Datadog manages default inbox rules. Their name, rule, and action are&lt;br /&gt;read-only, and each organization can change only whether they are enabled.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.finding_automation_default_inbox_rules
WHERE rule_id = '{{ rule_id }}' -- required
;
```
</TabItem>
<TabItem value="list_security_findings_automation_default_inbox_rules">

Get all default inbox rules for the current organization.&lt;br /&gt;Datadog manages default inbox rules. Their name, rule, and action are&lt;br /&gt;read-only, and each organization can change only whether they are enabled.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.finding_automation_default_inbox_rules
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="disable_security_findings_automation_default_inbox_rule"
    values={[
        { label: 'disable_security_findings_automation_default_inbox_rule', value: 'disable_security_findings_automation_default_inbox_rule' },
        { label: 'enable_security_findings_automation_default_inbox_rule', value: 'enable_security_findings_automation_default_inbox_rule' }
    ]}
>
<TabItem value="disable_security_findings_automation_default_inbox_rule">

Disable a default inbox rule for the current organization.&lt;br /&gt;A disabled default rule stops adding the findings that match its `rule` to the Security&lt;br /&gt;Inbox, and Datadog removes findings it added from the inbox unless another inbox rule matches them.&lt;br /&gt;Disable a default rule when it doesn't fit how your organization reviews findings. To add your own&lt;br /&gt;rules, use `CreateSecurityFindingsAutomationInboxRule`. Only `enabled`&lt;br /&gt;changes. Existing findings can take up to two hours to update. To turn it back on, use `EnableSecurityFindingsAutomationDefaultInboxRule`.

```sql
EXEC datadog.security.finding_automation_default_inbox_rules.disable_security_findings_automation_default_inbox_rule 
@rule_id='{{ rule_id }}' --required 
;
```
</TabItem>
<TabItem value="enable_security_findings_automation_default_inbox_rule">

Enable a default inbox rule for the current organization.&lt;br /&gt;An enabled default rule adds the findings that match its `rule` to the Security Inbox.&lt;br /&gt;Default rules are enabled unless the organization disabled them. Only `enabled` changes;&lt;br /&gt;the rule's `name`, `rule`, and `action` stay managed by Datadog. Existing findings can take up to two hours to update.&lt;br /&gt;To turn it off again, use&lt;br /&gt;`DisableSecurityFindingsAutomationDefaultInboxRule`.

```sql
EXEC datadog.security.finding_automation_default_inbox_rules.enable_security_findings_automation_default_inbox_rule 
@rule_id='{{ rule_id }}' --required 
;
```
</TabItem>
</Tabs>
