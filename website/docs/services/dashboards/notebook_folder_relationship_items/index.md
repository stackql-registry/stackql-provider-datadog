--- 
title: notebook_folder_relationship_items
hide_title: false
hide_table_of_contents: false
keywords:
  - notebook_folder_relationship_items
  - dashboards
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the notebook_folder_relationship_items resource in the datadog dashboards service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>notebook_folder_relationship_items</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="notebook_folder_relationship_items" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.dashboards.notebook_folder_relationship_items" /></td></tr>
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
    <td><a href="#add_folder_items"><CopyableCode code="add_folder_items" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-folder_id"><code>folder_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Add notebooks or nested folders to a notebook folder. Items already filed in another folder return `409`,&lt;br /&gt;and the API validates hierarchy constraints before writing. Existing memberships remain unchanged, and an&lt;br /&gt;empty request is accepted as a no-op.</td>
</tr>
<tr>
    <td><a href="#remove_folder_items"><CopyableCode code="remove_folder_items" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-folder_id"><code>folder_id</code></a></td>
    <td></td>
    <td>Remove memberships from a notebook folder without deleting the underlying notebooks or nested folders.&lt;br /&gt;The API ignores IDs that are not direct members and accepts an empty request as a no-op.</td>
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

## `INSERT` examples

<Tabs
    defaultValue="add_folder_items"
    values={[
        { label: 'add_folder_items', value: 'add_folder_items' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="add_folder_items">

Add notebooks or nested folders to a notebook folder. Items already filed in another folder return `409`,&lt;br /&gt;and the API validates hierarchy constraints before writing. Existing memberships remain unchanged, and an&lt;br /&gt;empty request is accepted as a no-op.

```sql
INSERT INTO datadog.dashboards.notebook_folder_relationship_items (
data,
folder_id
)
SELECT 
'{{ data }}' /* required */,
'{{ folder_id }}'
RETURNING
data,
included
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: notebook_folder_relationship_items
  props:
    - name: folder_id
      value: "{{ folder_id }}"
      description: Required parameter for the notebook_folder_relationship_items resource.
    - name: data
      description: |
        Notebook and nested folder resource identifiers.
      value:
        - id: "{{ id }}"
          type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="remove_folder_items"
    values={[
        { label: 'remove_folder_items', value: 'remove_folder_items' }
    ]}
>
<TabItem value="remove_folder_items">

Remove memberships from a notebook folder without deleting the underlying notebooks or nested folders.&lt;br /&gt;The API ignores IDs that are not direct members and accepts an empty request as a no-op.

```sql
DELETE FROM datadog.dashboards.notebook_folder_relationship_items
WHERE folder_id = '{{ folder_id }}' --required
;
```
</TabItem>
</Tabs>
