--- 
title: error_tracking_issue_impacts
hide_title: false
hide_table_of_contents: false
keywords:
  - error_tracking_issue_impacts
  - service_management
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the error_tracking_issue_impacts resource in the datadog service_management service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>error_tracking_issue_impacts</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="error_tracking_issue_impacts" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.service_management.error_tracking_issue_impacts" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_issue_impact"
    values={[
        { label: 'get_issue_impact', value: 'get_issue_impact' }
    ]}
>
<TabItem value="get_issue_impact">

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
    <td>Identifier of the issue. (example: c1726a66-1f64-11ee-b338-da7ad0900002)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The issue's errors in the time window, and the users, sessions, accounts, views, and endpoints they affect.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the object. (error_tracking_issue_impact) (example: error_tracking_issue_impact)</td>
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
    <td><a href="#get_issue_impact"><CopyableCode code="get_issue_impact" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-issue_id"><code>issue_id</code></a>, <a href="#parameter-filter[from]"><code>filter[from]</code></a>, <a href="#parameter-filter[to]"><code>filter[to]</code></a></td>
    <td></td>
    <td>Get an issue's impact over a time window: its error counts by source, and the users, sessions, accounts,&lt;br /&gt;RUM views, and endpoints it affects most.&lt;br /&gt;Returns 403 if the caller lacks the `error_tracking_read` permission or does not have access to the issue's&lt;br /&gt;data.</td>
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
    <td>Start of the time window, inclusive, in milliseconds since the Unix epoch. The window is evaluated in whole seconds: `filter&#91;from&#93;` is rounded down to the second. Must be in an earlier second than `filter&#91;to&#93;`, otherwise the request returns 400. (example: 1794152269473)</td>
</tr>
<tr id="parameter-filter[to]">
    <td><CopyableCode code="filter[to]" /></td>
    <td><code>integer (int64)</code></td>
    <td>End of the time window, exclusive, in milliseconds since the Unix epoch. The window is evaluated in whole seconds: `filter&#91;to&#93;` is rounded down to the second. To include the issue's latest error, use its `last_seen` plus 1000. (example: 1794238669473)</td>
</tr>
<tr id="parameter-issue_id">
    <td><CopyableCode code="issue_id" /></td>
    <td><code>string</code></td>
    <td>The identifier of the issue. (example: c1726a66-1f64-11ee-b338-da7ad0900002)</td>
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
    defaultValue="get_issue_impact"
    values={[
        { label: 'get_issue_impact', value: 'get_issue_impact' }
    ]}
>
<TabItem value="get_issue_impact">

Get an issue's impact over a time window: its error counts by source, and the users, sessions, accounts,&lt;br /&gt;RUM views, and endpoints it affects most.&lt;br /&gt;Returns 403 if the caller lacks the `error_tracking_read` permission or does not have access to the issue's&lt;br /&gt;data.

```sql
SELECT
id,
attributes,
type
FROM datadog.service_management.error_tracking_issue_impacts
WHERE issue_id = '{{ issue_id }}' -- required
AND filter[from] = '{{ filter[from] }}' -- required
AND filter[to] = '{{ filter[to] }}' -- required
;
```
</TabItem>
</Tabs>
