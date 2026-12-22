--- 
title: rum_archives
hide_title: false
hide_table_of_contents: false
keywords:
  - rum_archives
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the rum_archives resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>rum_archives</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="rum_archives" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.rum_archives" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_rumarchive_config"
    values={[
        { label: 'get_rumarchive_config', value: 'get_rumarchive_config' },
        { label: 'list_rumarchive_configs', value: 'list_rumarchive_configs' }
    ]}
>
<TabItem value="get_rumarchive_config">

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
    <td>RUM application ID. (example: abcd1234-0000-0000-abcd-1234abcd5678)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Archive configuration.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>JSON:API resource type. (rum_archive_config) (example: rum_archive_config)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_rumarchive_configs">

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
    <td>RUM application ID. (example: abcd1234-0000-0000-abcd-1234abcd5678)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Archive configuration.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>JSON:API resource type. (rum_archive_config) (example: rum_archive_config)</td>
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
    <td><a href="#get_rumarchive_config"><CopyableCode code="get_rumarchive_config" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-app_id"><code>app_id</code></a></td>
    <td></td>
    <td>Get the archive configuration for a RUM application.</td>
</tr>
<tr>
    <td><a href="#list_rumarchive_configs"><CopyableCode code="list_rumarchive_configs" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-page[number]"><code>page[number]</code></a>, <a href="#parameter-page[size]"><code>page[size]</code></a></td>
    <td>Get the list of archive configurations for your organization.</td>
</tr>
<tr>
    <td><a href="#delete_rumarchive_config"><CopyableCode code="delete_rumarchive_config" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-app_id"><code>app_id</code></a></td>
    <td></td>
    <td>Delete the archive configuration for a RUM application. Archived and recovered session data is not deleted.</td>
</tr>
<tr>
    <td><a href="#update_rumarchive_config"><CopyableCode code="update_rumarchive_config" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-app_id"><code>app_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create or update the archive configuration for a RUM application. The application ID in the path must match `data.id`. Disabling archiving does not delete archived sessions.</td>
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
<tr id="parameter-app_id">
    <td><CopyableCode code="app_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>RUM application ID. Must match data.id for PUT.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int32)</code></td>
    <td>Page number.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int32)</code></td>
    <td>Configurations per page.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_rumarchive_config"
    values={[
        { label: 'get_rumarchive_config', value: 'get_rumarchive_config' },
        { label: 'list_rumarchive_configs', value: 'list_rumarchive_configs' }
    ]}
>
<TabItem value="get_rumarchive_config">

Get the archive configuration for a RUM application.

```sql
SELECT
id,
attributes,
type
FROM datadog.digital_experience.rum_archives
WHERE app_id = '{{ app_id }}' -- required
;
```
</TabItem>
<TabItem value="list_rumarchive_configs">

Get the list of archive configurations for your organization.

```sql
SELECT
id,
attributes,
type
FROM datadog.digital_experience.rum_archives
WHERE page[number] = '{{ page[number] }}'
AND page[size] = '{{ page[size] }}'
;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_rumarchive_config"
    values={[
        { label: 'delete_rumarchive_config', value: 'delete_rumarchive_config' }
    ]}
>
<TabItem value="delete_rumarchive_config">

Delete the archive configuration for a RUM application. Archived and recovered session data is not deleted.

```sql
DELETE FROM datadog.digital_experience.rum_archives
WHERE app_id = '{{ app_id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="update_rumarchive_config"
    values={[
        { label: 'update_rumarchive_config', value: 'update_rumarchive_config' }
    ]}
>
<TabItem value="update_rumarchive_config">

Create or update the archive configuration for a RUM application. The application ID in the path must match `data.id`. Disabling archiving does not delete archived sessions.

```sql
EXEC datadog.digital_experience.rum_archives.update_rumarchive_config 
@app_id='{{ app_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
