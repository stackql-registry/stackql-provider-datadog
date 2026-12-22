--- 
title: experiment_metric_sql_models
hide_title: false
hide_table_of_contents: false
keywords:
  - experiment_metric_sql_models
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiment_metric_sql_models resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiment_metric_sql_models</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiment_metric_sql_models" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiment_metric_sql_models" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_metric_sqlmodel"
    values={[
        { label: 'get_metric_sqlmodel', value: 'get_metric_sqlmodel' },
        { label: 'list_metric_sqlmodels', value: 'list_metric_sqlmodels' }
    ]}
>
<TabItem value="get_metric_sqlmodel">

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
    <td>ID of the metric SQL model. (example: 550e8400-e29b-41d4-a716-446655440020)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Details of the metric SQL model.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Metric SQL models resource type. (metric-sql-models) (default: metric-sql-models, example: metric-sql-models)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_metric_sqlmodels">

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
    <td>ID of the metric SQL model. (example: 550e8400-e29b-41d4-a716-446655440020)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Details of the metric SQL model.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Metric SQL models resource type. (metric-sql-models) (default: metric-sql-models, example: metric-sql-models)</td>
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
    <td><a href="#get_metric_sqlmodel"><CopyableCode code="get_metric_sqlmodel" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-metric_sql_model_id"><code>metric_sql_model_id</code></a></td>
    <td><a href="#parameter-include"><code>include</code></a></td>
    <td>Get a metric SQL model. Returns a single model by its ID for the organization, including its subject types, measures and properties.</td>
</tr>
<tr>
    <td><a href="#list_metric_sqlmodels"><CopyableCode code="list_metric_sqlmodels" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-include"><code>include</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[offset]"><code>page[offset]</code></a>, <a href="#parameter-sort"><code>sort</code></a></td>
    <td>List metric SQL models. Returns a paginated list of the SQL models that metrics are defined on for the organization.</td>
</tr>
<tr>
    <td><a href="#create_metric_sqlmodel"><CopyableCode code="create_metric_sqlmodel" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a metric SQL model. Requires at least one subject type, whose subject_type_id must already exist for the organization (list them with GET /api/v2/experiments/subject-types). The model is created against the organization's warehouse connection, which is resolved server-side. Only customer-defined measures belong in measures. The response provides unique_subject_count_measure_id for each subject type and event_count_measure_id for use in metric aggregations. column_type is required for every measure and property. Certification is read-only and cannot be changed through this endpoint.</td>
</tr>
<tr>
    <td><a href="#update_metric_sqlmodel"><CopyableCode code="update_metric_sqlmodel" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-metric_sql_model_id"><code>metric_sql_model_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Replace a metric SQL model. This is a destructive full replace: subject types, customer-defined measures, and properties absent from the body are deleted, so send the complete set. Properties are matched by name; changing a property's column, type, or description preserves its ID. column_type is required for every measure and property. Removing a measure or property that an active metric references returns 409 Conflict. Server-generated IDs returned by GET are read-only and can be left in a replayed body. The response reports removals in meta.deleted_subject_types, meta.deleted_measures, and meta.deleted_properties. Certification is read-only. Certified models cannot be replaced through this endpoint.</td>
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
<tr id="parameter-metric_sql_model_id">
    <td><CopyableCode code="metric_sql_model_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the metric SQL model.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-include">
    <td><CopyableCode code="include" /></td>
    <td><code>array</code></td>
    <td>Optional fields to include. Repeat this parameter to request several fields. `counts` adds metric_count and experiment_count, which cost an extra aggregate query.</td>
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
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort field: name, created_at, updated_at, metric_count, or experiment_count. A single field only; a comma-separated list is rejected. Prefix with `-` for descending (for example, `-created_at`). Defaults to created_at descending.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_metric_sqlmodel"
    values={[
        { label: 'get_metric_sqlmodel', value: 'get_metric_sqlmodel' },
        { label: 'list_metric_sqlmodels', value: 'list_metric_sqlmodels' }
    ]}
>
<TabItem value="get_metric_sqlmodel">

Get a metric SQL model. Returns a single model by its ID for the organization, including its subject types, measures and properties.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_metric_sql_models
WHERE metric_sql_model_id = '{{ metric_sql_model_id }}' -- required
AND include = '{{ include }}'
;
```
</TabItem>
<TabItem value="list_metric_sqlmodels">

List metric SQL models. Returns a paginated list of the SQL models that metrics are defined on for the organization.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_metric_sql_models
WHERE include = '{{ include }}'
AND page[limit] = '{{ page[limit] }}'
AND page[offset] = '{{ page[offset] }}'
AND sort = '{{ sort }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_metric_sqlmodel"
    values={[
        { label: 'create_metric_sqlmodel', value: 'create_metric_sqlmodel' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_metric_sqlmodel">

Create a metric SQL model. Requires at least one subject type, whose subject_type_id must already exist for the organization (list them with GET /api/v2/experiments/subject-types). The model is created against the organization's warehouse connection, which is resolved server-side. Only customer-defined measures belong in measures. The response provides unique_subject_count_measure_id for each subject type and event_count_measure_id for use in metric aggregations. column_type is required for every measure and property. Certification is read-only and cannot be changed through this endpoint.

```sql
INSERT INTO datadog.software_delivery.experiment_metric_sql_models (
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
- name: experiment_metric_sql_models
  props:
    - name: data
      description: |
        Metric SQL model resource to create.
      value:
        attributes:
          date_partition_column: "{{ date_partition_column }}"
          description: "{{ description }}"
          measures:
            - column_name: "{{ column_name }}"
              column_type: "{{ column_type }}"
              description: "{{ description }}"
              migration_metadata: "{{ migration_metadata }}"
              name: "{{ name }}"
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
        id: "{{ id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_metric_sqlmodel"
    values={[
        { label: 'update_metric_sqlmodel', value: 'update_metric_sqlmodel' }
    ]}
>
<TabItem value="update_metric_sqlmodel">

Replace a metric SQL model. This is a destructive full replace: subject types, customer-defined measures, and properties absent from the body are deleted, so send the complete set. Properties are matched by name; changing a property's column, type, or description preserves its ID. column_type is required for every measure and property. Removing a measure or property that an active metric references returns 409 Conflict. Server-generated IDs returned by GET are read-only and can be left in a replayed body. The response reports removals in meta.deleted_subject_types, meta.deleted_measures, and meta.deleted_properties. Certification is read-only. Certified models cannot be replaced through this endpoint.

```sql
REPLACE datadog.software_delivery.experiment_metric_sql_models
SET 
data = '{{ data }}'
WHERE 
metric_sql_model_id = '{{ metric_sql_model_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data,
meta;
```
</TabItem>
</Tabs>
