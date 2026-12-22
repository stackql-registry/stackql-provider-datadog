--- 
title: notebook_folder_item_relationship_parents
hide_title: false
hide_table_of_contents: false
keywords:
  - notebook_folder_item_relationship_parents
  - dashboards
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the notebook_folder_item_relationship_parents resource in the datadog dashboards service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>notebook_folder_item_relationship_parents</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="notebook_folder_item_relationship_parents" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.dashboards.notebook_folder_item_relationship_parents" /></td></tr>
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
    <td><a href="#add_folder_item_parent"><CopyableCode code="add_folder_item_parent" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-item"><code>item</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Move one notebook or folder into a destination folder by adding its parent relationship. The item URL uses&lt;br /&gt;the item's existing ID, remains stable across moves, and has no source-folder precondition.</td>
</tr>
<tr>
    <td><a href="#update_folder_item_parent"><CopyableCode code="update_folder_item_parent" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-item"><code>item</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Move or file one notebook or folder by updating its parent relationship. Set `data` to null to detach the&lt;br /&gt;item from its folder. The item URL is stable across moves and has no source-folder precondition.</td>
</tr>
<tr>
    <td><a href="#remove_folder_item_parent"><CopyableCode code="remove_folder_item_parent" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-item"><code>item</code></a></td>
    <td></td>
    <td>Detach one notebook or folder from its parent folder without deleting the item. The detached item becomes a&lt;br /&gt;top-level item. The API ignores an item that has no parent.</td>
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
<tr id="parameter-item">
    <td><CopyableCode code="item" /></td>
    <td><code>string</code></td>
    <td>The item type and ID. Use `notebook:` followed by a positive notebook ID, such as `notebook:1234`, or `folder:` followed by a folder UUID. The API validates the folder UUID and returns `400` if it is invalid.</td>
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
    defaultValue="add_folder_item_parent"
    values={[
        { label: 'add_folder_item_parent', value: 'add_folder_item_parent' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="add_folder_item_parent">

Move one notebook or folder into a destination folder by adding its parent relationship. The item URL uses&lt;br /&gt;the item's existing ID, remains stable across moves, and has no source-folder precondition.

```sql
INSERT INTO datadog.dashboards.notebook_folder_item_relationship_parents (
data,
item
)
SELECT 
'{{ data }}' /* required */,
'{{ item }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: notebook_folder_item_relationship_parents
  props:
    - name: item
      value: "{{ item }}"
      description: Required parameter for the notebook_folder_item_relationship_parents resource.
    - name: data
      description: |
        A notebook folder resource identifier.
      value:
        id: "{{ id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_folder_item_parent"
    values={[
        { label: 'update_folder_item_parent', value: 'update_folder_item_parent' }
    ]}
>
<TabItem value="update_folder_item_parent">

Move or file one notebook or folder by updating its parent relationship. Set `data` to null to detach the&lt;br /&gt;item from its folder. The item URL is stable across moves and has no source-folder precondition.

```sql
UPDATE datadog.dashboards.notebook_folder_item_relationship_parents
SET 
data = '{{ data }}'
WHERE 
item = '{{ item }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="remove_folder_item_parent"
    values={[
        { label: 'remove_folder_item_parent', value: 'remove_folder_item_parent' }
    ]}
>
<TabItem value="remove_folder_item_parent">

Detach one notebook or folder from its parent folder without deleting the item. The detached item becomes a&lt;br /&gt;top-level item. The API ignores an item that has no parent.

```sql
DELETE FROM datadog.dashboards.notebook_folder_item_relationship_parents
WHERE item = '{{ item }}' --required
;
```
</TabItem>
</Tabs>
