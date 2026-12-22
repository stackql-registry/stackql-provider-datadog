--- 
title: experiment_holdout_analysis_plans
hide_title: false
hide_table_of_contents: false
keywords:
  - experiment_holdout_analysis_plans
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiment_holdout_analysis_plans resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiment_holdout_analysis_plans</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiment_holdout_analysis_plans" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiment_holdout_analysis_plans" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_holdout_analysis_plan"
    values={[
        { label: 'get_holdout_analysis_plan', value: 'get_holdout_analysis_plan' }
    ]}
>
<TabItem value="get_holdout_analysis_plan">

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
    <td>UUID of the holdout. (example: f1f2f3f4-0000-0000-0000-000000000000)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Shared statistical analysis settings for both holdout phases.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Analysis plans resource type. (analysis-plans) (default: analysis-plans, example: analysis-plans)</td>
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
    <td><a href="#get_holdout_analysis_plan"><CopyableCode code="get_holdout_analysis_plan" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-holdout_id"><code>holdout_id</code></a></td>
    <td></td>
    <td>Read effective analysis settings, including inherited defaults, from the primary phase. The `analysis-plans` resource ID is the holdout ID. Send its attributes to PATCH on this route, not to the holdout record. Writing inherited values back makes them explicit.</td>
</tr>
<tr>
    <td><a href="#update_holdout_analysis_plan"><CopyableCode code="update_holdout_analysis_plan" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-holdout_id"><code>holdout_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update both phases in one transaction. Send at least one setting as `data.attributes` of an `analysis-plans`&lt;br /&gt;resource. Omitted settings do not change. The same settings are accepted in `analysis_plan` on holdout creation:&lt;br /&gt;&lt;br /&gt;- `confidence_interval_method`: `Sequential`, `FixedSample`, `Bayesian`, or `SequentialFixedHybrid`.&lt;br /&gt;- `confidence_level`: greater than 0.5 and less than 1.&lt;br /&gt;- `is_cuped_enabled` and `is_multiple_testing_correction_enabled`: set to `true` or `false`.&lt;br /&gt;- `preferential_bonferroni_primary_metric_weight`: greater than 0 and less than 1.&lt;br /&gt;- `bayesian_prior`: an object with positive `standard_deviation`. Omit `degrees_of_freedom` or set it to null&lt;br /&gt;  for a normal prior; supply a value from 3 through 50 for a Student's t prior.&lt;br /&gt;&lt;br /&gt;Neither `futility_config` nor `count_distinct_strategy` is exposed by the holdout plan.&lt;br /&gt;On `200`, `meta.needs_pipeline_refresh` indicates whether this edit needs a pipeline run.&lt;br /&gt;If true, POST to `meta.refresh_endpoint` after the edits. The operation does not start the run.&lt;br /&gt;A server error can mean the change was saved. Use GET before you retry the write.</td>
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
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_holdout_analysis_plan"
    values={[
        { label: 'get_holdout_analysis_plan', value: 'get_holdout_analysis_plan' }
    ]}
>
<TabItem value="get_holdout_analysis_plan">

Read effective analysis settings, including inherited defaults, from the primary phase. The `analysis-plans` resource ID is the holdout ID. Send its attributes to PATCH on this route, not to the holdout record. Writing inherited values back makes them explicit.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_holdout_analysis_plans
WHERE holdout_id = '{{ holdout_id }}' -- required
;
```
</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_holdout_analysis_plan"
    values={[
        { label: 'update_holdout_analysis_plan', value: 'update_holdout_analysis_plan' }
    ]}
>
<TabItem value="update_holdout_analysis_plan">

Update both phases in one transaction. Send at least one setting as `data.attributes` of an `analysis-plans`&lt;br /&gt;resource. Omitted settings do not change. The same settings are accepted in `analysis_plan` on holdout creation:&lt;br /&gt;&lt;br /&gt;- `confidence_interval_method`: `Sequential`, `FixedSample`, `Bayesian`, or `SequentialFixedHybrid`.&lt;br /&gt;- `confidence_level`: greater than 0.5 and less than 1.&lt;br /&gt;- `is_cuped_enabled` and `is_multiple_testing_correction_enabled`: set to `true` or `false`.&lt;br /&gt;- `preferential_bonferroni_primary_metric_weight`: greater than 0 and less than 1.&lt;br /&gt;- `bayesian_prior`: an object with positive `standard_deviation`. Omit `degrees_of_freedom` or set it to null&lt;br /&gt;  for a normal prior; supply a value from 3 through 50 for a Student's t prior.&lt;br /&gt;&lt;br /&gt;Neither `futility_config` nor `count_distinct_strategy` is exposed by the holdout plan.&lt;br /&gt;On `200`, `meta.needs_pipeline_refresh` indicates whether this edit needs a pipeline run.&lt;br /&gt;If true, POST to `meta.refresh_endpoint` after the edits. The operation does not start the run.&lt;br /&gt;A server error can mean the change was saved. Use GET before you retry the write.

```sql
UPDATE datadog.software_delivery.experiment_holdout_analysis_plans
SET 
data = '{{ data }}'
WHERE 
holdout_id = '{{ holdout_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data,
meta;
```
</TabItem>
</Tabs>
