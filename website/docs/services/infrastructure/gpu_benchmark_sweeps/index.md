--- 
title: gpu_benchmark_sweeps
hide_title: false
hide_table_of_contents: false
keywords:
  - gpu_benchmark_sweeps
  - infrastructure
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the gpu_benchmark_sweeps resource in the datadog infrastructure service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>gpu_benchmark_sweeps</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="gpu_benchmark_sweeps" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.infrastructure.gpu_benchmark_sweeps" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_gpubenchmark_sweep"
    values={[
        { label: 'get_gpubenchmark_sweep', value: 'get_gpubenchmark_sweep' },
        { label: 'list_gpubenchmark_sweeps', value: 'list_gpubenchmark_sweeps' }
    ]}
>
<TabItem value="get_gpubenchmark_sweep">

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
    <td>ID of the sweep. (example: 1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a load sweep. The targets are the benchmark's when the sweep started.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the GPU benchmark sweep resource. (gpu_benchmark_sweeps) (default: gpu_benchmark_sweeps, example: gpu_benchmark_sweeps)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_gpubenchmark_sweeps">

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
    <td>ID of the sweep. (example: 1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a load sweep. The targets are the benchmark's when the sweep started.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the GPU benchmark sweep resource. (gpu_benchmark_sweeps) (default: gpu_benchmark_sweeps, example: gpu_benchmark_sweeps)</td>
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
    <td><a href="#get_gpubenchmark_sweep"><CopyableCode code="get_gpubenchmark_sweep" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-sweep_id"><code>sweep_id</code></a></td>
    <td></td>
    <td>Get a load sweep with its steps: each step's run, status, results and whether it met the targets.</td>
</tr>
<tr>
    <td><a href="#list_gpubenchmark_sweeps"><CopyableCode code="list_gpubenchmark_sweeps" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-benchmark_id"><code>benchmark_id</code></a></td>
    <td><a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[offset]"><code>page[offset]</code></a></td>
    <td>List the load sweeps of a GPU inference benchmark, newest first, without their steps.</td>
</tr>
<tr>
    <td><a href="#create_gpubenchmark_sweep"><CopyableCode code="create_gpubenchmark_sweep" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-benchmark_id"><code>benchmark_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td><a href="#parameter-idempotency-_key"><code>idempotency-_key</code></a></td>
    <td>Start a load sweep of a GPU inference benchmark: runs at several concurrency levels, one after another, on the benchmark's current definition and targets. A `search` finds the highest concurrency whose share of requests within the targets reaches `goodput_threshold`, and needs targets; a `curve` runs every level of `concurrency_levels`. A benchmark runs one run or sweep at a time.</td>
</tr>
<tr>
    <td><a href="#cancel_gpubenchmark_sweep"><CopyableCode code="cancel_gpubenchmark_sweep" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-sweep_id"><code>sweep_id</code></a></td>
    <td></td>
    <td>Cancel a load sweep. The step in progress stops asynchronously; the sweep's status becomes `cancelled` once it has.</td>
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
<tr id="parameter-benchmark_id">
    <td><CopyableCode code="benchmark_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>ID of the benchmark. (example: 6f1c2d3e-4a5b-4c6d-8e7f-9a0b1c2d3e4f)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-sweep_id">
    <td><CopyableCode code="sweep_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>ID of the sweep. (example: 1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d)</td>
</tr>
<tr id="parameter-idempotency-_key">
    <td><CopyableCode code="idempotency-_key" /></td>
    <td><code>string</code></td>
    <td>A request with the same key as an earlier one for this benchmark returns the outcome of that request instead of starting another. (example: 4f2c9a1e-run-1) (wire: Idempotency-Key)</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum number of sweeps to return.</td>
</tr>
<tr id="parameter-page[offset]">
    <td><CopyableCode code="page[offset]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of sweeps to skip.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_gpubenchmark_sweep"
    values={[
        { label: 'get_gpubenchmark_sweep', value: 'get_gpubenchmark_sweep' },
        { label: 'list_gpubenchmark_sweeps', value: 'list_gpubenchmark_sweeps' }
    ]}
>
<TabItem value="get_gpubenchmark_sweep">

Get a load sweep with its steps: each step's run, status, results and whether it met the targets.

```sql
SELECT
id,
attributes,
type
FROM datadog.infrastructure.gpu_benchmark_sweeps
WHERE sweep_id = '{{ sweep_id }}' -- required
;
```
</TabItem>
<TabItem value="list_gpubenchmark_sweeps">

List the load sweeps of a GPU inference benchmark, newest first, without their steps.

```sql
SELECT
id,
attributes,
type
FROM datadog.infrastructure.gpu_benchmark_sweeps
WHERE benchmark_id = '{{ benchmark_id }}' -- required
AND page[limit] = '{{ page[limit] }}'
AND page[offset] = '{{ page[offset] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_gpubenchmark_sweep"
    values={[
        { label: 'create_gpubenchmark_sweep', value: 'create_gpubenchmark_sweep' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_gpubenchmark_sweep">

Start a load sweep of a GPU inference benchmark: runs at several concurrency levels, one after another, on the benchmark's current definition and targets. A `search` finds the highest concurrency whose share of requests within the targets reaches `goodput_threshold`, and needs targets; a `curve` runs every level of `concurrency_levels`. A benchmark runs one run or sweep at a time.

```sql
INSERT INTO datadog.infrastructure.gpu_benchmark_sweeps (
data,
benchmark_id,
idempotency-_key
)
SELECT 
'{{ data }}' /* required */,
'{{ benchmark_id }}',
'{{ idempotency-_key }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: gpu_benchmark_sweeps
  props:
    - name: benchmark_id
      value: "{{ benchmark_id }}"
      description: Required parameter for the gpu_benchmark_sweeps resource.
    - name: data
      description: |
        A sweep to start.
      value:
        attributes:
          concurrency_levels:
            - {{ concurrency_levels }}
          goodput_threshold: {{ goodput_threshold }}
          kind: "{{ kind }}"
          max_concurrency: {{ max_concurrency }}
          min_concurrency: {{ min_concurrency }}
        type: "{{ type }}"
    - name: idempotency-_key
      value: "{{ idempotency-_key }}"
      description: A request with the same key as an earlier one for this benchmark returns the outcome of that request instead of starting another. (example: 4f2c9a1e-run-1)
      description: A request with the same key as an earlier one for this benchmark returns the outcome of that request instead of starting another. (example: 4f2c9a1e-run-1)
`}</CodeBlock>

</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="cancel_gpubenchmark_sweep"
    values={[
        { label: 'cancel_gpubenchmark_sweep', value: 'cancel_gpubenchmark_sweep' }
    ]}
>
<TabItem value="cancel_gpubenchmark_sweep">

Cancel a load sweep. The step in progress stops asynchronously; the sweep's status becomes `cancelled` once it has.

```sql
EXEC datadog.infrastructure.gpu_benchmark_sweeps.cancel_gpubenchmark_sweep 
@sweep_id='{{ sweep_id }}' --required 
;
```
</TabItem>
</Tabs>
