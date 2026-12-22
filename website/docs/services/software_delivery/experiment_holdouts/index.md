--- 
title: experiment_holdouts
hide_title: false
hide_table_of_contents: false
keywords:
  - experiment_holdouts
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiment_holdouts resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiment_holdouts</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiment_holdouts" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiment_holdouts" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_holdout"
    values={[
        { label: 'get_holdout', value: 'get_holdout' },
        { label: 'list_experiment_holdouts', value: 'list_experiment_holdouts' },
        { label: 'list_holdouts', value: 'list_holdouts' }
    ]}
>
<TabItem value="get_holdout">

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
    <td>UUID of the holdout. (example: f1f2f3f4-0000-0000-0000-000000000000)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a holdout record.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Holdouts resource type. (holdouts) (default: holdouts, example: holdouts)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_experiment_holdouts">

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
    <td>Identifier of the holdout. (example: e1e2e3e4-0000-0000-0000-000000000000)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a holdout that the experiment is attached to.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Experiment holdout resource type. (experiment-holdouts) (default: experiment-holdouts, example: experiment-holdouts)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_holdouts">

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
    <td>UUID of the holdout. (example: f1f2f3f4-0000-0000-0000-000000000000)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a holdout record.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Holdouts resource type. (holdouts) (default: holdouts, example: holdouts)</td>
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
    <td><a href="#get_holdout"><CopyableCode code="get_holdout" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-holdout_id"><code>holdout_id</code></a></td>
    <td><a href="#parameter-include"><code>include</code></a></td>
    <td>Read the holdout identity, whether Datadog feature flags serve it, coverage type, current state, and inclusion&lt;br /&gt;and analysis windows.&lt;br /&gt;To read or change analysis settings and results, use the holdout analysis plan and phase results endpoints.&lt;br /&gt;With `include=configuration`, send `data.attributes.configuration` unchanged as PATCH `data.attributes`.&lt;br /&gt;It contains `decision_metrics` (omitted when none exist), `additional_metric_groups`, and `split_by_properties`.&lt;br /&gt;It does not contain the analysis plan. For an external holdout only, the include also returns the create-only&lt;br /&gt;`data.attributes.status_quo_weight` outside `configuration`. Without the include, both attributes are omitted.</td>
</tr>
<tr>
    <td><a href="#list_experiment_holdouts"><CopyableCode code="list_experiment_holdouts" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-experiment_id"><code>experiment_id</code></a></td>
    <td></td>
    <td>List the holdouts an experiment is attached to, in evaluation order: MANAGED holdouts first, starting with the GLOBAL holdout, followed by EXTERNAL holdouts. For a draft experiment, the response includes the GLOBAL holdout that the experiment would join if it started. The response excludes archived and deleted holdouts, and MANAGED holdouts past their analysis window. EXTERNAL holdouts are listed until they are archived. MANAGED holdouts are listed only for experiments that use a Datadog feature flag, because Datadog serves holdouts only through its flags. The order matches the experiment's `holdout_ids` attribute.</td>
</tr>
<tr>
    <td><a href="#list_holdouts"><CopyableCode code="list_holdouts" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-page[offset]"><code>page[offset]</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-search"><code>search</code></a>, <a href="#parameter-status"><code>status</code></a>, <a href="#parameter-uses_datadog_feature_flags"><code>uses_datadog_feature_flags</code></a>, <a href="#parameter-type"><code>type</code></a>, <a href="#parameter-subject_type_id"><code>subject_type_id</code></a>, <a href="#parameter-eligible_for_experiment_id"><code>eligible_for_experiment_id</code></a>, <a href="#parameter-sort"><code>sort</code></a></td>
    <td>List non-archived holdouts that the caller can view. Access checks apply before pagination, so `meta.page.total` counts only visible matches. Pass filters as top-level query parameters, not as `filter&#91;...&#93;` parameters. Repeat a multi-value filter to match any of its values.</td>
</tr>
<tr>
    <td><a href="#attach_experiment_holdout"><CopyableCode code="attach_experiment_holdout" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-experiment_id"><code>experiment_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Attach the eligible holdout identified by `data.id` to the experiment. Global coverage is computed, not explicitly attached.</td>
</tr>
<tr>
    <td><a href="#create_holdout"><CopyableCode code="create_holdout" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a holdout. `uses_datadog_feature_flags` defaults to `true`: Datadog serves the holdout through a&lt;br /&gt;Datadog feature flag. Supply `holdout_type` (`GLOBAL` or `SELECTIVE`). The inclusion window cannot start in&lt;br /&gt;the past. Set `uses_datadog_feature_flags` to `false` when your flagging system serves traffic and Datadog&lt;br /&gt;only analyzes the exposures. Omit `holdout_type`; supply `key`, `exposure_sql_model_id`, and&lt;br /&gt;`status_quo_weight` (greater than 0 and less than 1). An external holdout can describe a historical window.&lt;br /&gt;Warehouse-backed analysis requires external analysis to be enabled for the organization.&lt;br /&gt;&lt;br /&gt;Supply `name`, `subject_type_id`, `traffic_allocation`, `experiment_inclusion_start`,&lt;br /&gt;`experiment_inclusion_end`, `analysis_start`, and `analysis_end`. Inclusion must end at or before analysis&lt;br /&gt;starts. Each window must have a positive duration. Use `covered_experiment_ids` to seed selective or&lt;br /&gt;external holdouts. Global coverage is computed.&lt;br /&gt;&lt;br /&gt;Use `decision_metrics` entries with `metric_id` and `is_primary`; exactly one metric must be primary.&lt;br /&gt;`split_by_properties` entries use `column_name`, optional `name`, and `column_type` when the column is unknown.&lt;br /&gt;Omit split properties or supply an empty list for warehouse-backed holdouts.&lt;br /&gt;Optional `analysis_plan` accepts the settings of the holdout analysis-plan resource. Creation is not idempotent.</td>
</tr>
<tr>
    <td><a href="#update_holdout"><CopyableCode code="update_holdout" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-holdout_id"><code>holdout_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Change `name`, `decision_metrics`, `additional_metric_groups`, or `split_by_properties` atomically.&lt;br /&gt;Omitted values do not change. A supplied list replaces its contents. Metrics and split properties use the&lt;br /&gt;same entries as create. `data.id` must match `holdout_id`. Use the analysis-plan resource&lt;br /&gt;to change statistical settings.&lt;br /&gt;&lt;br /&gt;A successful `200` includes `meta.needs_pipeline_refresh`. If true, POST to `meta.refresh_endpoint`&lt;br /&gt;after the edits. PATCH does not start a run. A name-only change neither requests a run nor clears a refresh&lt;br /&gt;needed by an earlier edit. A server error can mean the change was saved. Use GET before you retry the write.</td>
</tr>
<tr>
    <td><a href="#update_experiment_holdout_order"><CopyableCode code="update_experiment_holdout_order" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-experiment_id"><code>experiment_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Set the holdout evaluation order on a draft experiment. Supply every active managed selective holdout once in `data.attributes.holdout_ids` on an `experiment-holdout-orders` resource without attaching or detaching holdouts. The caller needs view and edit access to the experiment and edit access to the affected holdouts. Returns visible memberships in their actual evaluation positions without renumbering after filtering.</td>
</tr>
<tr>
    <td><a href="#detach_experiment_holdout"><CopyableCode code="detach_experiment_holdout" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-experiment_id"><code>experiment_id</code></a>, <a href="#parameter-holdout_id"><code>holdout_id</code></a></td>
    <td></td>
    <td>Remove the named membership, including a draft global opt-out. Does not delete the holdout.</td>
</tr>
<tr>
    <td><a href="#delete_holdout"><CopyableCode code="delete_holdout" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-holdout_id"><code>holdout_id</code></a></td>
    <td></td>
    <td>Delete the holdout and its analysis experiments, not the experiments it covered. Traffic and approval guards still apply.</td>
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
<tr id="parameter-experiment_id">
    <td><CopyableCode code="experiment_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the experiment.</td>
</tr>
<tr id="parameter-holdout_id">
    <td><CopyableCode code="holdout_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the holdout.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-eligible_for_experiment_id">
    <td><CopyableCode code="eligible_for_experiment_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Return holdouts eligible for this experiment UUID. Requires view access to the experiment.</td>
</tr>
<tr id="parameter-include">
    <td><CopyableCode code="include" /></td>
    <td><code>string</code></td>
    <td>Include writable configuration. Requires view access to the primary analysis and its configured metrics.</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum number of visible rows to return. Defaults to 25 when omitted, and values greater than 50 are capped at 50. The response includes `meta.page` (with `total`) and pagination links.</td>
</tr>
<tr id="parameter-page[offset]">
    <td><CopyableCode code="page[offset]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of visible rows to skip for pagination. Defaults to 0 when omitted.</td>
</tr>
<tr id="parameter-search">
    <td><CopyableCode code="search" /></td>
    <td><code>string</code></td>
    <td>Match a substring of the holdout name, ignoring case.</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort by one of `name`, `state`, `subject_type`, `timeframe`, `type`, or `traffic_allocation`. Prefix the field with `-` for descending order.</td>
</tr>
<tr id="parameter-status">
    <td><CopyableCode code="status" /></td>
    <td><code>array</code></td>
    <td>Filter by holdout lifecycle status. Repeat this parameter to match any supplied status.</td>
</tr>
<tr id="parameter-subject_type_id">
    <td><CopyableCode code="subject_type_id" /></td>
    <td><code>array</code></td>
    <td>Filter by subject type UUID. Repeat this parameter to match any supplied subject type.</td>
</tr>
<tr id="parameter-type">
    <td><CopyableCode code="type" /></td>
    <td><code>array</code></td>
    <td>Filter managed holdouts by coverage type (`GLOBAL` or `SELECTIVE`). Repeat this parameter to match any supplied type.</td>
</tr>
<tr id="parameter-uses_datadog_feature_flags">
    <td><CopyableCode code="uses_datadog_feature_flags" /></td>
    <td><code>boolean</code></td>
    <td>Filter by whether Datadog serves the holdout through its feature flags (`true` for Datadog-served holdouts, `false` for holdouts served by your own flagging system).</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_holdout"
    values={[
        { label: 'get_holdout', value: 'get_holdout' },
        { label: 'list_experiment_holdouts', value: 'list_experiment_holdouts' },
        { label: 'list_holdouts', value: 'list_holdouts' }
    ]}
>
<TabItem value="get_holdout">

Read the holdout identity, whether Datadog feature flags serve it, coverage type, current state, and inclusion&lt;br /&gt;and analysis windows.&lt;br /&gt;To read or change analysis settings and results, use the holdout analysis plan and phase results endpoints.&lt;br /&gt;With `include=configuration`, send `data.attributes.configuration` unchanged as PATCH `data.attributes`.&lt;br /&gt;It contains `decision_metrics` (omitted when none exist), `additional_metric_groups`, and `split_by_properties`.&lt;br /&gt;It does not contain the analysis plan. For an external holdout only, the include also returns the create-only&lt;br /&gt;`data.attributes.status_quo_weight` outside `configuration`. Without the include, both attributes are omitted.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_holdouts
WHERE holdout_id = '{{ holdout_id }}' -- required
AND include = '{{ include }}'
;
```
</TabItem>
<TabItem value="list_experiment_holdouts">

List the holdouts an experiment is attached to, in evaluation order: MANAGED holdouts first, starting with the GLOBAL holdout, followed by EXTERNAL holdouts. For a draft experiment, the response includes the GLOBAL holdout that the experiment would join if it started. The response excludes archived and deleted holdouts, and MANAGED holdouts past their analysis window. EXTERNAL holdouts are listed until they are archived. MANAGED holdouts are listed only for experiments that use a Datadog feature flag, because Datadog serves holdouts only through its flags. The order matches the experiment's `holdout_ids` attribute.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_holdouts
WHERE experiment_id = '{{ experiment_id }}' -- required
;
```
</TabItem>
<TabItem value="list_holdouts">

List non-archived holdouts that the caller can view. Access checks apply before pagination, so `meta.page.total` counts only visible matches. Pass filters as top-level query parameters, not as `filter[...]` parameters. Repeat a multi-value filter to match any of its values.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_holdouts
WHERE page[offset] = '{{ page[offset] }}'
AND page[limit] = '{{ page[limit] }}'
AND search = '{{ search }}'
AND status = '{{ status }}'
AND uses_datadog_feature_flags = '{{ uses_datadog_feature_flags }}'
AND type = '{{ type }}'
AND subject_type_id = '{{ subject_type_id }}'
AND eligible_for_experiment_id = '{{ eligible_for_experiment_id }}'
AND sort = '{{ sort }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="attach_experiment_holdout"
    values={[
        { label: 'attach_experiment_holdout', value: 'attach_experiment_holdout' },
        { label: 'create_holdout', value: 'create_holdout' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="attach_experiment_holdout">

Attach the eligible holdout identified by `data.id` to the experiment. Global coverage is computed, not explicitly attached.

```sql
INSERT INTO datadog.software_delivery.experiment_holdouts (
data,
experiment_id
)
SELECT 
'{{ data }}' /* required */,
'{{ experiment_id }}'
;
```
</TabItem>
<TabItem value="create_holdout">

Create a holdout. `uses_datadog_feature_flags` defaults to `true`: Datadog serves the holdout through a&lt;br /&gt;Datadog feature flag. Supply `holdout_type` (`GLOBAL` or `SELECTIVE`). The inclusion window cannot start in&lt;br /&gt;the past. Set `uses_datadog_feature_flags` to `false` when your flagging system serves traffic and Datadog&lt;br /&gt;only analyzes the exposures. Omit `holdout_type`; supply `key`, `exposure_sql_model_id`, and&lt;br /&gt;`status_quo_weight` (greater than 0 and less than 1). An external holdout can describe a historical window.&lt;br /&gt;Warehouse-backed analysis requires external analysis to be enabled for the organization.&lt;br /&gt;&lt;br /&gt;Supply `name`, `subject_type_id`, `traffic_allocation`, `experiment_inclusion_start`,&lt;br /&gt;`experiment_inclusion_end`, `analysis_start`, and `analysis_end`. Inclusion must end at or before analysis&lt;br /&gt;starts. Each window must have a positive duration. Use `covered_experiment_ids` to seed selective or&lt;br /&gt;external holdouts. Global coverage is computed.&lt;br /&gt;&lt;br /&gt;Use `decision_metrics` entries with `metric_id` and `is_primary`; exactly one metric must be primary.&lt;br /&gt;`split_by_properties` entries use `column_name`, optional `name`, and `column_type` when the column is unknown.&lt;br /&gt;Omit split properties or supply an empty list for warehouse-backed holdouts.&lt;br /&gt;Optional `analysis_plan` accepts the settings of the holdout analysis-plan resource. Creation is not idempotent.

```sql
INSERT INTO datadog.software_delivery.experiment_holdouts (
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
- name: experiment_holdouts
  props:
    - name: experiment_id
      value: "{{ experiment_id }}"
      description: Required parameter for the experiment_holdouts resource.
    - name: data
      description: |
        Holdout creation resource object.
      value:
        attributes:
          analysis_end: "{{ analysis_end }}"
          analysis_plan:
            bayesian_prior:
              degrees_of_freedom: {{ degrees_of_freedom }}
              standard_deviation: {{ standard_deviation }}
            confidence_interval_method: "{{ confidence_interval_method }}"
            confidence_level: {{ confidence_level }}
            is_cuped_enabled: {{ is_cuped_enabled }}
            is_multiple_testing_correction_enabled: {{ is_multiple_testing_correction_enabled }}
            preferential_bonferroni_primary_metric_weight: {{ preferential_bonferroni_primary_metric_weight }}
          analysis_start: "{{ analysis_start }}"
          covered_experiment_ids:
            - "{{ covered_experiment_ids }}"
          decision_metrics:
            - is_primary: {{ is_primary }}
              metric_id: "{{ metric_id }}"
          experiment_inclusion_end: "{{ experiment_inclusion_end }}"
          experiment_inclusion_start: "{{ experiment_inclusion_start }}"
          exposure_sql_model_id: "{{ exposure_sql_model_id }}"
          holdout_type: "{{ holdout_type }}"
          name: "{{ name }}"
          split_by_properties:
            - column_name: "{{ column_name }}"
              column_type: "{{ column_type }}"
              name: "{{ name }}"
          subject_type_id: "{{ subject_type_id }}"
          traffic_allocation: {{ traffic_allocation }}
          uses_datadog_feature_flags: {{ uses_datadog_feature_flags }}
          key: "{{ key }}"
          status_quo_weight: {{ status_quo_weight }}
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_holdout"
    values={[
        { label: 'update_holdout', value: 'update_holdout' }
    ]}
>
<TabItem value="update_holdout">

Change `name`, `decision_metrics`, `additional_metric_groups`, or `split_by_properties` atomically.&lt;br /&gt;Omitted values do not change. A supplied list replaces its contents. Metrics and split properties use the&lt;br /&gt;same entries as create. `data.id` must match `holdout_id`. Use the analysis-plan resource&lt;br /&gt;to change statistical settings.&lt;br /&gt;&lt;br /&gt;A successful `200` includes `meta.needs_pipeline_refresh`. If true, POST to `meta.refresh_endpoint`&lt;br /&gt;after the edits. PATCH does not start a run. A name-only change neither requests a run nor clears a refresh&lt;br /&gt;needed by an earlier edit. A server error can mean the change was saved. Use GET before you retry the write.

```sql
UPDATE datadog.software_delivery.experiment_holdouts
SET 
data = '{{ data }}'
WHERE 
holdout_id = '{{ holdout_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data,
meta;
```
</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_experiment_holdout_order"
    values={[
        { label: 'update_experiment_holdout_order', value: 'update_experiment_holdout_order' }
    ]}
>
<TabItem value="update_experiment_holdout_order">

Set the holdout evaluation order on a draft experiment. Supply every active managed selective holdout once in `data.attributes.holdout_ids` on an `experiment-holdout-orders` resource without attaching or detaching holdouts. The caller needs view and edit access to the experiment and edit access to the affected holdouts. Returns visible memberships in their actual evaluation positions without renumbering after filtering.

```sql
REPLACE datadog.software_delivery.experiment_holdouts
SET 
data = '{{ data }}'
WHERE 
experiment_id = '{{ experiment_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="detach_experiment_holdout"
    values={[
        { label: 'detach_experiment_holdout', value: 'detach_experiment_holdout' },
        { label: 'delete_holdout', value: 'delete_holdout' }
    ]}
>
<TabItem value="detach_experiment_holdout">

Remove the named membership, including a draft global opt-out. Does not delete the holdout.

```sql
DELETE FROM datadog.software_delivery.experiment_holdouts
WHERE experiment_id = '{{ experiment_id }}' --required
AND holdout_id = '{{ holdout_id }}' --required
;
```
</TabItem>
<TabItem value="delete_holdout">

Delete the holdout and its analysis experiments, not the experiments it covered. Traffic and approval guards still apply.

```sql
DELETE FROM datadog.software_delivery.experiment_holdouts
WHERE holdout_id = '{{ holdout_id }}' --required
;
```
</TabItem>
</Tabs>
