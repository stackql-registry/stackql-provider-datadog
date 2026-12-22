--- 
title: experiment_subject_types
hide_title: false
hide_table_of_contents: false
keywords:
  - experiment_subject_types
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiment_subject_types resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiment_subject_types</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiment_subject_types" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiment_subject_types" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_subject_type"
    values={[
        { label: 'get_subject_type', value: 'get_subject_type' },
        { label: 'list_subject_types', value: 'list_subject_types' }
    ]}
>
<TabItem value="get_subject_type">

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
    <td>ID of the subject type. (example: 550e8400-e29b-41d4-a716-446655440010)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Details of the subject type.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Subject types resource type. (subject-types) (default: subject-types, example: subject-types)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_subject_types">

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
    <td>ID of the subject type. (example: 550e8400-e29b-41d4-a716-446655440010)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Details of the subject type.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Subject types resource type. (subject-types) (default: subject-types, example: subject-types)</td>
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
    <td><a href="#get_subject_type"><CopyableCode code="get_subject_type" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-subject_type_id"><code>subject_type_id</code></a></td>
    <td><a href="#parameter-include"><code>include</code></a></td>
    <td>Get a subject type. Returns a single subject type by its ID for the organization.</td>
</tr>
<tr>
    <td><a href="#list_subject_types"><CopyableCode code="list_subject_types" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-include"><code>include</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[offset]"><code>page[offset]</code></a>, <a href="#parameter-search"><code>search</code></a>, <a href="#parameter-sort"><code>sort</code></a></td>
    <td>List subject types. Returns a paginated list of the subject types defined for the organization.</td>
</tr>
<tr>
    <td><a href="#create_subject_type"><CopyableCode code="create_subject_type" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a subject type for the organization.</td>
</tr>
<tr>
    <td><a href="#patch_subject_type"><CopyableCode code="patch_subject_type" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-subject_type_id"><code>subject_type_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update mutable fields on a subject type. Only the fields present in the body are changed. Any subject type can be updated, including the organization's default one, but the is_default flag itself is read-only here: which subject type is the default cannot be changed through this endpoint.</td>
</tr>
<tr>
    <td><a href="#delete_subject_type"><CopyableCode code="delete_subject_type" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-subject_type_id"><code>subject_type_id</code></a></td>
    <td></td>
    <td>Delete a subject type. The record is soft-deleted and stops appearing in reads. The call is idempotent: deleting the same subject type again also returns 204. The organization's default subject type cannot be deleted; make another one the default first. A subject type that experiments, exposure SQL models, metric SQL models or protocols still reference cannot be deleted either; the refusal names the blockers.</td>
</tr>
<tr>
    <td><a href="#set_default_subject_type"><CopyableCode code="set_default_subject_type" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-subject_type_id"><code>subject_type_id</code></a></td>
    <td></td>
    <td>Make this subject type the organization's default. Experiment creation uses the default when the request names no subject type. Promoting one subject type demotes the previous default in the same transaction, so the organization always has exactly one. The call is idempotent: promoting the current default succeeds and changes nothing. There is no matching demote, because an organization cannot have no default; promote a different subject type instead.</td>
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
<tr id="parameter-subject_type_id">
    <td><CopyableCode code="subject_type_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the subject type.</td>
</tr>
<tr id="parameter-include">
    <td><CopyableCode code="include" /></td>
    <td><code>string</code></td>
    <td>Set to `counts` to add experiment_count, exposure_source_count, metric_sql_model_count and protocol_count to each subject type. Each costs an extra query, so they are omitted unless asked for.</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum number of results to return. Defaults to 25 when omitted, and is capped at 50 (larger values are clamped to 50). The response includes meta.page (with total) and pagination links.</td>
</tr>
<tr id="parameter-page[offset]">
    <td><CopyableCode code="page[offset]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of results to skip for pagination. Defaults to 0 when omitted.</td>
</tr>
<tr id="parameter-search">
    <td><CopyableCode code="search" /></td>
    <td><code>string</code></td>
    <td>Find subject types whose names contain the search text, regardless of case.</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort fields: name, created_at, or updated_at. Use a comma-separated list in priority order, for example name,-created_at. Prefix each field with `-` for descending. Defaults to created_at descending.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_subject_type"
    values={[
        { label: 'get_subject_type', value: 'get_subject_type' },
        { label: 'list_subject_types', value: 'list_subject_types' }
    ]}
>
<TabItem value="get_subject_type">

Get a subject type. Returns a single subject type by its ID for the organization.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_subject_types
WHERE subject_type_id = '{{ subject_type_id }}' -- required
AND include = '{{ include }}'
;
```
</TabItem>
<TabItem value="list_subject_types">

List subject types. Returns a paginated list of the subject types defined for the organization.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_subject_types
WHERE include = '{{ include }}'
AND page[limit] = '{{ page[limit] }}'
AND page[offset] = '{{ page[offset] }}'
AND search = '{{ search }}'
AND sort = '{{ sort }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_subject_type"
    values={[
        { label: 'create_subject_type', value: 'create_subject_type' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_subject_type">

Create a subject type for the organization.

```sql
INSERT INTO datadog.software_delivery.experiment_subject_types (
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
- name: experiment_subject_types
  props:
    - name: data
      description: |
        Subject type resource to create.
      value:
        attributes:
          migration_metadata: "{{ migration_metadata }}"
          name: "{{ name }}"
          product_analytics_attribute: "{{ product_analytics_attribute }}"
          warehouse_column_names:
            - "{{ warehouse_column_names }}"
        id: "{{ id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="patch_subject_type"
    values={[
        { label: 'patch_subject_type', value: 'patch_subject_type' }
    ]}
>
<TabItem value="patch_subject_type">

Update mutable fields on a subject type. Only the fields present in the body are changed. Any subject type can be updated, including the organization's default one, but the is_default flag itself is read-only here: which subject type is the default cannot be changed through this endpoint.

```sql
UPDATE datadog.software_delivery.experiment_subject_types
SET 
data = '{{ data }}'
WHERE 
subject_type_id = '{{ subject_type_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_subject_type"
    values={[
        { label: 'delete_subject_type', value: 'delete_subject_type' }
    ]}
>
<TabItem value="delete_subject_type">

Delete a subject type. The record is soft-deleted and stops appearing in reads. The call is idempotent: deleting the same subject type again also returns 204. The organization's default subject type cannot be deleted; make another one the default first. A subject type that experiments, exposure SQL models, metric SQL models or protocols still reference cannot be deleted either; the refusal names the blockers.

```sql
DELETE FROM datadog.software_delivery.experiment_subject_types
WHERE subject_type_id = '{{ subject_type_id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="set_default_subject_type"
    values={[
        { label: 'set_default_subject_type', value: 'set_default_subject_type' }
    ]}
>
<TabItem value="set_default_subject_type">

Make this subject type the organization's default. Experiment creation uses the default when the request names no subject type. Promoting one subject type demotes the previous default in the same transaction, so the organization always has exactly one. The call is idempotent: promoting the current default succeeds and changes nothing. There is no matching demote, because an organization cannot have no default; promote a different subject type instead.

```sql
EXEC datadog.software_delivery.experiment_subject_types.set_default_subject_type 
@subject_type_id='{{ subject_type_id }}' --required 
;
```
</TabItem>
</Tabs>
