--- 
title: ai_gateway_budget_instances
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_gateway_budget_instances
  - llm_observability
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_gateway_budget_instances resource in the datadog llm_observability service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_gateway_budget_instances</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_gateway_budget_instances" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.llm_observability.ai_gateway_budget_instances" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_ai_gateway_budget_instances"
    values={[
        { label: 'list_ai_gateway_budget_instances', value: 'list_ai_gateway_budget_instances' }
    ]}
>
<TabItem value="list_ai_gateway_budget_instances">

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
    <td>Resource identifier. (example: 11111111-1111-1111-1111-111111111111|2026-10-01T00:00:00Z|)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>One budget instance counter.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Budget instance counter resource type. (budget-instances) (example: budget-instances)</td>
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
    <td><a href="#list_ai_gateway_budget_instances"><CopyableCode code="list_ai_gateway_budget_instances" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td><a href="#parameter-window"><code>window</code></a>, <a href="#parameter-split_dim"><code>split_dim</code></a>, <a href="#parameter-sort"><code>sort</code></a>, <a href="#parameter-limit"><code>limit</code></a>, <a href="#parameter-offset"><code>offset</code></a></td>
    <td>List instance counters for an accounting window. Legacy fixed-scope budgets return one pooled row with an empty instance_key. Omit window to use the current window. Use split_dim to keep only counters that match every given dimension value.&lt;br /&gt;Requires parent-budget View in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404.</td>
</tr>
<tr>
    <td><a href="#override_ai_gateway_budget_instance_capacity"><CopyableCode code="override_ai_gateway_budget_instance_capacity" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-id"><code>id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Override active-period capacity for one instance of a template budget, identified by its instance_key. Other instances and the budget's default capacity are unchanged. The override is retained in the budget adjustment audit history. Returns 404 when the instance has no counter in the active period. Not supported for legacy fixed-scope budgets.&lt;br /&gt;Requires parent-budget View and Edit in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404. Visible budgets without Edit return 403.</td>
</tr>
<tr>
    <td><a href="#reset_ai_gateway_budget_instance_spend"><CopyableCode code="reset_ai_gateway_budget_instance_spend" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-id"><code>id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Reset active-period spend for one instance of a template budget, identified by its instance_key. The reset is retained in the budget adjustment audit history. Returns 404 when the instance has no counter in the active period. Not supported for legacy fixed-scope budgets.&lt;br /&gt;Requires parent-budget View and Edit in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404. Visible budgets without Edit return 403.</td>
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
<tr id="parameter-limit">
    <td><CopyableCode code="limit" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum number of budget instance counters to return.</td>
</tr>
<tr id="parameter-offset">
    <td><CopyableCode code="offset" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of budget instance counters to skip.</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort order for budget instance counters.</td>
</tr>
<tr id="parameter-split_dim">
    <td><CopyableCode code="split_dim" /></td>
    <td><code>array</code></td>
    <td>Keep only instance counters whose split dimension equals a value, written as `&lt;dim&gt;=&lt;value&gt;`, such as `split_dim=user_id=&lt;uuid&gt;&split_dim=tag:env=prod`. Dimensions use the `split_dims` names `user_id`, `team_id`, `model`, `provider`, and `tag:&lt;key&gt;`. Repeat the parameter to filter on several dimensions; a counter must match all of them. Each dimension may appear once and must be a per-value dimension of the budget. (example: &#91;user_id=11111111-1111-1111-1111-111111111111, tag:env=prod&#93;)</td>
</tr>
<tr id="parameter-window">
    <td><CopyableCode code="window" /></td>
    <td><code>string (date-time)</code></td>
    <td>RFC3339 timestamp inside the desired accounting window. Omit to use the current window.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_ai_gateway_budget_instances"
    values={[
        { label: 'list_ai_gateway_budget_instances', value: 'list_ai_gateway_budget_instances' }
    ]}
>
<TabItem value="list_ai_gateway_budget_instances">

List instance counters for an accounting window. Legacy fixed-scope budgets return one pooled row with an empty instance_key. Omit window to use the current window. Use split_dim to keep only counters that match every given dimension value.&lt;br /&gt;Requires parent-budget View in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_budget_instances
WHERE id = '{{ id }}' -- required
AND window = '{{ window }}'
AND split_dim = '{{ split_dim }}'
AND sort = '{{ sort }}'
AND limit = '{{ limit }}'
AND offset = '{{ offset }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="override_ai_gateway_budget_instance_capacity"
    values={[
        { label: 'override_ai_gateway_budget_instance_capacity', value: 'override_ai_gateway_budget_instance_capacity' },
        { label: 'reset_ai_gateway_budget_instance_spend', value: 'reset_ai_gateway_budget_instance_spend' }
    ]}
>
<TabItem value="override_ai_gateway_budget_instance_capacity">

Override active-period capacity for one instance of a template budget, identified by its instance_key. Other instances and the budget's default capacity are unchanged. The override is retained in the budget adjustment audit history. Returns 404 when the instance has no counter in the active period. Not supported for legacy fixed-scope budgets.&lt;br /&gt;Requires parent-budget View and Edit in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404. Visible budgets without Edit return 403.

```sql
EXEC datadog.llm_observability.ai_gateway_budget_instances.override_ai_gateway_budget_instance_capacity 
@id='{{ id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="reset_ai_gateway_budget_instance_spend">

Reset active-period spend for one instance of a template budget, identified by its instance_key. The reset is retained in the budget adjustment audit history. Returns 404 when the instance has no counter in the active period. Not supported for legacy fixed-scope budgets.&lt;br /&gt;Requires parent-budget View and Edit in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404. Visible budgets without Edit return 403.

```sql
EXEC datadog.llm_observability.ai_gateway_budget_instances.reset_ai_gateway_budget_instance_spend 
@id='{{ id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
