--- 
title: recommendations
hide_title: false
hide_table_of_contents: false
keywords:
  - recommendations
  - cloud_costs
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the recommendations resource in the datadog cloud_costs service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>recommendations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="recommendations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.cloud_costs.recommendations" /></td></tr>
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
    <td><a href="#search_cost_recommendations"><CopyableCode code="search_cost_recommendations" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td><a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[token]"><code>page[token]</code></a></td>
    <td>List cost recommendations matching a filter, with pagination and sorting.<br /><br />Recommendations are generated once a day for each organization. Each run, called a generation,<br />is a complete snapshot of the organization's recommendations, and all of its events carry the<br />time of the run. The request reads the events with `from` &lt;= timestamp &lt; `to` (returned in<br />`meta.window`). Any 24-hour range holds exactly one generation, so the default range, the last<br />24 hours, returns the current recommendations. A longer range returns every generation in it:<br />each recommendation appears once per generation, and each row's `timestamp` is the time of its<br />generation. For example, to get a resource's recommendation history, filter on<br />`@dd_resource_key:&lt;key&gt;`, set `from` to `now-30d`, and sort by `timestamp` in ascending order.<br />Leave out `from` and `to` to get only the current recommendations.<br /><br />In `filter`, `sort`, and `projection`, `@a.b` refers to the recommendation attribute `a.b`, which<br />`projection` returns in `custom.a.b`, and a bare `a` refers to the tag `a`, which `projection`<br />returns in `tag.a`.<br /><br />Each result's `custom` always holds `code_location.file_path`, the file that defines the resource<br />when it is known, and in `actions` every action's `recommender.id` and its work item's `id`,<br />`key`, and `status` under `ccm_work_item`. They are at the same paths as the filter attributes<br />`@code_location.file_path`, `@actions.recommender.id`, and `@actions.ccm_work_item.*`. For example,<br />`@actions.ccm_work_item.status:"In Progress"` matches a recommendation when any of its actions<br />has a work item in progress.<br /><br />Savings and costs are daily amounts in the organization's Cloud Cost Management display currency,<br />the same amounts as the `@potential_daily_savings` and `@daily_cost` attributes and the monetary<br />computes of `AggregateCostRecommendations`. Multiply them by 30 for a monthly amount or by 365 for<br />a yearly amount.<br /><br />Status is live when the time range holds only the latest generation, as the default range does:<br />the `status` attribute, `view`, and a projected `@status` include dismissals and work item<br />changes made in the last few minutes, which the `@status` attribute can take up to about<br />3 minutes to reflect. Otherwise, for any range that includes an older generation (even one alone),<br />every row, including those of the latest generation, is returned as stored: `status`, a projected<br />`@status`, and `view` use the stored status. Projected `@actions.ccm_work_item.*` fields follow<br />the same rule, but `filter` always matches the stored values: right after a work item changes, a<br />filter on `@status` or `@actions.ccm_work_item.*` can match or miss a recommendation according to<br />its previous values for up to about 3 minutes.<br /><br />To get the next page, send the same request with `page&#91;token&#93;` set to `meta.page.next_page_token`.<br />With absolute `from` and `to`, the pages are stable. Without them, or with relative times such as<br />`now-7d`, the time range moves with the current time, so a paging loop that runs while a<br />generation enters or leaves the range can skip or repeat rows.</td>
</tr>
<tr>
    <td><a href="#aggregate_cost_recommendations"><CopyableCode code="aggregate_cost_recommendations" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Compute counts, sums, and other aggregations over cost recommendations, grouped by fields and<br />optionally over time. Use it for totals and breakdowns, and `SearchCostRecommendations` to list<br />the recommendations themselves.<br /><br />Recommendations are generated once a day for each organization. Each run, called a generation,<br />is a complete snapshot of the organization's recommendations, and all of its events carry the<br />time of the run. The request aggregates the events with `from` &lt;= timestamp &lt; `to` (returned in<br />`meta.window`). Any 24-hour range holds exactly one generation, so the default range, the last<br />24 hours, aggregates the current recommendations. A compute without `type` is a `total`, one value<br />per bucket, unless it sets `interval` or the range holds more than one generation; then it is a<br />`timeseries`. With `interval: 1d`, the default, each point is one generation, and its `time` is<br />00:00 UTC on the day of that generation. `interval` is a whole number of days, and a timeseries can have<br />at most 100 points. A `type: total` compute over more than one generation aggregates every<br />generation in the range, so `count` counts each recommendation once per generation it is in;<br />use `cardinality` of `@id` to count distinct recommendations.<br /><br />`@a.b` refers to the recommendation attribute `a.b` (`custom.a.b` in a search `projection`), and a<br />bare `a` refers to the tag `a` (`tag.a` in a search `projection`). Group by `@cloud_provider`<br />along with `@resource_type`, because a resource type name isn't unique across cloud providers.<br /><br />Savings and costs are daily amounts, so a `sum` over one generation, such as the default range or a<br />point with `interval: 1d`, is a daily total: multiply it by 30 for a monthly amount or by 365 for a<br />yearly amount. A `sum` over several generations adds up each generation's daily amount.<br />Any compute on `@potential_daily_savings` or `@daily_cost`, except `count` and `cardinality`, is<br />monetary. Datadog never combines amounts in different currencies, so the response also groups the<br />buckets by currency and gives it in each bucket's `currency`. Computes on other money attributes<br />aren't grouped by currency; add their currency attribute to `group_by` yourself.<br /><br />Buckets use the status recorded with each recommendation, which can take up to about 3 minutes to<br />reflect a dismissal or work item change. `meta.recently_changed` says how many matching<br />recommendations changed status in that time, so may be counted under their previous status.<br /><br />The response isn't paginated: each `group_by` field returns at most its `limit` buckets. A request<br />that doesn't complete in time returns a 504 error; retry it later.</td>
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
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int32)</code></td>
    <td>Number of results per page, from 1 to 5000. Defaults to 50.</td>
</tr>
<tr id="parameter-page[token]">
    <td><CopyableCode code="page[token]" /></td>
    <td><code>string</code></td>
    <td>Pagination token from a previous response.</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="search_cost_recommendations"
    values={[
        { label: 'search_cost_recommendations', value: 'search_cost_recommendations' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="search_cost_recommendations">

List cost recommendations matching a filter, with pagination and sorting.<br /><br />Recommendations are generated once a day for each organization. Each run, called a generation,<br />is a complete snapshot of the organization's recommendations, and all of its events carry the<br />time of the run. The request reads the events with `from` &lt;= timestamp &lt; `to` (returned in<br />`meta.window`). Any 24-hour range holds exactly one generation, so the default range, the last<br />24 hours, returns the current recommendations. A longer range returns every generation in it:<br />each recommendation appears once per generation, and each row's `timestamp` is the time of its<br />generation. For example, to get a resource's recommendation history, filter on<br />`@dd_resource_key:&lt;key&gt;`, set `from` to `now-30d`, and sort by `timestamp` in ascending order.<br />Leave out `from` and `to` to get only the current recommendations.<br /><br />In `filter`, `sort`, and `projection`, `@a.b` refers to the recommendation attribute `a.b`, which<br />`projection` returns in `custom.a.b`, and a bare `a` refers to the tag `a`, which `projection`<br />returns in `tag.a`.<br /><br />Each result's `custom` always holds `code_location.file_path`, the file that defines the resource<br />when it is known, and in `actions` every action's `recommender.id` and its work item's `id`,<br />`key`, and `status` under `ccm_work_item`. They are at the same paths as the filter attributes<br />`@code_location.file_path`, `@actions.recommender.id`, and `@actions.ccm_work_item.*`. For example,<br />`@actions.ccm_work_item.status:"In Progress"` matches a recommendation when any of its actions<br />has a work item in progress.<br /><br />Savings and costs are daily amounts in the organization's Cloud Cost Management display currency,<br />the same amounts as the `@potential_daily_savings` and `@daily_cost` attributes and the monetary<br />computes of `AggregateCostRecommendations`. Multiply them by 30 for a monthly amount or by 365 for<br />a yearly amount.<br /><br />Status is live when the time range holds only the latest generation, as the default range does:<br />the `status` attribute, `view`, and a projected `@status` include dismissals and work item<br />changes made in the last few minutes, which the `@status` attribute can take up to about<br />3 minutes to reflect. Otherwise, for any range that includes an older generation (even one alone),<br />every row, including those of the latest generation, is returned as stored: `status`, a projected<br />`@status`, and `view` use the stored status. Projected `@actions.ccm_work_item.*` fields follow<br />the same rule, but `filter` always matches the stored values: right after a work item changes, a<br />filter on `@status` or `@actions.ccm_work_item.*` can match or miss a recommendation according to<br />its previous values for up to about 3 minutes.<br /><br />To get the next page, send the same request with `page&#91;token&#93;` set to `meta.page.next_page_token`.<br />With absolute `from` and `to`, the pages are stable. Without them, or with relative times such as<br />`now-7d`, the time range moves with the current time, so a paging loop that runs while a<br />generation enters or leaves the range can skip or repeat rows.

```sql
INSERT INTO datadog.cloud_costs.recommendations (
data,
page[size],
page[token]
)
SELECT 
'{{ data }}' /* required */,
'{{ page[size] }}',
'{{ page[token] }}'
RETURNING
data,
meta
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: recommendations
  props:
    - name: data
      description: |
        JSON:API resource containing the cost recommendations filter. This legacy search contract
        uses the resource ID for the filter expression rather than as a persistent resource identifier.
      value:
        attributes:
          filter: "{{ filter }}"
          from: "{{ from }}"
          projection:
            - "{{ projection }}"
          scope: "{{ scope }}"
          sort:
            - expression: "{{ expression }}"
              order: "{{ order }}"
          to: "{{ to }}"
          view: "{{ view }}"
        id: "{{ id }}"
        type: "{{ type }}"
    - name: page[size]
      value: "{{ page[size] }}"
      description: Number of results per page, from 1 to 5000. Defaults to 50.
      description: Number of results per page, from 1 to 5000. Defaults to 50.
    - name: page[token]
      value: "{{ page[token] }}"
      description: Pagination token from a previous response.
      description: Pagination token from a previous response.
`}</CodeBlock>

</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="aggregate_cost_recommendations"
    values={[
        { label: 'aggregate_cost_recommendations', value: 'aggregate_cost_recommendations' }
    ]}
>
<TabItem value="aggregate_cost_recommendations">

Compute counts, sums, and other aggregations over cost recommendations, grouped by fields and<br />optionally over time. Use it for totals and breakdowns, and `SearchCostRecommendations` to list<br />the recommendations themselves.<br /><br />Recommendations are generated once a day for each organization. Each run, called a generation,<br />is a complete snapshot of the organization's recommendations, and all of its events carry the<br />time of the run. The request aggregates the events with `from` &lt;= timestamp &lt; `to` (returned in<br />`meta.window`). Any 24-hour range holds exactly one generation, so the default range, the last<br />24 hours, aggregates the current recommendations. A compute without `type` is a `total`, one value<br />per bucket, unless it sets `interval` or the range holds more than one generation; then it is a<br />`timeseries`. With `interval: 1d`, the default, each point is one generation, and its `time` is<br />00:00 UTC on the day of that generation. `interval` is a whole number of days, and a timeseries can have<br />at most 100 points. A `type: total` compute over more than one generation aggregates every<br />generation in the range, so `count` counts each recommendation once per generation it is in;<br />use `cardinality` of `@id` to count distinct recommendations.<br /><br />`@a.b` refers to the recommendation attribute `a.b` (`custom.a.b` in a search `projection`), and a<br />bare `a` refers to the tag `a` (`tag.a` in a search `projection`). Group by `@cloud_provider`<br />along with `@resource_type`, because a resource type name isn't unique across cloud providers.<br /><br />Savings and costs are daily amounts, so a `sum` over one generation, such as the default range or a<br />point with `interval: 1d`, is a daily total: multiply it by 30 for a monthly amount or by 365 for a<br />yearly amount. A `sum` over several generations adds up each generation's daily amount.<br />Any compute on `@potential_daily_savings` or `@daily_cost`, except `count` and `cardinality`, is<br />monetary. Datadog never combines amounts in different currencies, so the response also groups the<br />buckets by currency and gives it in each bucket's `currency`. Computes on other money attributes<br />aren't grouped by currency; add their currency attribute to `group_by` yourself.<br /><br />Buckets use the status recorded with each recommendation, which can take up to about 3 minutes to<br />reflect a dismissal or work item change. `meta.recently_changed` says how many matching<br />recommendations changed status in that time, so may be counted under their previous status.<br /><br />The response isn't paginated: each `group_by` field returns at most its `limit` buckets. A request<br />that doesn't complete in time returns a 504 error; retry it later.

```sql
EXEC datadog.cloud_costs.recommendations.aggregate_cost_recommendations 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
