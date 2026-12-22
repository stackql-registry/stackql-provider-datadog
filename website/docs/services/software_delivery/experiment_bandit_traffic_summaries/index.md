--- 
title: experiment_bandit_traffic_summaries
hide_title: false
hide_table_of_contents: false
keywords:
  - experiment_bandit_traffic_summaries
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiment_bandit_traffic_summaries resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiment_bandit_traffic_summaries</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiment_bandit_traffic_summaries" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiment_bandit_traffic_summaries" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_bandit_traffic_summary"
    values={[
        { label: 'get_bandit_traffic_summary', value: 'get_bandit_traffic_summary' }
    ]}
>
<TabItem value="get_bandit_traffic_summary">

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
    <td>The bandit ID. (example: 4b1f3c2e-8d5a-4f6b-9c7e-1a2b3c4d5e6f)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>What the bandit has observed, as of its latest saved refresh.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Bandit traffic summary resource type. (bandit-traffic-summary) (default: bandit-traffic-summary, example: bandit-traffic-summary)</td>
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
    <td><a href="#get_bandit_traffic_summary"><CopyableCode code="get_bandit_traffic_summary" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-bandit_id"><code>bandit_id</code></a></td>
    <td><a href="#parameter-filter[from]"><code>filter[from]</code></a>, <a href="#parameter-filter[to]"><code>filter[to]</code></a></td>
    <td>Get what a bandit has observed, as of its latest saved refresh: observation counts, subjects, and each arm's valid observations and subjects in total and per UTC day. An observation is a subject's reward on the arm it was exposed to, counted on the UTC day of its anchor time. `filter&#91;from&#93;` and `filter&#91;to&#93;` narrow only `daily`, not the totals. Bandits must be enabled for the organization.</td>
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
<tr id="parameter-bandit_id">
    <td><CopyableCode code="bandit_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the bandit.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[from]">
    <td><CopyableCode code="filter[from]" /></td>
    <td><code>string (date-time)</code></td>
    <td>Return only the UTC days that overlap the range starting at this RFC3339 timestamp. Inclusive.</td>
</tr>
<tr id="parameter-filter[to]">
    <td><CopyableCode code="filter[to]" /></td>
    <td><code>string (date-time)</code></td>
    <td>Return only the UTC days that overlap the range ending at this RFC3339 timestamp. Exclusive.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_bandit_traffic_summary"
    values={[
        { label: 'get_bandit_traffic_summary', value: 'get_bandit_traffic_summary' }
    ]}
>
<TabItem value="get_bandit_traffic_summary">

Get what a bandit has observed, as of its latest saved refresh: observation counts, subjects, and each arm's valid observations and subjects in total and per UTC day. An observation is a subject's reward on the arm it was exposed to, counted on the UTC day of its anchor time. `filter[from]` and `filter[to]` narrow only `daily`, not the totals. Bandits must be enabled for the organization.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_bandit_traffic_summaries
WHERE bandit_id = '{{ bandit_id }}' -- required
AND filter[from] = '{{ filter[from] }}'
AND filter[to] = '{{ filter[to] }}'
;
```
</TabItem>
</Tabs>
