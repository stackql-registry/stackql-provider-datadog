--- 
title: tag_aggregation_rules
hide_title: false
hide_table_of_contents: false
keywords:
  - tag_aggregation_rules
  - metrics
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the tag_aggregation_rules resource in the datadog metrics service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>tag_aggregation_rules</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="tag_aggregation_rules" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.metrics.tag_aggregation_rules" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_tag_aggregation_rule"
    values={[
        { label: 'get_tag_aggregation_rule', value: 'get_tag_aggregation_rule' },
        { label: 'list_tag_aggregation_rules', value: 'list_tag_aggregation_rules' }
    ]}
>
<TabItem value="get_tag_aggregation_rule">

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
    <td>Metric name. (example: my.metric)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a metric in a tag aggregation rule.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Tag aggregation rule metric resource type. (metric_tag_aggregation_rule_metrics) (default: metric_tag_aggregation_rule_metrics, example: metric_tag_aggregation_rule_metrics)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_tag_aggregation_rules">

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
    <td>Rule ID. (example: abc)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a tag aggregation rule summary.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Tag aggregation rule resource type. (metric_tag_aggregation_rules) (default: metric_tag_aggregation_rules, example: metric_tag_aggregation_rules)</td>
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
    <td><a href="#get_tag_aggregation_rule"><CopyableCode code="get_tag_aggregation_rule" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td><a href="#parameter-page[offset]"><code>page[offset]</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-filter[search]"><code>filter[search]</code></a></td>
    <td>Get one tag aggregation rule: a page of its metrics, with the rule in meta.</td>
</tr>
<tr>
    <td><a href="#list_tag_aggregation_rules"><CopyableCode code="list_tag_aggregation_rules" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List tag aggregation rule summaries, newest updated first, then by rule name.</td>
</tr>
<tr>
    <td><a href="#create_tag_aggregation_rule"><CopyableCode code="create_tag_aggregation_rule" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create one tag aggregation rule. Each metric's tags are copied from its tag configuration.&lt;br /&gt;Metrics without a tag configuration, and metrics that are not distributions or rates submitted through the Datadog Agent, are skipped and counted in the response. The request fails when every metric is skipped.</td>
</tr>
<tr>
    <td><a href="#update_tag_aggregation_rule"><CopyableCode code="update_tag_aggregation_rule" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-id"><code>id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Rename a tag aggregation rule, or add or remove its metrics.&lt;br /&gt;Each added metric's tags are copied from its tag configuration. Metrics that can't be added are skipped&lt;br /&gt;and counted in the response, as on create.</td>
</tr>
<tr>
    <td><a href="#delete_tag_aggregation_rule"><CopyableCode code="delete_tag_aggregation_rule" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Delete one tag aggregation rule.</td>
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
<tr id="parameter-id">
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>Tag aggregation rule ID.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[search]">
    <td><CopyableCode code="filter[search]" /></td>
    <td><code>string</code></td>
    <td>Search on the metric name. Use `*` as a wildcard: - `foo*` matches names that start with `foo`. - `*foo` matches names that end with `foo`. - `foo` or `*foo*` matches names that contain `foo`.</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum number of metrics to return.</td>
</tr>
<tr id="parameter-page[offset]">
    <td><CopyableCode code="page[offset]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Offset of the first metric to return.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_tag_aggregation_rule"
    values={[
        { label: 'get_tag_aggregation_rule', value: 'get_tag_aggregation_rule' },
        { label: 'list_tag_aggregation_rules', value: 'list_tag_aggregation_rules' }
    ]}
>
<TabItem value="get_tag_aggregation_rule">

Get one tag aggregation rule: a page of its metrics, with the rule in meta.

```sql
SELECT
id,
attributes,
type
FROM datadog.metrics.tag_aggregation_rules
WHERE id = '{{ id }}' -- required
AND page[offset] = '{{ page[offset] }}'
AND page[limit] = '{{ page[limit] }}'
AND filter[search] = '{{ filter[search] }}'
;
```
</TabItem>
<TabItem value="list_tag_aggregation_rules">

List tag aggregation rule summaries, newest updated first, then by rule name.

```sql
SELECT
id,
attributes,
type
FROM datadog.metrics.tag_aggregation_rules
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_tag_aggregation_rule"
    values={[
        { label: 'create_tag_aggregation_rule', value: 'create_tag_aggregation_rule' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_tag_aggregation_rule">

Create one tag aggregation rule. Each metric's tags are copied from its tag configuration.&lt;br /&gt;Metrics without a tag configuration, and metrics that are not distributions or rates submitted through the Datadog Agent, are skipped and counted in the response. The request fails when every metric is skipped.

```sql
INSERT INTO datadog.metrics.tag_aggregation_rules (
data
)
SELECT 
'{{ data }}' /* required */
RETURNING
data,
meta
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: tag_aggregation_rules
  props:
    - name: data
      description: |
        Tag aggregation rule create data.
      value:
        attributes:
          metric_names:
            - "{{ metric_names }}"
          rule_name: "{{ rule_name }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_tag_aggregation_rule"
    values={[
        { label: 'update_tag_aggregation_rule', value: 'update_tag_aggregation_rule' }
    ]}
>
<TabItem value="update_tag_aggregation_rule">

Rename a tag aggregation rule, or add or remove its metrics.&lt;br /&gt;Each added metric's tags are copied from its tag configuration. Metrics that can't be added are skipped&lt;br /&gt;and counted in the response, as on create.

```sql
UPDATE datadog.metrics.tag_aggregation_rules
SET 
data = '{{ data }}'
WHERE 
id = '{{ id }}' --required
AND data = '{{ data }}' --required
RETURNING
data,
meta;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_tag_aggregation_rule"
    values={[
        { label: 'delete_tag_aggregation_rule', value: 'delete_tag_aggregation_rule' }
    ]}
>
<TabItem value="delete_tag_aggregation_rule">

Delete one tag aggregation rule.

```sql
DELETE FROM datadog.metrics.tag_aggregation_rules
WHERE id = '{{ id }}' --required
;
```
</TabItem>
</Tabs>
