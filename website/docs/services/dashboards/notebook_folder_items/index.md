--- 
title: notebook_folder_items
hide_title: false
hide_table_of_contents: false
keywords:
  - notebook_folder_items
  - dashboards
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the notebook_folder_items resource in the datadog dashboards service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>notebook_folder_items</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="notebook_folder_items" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.dashboards.notebook_folder_items" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_folder_items"
    values={[
        { label: 'list_folder_items', value: 'list_folder_items' }
    ]}
>
<TabItem value="list_folder_items">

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
    <td>The notebook ID. (example: 12345, pattern: &lt;code&gt;^&#91;1-9&#93;&#91;0-9&#93;*$&lt;/code&gt;)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Public notebook metadata returned when listing or including direct folder contents.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API resource type for notebooks. (notebooks) (example: notebooks)</td>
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
    <td><a href="#list_folder_items"><CopyableCode code="list_folder_items" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-folder_id"><code>folder_id</code></a></td>
    <td></td>
    <td>List the visible notebooks and nested folders directly contained in a notebook folder. Expanded folder trees&lt;br /&gt;are not supported.</td>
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
<tr id="parameter-folder_id">
    <td><CopyableCode code="folder_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The notebook folder UUID.</td>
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
    defaultValue="list_folder_items"
    values={[
        { label: 'list_folder_items', value: 'list_folder_items' }
    ]}
>
<TabItem value="list_folder_items">

List the visible notebooks and nested folders directly contained in a notebook folder. Expanded folder trees&lt;br /&gt;are not supported.

```sql
SELECT
id,
attributes,
type
FROM datadog.dashboards.notebook_folder_items
WHERE folder_id = '{{ folder_id }}' -- required
;
```
</TabItem>
</Tabs>
