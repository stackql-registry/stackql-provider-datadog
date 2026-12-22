--- 
title: tag_aggregation_estimates
hide_title: false
hide_table_of_contents: false
keywords:
  - tag_aggregation_estimates
  - metrics
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the tag_aggregation_estimates resource in the datadog metrics service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>tag_aggregation_estimates</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="tag_aggregation_estimates" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.metrics.tag_aggregation_estimates" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_metric_tag_aggregation_estimates"
    values={[
        { label: 'list_metric_tag_aggregation_estimates', value: 'list_metric_tag_aggregation_estimates' }
    ]}
>
<TabItem value="list_metric_tag_aggregation_estimates">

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
    <td>Metric name. (example: my.metric)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a tag aggregation estimate. Cardinalities are Ingested timeseries, without the distribution multiplier.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Tag aggregation estimate resource type. (metric_tag_aggregation_estimates) (default: metric_tag_aggregation_estimates, example: metric_tag_aggregation_estimates)</td>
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
    <td><a href="#list_metric_tag_aggregation_estimates"><CopyableCode code="list_metric_tag_aggregation_estimates" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-filter[metric_name]"><code>filter[metric_name]</code></a></td>
    <td></td>
    <td>Estimate the Ingested cardinality of metrics once Agent-side tag aggregation is applied, compared with their current Ingested cardinality.&lt;br /&gt;The Agent aggregates a metric down to its configured tags but always keeps `host`, so the estimate groups the metric by its configured tags and `host`.&lt;br /&gt;A metric that can't be estimated gets a non-`ok` status instead of failing the request.</td>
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
<tr id="parameter-filter[metric_name]">
    <td><CopyableCode code="filter[metric_name]" /></td>
    <td><code>string</code></td>
    <td>Comma-separated list of metric names to estimate, at most 10 distinct names. (example: my.metric,my.other.metric)</td>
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
    defaultValue="list_metric_tag_aggregation_estimates"
    values={[
        { label: 'list_metric_tag_aggregation_estimates', value: 'list_metric_tag_aggregation_estimates' }
    ]}
>
<TabItem value="list_metric_tag_aggregation_estimates">

Estimate the Ingested cardinality of metrics once Agent-side tag aggregation is applied, compared with their current Ingested cardinality.&lt;br /&gt;The Agent aggregates a metric down to its configured tags but always keeps `host`, so the estimate groups the metric by its configured tags and `host`.&lt;br /&gt;A metric that can't be estimated gets a non-`ok` status instead of failing the request.

```sql
SELECT
id,
attributes,
type
FROM datadog.metrics.tag_aggregation_estimates
WHERE filter[metric_name] = '{{ filter[metric_name] }}' -- required
;
```
</TabItem>
</Tabs>
