--- 
title: rum_query_timeseries_aggregates
hide_title: false
hide_table_of_contents: false
keywords:
  - rum_query_timeseries_aggregates
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the rum_query_timeseries_aggregates resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>rum_query_timeseries_aggregates</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="rum_query_timeseries_aggregates" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.rum_query_timeseries_aggregates" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="aggregate_rumtimeseries"
    values={[
        { label: 'aggregate_rumtimeseries', value: 'aggregate_rumtimeseries' }
    ]}
>
<TabItem value="aggregate_rumtimeseries">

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
    <td>Deterministic identifier for the request parameters. (example: 3563bd5c34379654)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Aggregations for the requested session timeseries.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>JSON:API resource type for RUM session timeseries aggregations. (timeseries_aggregate) (default: timeseries_aggregate, example: timeseries_aggregate)</td>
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
    <td><a href="#aggregate_rumtimeseries"><CopyableCode code="aggregate_rumtimeseries" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-session_id"><code>session_id</code></a>, <a href="#parameter-application_id"><code>application_id</code></a>, <a href="#parameter-timeseries_name"><code>timeseries_name</code></a>, <a href="#parameter-from"><code>from</code></a>, <a href="#parameter-to"><code>to</code></a>, <a href="#parameter-aggregations"><code>aggregations</code></a></td>
    <td></td>
    <td>Compute min, max, avg, and sum over samples for the requested RUM Performance Timeseries signal from one&lt;br /&gt;RUM application and session within an inclusive time window.&lt;br /&gt;&lt;br /&gt;The count is the number of included timestamps. Empty columns have null aggregation values. Invalid stored&lt;br /&gt;events and batches with incompatible value columns are skipped. If no valid events match, the result is&lt;br /&gt;empty. Duplicate timestamps are retained. Permission checks may return legacy string errors in the `errors`&lt;br /&gt;array.</td>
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
<tr id="parameter-aggregations">
    <td><CopyableCode code="aggregations" /></td>
    <td><code>array</code></td>
    <td>Comma-separated operations per value column. Surrounding spaces and empty entries are ignored.</td>
</tr>
<tr id="parameter-application_id">
    <td><CopyableCode code="application_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Identifier of the RUM application.</td>
</tr>
<tr id="parameter-from">
    <td><CopyableCode code="from" /></td>
    <td><code>integer (int64)</code></td>
    <td>Inclusive window start in Unix milliseconds.</td>
</tr>
<tr id="parameter-session_id">
    <td><CopyableCode code="session_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Identifier of the RUM session.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-timeseries_name">
    <td><CopyableCode code="timeseries_name" /></td>
    <td><code>string</code></td>
    <td>Performance signal to query.</td>
</tr>
<tr id="parameter-to">
    <td><CopyableCode code="to" /></td>
    <td><code>integer (int64)</code></td>
    <td>Inclusive window end in Unix milliseconds. Must be greater than or equal to `from`.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="aggregate_rumtimeseries"
    values={[
        { label: 'aggregate_rumtimeseries', value: 'aggregate_rumtimeseries' }
    ]}
>
<TabItem value="aggregate_rumtimeseries">

Compute min, max, avg, and sum over samples for the requested RUM Performance Timeseries signal from one&lt;br /&gt;RUM application and session within an inclusive time window.&lt;br /&gt;&lt;br /&gt;The count is the number of included timestamps. Empty columns have null aggregation values. Invalid stored&lt;br /&gt;events and batches with incompatible value columns are skipped. If no valid events match, the result is&lt;br /&gt;empty. Duplicate timestamps are retained. Permission checks may return legacy string errors in the `errors`&lt;br /&gt;array.

```sql
SELECT
id,
attributes,
type
FROM datadog.digital_experience.rum_query_timeseries_aggregates
WHERE session_id = '{{ session_id }}' -- required
AND application_id = '{{ application_id }}' -- required
AND timeseries_name = '{{ timeseries_name }}' -- required
AND from = '{{ from }}' -- required
AND to = '{{ to }}' -- required
AND aggregations = '{{ aggregations }}' -- required
;
```
</TabItem>
</Tabs>
