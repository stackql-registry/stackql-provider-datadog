--- 
title: rum_replay_session_view_segments
hide_title: false
hide_table_of_contents: false
keywords:
  - rum_replay_session_view_segments
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the rum_replay_session_view_segments resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>rum_replay_session_view_segments</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="rum_replay_session_view_segments" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.rum_replay_session_view_segments" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

`SELECT` not supported for this resource, use `SHOW METHODS` to view available operations for the resource.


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
    <td><a href="#get_segments"><CopyableCode code="get_segments" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-view_id"><code>view_id</code></a>, <a href="#parameter-session_id"><code>session_id</code></a></td>
    <td><a href="#parameter-source"><code>source</code></a>, <a href="#parameter-ts"><code>ts</code></a>, <a href="#parameter-max_list_size"><code>max_list_size</code></a>, <a href="#parameter-paging"><code>paging</code></a></td>
    <td>Get segments for a view.</td>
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
<tr id="parameter-session_id">
    <td><CopyableCode code="session_id" /></td>
    <td><code>string</code></td>
    <td>Unique identifier of the session.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-view_id">
    <td><CopyableCode code="view_id" /></td>
    <td><code>string</code></td>
    <td>Unique identifier of the view.</td>
</tr>
<tr id="parameter-max_list_size">
    <td><CopyableCode code="max_list_size" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum size in bytes for the segment list.</td>
</tr>
<tr id="parameter-paging">
    <td><CopyableCode code="paging" /></td>
    <td><code>string</code></td>
    <td>Token of the next page from the `X-Paging` header of the previous response. Send it without changes, URL-encoded in the query string. Omit it to get the first page.</td>
</tr>
<tr id="parameter-source">
    <td><CopyableCode code="source" /></td>
    <td><code>string</code></td>
    <td>Storage source: 'event_platform' or 'blob'.</td>
</tr>
<tr id="parameter-ts">
    <td><CopyableCode code="ts" /></td>
    <td><code>integer (int64)</code></td>
    <td>Server-side timestamp in milliseconds.</td>
</tr>
</tbody>
</table>

## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="get_segments"
    values={[
        { label: 'get_segments', value: 'get_segments' }
    ]}
>
<TabItem value="get_segments">

Get segments for a view.

```sql
EXEC datadog.digital_experience.rum_replay_session_view_segments.get_segments 
@view_id='{{ view_id }}' --required, 
@session_id='{{ session_id }}' --required, 
@source='{{ source }}', 
@ts='{{ ts }}', 
@max_list_size='{{ max_list_size }}', 
@paging='{{ paging }}'
;
```
</TabItem>
</Tabs>
