--- 
title: gpu_benchmarks
hide_title: false
hide_table_of_contents: false
keywords:
  - gpu_benchmarks
  - infrastructure
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the gpu_benchmarks resource in the datadog infrastructure service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>gpu_benchmarks</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="gpu_benchmarks" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.infrastructure.gpu_benchmarks" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_gpubenchmark"
    values={[
        { label: 'get_gpubenchmark', value: 'get_gpubenchmark' },
        { label: 'list_gpubenchmarks', value: 'list_gpubenchmarks' }
    ]}
>
<TabItem value="get_gpubenchmark">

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
    <td>ID of the benchmark. (example: 6f1c2d3e-4a5b-4c6d-8e7f-9a0b1c2d3e4f)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a GPU benchmark.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the GPU benchmark resource. (gpu_benchmarks) (default: gpu_benchmarks, example: gpu_benchmarks)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_gpubenchmarks">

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
    <td>ID of the benchmark. (example: 6f1c2d3e-4a5b-4c6d-8e7f-9a0b1c2d3e4f)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a GPU benchmark.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the GPU benchmark resource. (gpu_benchmarks) (default: gpu_benchmarks, example: gpu_benchmarks)</td>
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
    <td><a href="#get_gpubenchmark"><CopyableCode code="get_gpubenchmark" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-benchmark_id"><code>benchmark_id</code></a></td>
    <td></td>
    <td>Get a GPU inference benchmark.</td>
</tr>
<tr>
    <td><a href="#list_gpubenchmarks"><CopyableCode code="list_gpubenchmarks" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[name]"><code>filter[name]</code></a>, <a href="#parameter-filter[deployment.source]"><code>filter[deployment.source]</code></a>, <a href="#parameter-filter[deployment.tag_key]"><code>filter[deployment.tag_key]</code></a>, <a href="#parameter-filter[deployment.name]"><code>filter[deployment.name]</code></a>, <a href="#parameter-filter[deployment.env]"><code>filter[deployment.env]</code></a>, <a href="#parameter-filter[deployment.namespace]"><code>filter[deployment.namespace]</code></a>, <a href="#parameter-filter[deployment.datacenter]"><code>filter[deployment.datacenter]</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[offset]"><code>page[offset]</code></a></td>
    <td>List the GPU inference benchmarks of your organization, most recently updated first.</td>
</tr>
<tr>
    <td><a href="#create_gpubenchmark"><CopyableCode code="create_gpubenchmark" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a GPU inference benchmark. Runs execute from Datadog against a public endpoint, or, with the `cluster` location, in your Kubernetes cluster against any endpoint it can reach. Header values are write-only: responses only include header names.</td>
</tr>
<tr>
    <td><a href="#update_gpubenchmark"><CopyableCode code="update_gpubenchmark" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-benchmark_id"><code>benchmark_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a GPU inference benchmark. Omitted fields are left unchanged. Changing the endpoint, the location or the workload increments `definition_version`.</td>
</tr>
<tr>
    <td><a href="#delete_gpubenchmark"><CopyableCode code="delete_gpubenchmark" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-benchmark_id"><code>benchmark_id</code></a></td>
    <td></td>
    <td>Delete a GPU inference benchmark and its runs. A benchmark with a run in progress cannot be deleted.</td>
</tr>
<tr>
    <td><a href="#test_gpubenchmark_connection"><CopyableCode code="test_gpubenchmark_connection" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Send one short chat completion to an endpoint, as a benchmark would define it, and report what came back: status, latency, output tokens and whether `/v1/models` lists the model. A failed request is a 200 with `ok` false. The test is sent from Datadog, whatever the location.</td>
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
<tr id="parameter-filter[deployment.datacenter]">
    <td><CopyableCode code="filter[deployment.datacenter]" /></td>
    <td><code>string</code></td>
    <td>Only return benchmarks linked to a model deployment in this datacenter. (example: us1.prod.dog)</td>
</tr>
<tr id="parameter-filter[deployment.env]">
    <td><CopyableCode code="filter[deployment.env]" /></td>
    <td><code>string</code></td>
    <td>Only return benchmarks linked to a model deployment in this env. (example: prod)</td>
</tr>
<tr id="parameter-filter[deployment.name]">
    <td><CopyableCode code="filter[deployment.name]" /></td>
    <td><code>string</code></td>
    <td>Only return benchmarks linked to a model deployment with this name, the value of its tag. (example: llama-70b-vllm)</td>
</tr>
<tr id="parameter-filter[deployment.namespace]">
    <td><CopyableCode code="filter[deployment.namespace]" /></td>
    <td><code>string</code></td>
    <td>Only return benchmarks linked to a model deployment in this Kubernetes namespace. (example: inference)</td>
</tr>
<tr id="parameter-filter[deployment.source]">
    <td><CopyableCode code="filter[deployment.source]" /></td>
    <td><code>string</code></td>
    <td>Only return benchmarks linked to a model deployment read from this source (`dynamo`, `vllm` or `sglang`).</td>
</tr>
<tr id="parameter-filter[deployment.tag_key]">
    <td><CopyableCode code="filter[deployment.tag_key]" /></td>
    <td><code>string</code></td>
    <td>Only return benchmarks linked to a model deployment named by this tag (`dynamo_graph_deployment`, `app` or `service`).</td>
</tr>
<tr id="parameter-filter[name]">
    <td><CopyableCode code="filter[name]" /></td>
    <td><code>string</code></td>
    <td>Only return benchmarks whose name contains this value, case-insensitive. (example: llama)</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum number of benchmarks to return.</td>
</tr>
<tr id="parameter-page[offset]">
    <td><CopyableCode code="page[offset]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of benchmarks to skip.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_gpubenchmark"
    values={[
        { label: 'get_gpubenchmark', value: 'get_gpubenchmark' },
        { label: 'list_gpubenchmarks', value: 'list_gpubenchmarks' }
    ]}
>
<TabItem value="get_gpubenchmark">

Get a GPU inference benchmark.

```sql
SELECT
id,
attributes,
type
FROM datadog.infrastructure.gpu_benchmarks
WHERE benchmark_id = '{{ benchmark_id }}' -- required
;
```
</TabItem>
<TabItem value="list_gpubenchmarks">

List the GPU inference benchmarks of your organization, most recently updated first.

```sql
SELECT
id,
attributes,
type
FROM datadog.infrastructure.gpu_benchmarks
WHERE filter[name] = '{{ filter[name] }}'
AND filter[deployment.source] = '{{ filter[deployment.source] }}'
AND filter[deployment.tag_key] = '{{ filter[deployment.tag_key] }}'
AND filter[deployment.name] = '{{ filter[deployment.name] }}'
AND filter[deployment.env] = '{{ filter[deployment.env] }}'
AND filter[deployment.namespace] = '{{ filter[deployment.namespace] }}'
AND filter[deployment.datacenter] = '{{ filter[deployment.datacenter] }}'
AND page[limit] = '{{ page[limit] }}'
AND page[offset] = '{{ page[offset] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_gpubenchmark"
    values={[
        { label: 'create_gpubenchmark', value: 'create_gpubenchmark' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_gpubenchmark">

Create a GPU inference benchmark. Runs execute from Datadog against a public endpoint, or, with the `cluster` location, in your Kubernetes cluster against any endpoint it can reach. Header values are write-only: responses only include header names.

```sql
INSERT INTO datadog.infrastructure.gpu_benchmarks (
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
- name: gpu_benchmarks
  props:
    - name: data
      description: |
        A GPU benchmark to create.
      value:
        attributes:
          deployment:
            datacenter: "{{ datacenter }}"
            env: "{{ env }}"
            name: "{{ name }}"
            namespace: "{{ namespace }}"
            source: "{{ source }}"
            tag_key: "{{ tag_key }}"
          endpoint:
            extra_body: "{{ extra_body }}"
            headers:
              - name: "{{ name }}"
                value: "{{ value }}"
            model: "{{ model }}"
            server_metrics_urls:
              - "{{ server_metrics_urls }}"
            streaming: {{ streaming }}
            url: "{{ url }}"
          gpu:
            count: {{ count }}
            hour_price_usd: {{ hour_price_usd }}
            type: "{{ type }}"
          location:
            orch_cluster_id: "{{ orch_cluster_id }}"
            type: "{{ type }}"
          max_duration_seconds: {{ max_duration_seconds }}
          name: "{{ name }}"
          schedule:
            cron: "{{ cron }}"
            paused: {{ paused }}
          tags:
            - "{{ tags }}"
          targets:
            itl_ms: {{ itl_ms }}
            ttft_ms: {{ ttft_ms }}
          workload:
            concurrency: {{ concurrency }}
            dataset:
              dataset_id: "{{ dataset_id }}"
              name: "{{ name }}"
              replay: "{{ replay }}"
            dataset_entries: {{ dataset_entries }}
            force_min_tokens: {{ force_min_tokens }}
            input_tokens:
              mean: {{ mean }}
              stddev: {{ stddev }}
            output_tokens:
              mean: {{ mean }}
              stddev: {{ stddev }}
            random_seed: {{ random_seed }}
            request_count: {{ request_count }}
            scenario:
              context: "{{ context }}"
              duration_seconds: {{ duration_seconds }}
              name: "{{ name }}"
            turns:
              mean: {{ mean }}
              stddev: {{ stddev }}
            warmup_concurrency: {{ warmup_concurrency }}
            warmup_request_count: {{ warmup_request_count }}
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_gpubenchmark"
    values={[
        { label: 'update_gpubenchmark', value: 'update_gpubenchmark' }
    ]}
>
<TabItem value="update_gpubenchmark">

Update a GPU inference benchmark. Omitted fields are left unchanged. Changing the endpoint, the location or the workload increments `definition_version`.

```sql
UPDATE datadog.infrastructure.gpu_benchmarks
SET 
data = '{{ data }}'
WHERE 
benchmark_id = '{{ benchmark_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_gpubenchmark"
    values={[
        { label: 'delete_gpubenchmark', value: 'delete_gpubenchmark' }
    ]}
>
<TabItem value="delete_gpubenchmark">

Delete a GPU inference benchmark and its runs. A benchmark with a run in progress cannot be deleted.

```sql
DELETE FROM datadog.infrastructure.gpu_benchmarks
WHERE benchmark_id = '{{ benchmark_id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="test_gpubenchmark_connection"
    values={[
        { label: 'test_gpubenchmark_connection', value: 'test_gpubenchmark_connection' }
    ]}
>
<TabItem value="test_gpubenchmark_connection">

Send one short chat completion to an endpoint, as a benchmark would define it, and report what came back: status, latency, output tokens and whether `/v1/models` lists the model. A failed request is a 200 with `ok` false. The test is sent from Datadog, whatever the location.

```sql
EXEC datadog.infrastructure.gpu_benchmarks.test_gpubenchmark_connection 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
