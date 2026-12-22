--- 
title: tag_indexing_rule_exemptions
hide_title: false
hide_table_of_contents: false
keywords:
  - tag_indexing_rule_exemptions
  - metrics
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the tag_indexing_rule_exemptions resource in the datadog metrics service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>tag_indexing_rule_exemptions</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="tag_indexing_rule_exemptions" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.metrics.tag_indexing_rule_exemptions" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_tag_indexing_rule_exemption"
    values={[
        { label: 'get_tag_indexing_rule_exemption', value: 'get_tag_indexing_rule_exemption' },
        { label: 'list_tag_indexing_rule_exemptions', value: 'list_tag_indexing_rule_exemptions' }
    ]}
>
<TabItem value="get_tag_indexing_rule_exemption">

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
    <td>The metric name, used as the resource ID. (example: dd.test.metric)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a tag indexing rule exemption.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The tag indexing rule exemption resource type. (tag_indexing_rule_exemptions) (default: tag_indexing_rule_exemptions, example: tag_indexing_rule_exemptions)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_tag_indexing_rule_exemptions">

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
    <td>The metric name, used as the resource ID. (example: dd.test.metric)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a tag indexing rule exemption.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The tag indexing rule exemption resource type. (tag_indexing_rule_exemptions) (default: tag_indexing_rule_exemptions, example: tag_indexing_rule_exemptions)</td>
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
    <td><a href="#get_tag_indexing_rule_exemption"><CopyableCode code="get_tag_indexing_rule_exemption" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-metric_name"><code>metric_name</code></a></td>
    <td></td>
    <td>Returns why a metric is excluded from tag indexing rules.&lt;br /&gt;Returns 200 with `kind=exemption` when an explicit exemption exists, 200 with&lt;br /&gt;`kind=legacy_tag_configuration` when the metric has a legacy tag configuration acting as an&lt;br /&gt;implicit exclusion, or 404 when neither applies.</td>
</tr>
<tr>
    <td><a href="#list_tag_indexing_rule_exemptions"><CopyableCode code="list_tag_indexing_rule_exemptions" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[metric_prefix]"><code>filter[metric_prefix]</code></a>, <a href="#parameter-filter[safe]"><code>filter[safe]</code></a>, <a href="#parameter-filter[tag_indexing_rule_id]"><code>filter[tag_indexing_rule_id]</code></a>, <a href="#parameter-sort"><code>sort</code></a>, <a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[cursor]"><code>page[cursor]</code></a></td>
    <td>Returns explicit exemptions and legacy tag configurations that exclude metrics from tag indexing rules.&lt;br /&gt;You can filter results by metric name prefix, whether an exemption is safe to remove, or the UUID of a matching&lt;br /&gt;tag indexing rule. You can sort results by metric name or by estimated change in indexed volume.</td>
</tr>
<tr>
    <td><a href="#create_tag_indexing_rule_exemption"><CopyableCode code="create_tag_indexing_rule_exemption" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-metric_name"><code>metric_name</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Exempt a metric from all tag indexing rules. The response includes the created&lt;br /&gt;exemption resource. Requires the `Manage Tags for Metrics` permission.</td>
</tr>
<tr>
    <td><a href="#update_tag_indexing_rule_exemption"><CopyableCode code="update_tag_indexing_rule_exemption" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-metric_name"><code>metric_name</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update the reason for an explicit tag indexing rule exemption. The exemption's `created_at` and&lt;br /&gt;`created_by_handle` values remain unchanged. Returns 404 when the metric has no explicit exemption or has&lt;br /&gt;only a legacy tag configuration. Requires the `Manage Tags for Metrics` permission.</td>
</tr>
<tr>
    <td><a href="#delete_tag_indexing_rule_exemption"><CopyableCode code="delete_tag_indexing_rule_exemption" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-metric_name"><code>metric_name</code></a></td>
    <td></td>
    <td>Remove a metric's exemption from tag indexing rules. Idempotent: returns 204 whether or not&lt;br /&gt;an exemption existed. Any associated legacy tag configuration record is also removed.&lt;br /&gt;Requires the `Manage Tags for Metrics` permission.</td>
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
<tr id="parameter-metric_name">
    <td><CopyableCode code="metric_name" /></td>
    <td><code>string</code></td>
    <td>The name of the metric. (example: dist.http.endpoint.request)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[metric_prefix]">
    <td><CopyableCode code="filter[metric_prefix]" /></td>
    <td><code>string</code></td>
    <td>Filter exemptions to metrics whose names start with this literal prefix. Matching is case-sensitive. Wildcard characters are treated literally. (example: dd.test.)</td>
</tr>
<tr id="parameter-filter[safe]">
    <td><CopyableCode code="filter[safe]" /></td>
    <td><code>boolean</code></td>
    <td>Filter exemptions by whether they are safe to remove. An exemption is considered safe when a fresh, usable estimate indicates that removing it would not increase indexed volume and would not drop tags used to query the metric in monitors, dashboards, notebooks, or SLOs. Set to `true` to return safe-to-remove exemptions, or `false` to return all other exemptions, including those with unavailable or stale estimates. (example: true)</td>
</tr>
<tr id="parameter-filter[tag_indexing_rule_id]">
    <td><CopyableCode code="filter[tag_indexing_rule_id]" /></td>
    <td><code>string (uuid)</code></td>
    <td>Filter exemptions to metrics matched by the tag indexing rule with this UUID. (example: 00000000-0000-0000-0000-000000000001)</td>
</tr>
<tr id="parameter-page[cursor]">
    <td><CopyableCode code="page[cursor]" /></td>
    <td><code>string</code></td>
    <td>Cursor for pagination. Use `page&#91;size&#93;` to opt-in to pagination and get the first page; for subsequent pages, use the value from `meta.pagination.next_cursor` in the response. Pagination is complete when `next_cursor` is null.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int32)</code></td>
    <td>Maximum number of results per page. Defaults to 10000; accepts values from 1 to 10000. If `meta.pagination.next_cursor` is non-null, request the next page by passing that value as `page&#91;cursor&#93;`. Continue until `next_cursor` is null. (example: 100)</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort field. Prefix the field with `-` for descending order. The default is `estimated_change_in_volume` in ascending order, with the largest reductions (most negative values) first.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_tag_indexing_rule_exemption"
    values={[
        { label: 'get_tag_indexing_rule_exemption', value: 'get_tag_indexing_rule_exemption' },
        { label: 'list_tag_indexing_rule_exemptions', value: 'list_tag_indexing_rule_exemptions' }
    ]}
>
<TabItem value="get_tag_indexing_rule_exemption">

Returns why a metric is excluded from tag indexing rules.&lt;br /&gt;Returns 200 with `kind=exemption` when an explicit exemption exists, 200 with&lt;br /&gt;`kind=legacy_tag_configuration` when the metric has a legacy tag configuration acting as an&lt;br /&gt;implicit exclusion, or 404 when neither applies.

```sql
SELECT
id,
attributes,
type
FROM datadog.metrics.tag_indexing_rule_exemptions
WHERE metric_name = '{{ metric_name }}' -- required
;
```
</TabItem>
<TabItem value="list_tag_indexing_rule_exemptions">

Returns explicit exemptions and legacy tag configurations that exclude metrics from tag indexing rules.&lt;br /&gt;You can filter results by metric name prefix, whether an exemption is safe to remove, or the UUID of a matching&lt;br /&gt;tag indexing rule. You can sort results by metric name or by estimated change in indexed volume.

```sql
SELECT
id,
attributes,
type
FROM datadog.metrics.tag_indexing_rule_exemptions
WHERE filter[metric_prefix] = '{{ filter[metric_prefix] }}'
AND filter[safe] = '{{ filter[safe] }}'
AND filter[tag_indexing_rule_id] = '{{ filter[tag_indexing_rule_id] }}'
AND sort = '{{ sort }}'
AND page[size] = '{{ page[size] }}'
AND page[cursor] = '{{ page[cursor] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_tag_indexing_rule_exemption"
    values={[
        { label: 'create_tag_indexing_rule_exemption', value: 'create_tag_indexing_rule_exemption' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_tag_indexing_rule_exemption">

Exempt a metric from all tag indexing rules. The response includes the created&lt;br /&gt;exemption resource. Requires the `Manage Tags for Metrics` permission.

```sql
INSERT INTO datadog.metrics.tag_indexing_rule_exemptions (
data,
metric_name
)
SELECT 
'{{ data }}' /* required */,
'{{ metric_name }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: tag_indexing_rule_exemptions
  props:
    - name: metric_name
      value: "{{ metric_name }}"
      description: Required parameter for the tag_indexing_rule_exemptions resource.
    - name: data
      description: |
        Data object for creating a tag indexing rule exemption.
      value:
        attributes:
          reason: "{{ reason }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_tag_indexing_rule_exemption"
    values={[
        { label: 'update_tag_indexing_rule_exemption', value: 'update_tag_indexing_rule_exemption' }
    ]}
>
<TabItem value="update_tag_indexing_rule_exemption">

Update the reason for an explicit tag indexing rule exemption. The exemption's `created_at` and&lt;br /&gt;`created_by_handle` values remain unchanged. Returns 404 when the metric has no explicit exemption or has&lt;br /&gt;only a legacy tag configuration. Requires the `Manage Tags for Metrics` permission.

```sql
REPLACE datadog.metrics.tag_indexing_rule_exemptions
SET 
data = '{{ data }}'
WHERE 
metric_name = '{{ metric_name }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_tag_indexing_rule_exemption"
    values={[
        { label: 'delete_tag_indexing_rule_exemption', value: 'delete_tag_indexing_rule_exemption' }
    ]}
>
<TabItem value="delete_tag_indexing_rule_exemption">

Remove a metric's exemption from tag indexing rules. Idempotent: returns 204 whether or not&lt;br /&gt;an exemption existed. Any associated legacy tag configuration record is also removed.&lt;br /&gt;Requires the `Manage Tags for Metrics` permission.

```sql
DELETE FROM datadog.metrics.tag_indexing_rule_exemptions
WHERE metric_name = '{{ metric_name }}' --required
;
```
</TabItem>
</Tabs>
