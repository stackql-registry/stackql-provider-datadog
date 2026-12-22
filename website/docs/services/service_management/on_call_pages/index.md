--- 
title: on_call_pages
hide_title: false
hide_table_of_contents: false
keywords:
  - on_call_pages
  - service_management
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the on_call_pages resource in the datadog service_management service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>on_call_pages</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="on_call_pages" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.service_management.on_call_pages" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_on_call_page"
    values={[
        { label: 'get_on_call_page', value: 'get_on_call_page' },
        { label: 'list_on_call_pages', value: 'list_on_call_pages' }
    ]}
>
<TabItem value="get_on_call_page">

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
    <td>The unique ID of the Page. (example: 15e74b8b-f865-48d0-bcc5-453323ed2c8f)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The attributes of an On-Call Page.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>The relationships of an On-Call Page.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Indicates that the resource is of type `pages`. (pages) (default: pages, example: pages)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_on_call_pages">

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
    <td>The unique ID of the Page. (example: 15e74b8b-f865-48d0-bcc5-453323ed2c8f)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The attributes of an On-Call Page.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>The relationships of an On-Call Page.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Indicates that the resource is of type `pages`. (pages) (default: pages, example: pages)</td>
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
    <td><a href="#get_on_call_page"><CopyableCode code="get_on_call_page" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-page_id"><code>page_id</code></a></td>
    <td></td>
    <td>Get the details of an On-Call Page.</td>
</tr>
<tr>
    <td><a href="#list_on_call_pages"><CopyableCode code="list_on_call_pages" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a>, <a href="#parameter-filter[query]"><code>filter[query]</code></a>, <a href="#parameter-sort"><code>sort</code></a></td>
    <td>Retrieve a paginated list of On-Call Pages, optionally filtered by a search query and sorted by a field.</td>
</tr>
<tr>
    <td><a href="#reroute_on_call_page"><CopyableCode code="reroute_on_call_page" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-page_id"><code>page_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Reroutes an On-Call Page.</td>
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
<tr id="parameter-page_id">
    <td><CopyableCode code="page_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The page ID.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[query]">
    <td><CopyableCode code="filter[query]" /></td>
    <td><code>string</code></td>
    <td>Search query to filter Pages. Supports filters such as `status`, `urgency`, `team`, `service`, and `tags`, for example `status:triggered`.</td>
</tr>
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Page of results to return, starting at 0. `page&#91;number&#93;` multiplied by `page&#91;size&#93;` must be less than 50000.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of On-Call Pages to return per page of results. The maximum allowed value is 1000.</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort Pages by the given field. Only one field is allowed.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_on_call_page"
    values={[
        { label: 'get_on_call_page', value: 'get_on_call_page' },
        { label: 'list_on_call_pages', value: 'list_on_call_pages' }
    ]}
>
<TabItem value="get_on_call_page">

Get the details of an On-Call Page.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.service_management.on_call_pages
WHERE page_id = '{{ page_id }}' -- required
;
```
</TabItem>
<TabItem value="list_on_call_pages">

Retrieve a paginated list of On-Call Pages, optionally filtered by a search query and sorted by a field.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.service_management.on_call_pages
WHERE page[size] = '{{ page[size] }}'
AND page[number] = '{{ page[number] }}'
AND filter[query] = '{{ filter[query] }}'
AND sort = '{{ sort }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="reroute_on_call_page"
    values={[
        { label: 'reroute_on_call_page', value: 'reroute_on_call_page' }
    ]}
>
<TabItem value="reroute_on_call_page">

Reroutes an On-Call Page.

```sql
EXEC datadog.service_management.on_call_pages.reroute_on_call_page 
@page_id='{{ page_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
