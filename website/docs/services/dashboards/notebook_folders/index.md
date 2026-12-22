--- 
title: notebook_folders
hide_title: false
hide_table_of_contents: false
keywords:
  - notebook_folders
  - dashboards
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the notebook_folders resource in the datadog dashboards service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>notebook_folders</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="notebook_folders" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.dashboards.notebook_folders" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_folder"
    values={[
        { label: 'get_folder', value: 'get_folder' },
        { label: 'list_folders', value: 'list_folders' }
    ]}
>
<TabItem value="get_folder">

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
    <td>The notebook folder UUID. (example: )</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Notebook folder metadata.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Relationships from a notebook folder to its direct contents.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API resource type for notebook folders. (folders) (example: folders)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_folders">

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
    <td>The notebook folder UUID. (example: )</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Notebook folder metadata.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API resource type for notebook folders. (folders) (example: folders)</td>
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
    <td><a href="#get_folder"><CopyableCode code="get_folder" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-folder_id"><code>folder_id</code></a></td>
    <td><a href="#parameter-include"><code>include</code></a></td>
    <td>Get notebook folder metadata and direct-content relationship linkage. Set `include=items` to include the&lt;br /&gt;visible direct contents as JSON:API included resources. Expanded folder trees are not supported.</td>
</tr>
<tr>
    <td><a href="#list_folders"><CopyableCode code="list_folders" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[favorited]"><code>filter[favorited]</code></a>, <a href="#parameter-filter[q]"><code>filter[q]</code></a>, <a href="#parameter-filter[author_id]"><code>filter[author_id]</code></a>, <a href="#parameter-filter[team_id]"><code>filter[team_id]</code></a>, <a href="#parameter-filter[root_only]"><code>filter[root_only]</code></a>, <a href="#parameter-filter[resource_id]"><code>filter[resource_id]</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a>, <a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-sort"><code>sort</code></a></td>
    <td>List notebook folders visible in the current organization, with filtering, sorting, and pagination.&lt;br /&gt;Favorite metadata and filtering are read-only; this API does not include favorite mutations.</td>
</tr>
<tr>
    <td><a href="#create_folder"><CopyableCode code="create_folder" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a notebook folder, optionally adding existing notebooks and nesting existing folders.</td>
</tr>
<tr>
    <td><a href="#update_folder"><CopyableCode code="update_folder" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-folder_id"><code>folder_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Rename a notebook folder or update its description. Omit a property to leave it unchanged, or set&lt;br /&gt;`description` to null to clear the description.</td>
</tr>
<tr>
    <td><a href="#delete_folder"><CopyableCode code="delete_folder" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-folder_id"><code>folder_id</code></a></td>
    <td></td>
    <td>Delete an empty notebook folder. A non-empty folder returns `409 folder_not_empty`.</td>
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
<tr id="parameter-filter[author_id]">
    <td><CopyableCode code="filter[author_id]" /></td>
    <td><code>string</code></td>
    <td>Comma-separated author UUIDs. A notebook folder matches any supplied author and must also match the team filter when both are set.</td>
</tr>
<tr id="parameter-filter[favorited]">
    <td><CopyableCode code="filter[favorited]" /></td>
    <td><code>boolean</code></td>
    <td>Return only notebook folders favorited by the requesting user when true.</td>
</tr>
<tr id="parameter-filter[q]">
    <td><CopyableCode code="filter[q]" /></td>
    <td><code>string</code></td>
    <td>Case-insensitive literal substring search on the notebook folder name.</td>
</tr>
<tr id="parameter-filter[resource_id]">
    <td><CopyableCode code="filter[resource_id]" /></td>
    <td><code>string</code></td>
    <td>Return only notebook folders directly containing this visible notebook ID.</td>
</tr>
<tr id="parameter-filter[root_only]">
    <td><CopyableCode code="filter[root_only]" /></td>
    <td><code>boolean</code></td>
    <td>Exclude notebook folders nested in another active folder when true.</td>
</tr>
<tr id="parameter-filter[team_id]">
    <td><CopyableCode code="filter[team_id]" /></td>
    <td><code>string</code></td>
    <td>Comma-separated list of up to 20 team UUIDs. A notebook folder matches if its author belongs to at least one of the specified teams. Using this filter requires both `teams_read` and `notebooks_read` permissions.</td>
</tr>
<tr id="parameter-include">
    <td><CopyableCode code="include" /></td>
    <td><code>string</code></td>
    <td>Include the visible direct contents in the top-level `included` array.</td>
</tr>
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Page number, starting at 1.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum notebook folders per page.</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Comma-separated fields from name, modified_at, created_at, and is_favorited. Prefix a field with `-` for descending order.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_folder"
    values={[
        { label: 'get_folder', value: 'get_folder' },
        { label: 'list_folders', value: 'list_folders' }
    ]}
>
<TabItem value="get_folder">

Get notebook folder metadata and direct-content relationship linkage. Set `include=items` to include the&lt;br /&gt;visible direct contents as JSON:API included resources. Expanded folder trees are not supported.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.dashboards.notebook_folders
WHERE folder_id = '{{ folder_id }}' -- required
AND include = '{{ include }}'
;
```
</TabItem>
<TabItem value="list_folders">

List notebook folders visible in the current organization, with filtering, sorting, and pagination.&lt;br /&gt;Favorite metadata and filtering are read-only; this API does not include favorite mutations.

```sql
SELECT
id,
attributes,
type
FROM datadog.dashboards.notebook_folders
WHERE filter[favorited] = '{{ filter[favorited] }}'
AND filter[q] = '{{ filter[q] }}'
AND filter[author_id] = '{{ filter[author_id] }}'
AND filter[team_id] = '{{ filter[team_id] }}'
AND filter[root_only] = '{{ filter[root_only] }}'
AND filter[resource_id] = '{{ filter[resource_id] }}'
AND page[number] = '{{ page[number] }}'
AND page[size] = '{{ page[size] }}'
AND sort = '{{ sort }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_folder"
    values={[
        { label: 'create_folder', value: 'create_folder' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_folder">

Create a notebook folder, optionally adding existing notebooks and nesting existing folders.

```sql
INSERT INTO datadog.dashboards.notebook_folders (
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
- name: notebook_folders
  props:
    - name: data
      description: |
        Data for creating a notebook folder.
      value:
        attributes:
          description: "{{ description }}"
          name: "{{ name }}"
        relationships:
          items:
            data:
              - id: "{{ id }}"
                type: "{{ type }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_folder"
    values={[
        { label: 'update_folder', value: 'update_folder' }
    ]}
>
<TabItem value="update_folder">

Rename a notebook folder or update its description. Omit a property to leave it unchanged, or set&lt;br /&gt;`description` to null to clear the description.

```sql
UPDATE datadog.dashboards.notebook_folders
SET 
data = '{{ data }}'
WHERE 
folder_id = '{{ folder_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_folder"
    values={[
        { label: 'delete_folder', value: 'delete_folder' }
    ]}
>
<TabItem value="delete_folder">

Delete an empty notebook folder. A non-empty folder returns `409 folder_not_empty`.

```sql
DELETE FROM datadog.dashboards.notebook_folders
WHERE folder_id = '{{ folder_id }}' --required
;
```
</TabItem>
</Tabs>
