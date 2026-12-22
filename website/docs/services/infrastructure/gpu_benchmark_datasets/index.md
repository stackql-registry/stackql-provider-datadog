--- 
title: gpu_benchmark_datasets
hide_title: false
hide_table_of_contents: false
keywords:
  - gpu_benchmark_datasets
  - infrastructure
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the gpu_benchmark_datasets resource in the datadog infrastructure service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>gpu_benchmark_datasets</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="gpu_benchmark_datasets" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.infrastructure.gpu_benchmark_datasets" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_gpubenchmark_dataset"
    values={[
        { label: 'get_gpubenchmark_dataset', value: 'get_gpubenchmark_dataset' },
        { label: 'list_gpubenchmark_datasets', value: 'list_gpubenchmark_datasets' }
    ]}
>
<TabItem value="get_gpubenchmark_dataset">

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
    <td>The ID of the dataset. (example: 00000000-0000-0000-0000-000000000000)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a benchmark dataset. Its content is never returned.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API type of a benchmark dataset. (gpu_benchmark_datasets) (example: gpu_benchmark_datasets)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_gpubenchmark_datasets">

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
    <td>The ID of the dataset. (example: 00000000-0000-0000-0000-000000000000)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a benchmark dataset. Its content is never returned.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API type of a benchmark dataset. (gpu_benchmark_datasets) (example: gpu_benchmark_datasets)</td>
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
    <td><a href="#get_gpubenchmark_dataset"><CopyableCode code="get_gpubenchmark_dataset" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-dataset_id"><code>dataset_id</code></a></td>
    <td></td>
    <td>Get a benchmark dataset. Its content is never returned.</td>
</tr>
<tr>
    <td><a href="#list_gpubenchmark_datasets"><CopyableCode code="list_gpubenchmark_datasets" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[offset]"><code>page[offset]</code></a></td>
    <td>List the organization's benchmark datasets, newest first.</td>
</tr>
<tr>
    <td><a href="#create_gpubenchmark_dataset"><CopyableCode code="create_gpubenchmark_dataset" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a dataset, for benchmarks that replay the organization's own traffic (Mooncake&lt;br /&gt;or Weka traces). By default the dataset is uploaded: upload its parts, then complete it.&lt;br /&gt;With a `cluster` location, the dataset stays on a volume of that cluster, which only&lt;br /&gt;benchmarks that run there can replay: it is ready once created and has no parts.&lt;br /&gt;An organization can have at most 20 datasets.</td>
</tr>
<tr>
    <td><a href="#delete_gpubenchmark_dataset"><CopyableCode code="delete_gpubenchmark_dataset" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-dataset_id"><code>dataset_id</code></a></td>
    <td></td>
    <td>Delete a benchmark dataset and its content. A dataset that a benchmark or a run&lt;br /&gt;in progress uses cannot be deleted.</td>
</tr>
<tr>
    <td><a href="#complete_gpubenchmark_dataset"><CopyableCode code="complete_gpubenchmark_dataset" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-dataset_id"><code>dataset_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Complete a dataset's upload: every part from 1 to `part_count` must be uploaded.&lt;br /&gt;The dataset becomes ready and can no longer change. A dataset in a cluster has nothing&lt;br /&gt;to complete, so the request returns 409 for it.</td>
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
<tr id="parameter-dataset_id">
    <td><CopyableCode code="dataset_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The dataset ID. (example: 00000000-0000-0000-0000-000000000000)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum number of datasets to return, up to 200.</td>
</tr>
<tr id="parameter-page[offset]">
    <td><CopyableCode code="page[offset]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of datasets to skip.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_gpubenchmark_dataset"
    values={[
        { label: 'get_gpubenchmark_dataset', value: 'get_gpubenchmark_dataset' },
        { label: 'list_gpubenchmark_datasets', value: 'list_gpubenchmark_datasets' }
    ]}
>
<TabItem value="get_gpubenchmark_dataset">

Get a benchmark dataset. Its content is never returned.

```sql
SELECT
id,
attributes,
type
FROM datadog.infrastructure.gpu_benchmark_datasets
WHERE dataset_id = '{{ dataset_id }}' -- required
;
```
</TabItem>
<TabItem value="list_gpubenchmark_datasets">

List the organization's benchmark datasets, newest first.

```sql
SELECT
id,
attributes,
type
FROM datadog.infrastructure.gpu_benchmark_datasets
WHERE page[limit] = '{{ page[limit] }}'
AND page[offset] = '{{ page[offset] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_gpubenchmark_dataset"
    values={[
        { label: 'create_gpubenchmark_dataset', value: 'create_gpubenchmark_dataset' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_gpubenchmark_dataset">

Create a dataset, for benchmarks that replay the organization's own traffic (Mooncake&lt;br /&gt;or Weka traces). By default the dataset is uploaded: upload its parts, then complete it.&lt;br /&gt;With a `cluster` location, the dataset stays on a volume of that cluster, which only&lt;br /&gt;benchmarks that run there can replay: it is ready once created and has no parts.&lt;br /&gt;An organization can have at most 20 datasets.

```sql
INSERT INTO datadog.infrastructure.gpu_benchmark_datasets (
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
- name: gpu_benchmark_datasets
  props:
    - name: data
      description: |
        Data to create a benchmark dataset.
      value:
        attributes:
          format: "{{ format }}"
          has_timestamps: {{ has_timestamps }}
          location:
            orch_cluster_id: "{{ orch_cluster_id }}"
            type: "{{ type }}"
          name: "{{ name }}"
          volume:
            claim_name: "{{ claim_name }}"
            path: "{{ path }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_gpubenchmark_dataset"
    values={[
        { label: 'delete_gpubenchmark_dataset', value: 'delete_gpubenchmark_dataset' }
    ]}
>
<TabItem value="delete_gpubenchmark_dataset">

Delete a benchmark dataset and its content. A dataset that a benchmark or a run&lt;br /&gt;in progress uses cannot be deleted.

```sql
DELETE FROM datadog.infrastructure.gpu_benchmark_datasets
WHERE dataset_id = '{{ dataset_id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="complete_gpubenchmark_dataset"
    values={[
        { label: 'complete_gpubenchmark_dataset', value: 'complete_gpubenchmark_dataset' }
    ]}
>
<TabItem value="complete_gpubenchmark_dataset">

Complete a dataset's upload: every part from 1 to `part_count` must be uploaded.&lt;br /&gt;The dataset becomes ready and can no longer change. A dataset in a cluster has nothing&lt;br /&gt;to complete, so the request returns 409 for it.

```sql
EXEC datadog.infrastructure.gpu_benchmark_datasets.complete_gpubenchmark_dataset 
@dataset_id='{{ dataset_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
