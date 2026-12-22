--- 
title: experiment_metrics
hide_title: false
hide_table_of_contents: false
keywords:
  - experiment_metrics
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiment_metrics resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiment_metrics</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiment_metrics" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiment_metrics" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_metric"
    values={[
        { label: 'get_metric', value: 'get_metric' },
        { label: 'list_metrics', value: 'list_metrics' }
    ]}
>
<TabItem value="get_metric">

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
    <td>ID of the metric. (example: 550e8400-e29b-41d4-a716-446655440002)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Details of the metric.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The metric resource type. (metrics) (default: metrics, example: metrics)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_metrics">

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
    <td>ID of the metric. (example: 550e8400-e29b-41d4-a716-446655440002)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Details of the metric.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The metric resource type. (metrics) (default: metrics, example: metrics)</td>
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
    <td><a href="#get_metric"><CopyableCode code="get_metric" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-metric_id"><code>metric_id</code></a></td>
    <td><a href="#parameter-include"><code>include</code></a></td>
    <td>Get a metric. Returns a single experiment metric by its ID for the organization.</td>
</tr>
<tr>
    <td><a href="#list_metrics"><CopyableCode code="list_metrics" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-include"><code>include</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[offset]"><code>page[offset]</code></a>, <a href="#parameter-search"><code>search</code></a>, <a href="#parameter-sort"><code>sort</code></a></td>
    <td>List metrics. Returns a paginated list of the experiment metrics defined for the organization.</td>
</tr>
<tr>
    <td><a href="#create_metric"><CopyableCode code="create_metric" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a metric. The metric's type is derived from the aggregation shape: a numerator alone is SIMPLE, a numerator with a denominator is RATIO, and a percentile aggregation is PERCENTILE. Warehouse aggregations reference measures by UUID. Property filters use property_id or measure_id UUIDs returned by the same metric SQL model; every reference must belong to the aggregation's data source. The is_certified attribute is rejected. Certification cannot be changed through this endpoint.</td>
</tr>
<tr>
    <td><a href="#update_metric"><CopyableCode code="update_metric" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-metric_id"><code>metric_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a metric. Certified metrics are read-only through this endpoint. This is a partial update: every attribute is optional and an omitted attribute keeps its stored value, so a body carrying only the fields being changed is enough. `guardrail_cutoff_threshold` is nullable -- send null to clear it, omit it to leave it alone. Omitting the aggregation leaves the metric's definition untouched; supplying one replaces it wholesale, and the metric's type is re-derived from the shape supplied. Property filters use property_id or measure_id UUIDs from the aggregation's data source. Attributes that are computed rather than stored (short_id, metric_type, certified_at, experiment_count, created_at, updated_at) are rejected rather than ignored, so a body copied from GET must have them removed. The is_certified attribute is rejected. Certification cannot be changed through this endpoint.</td>
</tr>
<tr>
    <td><a href="#delete_metric"><CopyableCode code="delete_metric" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-metric_id"><code>metric_id</code></a></td>
    <td></td>
    <td>Delete a metric. Certified metrics are read-only through this endpoint. The record is soft-deleted and stops appearing in reads. A metric still referenced by an experiment cannot be deleted; detach it from those experiments first.</td>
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
<tr id="parameter-metric_id">
    <td><CopyableCode code="metric_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the metric.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-include">
    <td><CopyableCode code="include" /></td>
    <td><code>array</code></td>
    <td>Optional fields to include. Repeat this parameter to request several fields. `counts` adds experiment_count on each metric, which costs an extra aggregate query.</td>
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
    <td>Find metrics whose names contain the search text, regardless of case.</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort field: name, created_at, or updated_at. Prefix with `-` for descending (for example, `-created_at`). A single field only; a comma-separated list is rejected. Defaults to created_at descending.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_metric"
    values={[
        { label: 'get_metric', value: 'get_metric' },
        { label: 'list_metrics', value: 'list_metrics' }
    ]}
>
<TabItem value="get_metric">

Get a metric. Returns a single experiment metric by its ID for the organization.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_metrics
WHERE metric_id = '{{ metric_id }}' -- required
AND include = '{{ include }}'
;
```
</TabItem>
<TabItem value="list_metrics">

List metrics. Returns a paginated list of the experiment metrics defined for the organization.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_metrics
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
    defaultValue="create_metric"
    values={[
        { label: 'create_metric', value: 'create_metric' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_metric">

Create a metric. The metric's type is derived from the aggregation shape: a numerator alone is SIMPLE, a numerator with a denominator is RATIO, and a percentile aggregation is PERCENTILE. Warehouse aggregations reference measures by UUID. Property filters use property_id or measure_id UUIDs returned by the same metric SQL model; every reference must belong to the aggregation's data source. The is_certified attribute is rejected. Certification cannot be changed through this endpoint.

```sql
INSERT INTO datadog.software_delivery.experiment_metrics (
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
- name: experiment_metrics
  props:
    - name: data
      description: |
        Metric resource to create.
      value:
        attributes:
          data_source_type: "{{ data_source_type }}"
          denominator_aggregation:
            aging_threshold_days: {{ aging_threshold_days }}
            datadog_metric_measure:
              column_name: "{{ column_name }}"
              column_type: "{{ column_type }}"
              filters: "{{ filters }}"
              name: "{{ name }}"
              query: "{{ query }}"
              source_definition_filter: "{{ source_definition_filter }}"
              source_subtype: "{{ source_subtype }}"
              source_type: "{{ source_type }}"
            enable_aging_subject_filter: {{ enable_aging_subject_filter }}
            operation: "{{ operation }}"
            property_filters:
              - "{{ property_filters }}"
            threshold_aggregation_type: "{{ threshold_aggregation_type }}"
            threshold_breach_value: {{ threshold_breach_value }}
            threshold_comparison_operator: "{{ threshold_comparison_operator }}"
            threshold_timeframe_dimension: "{{ threshold_timeframe_dimension }}"
            threshold_timeframe_value: {{ threshold_timeframe_value }}
            timeframe_end_value: {{ timeframe_end_value }}
            timeframe_start_value: {{ timeframe_start_value }}
            timeframe_unit: "{{ timeframe_unit }}"
            warehouse_metric_measure:
              id: "{{ id }}"
            winsor_lower_fixed_value: {{ winsor_lower_fixed_value }}
            winsor_lower_percentile: {{ winsor_lower_percentile }}
            winsor_upper_fixed_value: {{ winsor_upper_fixed_value }}
            winsor_upper_percentile: {{ winsor_upper_percentile }}
            winsorization_strategy: "{{ winsorization_strategy }}"
          description: "{{ description }}"
          desired_change: "{{ desired_change }}"
          format_as_percent: {{ format_as_percent }}
          guardrail_cutoff_threshold: {{ guardrail_cutoff_threshold }}
          migration_metadata: "{{ migration_metadata }}"
          name: "{{ name }}"
          numerator_aggregation:
            aging_threshold_days: {{ aging_threshold_days }}
            datadog_metric_measure:
              column_name: "{{ column_name }}"
              column_type: "{{ column_type }}"
              filters: "{{ filters }}"
              name: "{{ name }}"
              query: "{{ query }}"
              source_definition_filter: "{{ source_definition_filter }}"
              source_subtype: "{{ source_subtype }}"
              source_type: "{{ source_type }}"
            enable_aging_subject_filter: {{ enable_aging_subject_filter }}
            operation: "{{ operation }}"
            property_filters:
              - "{{ property_filters }}"
            threshold_aggregation_type: "{{ threshold_aggregation_type }}"
            threshold_breach_value: {{ threshold_breach_value }}
            threshold_comparison_operator: "{{ threshold_comparison_operator }}"
            threshold_timeframe_dimension: "{{ threshold_timeframe_dimension }}"
            threshold_timeframe_value: {{ threshold_timeframe_value }}
            timeframe_end_value: {{ timeframe_end_value }}
            timeframe_start_value: {{ timeframe_start_value }}
            timeframe_unit: "{{ timeframe_unit }}"
            warehouse_metric_measure:
              id: "{{ id }}"
            winsor_lower_fixed_value: {{ winsor_lower_fixed_value }}
            winsor_lower_percentile: {{ winsor_lower_percentile }}
            winsor_upper_fixed_value: {{ winsor_upper_fixed_value }}
            winsor_upper_percentile: {{ winsor_upper_percentile }}
            winsorization_strategy: "{{ winsorization_strategy }}"
          percentile_aggregation:
            datadog_metric_measure:
              column_name: "{{ column_name }}"
              column_type: "{{ column_type }}"
              filters: "{{ filters }}"
              name: "{{ name }}"
              query: "{{ query }}"
              source_definition_filter: "{{ source_definition_filter }}"
              source_subtype: "{{ source_subtype }}"
              source_type: "{{ source_type }}"
            percentile: {{ percentile }}
            property_filters:
              - "{{ property_filters }}"
            warehouse_metric_measure:
              id: "{{ id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_metric"
    values={[
        { label: 'update_metric', value: 'update_metric' }
    ]}
>
<TabItem value="update_metric">

Update a metric. Certified metrics are read-only through this endpoint. This is a partial update: every attribute is optional and an omitted attribute keeps its stored value, so a body carrying only the fields being changed is enough. `guardrail_cutoff_threshold` is nullable -- send null to clear it, omit it to leave it alone. Omitting the aggregation leaves the metric's definition untouched; supplying one replaces it wholesale, and the metric's type is re-derived from the shape supplied. Property filters use property_id or measure_id UUIDs from the aggregation's data source. Attributes that are computed rather than stored (short_id, metric_type, certified_at, experiment_count, created_at, updated_at) are rejected rather than ignored, so a body copied from GET must have them removed. The is_certified attribute is rejected. Certification cannot be changed through this endpoint.

```sql
UPDATE datadog.software_delivery.experiment_metrics
SET 
data = '{{ data }}'
WHERE 
metric_id = '{{ metric_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_metric"
    values={[
        { label: 'delete_metric', value: 'delete_metric' }
    ]}
>
<TabItem value="delete_metric">

Delete a metric. Certified metrics are read-only through this endpoint. The record is soft-deleted and stops appearing in reads. A metric still referenced by an experiment cannot be deleted; detach it from those experiments first.

```sql
DELETE FROM datadog.software_delivery.experiment_metrics
WHERE metric_id = '{{ metric_id }}' --required
;
```
</TabItem>
</Tabs>
