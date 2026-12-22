--- 
title: usage_monthly_resources
hide_title: false
hide_table_of_contents: false
keywords:
  - usage_monthly_resources
  - organization
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the usage_monthly_resources resource in the datadog organization service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>usage_monthly_resources</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="usage_monthly_resources" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.organization.usage_monthly_resources" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_usage_monthly_resources"
    values={[
        { label: 'get_usage_monthly_resources', value: 'get_usage_monthly_resources' }
    ]}
>
<TabItem value="get_usage_monthly_resources">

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
    <td>Identifier for the resource usage record. Treat this value as opaque.</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Resource usage and organization details for the requested month.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of a monthly resource usage record. (monthly_resource) (default: monthly_resource)</td>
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
    <td><a href="#get_usage_monthly_resources"><CopyableCode code="get_usage_monthly_resources" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-filter[billing_dimension]"><code>filter[billing_dimension]</code></a>, <a href="#parameter-filter[month]"><code>filter[month]</code></a>, <a href="#parameter-filter[view]"><code>filter[view]</code></a></td>
    <td><a href="#parameter-filter[include_descendants]"><code>filter[include_descendants]</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[next_record_id]"><code>page[next_record_id]</code></a></td>
    <td>Get resource-level usage for a billing dimension and month, using the same&lt;br /&gt;data as the resource breakdown in Plan & Usage. Supports all host and&lt;br /&gt;non-host resource types available in that breakdown. Availability depends&lt;br /&gt;on the billing dimension and the organization's usage data.&lt;br /&gt;&lt;br /&gt;Results are scoped to the authenticated organization. Set `filter&#91;include_descendants&#93;`&lt;br /&gt;to `true` to also return usage from its descendant organizations in all regions.&lt;br /&gt;&lt;br /&gt;Set `filter&#91;view&#93;` to `billable` to return resources that contribute to billable usage.&lt;br /&gt;For dimensions billed at the 99th percentile, this view returns resources at the&lt;br /&gt;selected billing hour. For sum-based dimensions, it returns monthly resource usage.&lt;br /&gt;Set `filter&#91;view&#93;` to `all` to return the full monthly resource breakdown. Requests&lt;br /&gt;for unsupported billing dimensions, or dimensions configured with an unsupported&lt;br /&gt;billing aggregation method, return a `400 Bad Request` error.&lt;br /&gt;&lt;br /&gt;To get the next page of results, pass the `meta.pagination.next_record_id` value&lt;br /&gt;from the previous response as `page&#91;next_record_id&#93;`, and keep all filters unchanged.&lt;br /&gt;A null cursor indicates the last page. Paginated responses contain at most&lt;br /&gt;`page&#91;limit&#93;` resource records, including queries across descendant organizations.&lt;br /&gt;&lt;br /&gt;Exception: for any billing dimension billed at the 99th percentile,&lt;br /&gt;`filter&#91;view&#93;=billable` returns the complete resource breakdown in one response,&lt;br /&gt;including requested descendants. Eligibility depends on the organization's&lt;br /&gt;billing configuration for the requested dimension and month, not on the product&lt;br /&gt;name. For these queries, `page&#91;limit&#93;` and `page&#91;next_record_id&#93;` are ignored, and&lt;br /&gt;`meta.pagination.next_record_id` is null. Sum-based usage and `filter&#91;view&#93;=all`&lt;br /&gt;remain paginated.</td>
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
<tr id="parameter-filter[billing_dimension]">
    <td><CopyableCode code="filter[billing_dimension]" /></td>
    <td><code>string</code></td>
    <td>Billing dimension to retrieve, such as `infra_host`, `indexed_points`, or `logs_indexed_30day`. (example: infra_host)</td>
</tr>
<tr id="parameter-filter[month]">
    <td><CopyableCode code="filter[month]" /></td>
    <td><code>string</code></td>
    <td>Month of usage to retrieve in `YYYY-MM` format. (example: 2026-04)</td>
</tr>
<tr id="parameter-filter[view]">
    <td><CopyableCode code="filter[view]" /></td>
    <td><code>string</code></td>
    <td>Set to `billable` to return resources that contribute to billable usage, or `all` to return the full monthly resource breakdown. (example: billable)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[include_descendants]">
    <td><CopyableCode code="filter[include_descendants]" /></td>
    <td><code>boolean</code></td>
    <td>Include usage for descendant organizations of the authenticated organization.</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum number of resource records per paginated response. Must be a positive integer. Values above 100,000 are capped at 100,000. Ignored for billable queries using 99th-percentile billing, which return the complete result in one response.</td>
</tr>
<tr id="parameter-page[next_record_id]">
    <td><CopyableCode code="page[next_record_id]" /></td>
    <td><code>string</code></td>
    <td>Opaque cursor from `meta.pagination.next_record_id` in the previous response. Omit for the first request. Ignored for billable queries using 99th-percentile billing, which always return the complete result.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_usage_monthly_resources"
    values={[
        { label: 'get_usage_monthly_resources', value: 'get_usage_monthly_resources' }
    ]}
>
<TabItem value="get_usage_monthly_resources">

Get resource-level usage for a billing dimension and month, using the same&lt;br /&gt;data as the resource breakdown in Plan & Usage. Supports all host and&lt;br /&gt;non-host resource types available in that breakdown. Availability depends&lt;br /&gt;on the billing dimension and the organization's usage data.&lt;br /&gt;&lt;br /&gt;Results are scoped to the authenticated organization. Set `filter&#91;include_descendants&#93;`&lt;br /&gt;to `true` to also return usage from its descendant organizations in all regions.&lt;br /&gt;&lt;br /&gt;Set `filter&#91;view&#93;` to `billable` to return resources that contribute to billable usage.&lt;br /&gt;For dimensions billed at the 99th percentile, this view returns resources at the&lt;br /&gt;selected billing hour. For sum-based dimensions, it returns monthly resource usage.&lt;br /&gt;Set `filter&#91;view&#93;` to `all` to return the full monthly resource breakdown. Requests&lt;br /&gt;for unsupported billing dimensions, or dimensions configured with an unsupported&lt;br /&gt;billing aggregation method, return a `400 Bad Request` error.&lt;br /&gt;&lt;br /&gt;To get the next page of results, pass the `meta.pagination.next_record_id` value&lt;br /&gt;from the previous response as `page&#91;next_record_id&#93;`, and keep all filters unchanged.&lt;br /&gt;A null cursor indicates the last page. Paginated responses contain at most&lt;br /&gt;`page&#91;limit&#93;` resource records, including queries across descendant organizations.&lt;br /&gt;&lt;br /&gt;Exception: for any billing dimension billed at the 99th percentile,&lt;br /&gt;`filter&#91;view&#93;=billable` returns the complete resource breakdown in one response,&lt;br /&gt;including requested descendants. Eligibility depends on the organization's&lt;br /&gt;billing configuration for the requested dimension and month, not on the product&lt;br /&gt;name. For these queries, `page&#91;limit&#93;` and `page&#91;next_record_id&#93;` are ignored, and&lt;br /&gt;`meta.pagination.next_record_id` is null. Sum-based usage and `filter&#91;view&#93;=all`&lt;br /&gt;remain paginated.

```sql
SELECT
id,
attributes,
type
FROM datadog.organization.usage_monthly_resources
WHERE filter[billing_dimension] = '{{ filter[billing_dimension] }}' -- required
AND filter[month] = '{{ filter[month] }}' -- required
AND filter[view] = '{{ filter[view] }}' -- required
AND filter[include_descendants] = '{{ filter[include_descendants] }}'
AND page[limit] = '{{ page[limit] }}'
AND page[next_record_id] = '{{ page[next_record_id] }}'
;
```
</TabItem>
</Tabs>
