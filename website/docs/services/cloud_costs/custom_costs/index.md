--- 
title: custom_costs
hide_title: false
hide_table_of_contents: false
keywords:
  - custom_costs
  - cloud_costs
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the custom_costs resource in the datadog cloud_costs service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>custom_costs</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="custom_costs" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.cloud_costs.custom_costs" /></td></tr>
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
    <td><a href="#update_custom_costs_file"><CopyableCode code="update_custom_costs_file" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-file_id"><code>file_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Mark whether a Custom Costs file holds AI provider costs. Datadog then recomputes the costs for the months that the file covers.</td>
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
<tr id="parameter-file_id">
    <td><CopyableCode code="file_id" /></td>
    <td><code>string</code></td>
    <td>File ID.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## `UPDATE` examples

<Tabs
    defaultValue="update_custom_costs_file"
    values={[
        { label: 'update_custom_costs_file', value: 'update_custom_costs_file' }
    ]}
>
<TabItem value="update_custom_costs_file">

Mark whether a Custom Costs file holds AI provider costs. Datadog then recomputes the costs for the months that the file covers.

```sql
UPDATE datadog.cloud_costs.custom_costs
SET 
data = '{{ data }}'
WHERE 
file_id = '{{ file_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data,
meta;
```
</TabItem>
</Tabs>
