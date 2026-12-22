--- 
title: ai_gateway_budget_instance_dimensions
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_gateway_budget_instance_dimensions
  - llm_observability
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_gateway_budget_instance_dimensions resource in the datadog llm_observability service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_gateway_budget_instance_dimensions</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_gateway_budget_instance_dimensions" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.llm_observability.ai_gateway_budget_instance_dimensions" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_ai_gateway_budget_instance_dimensions"
    values={[
        { label: 'list_ai_gateway_budget_instance_dimensions', value: 'list_ai_gateway_budget_instance_dimensions' }
    ]}
>
<TabItem value="list_ai_gateway_budget_instance_dimensions">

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
    <td>Resource identifier. (example: 11111111-1111-1111-1111-111111111111|2026-10-01T00:00:00Z|tag:env)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Values of one budget split dimension.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Budget split dimension values resource type. (budget-instance-dimensions) (example: budget-instance-dimensions)</td>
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
    <td><a href="#list_ai_gateway_budget_instance_dimensions"><CopyableCode code="list_ai_gateway_budget_instance_dimensions" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td><a href="#parameter-window"><code>window</code></a>, <a href="#parameter-split_dim"><code>split_dim</code></a>, <a href="#parameter-dim"><code>dim</code></a>, <a href="#parameter-query"><code>query</code></a>, <a href="#parameter-value"><code>value</code></a>, <a href="#parameter-limit"><code>limit</code></a></td>
    <td>Search the values that a template budget's split dimensions take across its instance counters in an accounting window. Each dimension returns its top values by spend, with counter counts. Use query or value to narrow results and limit to cap them. The truncated field reports whether more values matched. Each dimension's values are counted under the other dimensions' split_dim filters, so a dimension's own filter does not hide its alternatives. Legacy fixed-scope budgets return an empty list.&lt;br /&gt;Requires parent-budget View in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404.</td>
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
<tr id="parameter-dim">
    <td><CopyableCode code="dim" /></td>
    <td><code>array</code></td>
    <td>Return only these split dimensions, such as `dim=user_id`. Repeat the parameter for several dimensions. Omit it to return every split dimension of the budget. (example: &#91;user_id&#93;)</td>
</tr>
<tr id="parameter-limit">
    <td><CopyableCode code="limit" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum number of values to return per dimension.</td>
</tr>
<tr id="parameter-query">
    <td><CopyableCode code="query" /></td>
    <td><code>string</code></td>
    <td>Keep only values that contain this text, case-insensitively. It matches raw values, so User and Team values match their UUIDs; search their names elsewhere and pass the IDs as `value`. (example: prod)</td>
</tr>
<tr id="parameter-split_dim">
    <td><CopyableCode code="split_dim" /></td>
    <td><code>array</code></td>
    <td>Keep only instance counters whose split dimension equals a value, written as `&lt;dim&gt;=&lt;value&gt;`, such as `split_dim=user_id=&lt;uuid&gt;&split_dim=tag:env=prod`. Dimensions use the `split_dims` names `user_id`, `team_id`, `model`, `provider`, and `tag:&lt;key&gt;`. Repeat the parameter to filter on several dimensions; a counter must match all of them. Each dimension may appear once and must be a per-value dimension of the budget. (example: &#91;user_id=11111111-1111-1111-1111-111111111111, tag:env=prod&#93;)</td>
</tr>
<tr id="parameter-value">
    <td><CopyableCode code="value" /></td>
    <td><code>array</code></td>
    <td>Keep only these values. Repeat the parameter to check several candidates, such as User IDs found by name, and learn which of them have instance counters. (example: &#91;11111111-1111-1111-1111-111111111111&#93;)</td>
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
    defaultValue="list_ai_gateway_budget_instance_dimensions"
    values={[
        { label: 'list_ai_gateway_budget_instance_dimensions', value: 'list_ai_gateway_budget_instance_dimensions' }
    ]}
>
<TabItem value="list_ai_gateway_budget_instance_dimensions">

Search the values that a template budget's split dimensions take across its instance counters in an accounting window. Each dimension returns its top values by spend, with counter counts. Use query or value to narrow results and limit to cap them. The truncated field reports whether more values matched. Each dimension's values are counted under the other dimensions' split_dim filters, so a dimension's own filter does not hide its alternatives. Legacy fixed-scope budgets return an empty list.&lt;br /&gt;Requires parent-budget View in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_budget_instance_dimensions
WHERE id = '{{ id }}' -- required
AND window = '{{ window }}'
AND split_dim = '{{ split_dim }}'
AND dim = '{{ dim }}'
AND query = '{{ query }}'
AND value = '{{ value }}'
AND limit = '{{ limit }}'
;
```
</TabItem>
</Tabs>
