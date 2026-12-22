--- 
title: processes
hide_title: false
hide_table_of_contents: false
keywords:
  - processes
  - infrastructure
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the processes resource in the datadog infrastructure service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>processes</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="processes" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.infrastructure.processes" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_processes"
    values={[
        { label: 'list_processes', value: 'list_processes' }
    ]}
>
<TabItem value="list_processes">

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
    <td>Process ID.</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes for a process summary.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of process summary. (process) (default: process, example: process)</td>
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
    <td><a href="#list_processes"><CopyableCode code="list_processes" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-search"><code>search</code></a>, <a href="#parameter-tags"><code>tags</code></a>, <a href="#parameter-from"><code>from</code></a>, <a href="#parameter-to"><code>to</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[cursor]"><code>page[cursor]</code></a></td>
    <td>Get processes collected by Live Processes for your organization. One request covers a window of&lt;br /&gt;at most 1 hour that starts within the past 36 hours. To cover a longer period, make one request&lt;br /&gt;per hour. Older data is not available from this endpoint.&lt;br /&gt;&lt;br /&gt;When a process includes `identifying_tags`, pass them as `tag_filters` in a `process` data source&lt;br /&gt;query to `/api/v2/query/scalar` or `/api/v2/query/timeseries` to get CPU or memory metrics for that&lt;br /&gt;one process. If absent, don't substitute an empty filter, which would query all processes.</td>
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
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-from">
    <td><CopyableCode code="from" /></td>
    <td><code>integer (int64)</code></td>
    <td>Start of the query window, in Unix seconds. Must be within the past 36 hours and at most 1 hour before `to`. If not provided, the start of the query window is 15 minutes before the `to` timestamp. If neither `from` nor `to` is provided, the query window is `&#91;now - 15m, now&#93;`.</td>
</tr>
<tr id="parameter-page[cursor]">
    <td><CopyableCode code="page[cursor]" /></td>
    <td><code>string</code></td>
    <td>String to query the next page of results. This key is provided with each valid response from the API in `meta.page.after`.</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int32)</code></td>
    <td>Maximum number of results returned.</td>
</tr>
<tr id="parameter-search">
    <td><CopyableCode code="search" /></td>
    <td><code>string</code></td>
    <td>Free-text search over process fields such as the executable and user. When it contains several words, a process must match all of them. Use `tags` for exact values such as host.</td>
</tr>
<tr id="parameter-tags">
    <td><CopyableCode code="tags" /></td>
    <td><code>string</code></td>
    <td>Comma-separated `key:value` tags. A process must match every tag. Each tag starts with a letter and contains only letters, digits, `_`, `-`, `.`, `/`, `@`, and `:`. Values match exactly and are case-sensitive (tags are usually lowercase, so `env:PROD` matches nothing if the tag is `env:prod`). In a value, `*` matches any run of characters, including none. It can appear anywhere in the value and more than once, and it can't be escaped. For example, `env:prod*` matches `env:prod` and `env:prod-eu`, `service:*web*` matches `service:checkout-web-1`, and `env:*` matches any process with an `env` tag. These return `400 Bad Request`, with the reason in `errors&#91;0&#93;.detail`: a `*` in a key or in a tag without `:` (`kube_*:prod`, `*:prod`, `prod*`), a `?`, a leading `-` (negation), spaces (so `OR` and `IN (...)` can't be used), an empty value (`env:`), and more than 1024 characters in total. A `*` in the value of `started`, `infra_type`, or `apm_instrumented` also returns 400, but its `detail` is only `Bad Request`. To match unrelated values of one key, make one request per value. (example: env:prod*,user:admin)</td>
</tr>
<tr id="parameter-to">
    <td><CopyableCode code="to" /></td>
    <td><code>integer (int64)</code></td>
    <td>End of the query window, in Unix seconds. Must be at most 1 hour after `from`. If not provided, the end of the query window is 15 minutes after the `from` timestamp. If neither `from` nor `to` is provided, the query window is `&#91;now - 15m, now&#93;`.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_processes"
    values={[
        { label: 'list_processes', value: 'list_processes' }
    ]}
>
<TabItem value="list_processes">

Get processes collected by Live Processes for your organization. One request covers a window of&lt;br /&gt;at most 1 hour that starts within the past 36 hours. To cover a longer period, make one request&lt;br /&gt;per hour. Older data is not available from this endpoint.&lt;br /&gt;&lt;br /&gt;When a process includes `identifying_tags`, pass them as `tag_filters` in a `process` data source&lt;br /&gt;query to `/api/v2/query/scalar` or `/api/v2/query/timeseries` to get CPU or memory metrics for that&lt;br /&gt;one process. If absent, don't substitute an empty filter, which would query all processes.

```sql
SELECT
id,
attributes,
type
FROM datadog.infrastructure.processes
WHERE search = '{{ search }}'
AND tags = '{{ tags }}'
AND from = '{{ from }}'
AND to = '{{ to }}'
AND page[limit] = '{{ page[limit] }}'
AND page[cursor] = '{{ page[cursor] }}'
;
```
</TabItem>
</Tabs>
