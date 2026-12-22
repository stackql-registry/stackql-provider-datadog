--- 
title: event_pipeline_orders
hide_title: false
hide_table_of_contents: false
keywords:
  - event_pipeline_orders
  - service_management
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the event_pipeline_orders resource in the datadog service_management service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>event_pipeline_orders</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="event_pipeline_orders" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.service_management.event_pipeline_orders" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_event_pipeline_order"
    values={[
        { label: 'get_event_pipeline_order', value: 'get_event_pipeline_order' }
    ]}
>
<TabItem value="get_event_pipeline_order">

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
    <td>The ID of the event pipeline order. There is one order per organization, so the value is always `pipeline_order`. (example: pipeline_order)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of the event pipeline order.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the resource. The value should always be `event_pipeline_order`. (event_pipeline_order) (default: event_pipeline_order, example: event_pipeline_order)</td>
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
    <td><a href="#get_event_pipeline_order"><CopyableCode code="get_event_pipeline_order" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Get the order in which event pipelines run, including read-only integration pipelines.</td>
</tr>
<tr>
    <td><a href="#update_event_pipeline_order"><CopyableCode code="update_event_pipeline_order" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Set the order in which event pipelines run. The request must list the ID of every event pipeline&lt;br /&gt;in the organization, including read-only integration pipelines, each exactly once.</td>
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

## `SELECT` examples

<Tabs
    defaultValue="get_event_pipeline_order"
    values={[
        { label: 'get_event_pipeline_order', value: 'get_event_pipeline_order' }
    ]}
>
<TabItem value="get_event_pipeline_order">

Get the order in which event pipelines run, including read-only integration pipelines.

```sql
SELECT
id,
attributes,
type
FROM datadog.service_management.event_pipeline_orders
;
```
</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_event_pipeline_order"
    values={[
        { label: 'update_event_pipeline_order', value: 'update_event_pipeline_order' }
    ]}
>
<TabItem value="update_event_pipeline_order">

Set the order in which event pipelines run. The request must list the ID of every event pipeline&lt;br /&gt;in the organization, including read-only integration pipelines, each exactly once.

```sql
REPLACE datadog.service_management.event_pipeline_orders
SET 
data = '{{ data }}'
WHERE 
data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>
