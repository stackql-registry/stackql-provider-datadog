--- 
title: monitoring_batch_migration_resources
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_batch_migration_resources
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_batch_migration_resources resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_batch_migration_resources</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_batch_migration_resources" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_batch_migration_resources" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_security_monitoring_batch_migration_resources"
    values={[
        { label: 'list_security_monitoring_batch_migration_resources', value: 'list_security_monitoring_batch_migration_resources' }
    ]}
>
<TabItem value="list_security_monitoring_batch_migration_resources">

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
    <td>The UUID of the batch migration resource. (example: c968cf83-56c2-4d54-a993-6c86dfb83527)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a batch migration resource.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of resource for a batch migration resource. (batchMigrationResource) (example: batchMigrationResource)</td>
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
    <td><a href="#list_security_monitoring_batch_migration_resources"><CopyableCode code="list_security_monitoring_batch_migration_resources" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-batch_id"><code>batch_id</code></a></td>
    <td><a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a>, <a href="#parameter-filter[query]"><code>filter[query]</code></a></td>
    <td>List the resources of a batch migration, including the input of each source rule and,&lt;br /&gt;once translated, the proposed Cloud SIEM detection rule in `output`.</td>
</tr>
<tr>
    <td><a href="#create_security_monitoring_batch_migration_resources"><CopyableCode code="create_security_monitoring_batch_migration_resources" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-batch_id"><code>batch_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Add 1 to 1000 resources to a `draft` batch migration. Returns `409 Conflict` if the&lt;br /&gt;batch migration is not `draft`, and `400 Bad Request` if the batch migration would&lt;br /&gt;contain more than 1000 resources.</td>
</tr>
<tr>
    <td><a href="#update_security_monitoring_batch_migration_resource"><CopyableCode code="update_security_monitoring_batch_migration_resource" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-batch_id"><code>batch_id</code></a>, <a href="#parameter-resource_id"><code>resource_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a resource of a batch migration. At least one of `name`, `description`,&lt;br /&gt;`inputType`, or `input` must be provided. `name` and `description` can be updated at&lt;br /&gt;any time. `inputType` and `input` can only be updated while the resource is `pending`;&lt;br /&gt;otherwise, the request returns `409 Conflict`. The translated `output` cannot be edited.</td>
</tr>
<tr>
    <td><a href="#delete_security_monitoring_batch_migration_resources"><CopyableCode code="delete_security_monitoring_batch_migration_resources" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-batch_id"><code>batch_id</code></a></td>
    <td></td>
    <td>Delete resources from a batch migration. The request is all-or-nothing: it returns&lt;br /&gt;`404 Not Found` if any resource does not exist, and `409 Conflict` if any resource is&lt;br /&gt;`in_progress` or `publishing`. In both cases nothing is deleted. Duplicate resource IDs&lt;br /&gt;are ignored. Detection rules already published from the deleted resources are not deleted.</td>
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
<tr id="parameter-batch_id">
    <td><CopyableCode code="batch_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the batch migration.</td>
</tr>
<tr id="parameter-resource_id">
    <td><CopyableCode code="resource_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the batch migration resource.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[query]">
    <td><CopyableCode code="filter[query]" /></td>
    <td><code>string</code></td>
    <td>A search query in Datadog search syntax to filter resources, such as `status:completed`. Filterable attributes are `id`, `name`, `description`, `inputType`, `status`, `input`, `createdBy`, and `lastUpdatedBy`. Free text matches the resource name.</td>
</tr>
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Specific page number to return, starting at 1.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Size for a given page. The maximum allowed value is 500.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_security_monitoring_batch_migration_resources"
    values={[
        { label: 'list_security_monitoring_batch_migration_resources', value: 'list_security_monitoring_batch_migration_resources' }
    ]}
>
<TabItem value="list_security_monitoring_batch_migration_resources">

List the resources of a batch migration, including the input of each source rule and,&lt;br /&gt;once translated, the proposed Cloud SIEM detection rule in `output`.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_batch_migration_resources
WHERE batch_id = '{{ batch_id }}' -- required
AND page[size] = '{{ page[size] }}'
AND page[number] = '{{ page[number] }}'
AND filter[query] = '{{ filter[query] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_security_monitoring_batch_migration_resources"
    values={[
        { label: 'create_security_monitoring_batch_migration_resources', value: 'create_security_monitoring_batch_migration_resources' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_security_monitoring_batch_migration_resources">

Add 1 to 1000 resources to a `draft` batch migration. Returns `409 Conflict` if the&lt;br /&gt;batch migration is not `draft`, and `400 Bad Request` if the batch migration would&lt;br /&gt;contain more than 1000 resources.

```sql
INSERT INTO datadog.security.monitoring_batch_migration_resources (
data,
batch_id
)
SELECT 
'{{ data }}' /* required */,
'{{ batch_id }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: monitoring_batch_migration_resources
  props:
    - name: batch_id
      value: "{{ batch_id }}"
      description: Required parameter for the monitoring_batch_migration_resources resource.
    - name: data
      description: |
        Data of the resources to add to a batch migration.
      value:
        attributes:
          resources:
            - description: "{{ description }}"
              input: "{{ input }}"
              inputType: "{{ inputType }}"
              name: "{{ name }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_security_monitoring_batch_migration_resource"
    values={[
        { label: 'update_security_monitoring_batch_migration_resource', value: 'update_security_monitoring_batch_migration_resource' }
    ]}
>
<TabItem value="update_security_monitoring_batch_migration_resource">

Update a resource of a batch migration. At least one of `name`, `description`,&lt;br /&gt;`inputType`, or `input` must be provided. `name` and `description` can be updated at&lt;br /&gt;any time. `inputType` and `input` can only be updated while the resource is `pending`;&lt;br /&gt;otherwise, the request returns `409 Conflict`. The translated `output` cannot be edited.

```sql
UPDATE datadog.security.monitoring_batch_migration_resources
SET 
data = '{{ data }}'
WHERE 
batch_id = '{{ batch_id }}' --required
AND resource_id = '{{ resource_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_security_monitoring_batch_migration_resources"
    values={[
        { label: 'delete_security_monitoring_batch_migration_resources', value: 'delete_security_monitoring_batch_migration_resources' }
    ]}
>
<TabItem value="delete_security_monitoring_batch_migration_resources">

Delete resources from a batch migration. The request is all-or-nothing: it returns&lt;br /&gt;`404 Not Found` if any resource does not exist, and `409 Conflict` if any resource is&lt;br /&gt;`in_progress` or `publishing`. In both cases nothing is deleted. Duplicate resource IDs&lt;br /&gt;are ignored. Detection rules already published from the deleted resources are not deleted.

```sql
DELETE FROM datadog.security.monitoring_batch_migration_resources
WHERE batch_id = '{{ batch_id }}' --required
;
```
</TabItem>
</Tabs>
