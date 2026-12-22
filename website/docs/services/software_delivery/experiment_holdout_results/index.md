--- 
title: experiment_holdout_results
hide_title: false
hide_table_of_contents: false
keywords:
  - experiment_holdout_results
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiment_holdout_results resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiment_holdout_results</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiment_holdout_results" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiment_holdout_results" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_holdout_results"
    values={[
        { label: 'get_holdout_results', value: 'get_holdout_results' }
    ]}
>
<TabItem value="get_holdout_results">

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
    <td>Identifier of the holdout variant result (`&#123;holdout_id&#125;:&#123;phase&#125;:&#123;variant_key&#125;`). (example: f1f2f3f4-0000-0000-0000-000000000000:primary:status_quo)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Statistical results for one holdout variant.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Holdout variant results resource type. (holdout-variant-results) (default: holdout-variant-results, example: holdout-variant-results)</td>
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
    <td><a href="#get_holdout_results"><CopyableCode code="get_holdout_results" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-holdout_id"><code>holdout_id</code></a>, <a href="#parameter-phase"><code>phase</code></a></td>
    <td></td>
    <td>Return per-variant results from the latest successful run for the requested holdout phase, not necessarily the current phase. The metric result and freshness formats match experiments. Backing experiment IDs are omitted. The caller must be able to read the holdout, the selected phase, and the metrics in the results.</td>
</tr>
<tr>
    <td><a href="#refresh_holdout_results"><CopyableCode code="refresh_holdout_results" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-holdout_id"><code>holdout_id</code></a></td>
    <td><a href="#parameter-full_refresh"><code>full_refresh</code></a></td>
    <td>Queue an analysis run for the holdout's current phase. Requires holdout edit access. Acceptance (`202`) does not mean results are ready. A duplicate run or state conflict returns `409`. The organization concurrency limit returns `429`. A temporary pipeline outage or workflow timeout returns `503`. An unexpected failure returns `500`.</td>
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
<tr id="parameter-holdout_id">
    <td><CopyableCode code="holdout_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the holdout.</td>
</tr>
<tr id="parameter-phase">
    <td><CopyableCode code="phase" /></td>
    <td><code>string</code></td>
    <td>Holdout analysis phase (`preliminary` or `primary`). Specify exactly one value; there is no default.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-full_refresh">
    <td><CopyableCode code="full_refresh" /></td>
    <td><code>boolean</code></td>
    <td>Set to `true` to request a full rebuild. Otherwise request an incremental refresh.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_holdout_results"
    values={[
        { label: 'get_holdout_results', value: 'get_holdout_results' }
    ]}
>
<TabItem value="get_holdout_results">

Return per-variant results from the latest successful run for the requested holdout phase, not necessarily the current phase. The metric result and freshness formats match experiments. Backing experiment IDs are omitted. The caller must be able to read the holdout, the selected phase, and the metrics in the results.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_holdout_results
WHERE holdout_id = '{{ holdout_id }}' -- required
AND phase = '{{ phase }}' -- required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="refresh_holdout_results"
    values={[
        { label: 'refresh_holdout_results', value: 'refresh_holdout_results' }
    ]}
>
<TabItem value="refresh_holdout_results">

Queue an analysis run for the holdout's current phase. Requires holdout edit access. Acceptance (`202`) does not mean results are ready. A duplicate run or state conflict returns `409`. The organization concurrency limit returns `429`. A temporary pipeline outage or workflow timeout returns `503`. An unexpected failure returns `500`.

```sql
EXEC datadog.software_delivery.experiment_holdout_results.refresh_holdout_results 
@holdout_id='{{ holdout_id }}' --required, 
@full_refresh={{ full_refresh }}
;
```
</TabItem>
</Tabs>
