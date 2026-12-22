--- 
title: monitoring_rule_hygiene_actions
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_rule_hygiene_actions
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_rule_hygiene_actions resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_rule_hygiene_actions</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_rule_hygiene_actions" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_rule_hygiene_actions" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_security_monitoring_rule_hygiene_action"
    values={[
        { label: 'get_security_monitoring_rule_hygiene_action', value: 'get_security_monitoring_rule_hygiene_action' }
    ]}
>
<TabItem value="get_security_monitoring_rule_hygiene_action">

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
    <td>The ID of the detection rule. (example: abc-def-ghi)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of the hygiene action of a rule.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The rule hygiene action resource type. The value is always `rule_hygiene_action`. (rule_hygiene_action) (default: rule_hygiene_action, example: rule_hygiene_action)</td>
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
    <td><a href="#get_security_monitoring_rule_hygiene_action"><CopyableCode code="get_security_monitoring_rule_hygiene_action" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-rule_id"><code>rule_id</code></a></td>
    <td></td>
    <td>Get the latest hygiene action recorded on a Cloud SIEM detection rule. A rule without&lt;br /&gt;any recorded action is returned with the action `NO_ACTION`.</td>
</tr>
<tr>
    <td><a href="#record_security_monitoring_rule_hygiene_action"><CopyableCode code="record_security_monitoring_rule_hygiene_action" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-rule_id"><code>rule_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Record a hygiene action on a Cloud SIEM detection rule. `MUTED` overrides the rule's&lt;br /&gt;health status for 30 days. `ACK` overrides it until the rule's detection logic changes and&lt;br /&gt;the rule has health data for the new version. Updates that only change the rule's name,&lt;br /&gt;message, tags, or notifications do not end an `ACK`. `NO_ACTION` clears any previous&lt;br /&gt;override.</td>
</tr>
<tr>
    <td><a href="#batch_record_security_monitoring_rule_hygiene_actions"><CopyableCode code="batch_record_security_monitoring_rule_hygiene_actions" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Record a hygiene action for each of up to 500 Cloud SIEM detection rules. Each rule ID&lt;br /&gt;can appear only once per request. If any rule has no health data, no action is recorded&lt;br /&gt;and the request fails with a `404`.</td>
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
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_security_monitoring_rule_hygiene_action"
    values={[
        { label: 'get_security_monitoring_rule_hygiene_action', value: 'get_security_monitoring_rule_hygiene_action' }
    ]}
>
<TabItem value="get_security_monitoring_rule_hygiene_action">

Get the latest hygiene action recorded on a Cloud SIEM detection rule. A rule without&lt;br /&gt;any recorded action is returned with the action `NO_ACTION`.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_rule_hygiene_actions
WHERE rule_id = '{{ rule_id }}' -- required
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="record_security_monitoring_rule_hygiene_action"
    values={[
        { label: 'record_security_monitoring_rule_hygiene_action', value: 'record_security_monitoring_rule_hygiene_action' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="record_security_monitoring_rule_hygiene_action">

Record a hygiene action on a Cloud SIEM detection rule. `MUTED` overrides the rule's&lt;br /&gt;health status for 30 days. `ACK` overrides it until the rule's detection logic changes and&lt;br /&gt;the rule has health data for the new version. Updates that only change the rule's name,&lt;br /&gt;message, tags, or notifications do not end an `ACK`. `NO_ACTION` clears any previous&lt;br /&gt;override.

```sql
INSERT INTO datadog.security.monitoring_rule_hygiene_actions (
data,
rule_id
)
SELECT 
'{{ data }}' /* required */,
'{{ rule_id }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: monitoring_rule_hygiene_actions
  props:
    - name: rule_id
      value: "{{ rule_id }}"
      description: Required parameter for the monitoring_rule_hygiene_actions resource.
    - name: data
      description: |
        Data of the hygiene action to record.
      value:
        attributes:
          action: "{{ action }}"
          note: "{{ note }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="batch_record_security_monitoring_rule_hygiene_actions"
    values={[
        { label: 'batch_record_security_monitoring_rule_hygiene_actions', value: 'batch_record_security_monitoring_rule_hygiene_actions' }
    ]}
>
<TabItem value="batch_record_security_monitoring_rule_hygiene_actions">

Record a hygiene action for each of up to 500 Cloud SIEM detection rules. Each rule ID&lt;br /&gt;can appear only once per request. If any rule has no health data, no action is recorded&lt;br /&gt;and the request fails with a `404`.

```sql
EXEC datadog.security.monitoring_rule_hygiene_actions.batch_record_security_monitoring_rule_hygiene_actions 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
