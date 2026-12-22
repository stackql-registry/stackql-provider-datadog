--- 
title: error_tracking_issue_impact_accounts
hide_title: false
hide_table_of_contents: false
keywords:
  - error_tracking_issue_impact_accounts
  - service_management
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the error_tracking_issue_impact_accounts resource in the datadog service_management service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>error_tracking_issue_impact_accounts</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="error_tracking_issue_impact_accounts" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.service_management.error_tracking_issue_impact_accounts" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_error_tracking_issue_impacted_accounts"
    values={[
        { label: 'get_error_tracking_issue_impacted_accounts', value: 'get_error_tracking_issue_impacted_accounts' }
    ]}
>
<TabItem value="get_error_tracking_issue_impacted_accounts">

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
    <td>The accounts affected by the issue in the time window, from the errors' `account.id` attribute. Errors without an account aren't counted.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the object. (error_tracking_issue_impacted_accounts) (example: error_tracking_issue_impacted_accounts)</td>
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
    <td><a href="#get_error_tracking_issue_impacted_accounts"><CopyableCode code="get_error_tracking_issue_impacted_accounts" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-issue_id"><code>issue_id</code></a>, <a href="#parameter-filter[from]"><code>filter[from]</code></a>, <a href="#parameter-filter[to]"><code>filter[to]</code></a></td>
    <td><a href="#parameter-filter[query]"><code>filter[query]</code></a>, <a href="#parameter-filter[segment_ids]"><code>filter[segment_ids]</code></a>, <a href="#parameter-filter[segment_names]"><code>filter[segment_names]</code></a>, <a href="#parameter-filter[segment_only]"><code>filter[segment_only]</code></a>, <a href="#parameter-page[size]"><code>page[size]</code></a></td>
    <td>Get the accounts affected by an issue over a time window, most errors first, and the impact on the requested&lt;br /&gt;Product Analytics account segments.&lt;br /&gt;Returns 400 for a missing or invalid time window, or an invalid filter or `page&#91;size&#93;`. Returns 403 if the&lt;br /&gt;caller lacks the `error_tracking_read` or `rum_apps_read` permission, or does not have access to the issue's&lt;br /&gt;data. Returns 404 if the issue doesn't exist.</td>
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
<tr id="parameter-filter[query]">
    <td><CopyableCode code="filter[query]" /></td>
    <td><code>string</code></td>
    <td>Error search query that narrows the issue's errors. Only matching errors are counted. Parentheses must be balanced. (example: env:prod)</td>
</tr>
<tr id="parameter-filter[segment_ids]">
    <td><CopyableCode code="filter[segment_ids]" /></td>
    <td><code>array</code></td>
    <td>Comma-separated list of Product Analytics segment IDs to count the impact on. Up to 10 segments in total with `filter&#91;segment_names&#93;`. Segments that aren't enabled in the organization for the requested entity are ignored. (example: &#91;156254e8-738e-4b28-bda0-acbb2cba7592&#93;)</td>
</tr>
<tr id="parameter-filter[segment_names]">
    <td><CopyableCode code="filter[segment_names]" /></td>
    <td><code>array</code></td>
    <td>Comma-separated list of Product Analytics segment names to count the impact on, case-insensitive. Up to 10 segments in total with `filter&#91;segment_ids&#93;`. (example: &#91;VIP Customers&#93;)</td>
</tr>
<tr id="parameter-filter[segment_only]">
    <td><CopyableCode code="filter[segment_only]" /></td>
    <td><code>boolean</code></td>
    <td>Whether to list only the entries that belong to at least one requested segment. Without requested segments, no entries are listed.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum number of most affected entries to list. Entries of the requested segments can be listed in addition: see `accounts` and `users` in the response.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_error_tracking_issue_impacted_accounts"
    values={[
        { label: 'get_error_tracking_issue_impacted_accounts', value: 'get_error_tracking_issue_impacted_accounts' }
    ]}
>
<TabItem value="get_error_tracking_issue_impacted_accounts">

Get the accounts affected by an issue over a time window, most errors first, and the impact on the requested&lt;br /&gt;Product Analytics account segments.&lt;br /&gt;Returns 400 for a missing or invalid time window, or an invalid filter or `page&#91;size&#93;`. Returns 403 if the&lt;br /&gt;caller lacks the `error_tracking_read` or `rum_apps_read` permission, or does not have access to the issue's&lt;br /&gt;data. Returns 404 if the issue doesn't exist.

```sql
SELECT
id,
attributes,
type
FROM datadog.service_management.error_tracking_issue_impact_accounts
WHERE issue_id = '{{ issue_id }}' -- required
AND filter[from] = '{{ filter[from] }}' -- required
AND filter[to] = '{{ filter[to] }}' -- required
AND filter[query] = '{{ filter[query] }}'
AND filter[segment_ids] = '{{ filter[segment_ids] }}'
AND filter[segment_names] = '{{ filter[segment_names] }}'
AND filter[segment_only] = '{{ filter[segment_only] }}'
AND page[size] = '{{ page[size] }}'
;
```
</TabItem>
</Tabs>
