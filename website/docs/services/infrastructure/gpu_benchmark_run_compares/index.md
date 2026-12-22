--- 
title: gpu_benchmark_run_compares
hide_title: false
hide_table_of_contents: false
keywords:
  - gpu_benchmark_run_compares
  - infrastructure
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the gpu_benchmark_run_compares resource in the datadog infrastructure service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>gpu_benchmark_run_compares</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="gpu_benchmark_run_compares" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.infrastructure.gpu_benchmark_run_compares" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="compare_gpubenchmark_run"
    values={[
        { label: 'compare_gpubenchmark_run', value: 'compare_gpubenchmark_run' }
    ]}
>
<TabItem value="compare_gpubenchmark_run">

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
    <td>A run compared with another run.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the GPU benchmark run comparison resource. (gpu_benchmark_run_comparisons) (default: gpu_benchmark_run_comparisons, example: gpu_benchmark_run_comparisons)</td>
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
    <td><a href="#compare_gpubenchmark_run"><CopyableCode code="compare_gpubenchmark_run" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-run_id"><code>run_id</code></a></td>
    <td><a href="#parameter-with"><code>with</code></a></td>
    <td>Compare a GPU inference benchmark run with another run: the settings that differ, whether they are comparable, the deltas of the headline numbers with noise markers, and a verdict. Without `with`, the run is compared with its benchmark's baseline run, or the previous completed run of the benchmark with the same definition. The other run may belong to another benchmark of the organization, for example a hosted API: their endpoints then differ by design.</td>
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
<tr id="parameter-with">
    <td><CopyableCode code="with" /></td>
    <td><code>string (uuid)</code></td>
    <td>The run to compare with.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="compare_gpubenchmark_run"
    values={[
        { label: 'compare_gpubenchmark_run', value: 'compare_gpubenchmark_run' }
    ]}
>
<TabItem value="compare_gpubenchmark_run">

Compare a GPU inference benchmark run with another run: the settings that differ, whether they are comparable, the deltas of the headline numbers with noise markers, and a verdict. Without `with`, the run is compared with its benchmark's baseline run, or the previous completed run of the benchmark with the same definition. The other run may belong to another benchmark of the organization, for example a hosted API: their endpoints then differ by design.

```sql
SELECT
id,
attributes,
type
FROM datadog.infrastructure.gpu_benchmark_run_compares
WHERE run_id = '{{ run_id }}' -- required
AND with = '{{ with }}'
;
```
</TabItem>
</Tabs>
