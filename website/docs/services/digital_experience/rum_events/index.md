--- 
title: rum_events
hide_title: false
hide_table_of_contents: false
keywords:
  - rum_events
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the rum_events resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>rum_events</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="rum_events" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.rum_events" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_rumevents"
    values={[
        { label: 'list_rumevents', value: 'list_rumevents' }
    ]}
>
<TabItem value="list_rumevents">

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
    <td>Unique ID of the event. (example: AAAAAWgN8Xwgr1vKDQAAAABBV2dOOFh3ZzZobm1mWXJFYTR0OA)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>JSON object containing all event attributes and their associated values.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the event. (rum) (default: rum, example: rum)</td>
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
    <td><a href="#list_rumevents"><CopyableCode code="list_rumevents" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[query]"><code>filter[query]</code></a>, <a href="#parameter-filter[from]"><code>filter[from]</code></a>, <a href="#parameter-filter[to]"><code>filter[to]</code></a>, <a href="#parameter-sort"><code>sort</code></a>, <a href="#parameter-page[cursor]"><code>page[cursor]</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a></td>
    <td>Returns the RUM events that match a RUM search query within a time range. Use this endpoint to see your latest RUM events with a simple query. For long filters, use `SearchRUMEvents`. To compute counts, percentiles, or timeseries, use `AggregateRUMEvents`.&lt;br /&gt;&lt;br /&gt;The query follows the &#91;RUM search syntax&#93;&#91;2&#93;. Without `filter&#91;from&#93;` and `filter&#91;to&#93;`, the endpoint searches the last 15 minutes.&lt;br /&gt;&lt;br /&gt;&#91;Results are paginated&#93;&#91;1&#93;: `page&#91;limit&#93;` is at most 1000 (default 10). When more results are available, the response contains `meta.page.after` and `links.next`. Request `links.next`, or send `meta.page.after` as `page&#91;cursor&#93;` with the same other parameters, and repeat until they are absent.&lt;br /&gt;&lt;br /&gt;&#91;1&#93;: https:​//docs.datadoghq.com/logs/guide/collect-multiple-logs-with-pagination&lt;br /&gt;&#91;2&#93;: https:​//docs.datadoghq.com/real_user_monitoring/explorer/search_syntax/</td>
</tr>
<tr>
    <td><a href="#aggregate_rumevents"><CopyableCode code="aggregate_rumevents" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td></td>
    <td></td>
    <td>Aggregate RUM events into buckets of computed metrics and timeseries. Use this endpoint for counts, percentiles, top-N breakdowns, and timeseries. To read individual events, use `SearchRUMEvents` or `ListRUMEvents`.&lt;br /&gt;&lt;br /&gt;`filter` selects the events with the &#91;RUM search syntax&#93;&#91;1&#93; and a time range (`from` and `to` accept date math such as `now-15m`, ISO 8601 dates, and timestamps in milliseconds). Each `compute` rule produces one value (`type: total`) or one list of time points (`type: timeseries`) per bucket, keyed `c0`, `c1`, and so on, in the response. Each `group_by` rule splits the events into buckets by a facet, returned in `by`. Use `histogram` on a numeric facet to bucket it by ranges.&lt;br /&gt;&lt;br /&gt;&#91;1&#93;: https:​//docs.datadoghq.com/real_user_monitoring/explorer/search_syntax/</td>
</tr>
<tr>
    <td><a href="#search_rumevents"><CopyableCode code="search_rumevents" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td></td>
    <td></td>
    <td>Returns the RUM events that match a RUM search query within a time range, as a list of individual events. Use this endpoint when the filter is too long for a query string, or to set `options`. To compute counts, percentiles, or timeseries instead of reading events, use `AggregateRUMEvents`.&lt;br /&gt;&lt;br /&gt;The query follows the &#91;RUM search syntax&#93;&#91;2&#93;. `filter.from` and `filter.to` accept date math (`now-15m`), ISO 8601 dates, and timestamps in milliseconds.&lt;br /&gt;&lt;br /&gt;&#91;Results are paginated&#93;&#91;1&#93;: `page.limit` is at most 1000 (default 10). When more results are available, the response contains `meta.page.after`. Send it as `page.cursor`, with the same `filter` and `sort`, to get the next page, and repeat until `meta.page.after` is absent.&lt;br /&gt;&lt;br /&gt;&#91;1&#93;: https:​//docs.datadoghq.com/logs/guide/collect-multiple-logs-with-pagination&lt;br /&gt;&#91;2&#93;: https:​//docs.datadoghq.com/real_user_monitoring/explorer/search_syntax/</td>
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
<tr id="parameter-filter[from]">
    <td><CopyableCode code="filter[from]" /></td>
    <td><code>string</code></td>
    <td>Minimum time for requested events, inclusive. Accepts date math (for example `now-15m`), an ISO 8601 date, or a timestamp in milliseconds. Defaults to `now-15m`. (example: now-1h)</td>
</tr>
<tr id="parameter-filter[query]">
    <td><CopyableCode code="filter[query]" /></td>
    <td><code>string</code></td>
    <td>Search query following the &#91;RUM search syntax&#93;(https:​//docs.datadoghq.com/real_user_monitoring/explorer/search_syntax/). Defaults to `*`. (example: @type:session @application.id:abcd1234-0000-0000-abcd-1234abcd5678)</td>
</tr>
<tr id="parameter-filter[to]">
    <td><CopyableCode code="filter[to]" /></td>
    <td><code>string</code></td>
    <td>Maximum time for requested events. Accepts the same formats as `filter&#91;from&#93;`. Defaults to `now`. (example: now)</td>
</tr>
<tr id="parameter-page[cursor]">
    <td><CopyableCode code="page[cursor]" /></td>
    <td><code>string</code></td>
    <td>Cursor to get the next page of results, taken from `meta.page.after` or `links.next` of the previous response. Use it with the same other parameters. (example: eyJzdGFydEF0IjoiQVFBQUFYS2tMS3pPbm40NGV3QUFBQUJCV0V0clRFdDZVbG8zY3pCRmNsbHJiVmxDWlEifQ==)</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int32)</code></td>
    <td>Maximum number of events in the response. Between 1 and 1000. (example: 25)</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Order of events in results, by event timestamp.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_rumevents"
    values={[
        { label: 'list_rumevents', value: 'list_rumevents' }
    ]}
>
<TabItem value="list_rumevents">

Returns the RUM events that match a RUM search query within a time range. Use this endpoint to see your latest RUM events with a simple query. For long filters, use `SearchRUMEvents`. To compute counts, percentiles, or timeseries, use `AggregateRUMEvents`.&lt;br /&gt;&lt;br /&gt;The query follows the &#91;RUM search syntax&#93;&#91;2&#93;. Without `filter&#91;from&#93;` and `filter&#91;to&#93;`, the endpoint searches the last 15 minutes.&lt;br /&gt;&lt;br /&gt;&#91;Results are paginated&#93;&#91;1&#93;: `page&#91;limit&#93;` is at most 1000 (default 10). When more results are available, the response contains `meta.page.after` and `links.next`. Request `links.next`, or send `meta.page.after` as `page&#91;cursor&#93;` with the same other parameters, and repeat until they are absent.&lt;br /&gt;&lt;br /&gt;&#91;1&#93;: https:​//docs.datadoghq.com/logs/guide/collect-multiple-logs-with-pagination&lt;br /&gt;&#91;2&#93;: https:​//docs.datadoghq.com/real_user_monitoring/explorer/search_syntax/

```sql
SELECT
id,
attributes,
type
FROM datadog.digital_experience.rum_events
WHERE filter[query] = '{{ filter[query] }}'
AND filter[from] = '{{ filter[from] }}'
AND filter[to] = '{{ filter[to] }}'
AND sort = '{{ sort }}'
AND page[cursor] = '{{ page[cursor] }}'
AND page[limit] = '{{ page[limit] }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="aggregate_rumevents"
    values={[
        { label: 'aggregate_rumevents', value: 'aggregate_rumevents' },
        { label: 'search_rumevents', value: 'search_rumevents' }
    ]}
>
<TabItem value="aggregate_rumevents">

Aggregate RUM events into buckets of computed metrics and timeseries. Use this endpoint for counts, percentiles, top-N breakdowns, and timeseries. To read individual events, use `SearchRUMEvents` or `ListRUMEvents`.&lt;br /&gt;&lt;br /&gt;`filter` selects the events with the &#91;RUM search syntax&#93;&#91;1&#93; and a time range (`from` and `to` accept date math such as `now-15m`, ISO 8601 dates, and timestamps in milliseconds). Each `compute` rule produces one value (`type: total`) or one list of time points (`type: timeseries`) per bucket, keyed `c0`, `c1`, and so on, in the response. Each `group_by` rule splits the events into buckets by a facet, returned in `by`. Use `histogram` on a numeric facet to bucket it by ranges.&lt;br /&gt;&lt;br /&gt;&#91;1&#93;: https:​//docs.datadoghq.com/real_user_monitoring/explorer/search_syntax/

```sql
EXEC datadog.digital_experience.rum_events.aggregate_rumevents 
@@json=
'{
"compute": "{{ compute }}", 
"filter": "{{ filter }}", 
"group_by": "{{ group_by }}", 
"options": "{{ options }}", 
"page": "{{ page }}"
}'
;
```
</TabItem>
<TabItem value="search_rumevents">

Returns the RUM events that match a RUM search query within a time range, as a list of individual events. Use this endpoint when the filter is too long for a query string, or to set `options`. To compute counts, percentiles, or timeseries instead of reading events, use `AggregateRUMEvents`.&lt;br /&gt;&lt;br /&gt;The query follows the &#91;RUM search syntax&#93;&#91;2&#93;. `filter.from` and `filter.to` accept date math (`now-15m`), ISO 8601 dates, and timestamps in milliseconds.&lt;br /&gt;&lt;br /&gt;&#91;Results are paginated&#93;&#91;1&#93;: `page.limit` is at most 1000 (default 10). When more results are available, the response contains `meta.page.after`. Send it as `page.cursor`, with the same `filter` and `sort`, to get the next page, and repeat until `meta.page.after` is absent.&lt;br /&gt;&lt;br /&gt;&#91;1&#93;: https:​//docs.datadoghq.com/logs/guide/collect-multiple-logs-with-pagination&lt;br /&gt;&#91;2&#93;: https:​//docs.datadoghq.com/real_user_monitoring/explorer/search_syntax/

```sql
EXEC datadog.digital_experience.rum_events.search_rumevents 
@@json=
'{
"filter": "{{ filter }}", 
"options": "{{ options }}", 
"page": "{{ page }}", 
"sort": "{{ sort }}"
}'
;
```
</TabItem>
</Tabs>
