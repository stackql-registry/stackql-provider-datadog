--- 
title: experiment_metric_collections
hide_title: false
hide_table_of_contents: false
keywords:
  - experiment_metric_collections
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiment_metric_collections resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiment_metric_collections</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiment_metric_collections" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiment_metric_collections" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_metric_collection"
    values={[
        { label: 'get_metric_collection', value: 'get_metric_collection' },
        { label: 'list_metric_collections', value: 'list_metric_collections' }
    ]}
>
<TabItem value="get_metric_collection">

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
    <td>ID of the metric collection. (example: 550e8400-e29b-41d4-a716-446655440023)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Details of the metric collection.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Metric collections resource type. (metric-collections) (default: metric-collections, example: metric-collections)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_metric_collections">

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
    <td>ID of the metric collection. (example: 550e8400-e29b-41d4-a716-446655440023)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Details of the metric collection.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Metric collections resource type. (metric-collections) (default: metric-collections, example: metric-collections)</td>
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
    <td><a href="#get_metric_collection"><CopyableCode code="get_metric_collection" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-metric_collection_id"><code>metric_collection_id</code></a></td>
    <td></td>
    <td>Get metric collection.</td>
</tr>
<tr>
    <td><a href="#list_metric_collections"><CopyableCode code="list_metric_collections" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-include"><code>include</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[offset]"><code>page[offset]</code></a>, <a href="#parameter-search"><code>search</code></a>, <a href="#parameter-sort"><code>sort</code></a></td>
    <td>List metric collections for the organization. Collections are reusable ordered metric sets; attaching one to an experiment creates an independent snapshot.</td>
</tr>
<tr>
    <td><a href="#create_metric_collection"><CopyableCode code="create_metric_collection" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create metric collection.</td>
</tr>
<tr>
    <td><a href="#update_metric_collection"><CopyableCode code="update_metric_collection" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-metric_collection_id"><code>metric_collection_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update metric collection.</td>
</tr>
<tr>
    <td><a href="#delete_metric_collection"><CopyableCode code="delete_metric_collection" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-metric_collection_id"><code>metric_collection_id</code></a></td>
    <td></td>
    <td>Delete metric collection.</td>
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
<tr id="parameter-metric_collection_id">
    <td><CopyableCode code="metric_collection_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the metric collection.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-include">
    <td><CopyableCode code="include" /></td>
    <td><code>array</code></td>
    <td>Optional fields to include. Repeat this parameter to request several fields. `counts` adds metric_count.</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of results per page. The default is 25. Values above 50 are reduced to 50.</td>
</tr>
<tr id="parameter-page[offset]">
    <td><CopyableCode code="page[offset]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of results to skip before returning this page.</td>
</tr>
<tr id="parameter-search">
    <td><CopyableCode code="search" /></td>
    <td><code>string</code></td>
    <td>Find collections whose names contain the search text, regardless of case. Leading and trailing spaces are ignored. Blank values apply no filter. The maximum length is 1024 UTF-8 bytes.</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort by one field: `name`, `created_at`, or `updated_at`. Prefix with `-` for descending order. The default is `-created_at`.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_metric_collection"
    values={[
        { label: 'get_metric_collection', value: 'get_metric_collection' },
        { label: 'list_metric_collections', value: 'list_metric_collections' }
    ]}
>
<TabItem value="get_metric_collection">

Get metric collection.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_metric_collections
WHERE metric_collection_id = '{{ metric_collection_id }}' -- required
;
```
</TabItem>
<TabItem value="list_metric_collections">

List metric collections for the organization. Collections are reusable ordered metric sets; attaching one to an experiment creates an independent snapshot.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_metric_collections
WHERE include = '{{ include }}'
AND page[limit] = '{{ page[limit] }}'
AND page[offset] = '{{ page[offset] }}'
AND search = '{{ search }}'
AND sort = '{{ sort }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_metric_collection"
    values={[
        { label: 'create_metric_collection', value: 'create_metric_collection' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_metric_collection">

Create metric collection.

```sql
INSERT INTO datadog.software_delivery.experiment_metric_collections (
data
)
SELECT 
'{{ data }}' /* required */
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: experiment_metric_collections
  props:
    - name: data
      description: |
        Metric collection resource to create.
      value:
        attributes:
          description: "{{ description }}"
          is_guardrail: {{ is_guardrail }}
          metrics:
            - metric_id: "{{ metric_id }}"
          name: "{{ name }}"
        id: "{{ id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_metric_collection"
    values={[
        { label: 'update_metric_collection', value: 'update_metric_collection' }
    ]}
>
<TabItem value="update_metric_collection">

Update metric collection.

```sql
UPDATE datadog.software_delivery.experiment_metric_collections
SET 
data = '{{ data }}'
WHERE 
metric_collection_id = '{{ metric_collection_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_metric_collection"
    values={[
        { label: 'delete_metric_collection', value: 'delete_metric_collection' }
    ]}
>
<TabItem value="delete_metric_collection">

Delete metric collection.

```sql
DELETE FROM datadog.software_delivery.experiment_metric_collections
WHERE metric_collection_id = '{{ metric_collection_id }}' --required
;
```
</TabItem>
</Tabs>
