--- 
title: derived_metrics
hide_title: false
hide_table_of_contents: false
keywords:
  - derived_metrics
  - metrics
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the derived_metrics resource in the datadog metrics service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>derived_metrics</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="derived_metrics" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.metrics.derived_metrics" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_derived_metric"
    values={[
        { label: 'get_derived_metric', value: 'get_derived_metric' }
    ]}
>
<TabItem value="get_derived_metric">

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
    <td>The derived metric name used as the resource ID. (example: my.derived.metric)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a derived metric.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The derived metric resource type. (derived_metrics) (default: derived_metrics, example: derived_metrics)</td>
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
    <td><a href="#get_derived_metric"><CopyableCode code="get_derived_metric" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-metric_name"><code>metric_name</code></a></td>
    <td></td>
    <td>Get the definition of a derived metric by name.</td>
</tr>
<tr>
    <td><a href="#create_derived_metric"><CopyableCode code="create_derived_metric" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a derived metric for the org. The metric name is supplied as the resource `id`,&lt;br /&gt;and the `definition` sets the formula and the queries the formula is computed from.&lt;br /&gt;Requires the `Manage Tags for Metrics` permission.</td>
</tr>
<tr>
    <td><a href="#update_derived_metric"><CopyableCode code="update_derived_metric" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-metric_name"><code>metric_name</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update the definition of an existing derived metric. The `id` in the request body&lt;br /&gt;must match the `metric_name` path parameter. Requires the `Manage Tags for Metrics` permission.</td>
</tr>
<tr>
    <td><a href="#delete_derived_metric"><CopyableCode code="delete_derived_metric" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-metric_name"><code>metric_name</code></a></td>
    <td></td>
    <td>Delete a derived metric by name. Idempotent: returns 204 regardless of whether the derived&lt;br /&gt;metric existed. Requires the `Manage Tags for Metrics` permission.</td>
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
<tr id="parameter-metric_name">
    <td><CopyableCode code="metric_name" /></td>
    <td><code>string</code></td>
    <td>The name of the metric. (example: dist.http.endpoint.request)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_derived_metric"
    values={[
        { label: 'get_derived_metric', value: 'get_derived_metric' }
    ]}
>
<TabItem value="get_derived_metric">

Get the definition of a derived metric by name.

```sql
SELECT
id,
attributes,
type
FROM datadog.metrics.derived_metrics
WHERE metric_name = '{{ metric_name }}' -- required
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_derived_metric"
    values={[
        { label: 'create_derived_metric', value: 'create_derived_metric' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_derived_metric">

Create a derived metric for the org. The metric name is supplied as the resource `id`,&lt;br /&gt;and the `definition` sets the formula and the queries the formula is computed from.&lt;br /&gt;Requires the `Manage Tags for Metrics` permission.

```sql
INSERT INTO datadog.metrics.derived_metrics (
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
- name: derived_metrics
  props:
    - name: data
      description: |
        Data object for creating or updating a derived metric.
      value:
        attributes:
          definition:
            formula: "{{ formula }}"
            queries:
              - data_source: "{{ data_source }}"
                name: "{{ name }}"
                query: "{{ query }}"
        id: "{{ id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_derived_metric"
    values={[
        { label: 'update_derived_metric', value: 'update_derived_metric' }
    ]}
>
<TabItem value="update_derived_metric">

Update the definition of an existing derived metric. The `id` in the request body&lt;br /&gt;must match the `metric_name` path parameter. Requires the `Manage Tags for Metrics` permission.

```sql
REPLACE datadog.metrics.derived_metrics
SET 
data = '{{ data }}'
WHERE 
metric_name = '{{ metric_name }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_derived_metric"
    values={[
        { label: 'delete_derived_metric', value: 'delete_derived_metric' }
    ]}
>
<TabItem value="delete_derived_metric">

Delete a derived metric by name. Idempotent: returns 204 regardless of whether the derived&lt;br /&gt;metric existed. Requires the `Manage Tags for Metrics` permission.

```sql
DELETE FROM datadog.metrics.derived_metrics
WHERE metric_name = '{{ metric_name }}' --required
;
```
</TabItem>
</Tabs>
