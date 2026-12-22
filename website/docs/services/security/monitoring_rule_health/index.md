--- 
title: monitoring_rule_health
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_rule_health
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_rule_health resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_rule_health</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_rule_health" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_rule_health" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_security_monitoring_rule_health"
    values={[
        { label: 'get_security_monitoring_rule_health', value: 'get_security_monitoring_rule_health' },
        { label: 'list_security_monitoring_rule_health', value: 'list_security_monitoring_rule_health' }
    ]}
>
<TabItem value="get_security_monitoring_rule_health">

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
    <td>The ID of the rule health record. (example: 0b6d4b7e-3f2a-4c1d-9e8f-7a6b5c4d3e2f)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of the health detail of a rule.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The rule health resource type. The value is always `rule_health`. (rule_health) (default: rule_health, example: rule_health)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_security_monitoring_rule_health">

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
    <td>The ID of the rule health record. (example: 0b6d4b7e-3f2a-4c1d-9e8f-7a6b5c4d3e2f)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of the health status of a rule.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The rule health resource type. The value is always `rule_health`. (rule_health) (default: rule_health, example: rule_health)</td>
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
    <td><a href="#get_security_monitoring_rule_health"><CopyableCode code="get_security_monitoring_rule_health" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-rule_id"><code>rule_id</code></a></td>
    <td><a href="#parameter-include_log_counts"><code>include_log_counts</code></a>, <a href="#parameter-include_field_gates"><code>include_field_gates</code></a></td>
    <td>Get the health detail of a Cloud SIEM detection rule, including the presence of each&lt;br /&gt;field the rule's queries rely on. The status reflects any `MUTED` or `ACK` hygiene&lt;br /&gt;action recorded on the rule.</td>
</tr>
<tr>
    <td><a href="#list_security_monitoring_rule_health"><CopyableCode code="list_security_monitoring_rule_health" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-status"><code>status</code></a></td>
    <td>List the health status of your organization's Cloud SIEM detection rules. The status&lt;br /&gt;reflects any `MUTED` or `ACK` hygiene action recorded on the rule.</td>
</tr>
<tr>
    <td><a href="#batch_get_security_monitoring_rule_health"><CopyableCode code="batch_get_security_monitoring_rule_health" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Get the health status of up to 500 Cloud SIEM detection rules, in the order of the&lt;br /&gt;requested rule IDs. A rule without health data is returned with the status `UNSUPPORTED`.</td>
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
    <td>The ID of the rule.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-include_field_gates">
    <td><CopyableCode code="include_field_gates" /></td>
    <td><code>boolean</code></td>
    <td>Set to `true` to include each field's drift gates (`gates`) in `fieldPresence`. (wire: includeFieldGates)</td>
</tr>
<tr id="parameter-include_log_counts">
    <td><CopyableCode code="include_log_counts" /></td>
    <td><code>boolean</code></td>
    <td>Set to `true` to include each field's 30-day log count history (`logCounts`) in `fieldPresence`. (wire: includeLogCounts)</td>
</tr>
<tr id="parameter-status">
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>Filter rules by health status, case-insensitive. Filters on the status returned in the response, after any `MUTED` or `ACK` override.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_security_monitoring_rule_health"
    values={[
        { label: 'get_security_monitoring_rule_health', value: 'get_security_monitoring_rule_health' },
        { label: 'list_security_monitoring_rule_health', value: 'list_security_monitoring_rule_health' }
    ]}
>
<TabItem value="get_security_monitoring_rule_health">

Get the health detail of a Cloud SIEM detection rule, including the presence of each&lt;br /&gt;field the rule's queries rely on. The status reflects any `MUTED` or `ACK` hygiene&lt;br /&gt;action recorded on the rule.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_rule_health
WHERE rule_id = '{{ rule_id }}' -- required
AND include_log_counts = '{{ include_log_counts }}'
AND include_field_gates = '{{ include_field_gates }}'
;
```
</TabItem>
<TabItem value="list_security_monitoring_rule_health">

List the health status of your organization's Cloud SIEM detection rules. The status&lt;br /&gt;reflects any `MUTED` or `ACK` hygiene action recorded on the rule.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_rule_health
WHERE status = '{{ status }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="batch_get_security_monitoring_rule_health"
    values={[
        { label: 'batch_get_security_monitoring_rule_health', value: 'batch_get_security_monitoring_rule_health' }
    ]}
>
<TabItem value="batch_get_security_monitoring_rule_health">

Get the health status of up to 500 Cloud SIEM detection rules, in the order of the&lt;br /&gt;requested rule IDs. A rule without health data is returned with the status `UNSUPPORTED`.

```sql
EXEC datadog.security.monitoring_rule_health.batch_get_security_monitoring_rule_health 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
