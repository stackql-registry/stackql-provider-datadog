--- 
title: agent_health_issues
hide_title: false
hide_table_of_contents: false
keywords:
  - agent_health_issues
  - fleet
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the agent_health_issues resource in the datadog fleet service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>agent_health_issues</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="agent_health_issues" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.fleet.agent_health_issues" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_agent_health_issue"
    values={[
        { label: 'get_agent_health_issue', value: 'get_agent_health_issue' },
        { label: 'list_agent_health_issues', value: 'list_agent_health_issues' }
    ]}
>
<TabItem value="get_agent_health_issue">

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
    <td>The unique identifier of the issue. (example: invalid-config:4828e7d6c704c4a3)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an open Agent Health issue, including available remediation.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The Agent Health issue resource type. (agent_health_issues) (example: agent_health_issues)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_agent_health_issues">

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
    <td>The unique identifier of the issue. (example: invalid-config:4828e7d6c704c4a3)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an open Agent Health issue, including available remediation.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The Agent Health issue resource type. (agent_health_issues) (example: agent_health_issues)</td>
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
    <td><a href="#get_agent_health_issue"><CopyableCode code="get_agent_health_issue" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-issue_id"><code>issue_id</code></a></td>
    <td></td>
    <td>Get an Agent Health issue and its available remediation in your organization.&lt;br /&gt;The `remediation` attribute is omitted when the issue has no remediation.&lt;br /&gt;&lt;br /&gt;Returns `404` if the issue does not exist, belongs to another organization, or&lt;br /&gt;you do not have access to its data. This response does not reveal whether the&lt;br /&gt;issue exists. Returns `403` if you lack the `hosts_read` permission.</td>
</tr>
<tr>
    <td><a href="#list_agent_health_issues"><CopyableCode code="list_agent_health_issues" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-count_by"><code>count_by</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[offset]"><code>page[offset]</code></a>, <a href="#parameter-filter[severity]"><code>filter[severity]</code></a>, <a href="#parameter-filter[category]"><code>filter[category]</code></a>, <a href="#parameter-filter[issue_type]"><code>filter[issue_type]</code></a>, <a href="#parameter-filter[resource_kind]"><code>filter[resource_kind]</code></a>, <a href="#parameter-filter[resource_id]"><code>filter[resource_id]</code></a></td>
    <td>List open Agent Health issues across your organization. Returns `403` if you&lt;br /&gt;lack the `hosts_read` permission.&lt;br /&gt;&lt;br /&gt;Each item in `data` is a JSON:API resource object whose `attributes` hold the issue&lt;br /&gt;fields, including its `issue_type`. Issues use a stable order: severity rank&lt;br /&gt;(`high`, `medium`, `low`, then other values), then `first_seen_at` descending with&lt;br /&gt;missing timestamps last, then issue ID ascending.&lt;br /&gt;&lt;br /&gt;The response always includes `meta.page` with the applied `limit`, `offset`, and&lt;br /&gt;`total_count` (the number of open issues matching the filters). Set `count_by=issue_type`&lt;br /&gt;to also include `counts_by_issue_type` with per-issue-type counts.&lt;br /&gt;&lt;br /&gt;Each filter accepts up to 50 comma-separated exact values of at most 256 characters&lt;br /&gt;each, combined with OR within a filter and AND across filters. Blank entries are ignored; an all-blank filter&lt;br /&gt;is treated as absent.</td>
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
<tr id="parameter-issue_id">
    <td><CopyableCode code="issue_id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier of the issue. It can contain `:` and must be percent-encoded by clients when included in the path. (example: invalid-config:4828e7d6c704c4a3)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-count_by">
    <td><CopyableCode code="count_by" /></td>
    <td><code>string</code></td>
    <td>Set to `issue_type` to also include `counts_by_issue_type` in `meta.page` with per-issue-type counts. Pagination metadata is always included. Only `issue_type` is supported.</td>
</tr>
<tr id="parameter-filter[category]">
    <td><CopyableCode code="filter[category]" /></td>
    <td><code>string</code></td>
    <td>Filter by a comma-separated list of exact `category` values, up to 50 values of at most 256 characters each. Values are combined with OR within this filter and AND across filters. Blank entries are ignored; an all-blank filter is treated as absent. (example: configuration)</td>
</tr>
<tr id="parameter-filter[issue_type]">
    <td><CopyableCode code="filter[issue_type]" /></td>
    <td><code>string</code></td>
    <td>Filter by a comma-separated list of exact `issue_type` values, up to 50 values of at most 256 characters each. Values are combined with OR within this filter and AND across filters. Blank entries are ignored; an all-blank filter is treated as absent. (example: invalid_config)</td>
</tr>
<tr id="parameter-filter[resource_id]">
    <td><CopyableCode code="filter[resource_id]" /></td>
    <td><code>string</code></td>
    <td>Filter by a comma-separated list of exact `resource_id` values, up to 50 values of at most 256 characters each. Values are combined with OR within this filter and AND across filters. Blank entries are ignored; an all-blank filter is treated as absent. (example: my-hostname)</td>
</tr>
<tr id="parameter-filter[resource_kind]">
    <td><CopyableCode code="filter[resource_kind]" /></td>
    <td><code>string</code></td>
    <td>Filter by a comma-separated list of exact `resource_kind` values, up to 50 values of at most 256 characters each. Values are combined with OR within this filter and AND across filters. Blank entries are ignored; an all-blank filter is treated as absent. (example: host,deployment)</td>
</tr>
<tr id="parameter-filter[severity]">
    <td><CopyableCode code="filter[severity]" /></td>
    <td><code>string</code></td>
    <td>Filter by a comma-separated list of exact `severity` values, up to 50 values of at most 256 characters each. Values are combined with OR within this filter and AND across filters. Blank entries are ignored; an all-blank filter is treated as absent. (example: high,medium)</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>The maximum number of issues to return. Defaults to 100, with a minimum of 1 and a maximum of 1000. (example: 100)</td>
</tr>
<tr id="parameter-page[offset]">
    <td><CopyableCode code="page[offset]" /></td>
    <td><code>integer (int64)</code></td>
    <td>The number of issues to skip before returning results. Defaults to 0, with a minimum of 0. (example: 0)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_agent_health_issue"
    values={[
        { label: 'get_agent_health_issue', value: 'get_agent_health_issue' },
        { label: 'list_agent_health_issues', value: 'list_agent_health_issues' }
    ]}
>
<TabItem value="get_agent_health_issue">

Get an Agent Health issue and its available remediation in your organization.&lt;br /&gt;The `remediation` attribute is omitted when the issue has no remediation.&lt;br /&gt;&lt;br /&gt;Returns `404` if the issue does not exist, belongs to another organization, or&lt;br /&gt;you do not have access to its data. This response does not reveal whether the&lt;br /&gt;issue exists. Returns `403` if you lack the `hosts_read` permission.

```sql
SELECT
id,
attributes,
type
FROM datadog.fleet.agent_health_issues
WHERE issue_id = '{{ issue_id }}' -- required
;
```
</TabItem>
<TabItem value="list_agent_health_issues">

List open Agent Health issues across your organization. Returns `403` if you&lt;br /&gt;lack the `hosts_read` permission.&lt;br /&gt;&lt;br /&gt;Each item in `data` is a JSON:API resource object whose `attributes` hold the issue&lt;br /&gt;fields, including its `issue_type`. Issues use a stable order: severity rank&lt;br /&gt;(`high`, `medium`, `low`, then other values), then `first_seen_at` descending with&lt;br /&gt;missing timestamps last, then issue ID ascending.&lt;br /&gt;&lt;br /&gt;The response always includes `meta.page` with the applied `limit`, `offset`, and&lt;br /&gt;`total_count` (the number of open issues matching the filters). Set `count_by=issue_type`&lt;br /&gt;to also include `counts_by_issue_type` with per-issue-type counts.&lt;br /&gt;&lt;br /&gt;Each filter accepts up to 50 comma-separated exact values of at most 256 characters&lt;br /&gt;each, combined with OR within a filter and AND across filters. Blank entries are ignored; an all-blank filter&lt;br /&gt;is treated as absent.

```sql
SELECT
id,
attributes,
type
FROM datadog.fleet.agent_health_issues
WHERE count_by = '{{ count_by }}'
AND page[limit] = '{{ page[limit] }}'
AND page[offset] = '{{ page[offset] }}'
AND filter[severity] = '{{ filter[severity] }}'
AND filter[category] = '{{ filter[category] }}'
AND filter[issue_type] = '{{ filter[issue_type] }}'
AND filter[resource_kind] = '{{ filter[resource_kind] }}'
AND filter[resource_id] = '{{ filter[resource_id] }}'
;
```
</TabItem>
</Tabs>
