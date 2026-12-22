--- 
title: tag_configurations
hide_title: false
hide_table_of_contents: false
keywords:
  - tag_configurations
  - metrics
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the tag_configurations resource in the datadog metrics service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>tag_configurations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="tag_configurations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.metrics.tag_configurations" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_tag_configuration_by_name"
    values={[
        { label: 'list_tag_configuration_by_name', value: 'list_tag_configuration_by_name' },
        { label: 'list_tag_configurations', value: 'list_tag_configurations' }
    ]}
>
<TabItem value="list_tag_configuration_by_name">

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
    <td>The metric name for this resource. (example: test.metric.latency)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Object containing the definition of a metric tag configuration attributes.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Relationships for a metric.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The metric tag configuration resource type. (manage_tags) (default: manage_tags, example: manage_tags)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_tag_configurations">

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
    <td>The metric name for this resource. (example: test.metric.latency)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Object containing the definition of a metric tag configuration attributes.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Relationships for a metric.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The metric resource type. (metrics) (default: metrics, example: metrics)</td>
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
    <td><a href="#list_tag_configuration_by_name"><CopyableCode code="list_tag_configuration_by_name" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-metric_name"><code>metric_name</code></a></td>
    <td></td>
    <td>Returns the tag configuration for the given metric name.&lt;br /&gt;&lt;br /&gt;A metric may exist and submit data without having a tag configuration. Both cases return `404 Not Found`,&lt;br /&gt;with different messages: `No tag configuration for &lt;metric_name&gt;` when the metric exists without a tag&lt;br /&gt;configuration, and `&lt;metric_name&gt; not found` when no metric with this name exists in your organization.&lt;br /&gt;&lt;br /&gt;To list tag configurations for many metrics, use `GET /api/v2/metrics` with `filter&#91;configured&#93;=true`&lt;br /&gt;instead of calling this endpoint for each metric.</td>
</tr>
<tr>
    <td><a href="#list_tag_configurations"><CopyableCode code="list_tag_configurations" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[configured]"><code>filter[configured]</code></a>, <a href="#parameter-filter[is_configurable]"><code>filter[is_configurable]</code></a>, <a href="#parameter-filter[tags_configured]"><code>filter[tags_configured]</code></a>, <a href="#parameter-filter[metric_type]"><code>filter[metric_type]</code></a>, <a href="#parameter-filter[include_percentiles]"><code>filter[include_percentiles]</code></a>, <a href="#parameter-filter[queried]"><code>filter[queried]</code></a>, <a href="#parameter-filter[queried][window][seconds]"><code>filter[queried][window][seconds]</code></a>, <a href="#parameter-filter[tags]"><code>filter[tags]</code></a>, <a href="#parameter-filter[related_assets]"><code>filter[related_assets]</code></a>, <a href="#parameter-filter[metrics.id]"><code>filter[metrics.id]</code></a>, <a href="#parameter-filter[historical_metrics]"><code>filter[historical_metrics]</code></a>, <a href="#parameter-include"><code>include</code></a>, <a href="#parameter-sort"><code>sort</code></a>, <a href="#parameter-window[seconds]"><code>window[seconds]</code></a>, <a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[cursor]"><code>page[cursor]</code></a></td>
    <td>Get a list of actively reporting metrics for your organization, with optional volumes, query activity,&lt;br /&gt;and tag configuration filters. When you need volumes, query activity, or tag configuration status for&lt;br /&gt;many metrics, use this endpoint instead of calling per-metric endpoints (such as&lt;br /&gt;`GET /api/v2/metrics/&#123;metric_name&#125;/volumes` or `GET /api/v2/metrics/&#123;metric_name&#125;/tags`) in a loop,&lt;br /&gt;which is slower and quickly reaches rate limits. This endpoint does not return the tag keys or values&lt;br /&gt;that a metric was submitted with.&lt;br /&gt;&lt;br /&gt;Always paginate: send `page&#91;size&#93;` (up to 10000; a few hundred to a few thousand is typical) and follow&lt;br /&gt;`meta.pagination.next_cursor` (or `links.next`) until it is null or missing. Without `page&#91;size&#93;` or `page&#91;cursor&#93;`,&lt;br /&gt;the response is not paginated: it returns matching metrics in one response, with no pagination metadata,&lt;br /&gt;up to a limit of 250,000 metrics by default (some organizations have a different limit). Metrics beyond&lt;br /&gt;the limit are left out without any indication. Unpaginated requests in large organizations can also be&lt;br /&gt;slow or time out, and clients with response-size limits may fail or truncate the response.&lt;br /&gt;If a request with `page&#91;cursor&#93;` returns `410 Gone`, the cursor has expired: restart from the first page&lt;br /&gt;(send `page&#91;size&#93;` without `page&#91;cursor&#93;`).&lt;br /&gt;&lt;br /&gt;- **Volumes**: `include=metric_volumes` adds the indexed and ingested volume of each metric. The volume is a&lt;br /&gt;  fixed one-hour value and is not affected by `window&#91;seconds&#93;`. Volumes are not returned inside `data`:&lt;br /&gt;  each metric with volume data has a `relationships.metric_volumes.data` reference, and the volumes&lt;br /&gt;  themselves are returned as `metric_volumes` resources in the top-level `included` array. To join them,&lt;br /&gt;  match `included&#91;&#93;.id` to the `id` of `data&#91;&#93;` items with type `metrics`; both are the metric name.&lt;br /&gt;  `manage_tags` items in `data` repeat the same `id`, so skip them when joining. Metrics without volume&lt;br /&gt;  data, such as standard (non-custom) metrics, have no `metric_volumes` reference or entry.&lt;br /&gt;- **Top metrics by volume**: `sort=-metric_volumes.indexed_volume` together with `include=metric_volumes`&lt;br /&gt;  and `page&#91;size&#93;` (for example, `page&#91;size&#93;=20`) returns the metrics with the highest indexed volume&lt;br /&gt;  first. Sorting requires a paginated request.&lt;br /&gt;- **Volume for a family of metrics**: `filter&#91;metrics.id&#93;=http.request*` with `include=metric_volumes`&lt;br /&gt;  and `page&#91;size&#93;` returns volumes for every metric whose name starts with `http.request` (a value whose&lt;br /&gt;  only `*` is at the end is case-sensitive). A value without `*` matches names that contain it, ignoring&lt;br /&gt;  case.&lt;br /&gt;- **Unqueried metrics**: `filter&#91;queried&#93;=false` with `filter&#91;queried&#93;&#91;window&#93;&#91;seconds&#93;` (for example,&lt;br /&gt;  `2592000` for 30 days) and `page&#91;size&#93;` returns metrics that were not queried in that window.&lt;br /&gt;- **Metrics without a tag configuration**: `filter&#91;configured&#93;=false` with `page&#91;size&#93;` returns custom&lt;br /&gt;  metrics that have no Metrics without Limits&trade; tag configuration.&lt;br /&gt;- **Metric types**: if `filter&#91;metric_type&#93;` is omitted, metrics of all types are returned.&lt;br /&gt;&lt;br /&gt;Examples:&lt;br /&gt;- Top 20 metrics by indexed volume:&lt;br /&gt;  `GET /api/v2/metrics?include=metric_volumes&sort=-metric_volumes.indexed_volume&page&#91;size&#93;=20`&lt;br /&gt;- Metrics not queried in the last 30 days, with their volumes:&lt;br /&gt;  `GET /api/v2/metrics?filter&#91;queried&#93;=false&filter&#91;queried&#93;&#91;window&#93;&#91;seconds&#93;=2592000&include=metric_volumes&page&#91;size&#93;=1000`&lt;br /&gt;- Metrics without a tag configuration:&lt;br /&gt;  `GET /api/v2/metrics?filter&#91;configured&#93;=false&page&#91;size&#93;=1000`&lt;br /&gt;- Volumes for metrics whose name starts with `http.request`:&lt;br /&gt;  `GET /api/v2/metrics?filter&#91;metrics.id&#93;=http.request*&include=metric_volumes&page&#91;size&#93;=1000`&lt;br /&gt;&lt;br /&gt;Query parameters use bracket notation (for example, `filter&#91;tags&#93;`, `filter&#91;queried&#93;&#91;window&#93;&#91;seconds&#93;`).&lt;br /&gt;Pass them as standard URL query strings, URL-encoding the brackets if your client does not handle them.&lt;br /&gt;For example: `GET /api/v2/metrics?filter&#91;tags&#93;=env:prod&window&#91;seconds&#93;=86400&page&#91;size&#93;=500`.</td>
</tr>
<tr>
    <td><a href="#create_tag_configuration"><CopyableCode code="create_tag_configuration" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-metric_name"><code>metric_name</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Define queryable tag keys for an existing count, gauge, rate, distribution, or native histogram metric.&lt;br /&gt;Distribution and native histogram metrics support percentile aggregations. By setting `exclude_tags_mode`&lt;br /&gt;to true, the behavior is changed from an allow-list to a deny-list, and tags in the defined list are&lt;br /&gt;not queryable. Can only be used with application keys of users with the `Manage Tags for Metrics`&lt;br /&gt;permission.</td>
</tr>
<tr>
    <td><a href="#update_tag_configuration"><CopyableCode code="update_tag_configuration" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-metric_name"><code>metric_name</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update the tag configuration of a metric, percentile aggregations of a distribution or native histogram metric,&lt;br /&gt;or custom aggregations of a count, rate, or gauge metric. By setting `exclude_tags_mode` to true, the behavior changes&lt;br /&gt;from an allow-list to a deny-list, and tags in the defined list will not be queryable.&lt;br /&gt;Can only be used with application keys from users with the `Manage Tags for Metrics` permission. This endpoint requires&lt;br /&gt;a tag configuration to be created first.</td>
</tr>
<tr>
    <td><a href="#delete_tag_configuration"><CopyableCode code="delete_tag_configuration" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-metric_name"><code>metric_name</code></a></td>
    <td></td>
    <td>Deletes a metric's tag configuration. Can only be used with application&lt;br /&gt;keys from users with the `Manage Tags for Metrics` permission.&lt;br /&gt;Note: This operation is irreversible.</td>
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
<tr id="parameter-filter[configured]">
    <td><CopyableCode code="filter[configured]" /></td>
    <td><code>boolean</code></td>
    <td>Only return custom metrics that have been configured (`true`) or not configured (`false`) with Metrics Without Limits.</td>
</tr>
<tr id="parameter-filter[historical_metrics]">
    <td><CopyableCode code="filter[historical_metrics]" /></td>
    <td><code>boolean</code></td>
    <td>Only return metrics that have historical metrics ingestion enabled (`true`) or not enabled (`false`).</td>
</tr>
<tr id="parameter-filter[include_percentiles]">
    <td><CopyableCode code="filter[include_percentiles]" /></td>
    <td><code>boolean</code></td>
    <td>Only return distribution metrics that have percentile aggregations enabled (true) or disabled (false).</td>
</tr>
<tr id="parameter-filter[is_configurable]">
    <td><CopyableCode code="filter[is_configurable]" /></td>
    <td><code>boolean</code></td>
    <td>Only return metrics that are eligible (`true`) or ineligible (`false`) for configuration with Metrics Without Limits.</td>
</tr>
<tr id="parameter-filter[metric_type]">
    <td><CopyableCode code="filter[metric_type]" /></td>
    <td><code>string</code></td>
    <td>Only return metrics of the given metric type. If omitted, metrics of all types are returned. `distribution` also matches OpenTelemetry histograms; use `exponential_histogram` or `explicit_histogram` to return only one kind of OpenTelemetry histogram.</td>
</tr>
<tr id="parameter-filter[metrics.id]">
    <td><CopyableCode code="filter[metrics.id]" /></td>
    <td><code>string</code></td>
    <td>Only return metrics whose name matches this value. A value without `*` matches metric names that contain it, ignoring case (for example, `http.request` matches `app.HTTP.request.count`). A full metric name also matches longer names that contain it. `*` is a wildcard that can appear anywhere and more than once, and these patterns also ignore case: `*.request.count` matches names that end with `.request.count`, and `app.*.count` matches names that start with `app.` and end with `.count`. The exception is a value whose only `*` is at the end (for example, `http.request*`): it matches names that start with that text and is case-sensitive. Spaces are treated as `*`. Only one value is accepted; repeating the parameter returns `400 Bad Request`. Allowed characters are letters, digits, `_`, `.`, `*`, and spaces. Surrounding spaces are ignored, and an empty or spaces-only value is ignored. The value can be at most 200 characters (the longest metric name); a longer value returns `400 Bad Request`.</td>
</tr>
<tr id="parameter-filter[queried]">
    <td><CopyableCode code="filter[queried]" /></td>
    <td><code>boolean</code></td>
    <td>Only return metrics that have been queried (true) or not queried (false) in the look back window. Set the window with `filter&#91;queried&#93;&#91;window&#93;&#91;seconds&#93;`; if omitted, a default window is used.</td>
</tr>
<tr id="parameter-filter[queried][window][seconds]">
    <td><CopyableCode code="filter[queried][window][seconds]" /></td>
    <td><code>integer (int64)</code></td>
    <td>The look-back window for `filter&#91;queried&#93;`, in seconds. You must also set `filter&#91;queried&#93;`, or the request returns a 400 error. The default value is 2,592,000 seconds (30 days), the maximum value is 15,552,000 seconds (180 days), and the minimum value is 0. With `0`, the window ends now, so `filter&#91;queried&#93;=true` returns almost no metrics and `filter&#91;queried&#93;=false` returns all metrics. For example: `filter&#91;queried&#93;=true&filter&#91;queried&#93;&#91;window&#93;&#91;seconds&#93;=604800`.</td>
</tr>
<tr id="parameter-filter[related_assets]">
    <td><CopyableCode code="filter[related_assets]" /></td>
    <td><code>boolean</code></td>
    <td>Only return metrics that are used in at least one dashboard, monitor, notebook, or SLO.</td>
</tr>
<tr id="parameter-filter[tags]">
    <td><CopyableCode code="filter[tags]" /></td>
    <td><code>string</code></td>
    <td>Only return metrics that were submitted with tags matching this expression. You can use AND, OR, IN, and wildcards. For example: `filter&#91;tags&#93;=env IN (staging,test) AND service:web*`.</td>
</tr>
<tr id="parameter-filter[tags_configured]">
    <td><CopyableCode code="filter[tags_configured]" /></td>
    <td><code>string</code></td>
    <td>Only return metrics that have the given tag key(s) in their Metrics Without Limits configuration (included or excluded).</td>
</tr>
<tr id="parameter-include">
    <td><CopyableCode code="include" /></td>
    <td><code>string</code></td>
    <td>Include related resources in the response. Set to `metric_volumes` to include indexed and ingested volume counts for each metric. (example: metric_volumes)</td>
</tr>
<tr id="parameter-page[cursor]">
    <td><CopyableCode code="page[cursor]" /></td>
    <td><code>string</code></td>
    <td>Cursor for pagination. Use `page&#91;size&#93;` to opt-in to pagination and get the first page; for subsequent pages, use the value from `meta.pagination.next_cursor` in the response. Pagination is complete when `next_cursor` is null. An expired cursor returns `410 Gone`; restart from the first page without `page&#91;cursor&#93;`.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int32)</code></td>
    <td>Maximum number of results per page. Always send it: without `page&#91;size&#93;` or `page&#91;cursor&#93;`, the response is not paginated and is capped at 250,000 metrics by default, with no indication when results are left out. Send `page&#91;size&#93;` on the first request to opt in to pagination. On subsequent requests, send `page&#91;cursor&#93;` set to the value of `meta.pagination.next_cursor` from the previous response. To retain a custom page size, include `page&#91;size&#93;` on every request. The default value is 10000, the maximum value is 10000, and the minimum value is 1. (example: 20)</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort results by metric volume. Prefix a key with `-` for descending order. Supported keys: `metric_volumes.indexed_volume`, `metric_volumes.ingested_volume`, `metric_volumes.indexed_volume_delta`, `metric_volumes.ingested_volume_delta`. Requires a paginated request (`page&#91;size&#93;` or `page&#91;cursor&#93;`). (example: -metric_volumes.indexed_volume)</td>
</tr>
<tr id="parameter-window[seconds]">
    <td><CopyableCode code="window[seconds]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Only return metrics that have been actively reporting in this window. The default value is 3,600 seconds (1 hour), the maximum value is 5,184,000 seconds (60 days), and the minimum value is 0. With `0`, the API returns only metrics that reported in the last few minutes.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_tag_configuration_by_name"
    values={[
        { label: 'list_tag_configuration_by_name', value: 'list_tag_configuration_by_name' },
        { label: 'list_tag_configurations', value: 'list_tag_configurations' }
    ]}
>
<TabItem value="list_tag_configuration_by_name">

Returns the tag configuration for the given metric name.&lt;br /&gt;&lt;br /&gt;A metric may exist and submit data without having a tag configuration. Both cases return `404 Not Found`,&lt;br /&gt;with different messages: `No tag configuration for &lt;metric_name&gt;` when the metric exists without a tag&lt;br /&gt;configuration, and `&lt;metric_name&gt; not found` when no metric with this name exists in your organization.&lt;br /&gt;&lt;br /&gt;To list tag configurations for many metrics, use `GET /api/v2/metrics` with `filter&#91;configured&#93;=true`&lt;br /&gt;instead of calling this endpoint for each metric.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.metrics.tag_configurations
WHERE metric_name = '{{ metric_name }}' -- required
;
```
</TabItem>
<TabItem value="list_tag_configurations">

Get a list of actively reporting metrics for your organization, with optional volumes, query activity,&lt;br /&gt;and tag configuration filters. When you need volumes, query activity, or tag configuration status for&lt;br /&gt;many metrics, use this endpoint instead of calling per-metric endpoints (such as&lt;br /&gt;`GET /api/v2/metrics/&#123;metric_name&#125;/volumes` or `GET /api/v2/metrics/&#123;metric_name&#125;/tags`) in a loop,&lt;br /&gt;which is slower and quickly reaches rate limits. This endpoint does not return the tag keys or values&lt;br /&gt;that a metric was submitted with.&lt;br /&gt;&lt;br /&gt;Always paginate: send `page&#91;size&#93;` (up to 10000; a few hundred to a few thousand is typical) and follow&lt;br /&gt;`meta.pagination.next_cursor` (or `links.next`) until it is null or missing. Without `page&#91;size&#93;` or `page&#91;cursor&#93;`,&lt;br /&gt;the response is not paginated: it returns matching metrics in one response, with no pagination metadata,&lt;br /&gt;up to a limit of 250,000 metrics by default (some organizations have a different limit). Metrics beyond&lt;br /&gt;the limit are left out without any indication. Unpaginated requests in large organizations can also be&lt;br /&gt;slow or time out, and clients with response-size limits may fail or truncate the response.&lt;br /&gt;If a request with `page&#91;cursor&#93;` returns `410 Gone`, the cursor has expired: restart from the first page&lt;br /&gt;(send `page&#91;size&#93;` without `page&#91;cursor&#93;`).&lt;br /&gt;&lt;br /&gt;- **Volumes**: `include=metric_volumes` adds the indexed and ingested volume of each metric. The volume is a&lt;br /&gt;  fixed one-hour value and is not affected by `window&#91;seconds&#93;`. Volumes are not returned inside `data`:&lt;br /&gt;  each metric with volume data has a `relationships.metric_volumes.data` reference, and the volumes&lt;br /&gt;  themselves are returned as `metric_volumes` resources in the top-level `included` array. To join them,&lt;br /&gt;  match `included&#91;&#93;.id` to the `id` of `data&#91;&#93;` items with type `metrics`; both are the metric name.&lt;br /&gt;  `manage_tags` items in `data` repeat the same `id`, so skip them when joining. Metrics without volume&lt;br /&gt;  data, such as standard (non-custom) metrics, have no `metric_volumes` reference or entry.&lt;br /&gt;- **Top metrics by volume**: `sort=-metric_volumes.indexed_volume` together with `include=metric_volumes`&lt;br /&gt;  and `page&#91;size&#93;` (for example, `page&#91;size&#93;=20`) returns the metrics with the highest indexed volume&lt;br /&gt;  first. Sorting requires a paginated request.&lt;br /&gt;- **Volume for a family of metrics**: `filter&#91;metrics.id&#93;=http.request*` with `include=metric_volumes`&lt;br /&gt;  and `page&#91;size&#93;` returns volumes for every metric whose name starts with `http.request` (a value whose&lt;br /&gt;  only `*` is at the end is case-sensitive). A value without `*` matches names that contain it, ignoring&lt;br /&gt;  case.&lt;br /&gt;- **Unqueried metrics**: `filter&#91;queried&#93;=false` with `filter&#91;queried&#93;&#91;window&#93;&#91;seconds&#93;` (for example,&lt;br /&gt;  `2592000` for 30 days) and `page&#91;size&#93;` returns metrics that were not queried in that window.&lt;br /&gt;- **Metrics without a tag configuration**: `filter&#91;configured&#93;=false` with `page&#91;size&#93;` returns custom&lt;br /&gt;  metrics that have no Metrics without Limits&trade; tag configuration.&lt;br /&gt;- **Metric types**: if `filter&#91;metric_type&#93;` is omitted, metrics of all types are returned.&lt;br /&gt;&lt;br /&gt;Examples:&lt;br /&gt;- Top 20 metrics by indexed volume:&lt;br /&gt;  `GET /api/v2/metrics?include=metric_volumes&sort=-metric_volumes.indexed_volume&page&#91;size&#93;=20`&lt;br /&gt;- Metrics not queried in the last 30 days, with their volumes:&lt;br /&gt;  `GET /api/v2/metrics?filter&#91;queried&#93;=false&filter&#91;queried&#93;&#91;window&#93;&#91;seconds&#93;=2592000&include=metric_volumes&page&#91;size&#93;=1000`&lt;br /&gt;- Metrics without a tag configuration:&lt;br /&gt;  `GET /api/v2/metrics?filter&#91;configured&#93;=false&page&#91;size&#93;=1000`&lt;br /&gt;- Volumes for metrics whose name starts with `http.request`:&lt;br /&gt;  `GET /api/v2/metrics?filter&#91;metrics.id&#93;=http.request*&include=metric_volumes&page&#91;size&#93;=1000`&lt;br /&gt;&lt;br /&gt;Query parameters use bracket notation (for example, `filter&#91;tags&#93;`, `filter&#91;queried&#93;&#91;window&#93;&#91;seconds&#93;`).&lt;br /&gt;Pass them as standard URL query strings, URL-encoding the brackets if your client does not handle them.&lt;br /&gt;For example: `GET /api/v2/metrics?filter&#91;tags&#93;=env:prod&window&#91;seconds&#93;=86400&page&#91;size&#93;=500`.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.metrics.tag_configurations
WHERE filter[configured] = '{{ filter[configured] }}'
AND filter[is_configurable] = '{{ filter[is_configurable] }}'
AND filter[tags_configured] = '{{ filter[tags_configured] }}'
AND filter[metric_type] = '{{ filter[metric_type] }}'
AND filter[include_percentiles] = '{{ filter[include_percentiles] }}'
AND filter[queried] = '{{ filter[queried] }}'
AND filter[queried][window][seconds] = '{{ filter[queried][window][seconds] }}'
AND filter[tags] = '{{ filter[tags] }}'
AND filter[related_assets] = '{{ filter[related_assets] }}'
AND filter[metrics.id] = '{{ filter[metrics.id] }}'
AND filter[historical_metrics] = '{{ filter[historical_metrics] }}'
AND include = '{{ include }}'
AND sort = '{{ sort }}'
AND window[seconds] = '{{ window[seconds] }}'
AND page[size] = '{{ page[size] }}'
AND page[cursor] = '{{ page[cursor] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_tag_configuration"
    values={[
        { label: 'create_tag_configuration', value: 'create_tag_configuration' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_tag_configuration">

Define queryable tag keys for an existing count, gauge, rate, distribution, or native histogram metric.&lt;br /&gt;Distribution and native histogram metrics support percentile aggregations. By setting `exclude_tags_mode`&lt;br /&gt;to true, the behavior is changed from an allow-list to a deny-list, and tags in the defined list are&lt;br /&gt;not queryable. Can only be used with application keys of users with the `Manage Tags for Metrics`&lt;br /&gt;permission.

```sql
INSERT INTO datadog.metrics.tag_configurations (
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
- name: tag_configurations
  props:
    - name: metric_name
      value: "{{ metric_name }}"
      description: Required parameter for the tag_configurations resource.
    - name: data
      description: |
        Object for a single metric to be configure tags on.
      value:
        attributes:
          aggregations:
            - space: "{{ space }}"
              time: "{{ time }}"
          exclude_tags_mode: {{ exclude_tags_mode }}
          include_percentiles: {{ include_percentiles }}
          metric_type: "{{ metric_type }}"
          tags:
            - "{{ tags }}"
        id: "{{ id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_tag_configuration"
    values={[
        { label: 'update_tag_configuration', value: 'update_tag_configuration' }
    ]}
>
<TabItem value="update_tag_configuration">

Update the tag configuration of a metric, percentile aggregations of a distribution or native histogram metric,&lt;br /&gt;or custom aggregations of a count, rate, or gauge metric. By setting `exclude_tags_mode` to true, the behavior changes&lt;br /&gt;from an allow-list to a deny-list, and tags in the defined list will not be queryable.&lt;br /&gt;Can only be used with application keys from users with the `Manage Tags for Metrics` permission. This endpoint requires&lt;br /&gt;a tag configuration to be created first.

```sql
UPDATE datadog.metrics.tag_configurations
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
    defaultValue="delete_tag_configuration"
    values={[
        { label: 'delete_tag_configuration', value: 'delete_tag_configuration' }
    ]}
>
<TabItem value="delete_tag_configuration">

Deletes a metric's tag configuration. Can only be used with application&lt;br /&gt;keys from users with the `Manage Tags for Metrics` permission.&lt;br /&gt;Note: This operation is irreversible.

```sql
DELETE FROM datadog.metrics.tag_configurations
WHERE metric_name = '{{ metric_name }}' --required
;
```
</TabItem>
</Tabs>
