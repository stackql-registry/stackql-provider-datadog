--- 
title: gpu_benchmark_runs
hide_title: false
hide_table_of_contents: false
keywords:
  - gpu_benchmark_runs
  - infrastructure
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the gpu_benchmark_runs resource in the datadog infrastructure service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>gpu_benchmark_runs</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="gpu_benchmark_runs" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.infrastructure.gpu_benchmark_runs" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_gpubenchmark_run"
    values={[
        { label: 'get_gpubenchmark_run', value: 'get_gpubenchmark_run' },
        { label: 'list_gpubenchmark_runs', value: 'list_gpubenchmark_runs' }
    ]}
>
<TabItem value="get_gpubenchmark_run">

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
    <td>ID of the run. (example: 0c1d2e3f-4a5b-4c6d-8e7f-a0b1c2d3e4f5)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a GPU benchmark run. The endpoint, location, workload, deployment, tags and GPUs are the benchmark's when the run started.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the GPU benchmark run resource. (gpu_benchmark_runs) (default: gpu_benchmark_runs, example: gpu_benchmark_runs)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_gpubenchmark_runs">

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
    <td>ID of the run. (example: 0c1d2e3f-4a5b-4c6d-8e7f-a0b1c2d3e4f5)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a GPU benchmark run. The endpoint, location, workload, deployment, tags and GPUs are the benchmark's when the run started.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the GPU benchmark run resource. (gpu_benchmark_runs) (default: gpu_benchmark_runs, example: gpu_benchmark_runs)</td>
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
    <td><a href="#get_gpubenchmark_run"><CopyableCode code="get_gpubenchmark_run" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-run_id"><code>run_id</code></a></td>
    <td></td>
    <td>Get a GPU inference benchmark run, with its results and the deployment's configuration.</td>
</tr>
<tr>
    <td><a href="#list_gpubenchmark_runs"><CopyableCode code="list_gpubenchmark_runs" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-benchmark_id"><code>benchmark_id</code></a></td>
    <td><a href="#parameter-filter[sweep_id]"><code>filter[sweep_id]</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[offset]"><code>page[offset]</code></a></td>
    <td>List the runs of a GPU inference benchmark, newest first.</td>
</tr>
<tr>
    <td><a href="#create_gpubenchmark_run"><CopyableCode code="create_gpubenchmark_run" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-benchmark_id"><code>benchmark_id</code></a></td>
    <td><a href="#parameter-idempotency-_key"><code>idempotency-_key</code></a></td>
    <td>Start a run of a GPU inference benchmark on its current definition. The run executes asynchronously: poll it until its status is final. A benchmark runs one run or sweep at a time.</td>
</tr>
<tr>
    <td><a href="#cancel_gpubenchmark_run"><CopyableCode code="cancel_gpubenchmark_run" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-run_id"><code>run_id</code></a></td>
    <td></td>
    <td>Cancel a GPU inference benchmark run. The run stops asynchronously: its status becomes `cancelled` once traffic has stopped.</td>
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
<tr id="parameter-run_id">
    <td><CopyableCode code="run_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>ID of the run. (example: 0c1d2e3f-4a5b-4c6d-8e7f-a0b1c2d3e4f5)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[sweep_id]">
    <td><CopyableCode code="filter[sweep_id]" /></td>
    <td><code>string (uuid)</code></td>
    <td>Only return the runs of this sweep.</td>
</tr>
<tr id="parameter-idempotency-_key">
    <td><CopyableCode code="idempotency-_key" /></td>
    <td><code>string</code></td>
    <td>A request with the same key as an earlier one for this benchmark returns the outcome of that request instead of starting another. (example: 4f2c9a1e-run-1) (wire: Idempotency-Key)</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum number of runs to return.</td>
</tr>
<tr id="parameter-page[offset]">
    <td><CopyableCode code="page[offset]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of runs to skip.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_gpubenchmark_run"
    values={[
        { label: 'get_gpubenchmark_run', value: 'get_gpubenchmark_run' },
        { label: 'list_gpubenchmark_runs', value: 'list_gpubenchmark_runs' }
    ]}
>
<TabItem value="get_gpubenchmark_run">

Get a GPU inference benchmark run, with its results and the deployment's configuration.

```sql
SELECT
id,
attributes,
type
FROM datadog.infrastructure.gpu_benchmark_runs
WHERE run_id = '{{ run_id }}' -- required
;
```
</TabItem>
<TabItem value="list_gpubenchmark_runs">

List the runs of a GPU inference benchmark, newest first.

```sql
SELECT
id,
attributes,
type
FROM datadog.infrastructure.gpu_benchmark_runs
WHERE benchmark_id = '{{ benchmark_id }}' -- required
AND filter[sweep_id] = '{{ filter[sweep_id] }}'
AND page[limit] = '{{ page[limit] }}'
AND page[offset] = '{{ page[offset] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_gpubenchmark_run"
    values={[
        { label: 'create_gpubenchmark_run', value: 'create_gpubenchmark_run' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_gpubenchmark_run">

Start a run of a GPU inference benchmark on its current definition. The run executes asynchronously: poll it until its status is final. A benchmark runs one run or sweep at a time.

```sql
INSERT INTO datadog.infrastructure.gpu_benchmark_runs (
benchmark_id,
idempotency-_key
)
SELECT 
'{{ benchmark_id }}',
'{{ idempotency-_key }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: gpu_benchmark_runs
  props:
    - name: benchmark_id
      value: "{{ benchmark_id }}"
      description: Required parameter for the gpu_benchmark_runs resource.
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
    defaultValue="cancel_gpubenchmark_run"
    values={[
        { label: 'cancel_gpubenchmark_run', value: 'cancel_gpubenchmark_run' }
    ]}
>
<TabItem value="cancel_gpubenchmark_run">

Cancel a GPU inference benchmark run. The run stops asynchronously: its status becomes `cancelled` once traffic has stopped.

```sql
EXEC datadog.infrastructure.gpu_benchmark_runs.cancel_gpubenchmark_run 
@run_id='{{ run_id }}' --required 
;
```
</TabItem>
</Tabs>
