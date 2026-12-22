--- 
title: ai_gateway_budget_instance_capacities
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_gateway_budget_instance_capacities
  - llm_observability
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_gateway_budget_instance_capacities resource in the datadog llm_observability service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_gateway_budget_instance_capacities</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_gateway_budget_instance_capacities" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.llm_observability.ai_gateway_budget_instance_capacities" /></td></tr>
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
    <td><a href="#override_ai_gateway_budget_instance_capacity"><CopyableCode code="override_ai_gateway_budget_instance_capacity" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-id"><code>id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Override active-period capacity for one instance of a template budget, identified by its instance_key. Other instances and the budget's default capacity are unchanged. The override is retained in the budget adjustment audit history. Returns 404 when the instance has no counter in the active period. Not supported for legacy fixed-scope budgets.&lt;br /&gt;Requires parent-budget View and Edit in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404. Visible budgets without Edit return 403.</td>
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
    <td><code>string (uuid)</code></td>
    <td>Budget UUID. (example: 11111111-1111-1111-1111-111111111111)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="override_ai_gateway_budget_instance_capacity"
    values={[
        { label: 'override_ai_gateway_budget_instance_capacity', value: 'override_ai_gateway_budget_instance_capacity' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="override_ai_gateway_budget_instance_capacity">

Override active-period capacity for one instance of a template budget, identified by its instance_key. Other instances and the budget's default capacity are unchanged. The override is retained in the budget adjustment audit history. Returns 404 when the instance has no counter in the active period. Not supported for legacy fixed-scope budgets.&lt;br /&gt;Requires parent-budget View and Edit in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404. Visible budgets without Edit return 403.

```sql
INSERT INTO datadog.llm_observability.ai_gateway_budget_instance_capacities (
data,
id
)
SELECT 
'{{ data }}' /* required */,
'{{ id }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: ai_gateway_budget_instance_capacities
  props:
    - name: id
      value: "{{ id }}"
      description: Required parameter for the ai_gateway_budget_instance_capacities resource.
    - name: data
      description: |
        Data used to override one budget instance's active-period capacity.
      value:
        attributes:
          capacity_microcents: {{ capacity_microcents }}
          instance_key: "{{ instance_key }}"
          reason: "{{ reason }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>
