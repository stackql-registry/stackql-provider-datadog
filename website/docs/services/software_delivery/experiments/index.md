--- 
title: experiments
hide_title: false
hide_table_of_contents: false
keywords:
  - experiments
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiments resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiments</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiments" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiments" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_experiment"
    values={[
        { label: 'get_experiment', value: 'get_experiment' },
        { label: 'list_experiments', value: 'list_experiments' }
    ]}
>
<TabItem value="get_experiment">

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
    <td>Identifier of the experiment. (example: 550e8400-e29b-41d4-a716-446655440000)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Details of the experiment.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Experiments resource type. (experiments) (default: experiments, example: experiments)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_experiments">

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
    <td>Identifier of the experiment. (example: 550e8400-e29b-41d4-a716-446655440000)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Summary fields for an experiment returned in a list.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Experiments resource type. (experiments) (default: experiments, example: experiments)</td>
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
    <td><a href="#get_experiment"><CopyableCode code="get_experiment" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-experiment_id"><code>experiment_id</code></a></td>
    <td></td>
    <td>Get a complete experiment by ID. The response includes structured metadata, related links, and, when a complete setup exists, decision metrics, variants, `warehouse_exposure_configuration`, `datadog_flag_configuration`, STATIC or STEPS traffic exposure, and assignment and event dates. STEPS describes the configured plan rather than wall-clock history; Datadog step durations exclude pauses. The list endpoint omits these setup details.</td>
</tr>
<tr>
    <td><a href="#list_experiments"><CopyableCode code="list_experiments" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-concluded_since"><code>concluded_since</code></a>, <a href="#parameter-created_since"><code>created_since</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[offset]"><code>page[offset]</code></a>, <a href="#parameter-protocol_id"><code>protocol_id</code></a>, <a href="#parameter-results_updated_before"><code>results_updated_before</code></a>, <a href="#parameter-results_updated_since"><code>results_updated_since</code></a>, <a href="#parameter-search"><code>search</code></a>, <a href="#parameter-sort"><code>sort</code></a>, <a href="#parameter-status"><code>status</code></a>, <a href="#parameter-tags"><code>tags</code></a></td>
    <td>List experiments. Returns a paginated list of experiments and their structured metadata for the organization. Supports filtering and pagination. Use Get experiment for variants, decision metrics, traffic exposure, and assignment configuration.</td>
</tr>
<tr>
    <td><a href="#create_experiment"><CopyableCode code="create_experiment" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a draft experiment. `name` is required. `structured_metadata` identifies each metadata field by `field_key`; use `freetext_value` for free-text fields and `enum_values` for enum fields. When this attribute is present, the request must include a value for every required metadata field. When `protocol_id` is present, the published protocol supplies the subject type, decision metrics, analysis-plan defaults, and configuration and enforcement baselines. The request may also include hypothesis, tags, teams, related links, and assignment or event date overrides that satisfy the protocol's duration rules; omit subject_type_id, decision_metrics, variants, warehouse_exposure_configuration, datadog_flag_configuration, traffic_exposure, split_by_properties, and structured_metadata. The protocol association cannot be changed after creation. Without `protocol_id`, a complete Warehouse or Datadog configuration saves the experiment and its configuration in one transaction. For Datadog flag configuration, send `name`, `subject_type_id`, `decision_metrics`, `variants`, `traffic_exposure`, `assignments_start_date`, `assignments_end_date`, `events_start_date`, and `events_end_date`. The four date fields can be null. Inside `datadog_flag_configuration`, send `feature_flag_id`, `environment_id`, `targeting_rules`, and `entry_point`. Use `targeting_rules: &#91;&#93;` and `entry_point: null` when unused. This creates one saved draft allocation that does not serve traffic. Omit all configuration fields to create an experiment without an allocation. This endpoint is not idempotent.</td>
</tr>
<tr>
    <td><a href="#patch_experiment"><CopyableCode code="patch_experiment" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-experiment_id"><code>experiment_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update mutable experiment fields. State and protocol restrictions apply.&lt;br /&gt;&lt;br /&gt;**PATCH behavior**&lt;br /&gt;&lt;br /&gt;- Omitted fields stay unchanged, including fields inside `datadog_flag_configuration`.&lt;br /&gt;- Supplied `tags`, `teams`, `related_links`, `decision_metrics`, and `variants` replace their stored lists.&lt;br /&gt;- Validation can return several field errors before saving any changes. The response is HTTP 400 if any error&lt;br /&gt;  concerns invalid input. It is HTTP 409 if all errors concern state or protocol conflicts.&lt;br /&gt;&lt;br /&gt;**Result refreshes**&lt;br /&gt;&lt;br /&gt;This endpoint does not start a pipeline run. `meta.needs_pipeline_refresh` states whether the edit requires a&lt;br /&gt;run. When true, POST to `meta.refresh_endpoint` after finishing your edits. Its `full_refresh` query parameter&lt;br /&gt;selects the run type.&lt;br /&gt;&lt;br /&gt;Keep refresh requirements across edits. A later false value does not clear an earlier requirement. Any&lt;br /&gt;`full_refresh=true` requirement takes priority.&lt;br /&gt;&lt;br /&gt;After start, STATIC and STEPS exposure changes for warehouse experiments without a Datadog flag attempt to&lt;br /&gt;recalculate stored results. Changes to decision metrics or the control variant also attempt recalculation when&lt;br /&gt;results exist. If stored data is insufficient or recalculation fails, the edit stays saved and&lt;br /&gt;`meta.needs_pipeline_refresh` is true.&lt;br /&gt;&lt;br /&gt;**Exposure rules**&lt;br /&gt;&lt;br /&gt;- Draft experiments can replace the full STATIC or STEPS plan through `traffic_exposure`.&lt;br /&gt;- Warehouse steps start at `assignments_start_date` and can have different durations.&lt;br /&gt;- Running warehouse experiments can replace step fractions, durations, and exposure mode. Retained variant&lt;br /&gt;  weights cannot change through this API. You can send unchanged values again.&lt;br /&gt;- After a warehouse experiment ends, configuration replacement supports only STATIC fraction changes.&lt;br /&gt;- New Datadog plans have at most five steps. The first fraction must be positive. All steps except the last&lt;br /&gt;  have equal durations. Durations exclude pauses.&lt;br /&gt;- The last step has a null duration. Its fraction stays in effect until assignment ends.&lt;br /&gt;- After start, use the experiment UI to change traffic exposure for experiments linked to a Datadog flag.&lt;br /&gt;&lt;br /&gt;**Metadata**&lt;br /&gt;&lt;br /&gt;`structured_metadata` updates fields by `field_key`. Use `freetext_value: ""` or `enum_values: &#91;&#93;` to clear an&lt;br /&gt;optional field. Omitted fields stay unchanged. A null or empty `structured_metadata` attribute makes no&lt;br /&gt;change.&lt;br /&gt;&lt;br /&gt;**Flag changes**&lt;br /&gt;&lt;br /&gt;Before start, a Datadog update creates or edits the saved draft allocation. To add or replace a flag, send&lt;br /&gt;`variants` and `traffic_exposure`. Inside `datadog_flag_configuration`, send `feature_flag_id`,&lt;br /&gt;`environment_id`, `targeting_rules`, and `entry_point`. Use `targeting_rules: &#91;&#93;` and `entry_point: null` when&lt;br /&gt;unused.&lt;br /&gt;&lt;br /&gt;To replace a flag, also set `reset_on_feature_flag_change: true` inside that object. The server deletes the&lt;br /&gt;old draft and creates a new one in the same transaction. The response includes a&lt;br /&gt;`datadog_flag_configuration_reset` warning in `meta.warnings`.&lt;br /&gt;&lt;br /&gt;Set `datadog_flag_configuration: null` to delete the draft allocation. This also clears the experiment's flag&lt;br /&gt;association, variants, assignment sources, and entry point. The experiment remains.&lt;br /&gt;&lt;br /&gt;Flag replacement and removal require a draft experiment without warehouse exposure. These actions do not&lt;br /&gt;convert hybrid experiments.</td>
</tr>
<tr>
    <td><a href="#delete_experiment"><CopyableCode code="delete_experiment" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-experiment_id"><code>experiment_id</code></a></td>
    <td></td>
    <td>Delete an experiment and its linked feature flag allocations in one database transaction. After deletion, the experiment is no longer returned by the API. If the transaction fails, neither the experiment nor its allocations are deleted. Deleting an experiment cannot be undone.</td>
</tr>
<tr>
    <td><a href="#cancel_experiment"><CopyableCode code="cancel_experiment" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-experiment_id"><code>experiment_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Cancel an experiment, ending it without a winning variant. The experiment moves to CANCELLED status, the&lt;br /&gt;supplied reason is recorded in its conclusion as the decision reason, and the experiment is unlinked from the&lt;br /&gt;feature flag allocations that exposed it, which stops its exposure. An experiment that has already completed&lt;br /&gt;its rollout, had its code removed, or been canceled cannot be canceled again. Canceling is not reversible: an&lt;br /&gt;experiment cannot be returned to a running state afterward. It is also not idempotent: canceling an&lt;br /&gt;already-canceled experiment returns 409, so a retry after a timeout cannot be distinguished from a&lt;br /&gt;cancellation made by someone else.</td>
</tr>
<tr>
    <td><a href="#conclude_experiment"><CopyableCode code="conclude_experiment" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-experiment_id"><code>experiment_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Conclude an experiment on a winning variant. The experiment moves to DECISION_MADE status, the outcome is recorded in its conclusion, and for a flag-backed experiment the winning variant is rolled out to 100% of the linked feature flag allocation. `decision_variant_key` must match a variant in the experiment. Only an experiment that is currently running or ready for a decision can be concluded. Concluding is not reversible and is not idempotent: concluding an already-concluded experiment returns 409.</td>
</tr>
<tr>
    <td><a href="#start_experiment"><CopyableCode code="start_experiment" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-experiment_id"><code>experiment_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Start an experiment. The experiment is started exactly as it is configured; this endpoint accepts no attributes, and a request body carrying any is rejected rather than ignored. Set the run window, duration, or variants with PATCH /api/v2/experiments/&#123;experiment_id&#125; before starting. An unconfigured draft returns HTTP 409. Configure either warehouse_exposure_configuration or datadog_flag_configuration, plus the required experiment fields, before starting. Start validation errors can include meta.configuration_pointer to identify a field on the experiment to correct. For a flag-backed experiment this enables the linked feature flag's environment, clears any stored variant override on it, and starts the allocation's rollout. The request is idempotent: an experiment that is already running or ready for a decision still returns 204, so a retry after a timeout is safe. One exception: an experiment scheduled to start is accepted only when it is backed by your own feature flag; a Datadog-flag experiment in that state returns 409 because its stored state and flag allocation disagree. Cancel and conclude are not idempotent and return 409 when repeated.</td>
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
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-concluded_since">
    <td><CopyableCode code="concluded_since" /></td>
    <td><code>string (date-time)</code></td>
    <td>Return only experiments concluded at or after this RFC3339 timestamp. Inclusive, and excludes experiments that have not concluded.</td>
</tr>
<tr id="parameter-created_since">
    <td><CopyableCode code="created_since" /></td>
    <td><code>string (date-time)</code></td>
    <td>Return only experiments created at or after this RFC3339 timestamp. Inclusive.</td>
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
<tr id="parameter-protocol_id">
    <td><CopyableCode code="protocol_id" /></td>
    <td><code>array</code></td>
    <td>Filter by protocol UUID. Repeat this parameter to supply several IDs. An experiment matches if it uses any listed protocol.</td>
</tr>
<tr id="parameter-results_updated_before">
    <td><CopyableCode code="results_updated_before" /></td>
    <td><code>string (date-time)</code></td>
    <td>Return only experiments whose results_last_updated is before this RFC3339 timestamp. results_last_updated is the later of the latest successful run completion and the latest stored result refresh. Exclusive, and excludes experiments without successful results.</td>
</tr>
<tr id="parameter-results_updated_since">
    <td><CopyableCode code="results_updated_since" /></td>
    <td><code>string (date-time)</code></td>
    <td>Return only experiments whose results_last_updated is at or after this RFC3339 timestamp. results_last_updated is the later of the latest successful run completion and the latest stored result refresh. Inclusive, and excludes experiments without successful results. This filter does not include all metadata edits or deletions.</td>
</tr>
<tr id="parameter-search">
    <td><CopyableCode code="search" /></td>
    <td><code>string</code></td>
    <td>Find experiments whose names contain the search text, regardless of case.</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort fields: name, created_at, or updated_at. Use a comma-separated list in priority order, for example name,-created_at. Prefix each field with `-` for descending. Defaults to created_at descending.</td>
</tr>
<tr id="parameter-status">
    <td><CopyableCode code="status" /></td>
    <td><code>array</code></td>
    <td>Filter by experiment status. Accepted values are DRAFT, SCHEDULED, IN_PROGRESS, READY_FOR_DECISION, DECISION_MADE, and CANCELLED. Repeat this parameter to select several statuses, for example `status=IN_PROGRESS&status=READY_FOR_DECISION`.</td>
</tr>
<tr id="parameter-tags">
    <td><CopyableCode code="tags" /></td>
    <td><code>array</code></td>
    <td>Filter by tag name. Repeat this parameter to supply several tags. An experiment matches if it has at least one listed tag.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_experiment"
    values={[
        { label: 'get_experiment', value: 'get_experiment' },
        { label: 'list_experiments', value: 'list_experiments' }
    ]}
>
<TabItem value="get_experiment">

Get a complete experiment by ID. The response includes structured metadata, related links, and, when a complete setup exists, decision metrics, variants, `warehouse_exposure_configuration`, `datadog_flag_configuration`, STATIC or STEPS traffic exposure, and assignment and event dates. STEPS describes the configured plan rather than wall-clock history; Datadog step durations exclude pauses. The list endpoint omits these setup details.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiments
WHERE experiment_id = '{{ experiment_id }}' -- required
;
```
</TabItem>
<TabItem value="list_experiments">

List experiments. Returns a paginated list of experiments and their structured metadata for the organization. Supports filtering and pagination. Use Get experiment for variants, decision metrics, traffic exposure, and assignment configuration.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiments
WHERE concluded_since = '{{ concluded_since }}'
AND created_since = '{{ created_since }}'
AND page[limit] = '{{ page[limit] }}'
AND page[offset] = '{{ page[offset] }}'
AND protocol_id = '{{ protocol_id }}'
AND results_updated_before = '{{ results_updated_before }}'
AND results_updated_since = '{{ results_updated_since }}'
AND search = '{{ search }}'
AND sort = '{{ sort }}'
AND status = '{{ status }}'
AND tags = '{{ tags }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_experiment"
    values={[
        { label: 'create_experiment', value: 'create_experiment' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_experiment">

Create a draft experiment. `name` is required. `structured_metadata` identifies each metadata field by `field_key`; use `freetext_value` for free-text fields and `enum_values` for enum fields. When this attribute is present, the request must include a value for every required metadata field. When `protocol_id` is present, the published protocol supplies the subject type, decision metrics, analysis-plan defaults, and configuration and enforcement baselines. The request may also include hypothesis, tags, teams, related links, and assignment or event date overrides that satisfy the protocol's duration rules; omit subject_type_id, decision_metrics, variants, warehouse_exposure_configuration, datadog_flag_configuration, traffic_exposure, split_by_properties, and structured_metadata. The protocol association cannot be changed after creation. Without `protocol_id`, a complete Warehouse or Datadog configuration saves the experiment and its configuration in one transaction. For Datadog flag configuration, send `name`, `subject_type_id`, `decision_metrics`, `variants`, `traffic_exposure`, `assignments_start_date`, `assignments_end_date`, `events_start_date`, and `events_end_date`. The four date fields can be null. Inside `datadog_flag_configuration`, send `feature_flag_id`, `environment_id`, `targeting_rules`, and `entry_point`. Use `targeting_rules: []` and `entry_point: null` when unused. This creates one saved draft allocation that does not serve traffic. Omit all configuration fields to create an experiment without an allocation. This endpoint is not idempotent.

```sql
INSERT INTO datadog.software_delivery.experiments (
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
- name: experiments
  props:
    - name: data
      description: |
        Experiment resource to create.
      value:
        attributes:
          assignments_end_date: "{{ assignments_end_date }}"
          assignments_start_date: "{{ assignments_start_date }}"
          datadog_flag_configuration:
            entry_point:
              filters:
                - "{{ filters }}"
              measure_id: "{{ measure_id }}"
            environment_id: "{{ environment_id }}"
            feature_flag_id: "{{ feature_flag_id }}"
            reset_on_feature_flag_change: {{ reset_on_feature_flag_change }}
            targeting_rules:
              - conditions: "{{ conditions }}"
          decision_metrics:
            - is_primary: {{ is_primary }}
              metric_id: "{{ metric_id }}"
          events_end_date: "{{ events_end_date }}"
          events_start_date: "{{ events_start_date }}"
          hypothesis: "{{ hypothesis }}"
          migration_metadata: "{{ migration_metadata }}"
          name: "{{ name }}"
          protocol_id: "{{ protocol_id }}"
          related_links:
            - id: "{{ id }}"
              title: "{{ title }}"
              url: "{{ url }}"
          split_by_properties:
            - column_name: "{{ column_name }}"
              column_type: "{{ column_type }}"
              name: "{{ name }}"
          structured_metadata:
            - enum_values: "{{ enum_values }}"
              field_key: "{{ field_key }}"
              freetext_value: "{{ freetext_value }}"
          subject_type_id: "{{ subject_type_id }}"
          summary: "{{ summary }}"
          tags:
            - "{{ tags }}"
          teams:
            - "{{ teams }}"
          traffic_exposure:
            fraction: {{ fraction }}
            mode: "{{ mode }}"
            steps:
              - duration_ms: {{ duration_ms }}
                fraction: {{ fraction }}
          variants:
            - feature_flag_variant_id: "{{ feature_flag_variant_id }}"
              is_active: {{ is_active }}
              is_control: {{ is_control }}
              key: "{{ key }}"
              name: "{{ name }}"
              weight: {{ weight }}
          warehouse_exposure_configuration:
            entry_point:
              filters:
                - operation: "{{ operation }}"
                  property_id: "{{ property_id }}"
                  values: "{{ values }}"
              measure_id: "{{ measure_id }}"
            experiment_key: "{{ experiment_key }}"
            exposure_sql_model_id: "{{ exposure_sql_model_id }}"
        id: "{{ id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="patch_experiment"
    values={[
        { label: 'patch_experiment', value: 'patch_experiment' }
    ]}
>
<TabItem value="patch_experiment">

Update mutable experiment fields. State and protocol restrictions apply.&lt;br /&gt;&lt;br /&gt;**PATCH behavior**&lt;br /&gt;&lt;br /&gt;- Omitted fields stay unchanged, including fields inside `datadog_flag_configuration`.&lt;br /&gt;- Supplied `tags`, `teams`, `related_links`, `decision_metrics`, and `variants` replace their stored lists.&lt;br /&gt;- Validation can return several field errors before saving any changes. The response is HTTP 400 if any error&lt;br /&gt;  concerns invalid input. It is HTTP 409 if all errors concern state or protocol conflicts.&lt;br /&gt;&lt;br /&gt;**Result refreshes**&lt;br /&gt;&lt;br /&gt;This endpoint does not start a pipeline run. `meta.needs_pipeline_refresh` states whether the edit requires a&lt;br /&gt;run. When true, POST to `meta.refresh_endpoint` after finishing your edits. Its `full_refresh` query parameter&lt;br /&gt;selects the run type.&lt;br /&gt;&lt;br /&gt;Keep refresh requirements across edits. A later false value does not clear an earlier requirement. Any&lt;br /&gt;`full_refresh=true` requirement takes priority.&lt;br /&gt;&lt;br /&gt;After start, STATIC and STEPS exposure changes for warehouse experiments without a Datadog flag attempt to&lt;br /&gt;recalculate stored results. Changes to decision metrics or the control variant also attempt recalculation when&lt;br /&gt;results exist. If stored data is insufficient or recalculation fails, the edit stays saved and&lt;br /&gt;`meta.needs_pipeline_refresh` is true.&lt;br /&gt;&lt;br /&gt;**Exposure rules**&lt;br /&gt;&lt;br /&gt;- Draft experiments can replace the full STATIC or STEPS plan through `traffic_exposure`.&lt;br /&gt;- Warehouse steps start at `assignments_start_date` and can have different durations.&lt;br /&gt;- Running warehouse experiments can replace step fractions, durations, and exposure mode. Retained variant&lt;br /&gt;  weights cannot change through this API. You can send unchanged values again.&lt;br /&gt;- After a warehouse experiment ends, configuration replacement supports only STATIC fraction changes.&lt;br /&gt;- New Datadog plans have at most five steps. The first fraction must be positive. All steps except the last&lt;br /&gt;  have equal durations. Durations exclude pauses.&lt;br /&gt;- The last step has a null duration. Its fraction stays in effect until assignment ends.&lt;br /&gt;- After start, use the experiment UI to change traffic exposure for experiments linked to a Datadog flag.&lt;br /&gt;&lt;br /&gt;**Metadata**&lt;br /&gt;&lt;br /&gt;`structured_metadata` updates fields by `field_key`. Use `freetext_value: ""` or `enum_values: &#91;&#93;` to clear an&lt;br /&gt;optional field. Omitted fields stay unchanged. A null or empty `structured_metadata` attribute makes no&lt;br /&gt;change.&lt;br /&gt;&lt;br /&gt;**Flag changes**&lt;br /&gt;&lt;br /&gt;Before start, a Datadog update creates or edits the saved draft allocation. To add or replace a flag, send&lt;br /&gt;`variants` and `traffic_exposure`. Inside `datadog_flag_configuration`, send `feature_flag_id`,&lt;br /&gt;`environment_id`, `targeting_rules`, and `entry_point`. Use `targeting_rules: &#91;&#93;` and `entry_point: null` when&lt;br /&gt;unused.&lt;br /&gt;&lt;br /&gt;To replace a flag, also set `reset_on_feature_flag_change: true` inside that object. The server deletes the&lt;br /&gt;old draft and creates a new one in the same transaction. The response includes a&lt;br /&gt;`datadog_flag_configuration_reset` warning in `meta.warnings`.&lt;br /&gt;&lt;br /&gt;Set `datadog_flag_configuration: null` to delete the draft allocation. This also clears the experiment's flag&lt;br /&gt;association, variants, assignment sources, and entry point. The experiment remains.&lt;br /&gt;&lt;br /&gt;Flag replacement and removal require a draft experiment without warehouse exposure. These actions do not&lt;br /&gt;convert hybrid experiments.

```sql
UPDATE datadog.software_delivery.experiments
SET 
data = '{{ data }}'
WHERE 
experiment_id = '{{ experiment_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data,
meta;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_experiment"
    values={[
        { label: 'delete_experiment', value: 'delete_experiment' }
    ]}
>
<TabItem value="delete_experiment">

Delete an experiment and its linked feature flag allocations in one database transaction. After deletion, the experiment is no longer returned by the API. If the transaction fails, neither the experiment nor its allocations are deleted. Deleting an experiment cannot be undone.

```sql
DELETE FROM datadog.software_delivery.experiments
WHERE experiment_id = '{{ experiment_id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="cancel_experiment"
    values={[
        { label: 'cancel_experiment', value: 'cancel_experiment' },
        { label: 'conclude_experiment', value: 'conclude_experiment' },
        { label: 'start_experiment', value: 'start_experiment' }
    ]}
>
<TabItem value="cancel_experiment">

Cancel an experiment, ending it without a winning variant. The experiment moves to CANCELLED status, the&lt;br /&gt;supplied reason is recorded in its conclusion as the decision reason, and the experiment is unlinked from the&lt;br /&gt;feature flag allocations that exposed it, which stops its exposure. An experiment that has already completed&lt;br /&gt;its rollout, had its code removed, or been canceled cannot be canceled again. Canceling is not reversible: an&lt;br /&gt;experiment cannot be returned to a running state afterward. It is also not idempotent: canceling an&lt;br /&gt;already-canceled experiment returns 409, so a retry after a timeout cannot be distinguished from a&lt;br /&gt;cancellation made by someone else.

```sql
EXEC datadog.software_delivery.experiments.cancel_experiment 
@experiment_id='{{ experiment_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="conclude_experiment">

Conclude an experiment on a winning variant. The experiment moves to DECISION_MADE status, the outcome is recorded in its conclusion, and for a flag-backed experiment the winning variant is rolled out to 100% of the linked feature flag allocation. `decision_variant_key` must match a variant in the experiment. Only an experiment that is currently running or ready for a decision can be concluded. Concluding is not reversible and is not idempotent: concluding an already-concluded experiment returns 409.

```sql
EXEC datadog.software_delivery.experiments.conclude_experiment 
@experiment_id='{{ experiment_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="start_experiment">

Start an experiment. The experiment is started exactly as it is configured; this endpoint accepts no attributes, and a request body carrying any is rejected rather than ignored. Set the run window, duration, or variants with PATCH /api/v2/experiments/&#123;experiment_id&#125; before starting. An unconfigured draft returns HTTP 409. Configure either warehouse_exposure_configuration or datadog_flag_configuration, plus the required experiment fields, before starting. Start validation errors can include meta.configuration_pointer to identify a field on the experiment to correct. For a flag-backed experiment this enables the linked feature flag's environment, clears any stored variant override on it, and starts the allocation's rollout. The request is idempotent: an experiment that is already running or ready for a decision still returns 204, so a retry after a timeout is safe. One exception: an experiment scheduled to start is accepted only when it is backed by your own feature flag; a Datadog-flag experiment in that state returns 409 because its stored state and flag allocation disagree. Cancel and conclude are not idempotent and return 409 when repeated.

```sql
EXEC datadog.software_delivery.experiments.start_experiment 
@experiment_id='{{ experiment_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
