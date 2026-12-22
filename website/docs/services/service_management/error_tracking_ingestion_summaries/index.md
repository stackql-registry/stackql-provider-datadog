--- 
title: error_tracking_ingestion_summaries
hide_title: false
hide_table_of_contents: false
keywords:
  - error_tracking_ingestion_summaries
  - service_management
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the error_tracking_ingestion_summaries resource in the datadog service_management service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>error_tracking_ingestion_summaries</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="error_tracking_ingestion_summaries" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.service_management.error_tracking_ingestion_summaries" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_error_tracking_ingestion_summary"
    values={[
        { label: 'get_error_tracking_ingestion_summary', value: 'get_error_tracking_ingestion_summary' }
    ]}
>
<TabItem value="get_error_tracking_ingestion_summary">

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
    <td>Deterministic identifier for the queried scope. (example: a98d13ac0967594fc8dc305ca3f205dc)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an Error Tracking ingestion summary.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the ingestion summary resource. (error_tracking_ingestion_summary) (example: error_tracking_ingestion_summary)</td>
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
    <td><a href="#get_error_tracking_ingestion_summary"><CopyableCode code="get_error_tracking_ingestion_summary" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-filter[from]"><code>filter[from]</code></a>, <a href="#parameter-filter[to]"><code>filter[to]</code></a></td>
    <td><a href="#parameter-filter[query]"><code>filter[query]</code></a>, <a href="#parameter-filter[source]"><code>filter[source]</code></a></td>
    <td>Get counts of tracked and skipped errors per source over a time window, along with top breakdowns and event&lt;br /&gt;search queries for each entry.&lt;br /&gt;The response omits sources that you don't have read access to.</td>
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
<tr id="parameter-filter[from]">
    <td><CopyableCode code="filter[from]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Start of the time window, in milliseconds since the Unix epoch. Must be before `filter&#91;to&#93;`. (example: 1794152269473)</td>
</tr>
<tr id="parameter-filter[to]">
    <td><CopyableCode code="filter[to]" /></td>
    <td><code>integer (int64)</code></td>
    <td>End of the time window, in milliseconds since the Unix epoch. (example: 1794238669473)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[query]">
    <td><CopyableCode code="filter[query]" /></td>
    <td><code>string</code></td>
    <td>Event search query to scope the ingestion summary. (example: team:payments)</td>
</tr>
<tr id="parameter-filter[source]">
    <td><CopyableCode code="filter[source]" /></td>
    <td><code>array</code></td>
    <td>Comma-separated list of sources to include. Allowed values are `apm`, `logs`, `rum`, and `llmobs`.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_error_tracking_ingestion_summary"
    values={[
        { label: 'get_error_tracking_ingestion_summary', value: 'get_error_tracking_ingestion_summary' }
    ]}
>
<TabItem value="get_error_tracking_ingestion_summary">

Get counts of tracked and skipped errors per source over a time window, along with top breakdowns and event&lt;br /&gt;search queries for each entry.&lt;br /&gt;The response omits sources that you don't have read access to.

```sql
SELECT
id,
attributes,
type
FROM datadog.service_management.error_tracking_ingestion_summaries
WHERE filter[from] = '{{ filter[from] }}' -- required
AND filter[to] = '{{ filter[to] }}' -- required
AND filter[query] = '{{ filter[query] }}'
AND filter[source] = '{{ filter[source] }}'
;
```
</TabItem>
</Tabs>
