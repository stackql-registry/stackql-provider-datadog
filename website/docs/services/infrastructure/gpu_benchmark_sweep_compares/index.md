--- 
title: gpu_benchmark_sweep_compares
hide_title: false
hide_table_of_contents: false
keywords:
  - gpu_benchmark_sweep_compares
  - infrastructure
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the gpu_benchmark_sweep_compares resource in the datadog infrastructure service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>gpu_benchmark_sweep_compares</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="gpu_benchmark_sweep_compares" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.infrastructure.gpu_benchmark_sweep_compares" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="compare_gpubenchmark_sweep"
    values={[
        { label: 'compare_gpubenchmark_sweep', value: 'compare_gpubenchmark_sweep' }
    ]}
>
<TabItem value="compare_gpubenchmark_sweep">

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
    <td>A sweep compared step by step, matching steps by concurrency.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the GPU benchmark sweep comparison resource. (gpu_benchmark_sweep_comparisons) (default: gpu_benchmark_sweep_comparisons, example: gpu_benchmark_sweep_comparisons)</td>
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
    <td><a href="#compare_gpubenchmark_sweep"><CopyableCode code="compare_gpubenchmark_sweep" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-sweep_id"><code>sweep_id</code></a></td>
    <td><a href="#parameter-with"><code>with</code></a></td>
    <td>Compare each completed step of a GPU inference benchmark sweep with the step of another sweep at the same concurrency. Without `with`, each step is compared with its benchmark's baseline (or the baseline sweep's step at the same concurrency) or its previous completed run.</td>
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
<tr id="parameter-sweep_id">
    <td><CopyableCode code="sweep_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>ID of the sweep. (example: 1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d)</td>
</tr>
<tr id="parameter-with">
    <td><CopyableCode code="with" /></td>
    <td><code>string (uuid)</code></td>
    <td>The sweep to compare with.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="compare_gpubenchmark_sweep"
    values={[
        { label: 'compare_gpubenchmark_sweep', value: 'compare_gpubenchmark_sweep' }
    ]}
>
<TabItem value="compare_gpubenchmark_sweep">

Compare each completed step of a GPU inference benchmark sweep with the step of another sweep at the same concurrency. Without `with`, each step is compared with its benchmark's baseline (or the baseline sweep's step at the same concurrency) or its previous completed run.

```sql
SELECT
id,
attributes,
type
FROM datadog.infrastructure.gpu_benchmark_sweep_compares
WHERE sweep_id = '{{ sweep_id }}' -- required
AND with = '{{ with }}'
;
```
</TabItem>
</Tabs>
