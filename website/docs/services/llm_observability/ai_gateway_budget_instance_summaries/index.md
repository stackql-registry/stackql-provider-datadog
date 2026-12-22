--- 
title: ai_gateway_budget_instance_summaries
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_gateway_budget_instance_summaries
  - llm_observability
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_gateway_budget_instance_summaries resource in the datadog llm_observability service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_gateway_budget_instance_summaries</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_gateway_budget_instance_summaries" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.llm_observability.ai_gateway_budget_instance_summaries" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_ai_gateway_budget_instances_summary"
    values={[
        { label: 'get_ai_gateway_budget_instances_summary', value: 'get_ai_gateway_budget_instances_summary' }
    ]}
>
<TabItem value="get_ai_gateway_budget_instances_summary">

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
    <td><code>string (uuid)</code></td>
    <td>Resource identifier. (example: 11111111-1111-1111-1111-111111111111)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Aggregate state across budget instance counters.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Budget instance summary resource type. (budget-instances-summary) (example: budget-instances-summary)</td>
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
    <td><a href="#get_ai_gateway_budget_instances_summary"><CopyableCode code="get_ai_gateway_budget_instances_summary" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td><a href="#parameter-window"><code>window</code></a>, <a href="#parameter-split_dim"><code>split_dim</code></a></td>
    <td>Aggregate counters for an accounting window, including total spend and the numbers of instances at or above the warning threshold and capacity. Use split_dim to aggregate only counters that match every given dimension value.&lt;br /&gt;Requires parent-budget View in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404.</td>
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
    defaultValue="get_ai_gateway_budget_instances_summary"
    values={[
        { label: 'get_ai_gateway_budget_instances_summary', value: 'get_ai_gateway_budget_instances_summary' }
    ]}
>
<TabItem value="get_ai_gateway_budget_instances_summary">

Aggregate counters for an accounting window, including total spend and the numbers of instances at or above the warning threshold and capacity. Use split_dim to aggregate only counters that match every given dimension value.&lt;br /&gt;Requires parent-budget View in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_budget_instance_summaries
WHERE id = '{{ id }}' -- required
AND window = '{{ window }}'
AND split_dim = '{{ split_dim }}'
;
```
</TabItem>
</Tabs>
