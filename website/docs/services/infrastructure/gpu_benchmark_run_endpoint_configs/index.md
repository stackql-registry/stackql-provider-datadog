--- 
title: gpu_benchmark_run_endpoint_configs
hide_title: false
hide_table_of_contents: false
keywords:
  - gpu_benchmark_run_endpoint_configs
  - infrastructure
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the gpu_benchmark_run_endpoint_configs resource in the datadog infrastructure service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>gpu_benchmark_run_endpoint_configs</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="gpu_benchmark_run_endpoint_configs" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.infrastructure.gpu_benchmark_run_endpoint_configs" /></td></tr>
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
    <td><a href="#declare_gpubenchmark_run_endpoint_config"><CopyableCode code="declare_gpubenchmark_run_endpoint_config" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-run_id"><code>run_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Declare how a hosted endpoint was configured during a run, for endpoints whose configuration Datadog can't capture from the organization's data, such as a model provider's API. It is stored as the run's `start` deployment configuration, each setting with the declared `source`; sending it again replaces it. Runs of a benchmark linked to a deployment are refused: their configuration is captured.</td>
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
</tbody>
</table>

## `REPLACE` examples

<Tabs
    defaultValue="declare_gpubenchmark_run_endpoint_config"
    values={[
        { label: 'declare_gpubenchmark_run_endpoint_config', value: 'declare_gpubenchmark_run_endpoint_config' }
    ]}
>
<TabItem value="declare_gpubenchmark_run_endpoint_config">

Declare how a hosted endpoint was configured during a run, for endpoints whose configuration Datadog can't capture from the organization's data, such as a model provider's API. It is stored as the run's `start` deployment configuration, each setting with the declared `source`; sending it again replaces it. Runs of a benchmark linked to a deployment are refused: their configuration is captured.

```sql
REPLACE datadog.infrastructure.gpu_benchmark_run_endpoint_configs
SET 
data = '{{ data }}'
WHERE 
run_id = '{{ run_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>
