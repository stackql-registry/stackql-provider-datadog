--- 
title: experiment_exposure_sql_models
hide_title: false
hide_table_of_contents: false
keywords:
  - experiment_exposure_sql_models
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiment_exposure_sql_models resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiment_exposure_sql_models</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiment_exposure_sql_models" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiment_exposure_sql_models" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_exposure_sqlmodel"
    values={[
        { label: 'get_exposure_sqlmodel', value: 'get_exposure_sqlmodel' },
        { label: 'list_exposure_sqlmodels', value: 'list_exposure_sqlmodels' }
    ]}
>
<TabItem value="get_exposure_sqlmodel">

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
    <td>Identifier of the exposure SQL model. (example: 550e8400-e29b-41d4-a716-446655440030)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Query and column mappings used to read experiment assignment data.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Exposure SQL models resource type. (exposure-sql-models) (default: exposure-sql-models, example: exposure-sql-models)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_exposure_sqlmodels">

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
    <td>Identifier of the exposure SQL model. (example: 550e8400-e29b-41d4-a716-446655440030)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Query and column mappings used to read experiment assignment data.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Exposure SQL models resource type. (exposure-sql-models) (default: exposure-sql-models, example: exposure-sql-models)</td>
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
    <td><a href="#get_exposure_sqlmodel"><CopyableCode code="get_exposure_sqlmodel" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-exposure_sql_model_id"><code>exposure_sql_model_id</code></a></td>
    <td><a href="#parameter-include"><code>include</code></a></td>
    <td>Get an exposure SQL model. Returns a single model by its ID for the organization, including its subject types and properties.</td>
</tr>
<tr>
    <td><a href="#list_exposure_sqlmodels"><CopyableCode code="list_exposure_sqlmodels" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-include"><code>include</code></a>, <a href="#parameter-include_archived"><code>include_archived</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[offset]"><code>page[offset]</code></a>, <a href="#parameter-search"><code>search</code></a>, <a href="#parameter-sort"><code>sort</code></a></td>
    <td>List exposure SQL models. Returns a paginated list of the SQL models that experiment exposures are read from for the organization. Models maintained by Datadog are not included: they cannot be modified and cannot be used as an experiment's assignment source.</td>
</tr>
<tr>
    <td><a href="#create_exposure_sqlmodel"><CopyableCode code="create_exposure_sqlmodel" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create an exposure SQL model. Requires at least one subject type. The warehouse connection is resolved from the organization, which has exactly one.</td>
</tr>
<tr>
    <td><a href="#update_exposure_sqlmodel"><CopyableCode code="update_exposure_sqlmodel" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-exposure_sql_model_id"><code>exposure_sql_model_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td><a href="#parameter-include"><code>include</code></a></td>
    <td>Replace an exposure SQL model. This is a full replacement and is destructive: any subject type or property not present in the body is deleted, and properties are matched on name, column_name and column_type together, so changing one of those replaces the property rather than editing it. Send the complete set you want to keep. Anything removed is listed under meta.removed_subject_type_ids and meta.removed_property_names in the response. The warehouse connection is not settable and is left as stored.</td>
</tr>
<tr>
    <td><a href="#archive_exposure_sqlmodel"><CopyableCode code="archive_exposure_sqlmodel" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-exposure_sql_model_id"><code>exposure_sql_model_id</code></a></td>
    <td></td>
    <td>Archive an exposure SQL model. Archived models are hidden from the default list and are no longer refreshed for new feature flags. Experiments already reading from the model keep working. Archiving is how a model that is in use by an experiment, and therefore cannot be deleted, is retired.</td>
</tr>
<tr>
    <td><a href="#unarchive_exposure_sqlmodel"><CopyableCode code="unarchive_exposure_sqlmodel" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-exposure_sql_model_id"><code>exposure_sql_model_id</code></a></td>
    <td></td>
    <td>Unarchive an exposure SQL model. Restores an archived model to the default list.</td>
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
<tr id="parameter-exposure_sql_model_id">
    <td><CopyableCode code="exposure_sql_model_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the exposure SQL model.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-include">
    <td><CopyableCode code="include" /></td>
    <td><code>array</code></td>
    <td>Optional fields to include. Repeat this parameter to request several fields. `counts` adds experiment_count to the updated model.</td>
</tr>
<tr id="parameter-include_archived">
    <td><CopyableCode code="include_archived" /></td>
    <td><code>boolean</code></td>
    <td>When `true`, archived models are included in the result. Defaults to `false`, so archived models are hidden.</td>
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
    <td>Find exposure SQL models whose names contain the search text, regardless of case.</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort field: `name`, `created_at`, or `updated_at`. Prefix with `-` for descending (for example, `-created_at`). Defaults to `created_at` descending.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_exposure_sqlmodel"
    values={[
        { label: 'get_exposure_sqlmodel', value: 'get_exposure_sqlmodel' },
        { label: 'list_exposure_sqlmodels', value: 'list_exposure_sqlmodels' }
    ]}
>
<TabItem value="get_exposure_sqlmodel">

Get an exposure SQL model. Returns a single model by its ID for the organization, including its subject types and properties.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_exposure_sql_models
WHERE exposure_sql_model_id = '{{ exposure_sql_model_id }}' -- required
AND include = '{{ include }}'
;
```
</TabItem>
<TabItem value="list_exposure_sqlmodels">

List exposure SQL models. Returns a paginated list of the SQL models that experiment exposures are read from for the organization. Models maintained by Datadog are not included: they cannot be modified and cannot be used as an experiment's assignment source.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_exposure_sql_models
WHERE include = '{{ include }}'
AND include_archived = '{{ include_archived }}'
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
    defaultValue="create_exposure_sqlmodel"
    values={[
        { label: 'create_exposure_sqlmodel', value: 'create_exposure_sqlmodel' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_exposure_sqlmodel">

Create an exposure SQL model. Requires at least one subject type. The warehouse connection is resolved from the organization, which has exactly one.

```sql
INSERT INTO datadog.software_delivery.experiment_exposure_sql_models (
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
- name: experiment_exposure_sql_models
  props:
    - name: data
      description: |
        Exposure SQL model resource to create.
      value:
        attributes:
          date_partition_column: "{{ date_partition_column }}"
          experiment_column: "{{ experiment_column }}"
          migration_metadata: "{{ migration_metadata }}"
          name: "{{ name }}"
          properties:
            - column_name: "{{ column_name }}"
              column_type: "{{ column_type }}"
              description: "{{ description }}"
              migration_metadata: "{{ migration_metadata }}"
              name: "{{ name }}"
          sql: "{{ sql }}"
          subject_types:
            - column_name: "{{ column_name }}"
              subject_type_id: "{{ subject_type_id }}"
          timestamp_column: "{{ timestamp_column }}"
          variant_column: "{{ variant_column }}"
        id: "{{ id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_exposure_sqlmodel"
    values={[
        { label: 'update_exposure_sqlmodel', value: 'update_exposure_sqlmodel' }
    ]}
>
<TabItem value="update_exposure_sqlmodel">

Replace an exposure SQL model. This is a full replacement and is destructive: any subject type or property not present in the body is deleted, and properties are matched on name, column_name and column_type together, so changing one of those replaces the property rather than editing it. Send the complete set you want to keep. Anything removed is listed under meta.removed_subject_type_ids and meta.removed_property_names in the response. The warehouse connection is not settable and is left as stored.

```sql
REPLACE datadog.software_delivery.experiment_exposure_sql_models
SET 
data = '{{ data }}'
WHERE 
exposure_sql_model_id = '{{ exposure_sql_model_id }}' --required
AND data = '{{ data }}' --required
AND include = '{{ include}}'
RETURNING
data,
meta;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="archive_exposure_sqlmodel"
    values={[
        { label: 'archive_exposure_sqlmodel', value: 'archive_exposure_sqlmodel' },
        { label: 'unarchive_exposure_sqlmodel', value: 'unarchive_exposure_sqlmodel' }
    ]}
>
<TabItem value="archive_exposure_sqlmodel">

Archive an exposure SQL model. Archived models are hidden from the default list and are no longer refreshed for new feature flags. Experiments already reading from the model keep working. Archiving is how a model that is in use by an experiment, and therefore cannot be deleted, is retired.

```sql
EXEC datadog.software_delivery.experiment_exposure_sql_models.archive_exposure_sqlmodel 
@exposure_sql_model_id='{{ exposure_sql_model_id }}' --required 
;
```
</TabItem>
<TabItem value="unarchive_exposure_sqlmodel">

Unarchive an exposure SQL model. Restores an archived model to the default list.

```sql
EXEC datadog.software_delivery.experiment_exposure_sql_models.unarchive_exposure_sqlmodel 
@exposure_sql_model_id='{{ exposure_sql_model_id }}' --required 
;
```
</TabItem>
</Tabs>
