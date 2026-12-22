--- 
title: unit_costs
hide_title: false
hide_table_of_contents: false
keywords:
  - unit_costs
  - cloud_costs
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the unit_costs resource in the datadog cloud_costs service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>unit_costs</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="unit_costs" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.cloud_costs.unit_costs" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_unit_cost"
    values={[
        { label: 'get_unit_cost', value: 'get_unit_cost' },
        { label: 'list_unit_costs', value: 'list_unit_costs' }
    ]}
>
<TabItem value="get_unit_cost">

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
    <td>The UUID of the unit cost. (example: 64aecd58-e355-4f07-9c3a-56ff6bda6cd8)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The attributes of a unit cost.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API resource type for a unit cost. (unit_cost) (default: unit_cost, example: unit_cost)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_unit_costs">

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
    <td>The UUID of the unit cost. (example: 64aecd58-e355-4f07-9c3a-56ff6bda6cd8)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The attributes of a unit cost.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API resource type for a unit cost. (unit_cost) (default: unit_cost, example: unit_cost)</td>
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
    <td><a href="#get_unit_cost"><CopyableCode code="get_unit_cost" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-unit_cost_id"><code>unit_cost_id</code></a></td>
    <td></td>
    <td>Retrieve an ROI metric (unit cost) by UUID.</td>
</tr>
<tr>
    <td><a href="#list_unit_costs"><CopyableCode code="list_unit_costs" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List the ROI metrics (unit costs) for the authenticated organization.</td>
</tr>
<tr>
    <td><a href="#create_unit_cost"><CopyableCode code="create_unit_cost" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create an ROI metric (unit cost) using the given numerator and denominator queries.</td>
</tr>
<tr>
    <td><a href="#update_unit_cost"><CopyableCode code="update_unit_cost" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-unit_cost_id"><code>unit_cost_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Replace an ROI metric (unit cost) with a new set of attributes.</td>
</tr>
<tr>
    <td><a href="#delete_unit_cost"><CopyableCode code="delete_unit_cost" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-unit_cost_id"><code>unit_cost_id</code></a></td>
    <td></td>
    <td>Delete an ROI metric (unit cost).</td>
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
<tr id="parameter-unit_cost_id">
    <td><CopyableCode code="unit_cost_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the unit cost. (example: 64aecd58-e355-4f07-9c3a-56ff6bda6cd8)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_unit_cost"
    values={[
        { label: 'get_unit_cost', value: 'get_unit_cost' },
        { label: 'list_unit_costs', value: 'list_unit_costs' }
    ]}
>
<TabItem value="get_unit_cost">

Retrieve an ROI metric (unit cost) by UUID.

```sql
SELECT
id,
attributes,
type
FROM datadog.cloud_costs.unit_costs
WHERE unit_cost_id = '{{ unit_cost_id }}' -- required
;
```
</TabItem>
<TabItem value="list_unit_costs">

List the ROI metrics (unit costs) for the authenticated organization.

```sql
SELECT
id,
attributes,
type
FROM datadog.cloud_costs.unit_costs
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_unit_cost"
    values={[
        { label: 'create_unit_cost', value: 'create_unit_cost' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_unit_cost">

Create an ROI metric (unit cost) using the given numerator and denominator queries.

```sql
INSERT INTO datadog.cloud_costs.unit_costs (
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
- name: unit_costs
  props:
    - name: data
      description: |
        The data object of a unit cost create request.
      value:
        attributes:
          denominator_query:
            formulas: "{{ formulas }}"
            queries: "{{ queries }}"
          description: "{{ description }}"
          name: "{{ name }}"
          numerator_query:
            formulas: "{{ formulas }}"
            queries: "{{ queries }}"
          unit_label: "{{ unit_label }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_unit_cost"
    values={[
        { label: 'update_unit_cost', value: 'update_unit_cost' }
    ]}
>
<TabItem value="update_unit_cost">

Replace an ROI metric (unit cost) with a new set of attributes.

```sql
REPLACE datadog.cloud_costs.unit_costs
SET 
data = '{{ data }}'
WHERE 
unit_cost_id = '{{ unit_cost_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_unit_cost"
    values={[
        { label: 'delete_unit_cost', value: 'delete_unit_cost' }
    ]}
>
<TabItem value="delete_unit_cost">

Delete an ROI metric (unit cost).

```sql
DELETE FROM datadog.cloud_costs.unit_costs
WHERE unit_cost_id = '{{ unit_cost_id }}' --required
;
```
</TabItem>
</Tabs>
