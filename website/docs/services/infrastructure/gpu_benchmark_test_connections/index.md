--- 
title: gpu_benchmark_test_connections
hide_title: false
hide_table_of_contents: false
keywords:
  - gpu_benchmark_test_connections
  - infrastructure
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the gpu_benchmark_test_connections resource in the datadog infrastructure service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>gpu_benchmark_test_connections</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="gpu_benchmark_test_connections" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.infrastructure.gpu_benchmark_test_connections" /></td></tr>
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
    <td><a href="#test_gpubenchmark_connection"><CopyableCode code="test_gpubenchmark_connection" /></a></td>
    <td><CopyableCode code="insert" /></td>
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
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="test_gpubenchmark_connection"
    values={[
        { label: 'test_gpubenchmark_connection', value: 'test_gpubenchmark_connection' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="test_gpubenchmark_connection">

Send one short chat completion to an endpoint, as a benchmark would define it, and report what came back: status, latency, output tokens and whether `/v1/models` lists the model. A failed request is a 200 with `ok` false. The test is sent from Datadog, whatever the location.

```sql
INSERT INTO datadog.infrastructure.gpu_benchmark_test_connections (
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
- name: gpu_benchmark_test_connections
  props:
    - name: data
      description: |
        A connection test to run.
      value:
        attributes:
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
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>
