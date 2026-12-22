--- 
title: experiment_metric_group_from_collections
hide_title: false
hide_table_of_contents: false
keywords:
  - experiment_metric_group_from_collections
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiment_metric_group_from_collections resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiment_metric_group_from_collections</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiment_metric_group_from_collections" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiment_metric_group_from_collections" /></td></tr>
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
    <td><a href="#create_experiment_metric_group_from_collection"><CopyableCode code="create_experiment_metric_group_from_collection" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-experiment_id"><code>experiment_id</code></a>, <a href="#parameter-metric_collection_id"><code>metric_collection_id</code></a></td>
    <td></td>
    <td>Copy a metric collection into a new non-decision metric group. The group is a request-time snapshot: later changes to the collection do not affect the experiment. Metric order is preserved. The operation is not idempotent, and incompatible or empty collections are rejected without creating a group.</td>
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
<tr id="parameter-experiment_id">
    <td><CopyableCode code="experiment_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the experiment.</td>
</tr>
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
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="create_experiment_metric_group_from_collection"
    values={[
        { label: 'create_experiment_metric_group_from_collection', value: 'create_experiment_metric_group_from_collection' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_experiment_metric_group_from_collection">

Copy a metric collection into a new non-decision metric group. The group is a request-time snapshot: later changes to the collection do not affect the experiment. Metric order is preserved. The operation is not idempotent, and incompatible or empty collections are rejected without creating a group.

```sql
INSERT INTO datadog.software_delivery.experiment_metric_group_from_collections (
experiment_id,
metric_collection_id
)
SELECT 
'{{ experiment_id }}',
'{{ metric_collection_id }}'
RETURNING
data,
meta
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: experiment_metric_group_from_collections
  props:
    - name: experiment_id
      value: "{{ experiment_id }}"
      description: Required parameter for the experiment_metric_group_from_collections resource.
    - name: metric_collection_id
      value: "{{ metric_collection_id }}"
      description: Required parameter for the experiment_metric_group_from_collections resource.
`}</CodeBlock>

</TabItem>
</Tabs>
