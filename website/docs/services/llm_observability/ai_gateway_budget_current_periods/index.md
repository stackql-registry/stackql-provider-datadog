--- 
title: ai_gateway_budget_current_periods
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_gateway_budget_current_periods
  - llm_observability
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_gateway_budget_current_periods resource in the datadog llm_observability service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_gateway_budget_current_periods</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_gateway_budget_current_periods" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.llm_observability.ai_gateway_budget_current_periods" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_ai_gateway_budget_current_period"
    values={[
        { label: 'get_ai_gateway_budget_current_period', value: 'get_ai_gateway_budget_current_period' }
    ]}
>
<TabItem value="get_ai_gateway_budget_current_period">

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
    <td>Budget identifier associated with this active period. (example: 11111111-1111-1111-1111-111111111111)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Accounting state enforced for an AI Gateway budget's active period.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>AI Gateway budget period resource type. (budget-periods) (example: budget-periods)</td>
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
    <td><a href="#get_ai_gateway_budget_current_period"><CopyableCode code="get_ai_gateway_budget_current_period" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Get the active accounting window, enforced capacity, and current spend.&lt;br /&gt;Requires parent-budget View in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404.</td>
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

## `SELECT` examples

<Tabs
    defaultValue="get_ai_gateway_budget_current_period"
    values={[
        { label: 'get_ai_gateway_budget_current_period', value: 'get_ai_gateway_budget_current_period' }
    ]}
>
<TabItem value="get_ai_gateway_budget_current_period">

Get the active accounting window, enforced capacity, and current spend.&lt;br /&gt;Requires parent-budget View in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_budget_current_periods
WHERE id = '{{ id }}' -- required
;
```
</TabItem>
</Tabs>
