--- 
title: feature_flag_histories
hide_title: false
hide_table_of_contents: false
keywords:
  - feature_flag_histories
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the feature_flag_histories resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>feature_flag_histories</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="feature_flag_histories" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.feature_flag_histories" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_feature_flag_history"
    values={[
        { label: 'list_feature_flag_history', value: 'list_feature_flag_history' }
    ]}
>
<TabItem value="list_feature_flag_history">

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
    <td>The ID of the change event. (example: 550e8400-e29b-41d4-a716-446655440005)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a feature flag change event.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The resource type. (change-events) (example: change-events)</td>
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
    <td><a href="#list_feature_flag_history"><CopyableCode code="list_feature_flag_history" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-start_date"><code>start_date</code></a>, <a href="#parameter-end_date"><code>end_date</code></a>, <a href="#parameter-teams"><code>teams</code></a>, <a href="#parameter-tags"><code>tags</code></a>, <a href="#parameter-feature_flag_id"><code>feature_flag_id</code></a>, <a href="#parameter-environment_id"><code>environment_id</code></a>, <a href="#parameter-include_suggestion_events"><code>include_suggestion_events</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[offset]"><code>page[offset]</code></a></td>
    <td>Returns the organization's feature flag change events, newest first.&lt;br /&gt;Each event includes a readable description of the change.&lt;br /&gt;All filters are optional, and events must match every filter you set. Without a date range, the whole history is listed.&lt;br /&gt;Results are paginated with `page&#91;limit&#93;` and `page&#91;offset&#93;`; follow `links.next` to read further back.</td>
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
<tr id="parameter-end_date">
    <td><CopyableCode code="end_date" /></td>
    <td><code>string (date-time)</code></td>
    <td>Only include changes made before this time, for example `2026-02-01T00:00:00Z`. The bound is exclusive, so a change made exactly at this time is not included. Omit for no upper bound. Must be after `start_date` when both are set.</td>
</tr>
<tr id="parameter-environment_id">
    <td><CopyableCode code="environment_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Only include changes to this environment. Changes to the flag itself, which have no environment, are always included.</td>
</tr>
<tr id="parameter-feature_flag_id">
    <td><CopyableCode code="feature_flag_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Only include changes to this feature flag.</td>
</tr>
<tr id="parameter-include_suggestion_events">
    <td><CopyableCode code="include_suggestion_events" /></td>
    <td><code>boolean</code></td>
    <td>Also include review events for change requests that needed approval: rejected requests and requests still pending review. Applies only to organizations with flag approvals enabled.</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum number of events to return. Defaults to `25`. Values above `50` return `50` events. Non-positive or empty values use the default. A non-integer value returns a `400 Bad Request` error. (example: 25)</td>
</tr>
<tr id="parameter-page[offset]">
    <td><CopyableCode code="page[offset]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of matching events to skip before returning results. Defaults to `0`. Negative or empty values are set to `0`. A non-integer value returns a `400 Bad Request` error. (example: 0)</td>
</tr>
<tr id="parameter-start_date">
    <td><CopyableCode code="start_date" /></td>
    <td><code>string (date-time)</code></td>
    <td>Only include changes made after this time, for example `2026-01-01T00:00:00Z`. The bound is exclusive, so a change made exactly at this time is not included. Omit for no lower bound.</td>
</tr>
<tr id="parameter-tags">
    <td><CopyableCode code="tags" /></td>
    <td><code>array</code></td>
    <td>Only include changes to flags that have all of these exact tags, as repeated parameters, such as `tags=env:prod&tags=tier:1`. Values of the form `team:&lt;handle&gt;` match any selected team and are combined with `teams`. Empty values are ignored. (example: &#91;env:prod, tier:1&#93;)</td>
</tr>
<tr id="parameter-teams">
    <td><CopyableCode code="teams" /></td>
    <td><code>array</code></td>
    <td>Only include changes to flags that belong to at least one of these teams. Use team handles without the `team:` prefix, as repeated parameters, such as `teams=checkout&teams=payments`. Handles from `teams` and `team:&lt;handle&gt;` values from `tags` are treated as one set. Handles that are empty, have surrounding white space, or include the `team:` prefix return a `400 Bad Request` error. (example: &#91;checkout, payments&#93;)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_feature_flag_history"
    values={[
        { label: 'list_feature_flag_history', value: 'list_feature_flag_history' }
    ]}
>
<TabItem value="list_feature_flag_history">

Returns the organization's feature flag change events, newest first.&lt;br /&gt;Each event includes a readable description of the change.&lt;br /&gt;All filters are optional, and events must match every filter you set. Without a date range, the whole history is listed.&lt;br /&gt;Results are paginated with `page&#91;limit&#93;` and `page&#91;offset&#93;`; follow `links.next` to read further back.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.feature_flag_histories
WHERE start_date = '{{ start_date }}'
AND end_date = '{{ end_date }}'
AND teams = '{{ teams }}'
AND tags = '{{ tags }}'
AND feature_flag_id = '{{ feature_flag_id }}'
AND environment_id = '{{ environment_id }}'
AND include_suggestion_events = '{{ include_suggestion_events }}'
AND page[limit] = '{{ page[limit] }}'
AND page[offset] = '{{ page[offset] }}'
;
```
</TabItem>
</Tabs>
