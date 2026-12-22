--- 
title: experiment_bandits
hide_title: false
hide_table_of_contents: false
keywords:
  - experiment_bandits
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiment_bandits resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiment_bandits</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiment_bandits" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiment_bandits" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_bandit"
    values={[
        { label: 'get_bandit', value: 'get_bandit' },
        { label: 'list_bandits', value: 'list_bandits' }
    ]}
>
<TabItem value="get_bandit">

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
    <td>The bandit ID. (example: 4b1f3c2e-8d5a-4f6b-9c7e-1a2b3c4d5e6f)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>A bandit's setup, the policy it serves, and its latest refresh.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Bandit resource type. (bandits) (default: bandits, example: bandits)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_bandits">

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
    <td>The bandit ID. (example: 4b1f3c2e-8d5a-4f6b-9c7e-1a2b3c4d5e6f)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Summary of a bandit. Use Get bandit for its setup, active policy, and latest refresh.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Bandit resource type. (bandits) (default: bandits, example: bandits)</td>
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
    <td><a href="#get_bandit"><CopyableCode code="get_bandit" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-bandit_id"><code>bandit_id</code></a></td>
    <td></td>
    <td>Get a bandit: its setup, the policy it serves, its latest refresh, and the arm most likely to be best. When the caller lacks feature flag or environment read permissions, the response omits `datadog_flag_configuration` and `meta.warnings` includes `datadog_flag_configuration_omitted`. Bandits must be enabled for the organization.</td>
</tr>
<tr>
    <td><a href="#list_bandits"><CopyableCode code="list_bandits" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-page[offset]"><code>page[offset]</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-filter[query]"><code>filter[query]</code></a>, <a href="#parameter-sort"><code>sort</code></a>, <a href="#parameter-filter[status]"><code>filter[status]</code></a>, <a href="#parameter-filter[subject_type_id]"><code>filter[subject_type_id]</code></a>, <a href="#parameter-filter[tags]"><code>filter[tags]</code></a></td>
    <td>List the organization's bandits, newest first by default. Each item is a summary. For a bandit's setup, active policy, and latest refresh, use Get bandit. Bandits must be enabled for the organization.</td>
</tr>
<tr>
    <td><a href="#create_bandit"><CopyableCode code="create_bandit" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a draft bandit. `name` is required; you can set everything else now, or later with PATCH `/api/v2/experiments/bandits/&#123;bandit_id&#125;`. A draft on a flag holds a targeting rule that doesn't serve traffic until the bandit starts. `variants` lists the flag variants the bandit uses by `feature_flag_variant_id`: `is_active` makes a variant an arm (the default), and `is_fallback` marks the variant served after a scheduled end. The server fills in each variant's `key` and `name` from the flag. A scheduled end needs a fallback. Setting `datadog_flag_configuration` or `variants` needs feature flag and environment read permissions and edit access to the flag. Whether the draft is ready to run is checked when it starts. Validation can return several field errors at once. This endpoint is not idempotent. Bandits must be enabled for the organization.</td>
</tr>
<tr>
    <td><a href="#patch_bandit"><CopyableCode code="patch_bandit" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-bandit_id"><code>bandit_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a bandit. Omitted attributes, including omitted fields of `datadog_flag_configuration` and `bayesian_prior`, are unchanged. `variants`, `tags`, and `teams` replace the stored lists. Setting a nullable attribute to `null` clears it; `datadog_flag_configuration: null` takes a draft off its flag. What can change depends on the status. A draft can change anything. A running or paused bandit can change its name, description, refresh schedule, scheduled end, prior, fallback (send the current arms in `variants` with a different `is_fallback`), tags, and teams. A stopped or completed bandit can change only its tags and teams. Values that don't change can be sent again in any status. Setting `datadog_flag_configuration` or `variants` needs feature flag and environment read permissions and edit access to the flag. Validation can return several field errors at once: HTTP 400 if any is about invalid input, or 409 if all are status conflicts. Bandits must be enabled for the organization.</td>
</tr>
<tr>
    <td><a href="#delete_bandit"><CopyableCode code="delete_bandit" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-bandit_id"><code>bandit_id</code></a></td>
    <td></td>
    <td>Delete a bandit in any status, with its targeting rule, in one transaction. As with deleting an experiment, a running bandit's rule stops serving and traffic falls through to the flag's other rules; the flag can then be used by another bandit or experiment. After deletion the API no longer returns the bandit. Deleting a bandit cannot be undone. Bandits must be enabled for the organization.</td>
</tr>
<tr>
    <td><a href="#pause_bandit"><CopyableCode code="pause_bandit" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-bandit_id"><code>bandit_id</code></a></td>
    <td></td>
    <td>Pause a running bandit. Its targeting rule keeps serving the current traffic split, and refreshes stop changing the split until the bandit is resumed. Pausing a bandit that isn't running returns 409. Bandits must be enabled for the organization.</td>
</tr>
<tr>
    <td><a href="#refresh_bandit"><CopyableCode code="refresh_bandit" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-bandit_id"><code>bandit_id</code></a></td>
    <td><a href="#parameter-full_refresh"><code>full_refresh</code></a></td>
    <td>Start a refresh of a running bandit now, instead of waiting for its schedule. The refresh reads the bandit's latest data and saves new results. Outside warmup it also serves the traffic split it proposes, so it can change traffic. HTTP 202 confirms the refresh started, not that it finished. The response returns the refresh ID, which the bandit then reports as `latest_refresh`. Bandits must be enabled for the organization.</td>
</tr>
<tr>
    <td><a href="#resume_bandit"><CopyableCode code="resume_bandit" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-bandit_id"><code>bandit_id</code></a></td>
    <td></td>
    <td>Resume a paused bandit, so refreshes change its traffic split again. Resuming a bandit that isn't paused returns 409. Bandits must be enabled for the organization.</td>
</tr>
<tr>
    <td><a href="#start_bandit"><CopyableCode code="start_bandit" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-bandit_id"><code>bandit_id</code></a></td>
    <td></td>
    <td>Start a draft bandit. Its targeting rule is published serving every arm equally, and each refresh then shifts traffic toward the arms that do best. The bandit starts exactly as it is configured; set it up with PATCH `/api/v2/experiments/bandits/&#123;bandit_id&#125;` first. It needs a flag, at least two arms, a subject type, a metric, and an exposure SQL model. The request is idempotent: a bandit that is already running still returns 204, so a retry after a timeout is safe. Stop is not idempotent. A start is blocked when the flag environment requires an approval or a pending change request touches the flag's targeting rules; retrying alone does not resolve an approval requirement. Bandits must be enabled for the organization.</td>
</tr>
<tr>
    <td><a href="#stop_bandit"><CopyableCode code="stop_bandit" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-bandit_id"><code>bandit_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Stop a running or paused bandit. From then on its targeting rule serves `served_variant_key` to everyone, overriding any configured fallback, and the bandit stops refreshing. `served_variant_key` can be any of the flag's variants. Stopping can't be reversed and is not idempotent: stopping a bandit that has already stopped or completed returns 409. Bandits must be enabled for the organization.</td>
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
<tr id="parameter-bandit_id">
    <td><CopyableCode code="bandit_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the bandit.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[query]">
    <td><CopyableCode code="filter[query]" /></td>
    <td><code>string</code></td>
    <td>Find bandits whose names contain the search text, regardless of case.</td>
</tr>
<tr id="parameter-filter[status]">
    <td><CopyableCode code="filter[status]" /></td>
    <td><code>array</code></td>
    <td>Filter by bandit status. Accepted values are `DRAFT`, `SCHEDULED`, `RUNNING`, `PAUSED`, `STOPPED`, and `COMPLETED`. Repeat this parameter to select several statuses; for example, `filter&#91;status&#93;=RUNNING&filter&#91;status&#93;=PAUSED`.</td>
</tr>
<tr id="parameter-filter[subject_type_id]">
    <td><CopyableCode code="filter[subject_type_id]" /></td>
    <td><code>array</code></td>
    <td>Filter by subject type UUID. Repeat this parameter to supply several IDs. A bandit matches if it uses any listed subject type.</td>
</tr>
<tr id="parameter-filter[tags]">
    <td><CopyableCode code="filter[tags]" /></td>
    <td><code>array</code></td>
    <td>Filter by tag name. Repeat this parameter to supply several tags. A bandit matches if it has at least one listed tag. Use `team:&lt;handle&gt;` to filter by team. When both tags and teams are given, a bandit must match one of each.</td>
</tr>
<tr id="parameter-full_refresh">
    <td><CopyableCode code="full_refresh" /></td>
    <td><code>boolean</code></td>
    <td>Recompute the bandit's whole history instead of updating its latest refresh; for example, after its exposure or metric data was backfilled. Defaults to `false`.</td>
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
    <td>Sort fields: `name`, `created_at`, or `updated_at`. Use a comma-separated list in priority order; for example, `name,-created_at`. Prefix each field with `-` for descending. Defaults to `created_at` descending.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_bandit"
    values={[
        { label: 'get_bandit', value: 'get_bandit' },
        { label: 'list_bandits', value: 'list_bandits' }
    ]}
>
<TabItem value="get_bandit">

Get a bandit: its setup, the policy it serves, its latest refresh, and the arm most likely to be best. When the caller lacks feature flag or environment read permissions, the response omits `datadog_flag_configuration` and `meta.warnings` includes `datadog_flag_configuration_omitted`. Bandits must be enabled for the organization.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_bandits
WHERE bandit_id = '{{ bandit_id }}' -- required
;
```
</TabItem>
<TabItem value="list_bandits">

List the organization's bandits, newest first by default. Each item is a summary. For a bandit's setup, active policy, and latest refresh, use Get bandit. Bandits must be enabled for the organization.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_bandits
WHERE page[offset] = '{{ page[offset] }}'
AND page[limit] = '{{ page[limit] }}'
AND filter[query] = '{{ filter[query] }}'
AND sort = '{{ sort }}'
AND filter[status] = '{{ filter[status] }}'
AND filter[subject_type_id] = '{{ filter[subject_type_id] }}'
AND filter[tags] = '{{ filter[tags] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_bandit"
    values={[
        { label: 'create_bandit', value: 'create_bandit' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_bandit">

Create a draft bandit. `name` is required; you can set everything else now, or later with PATCH `/api/v2/experiments/bandits/&#123;bandit_id&#125;`. A draft on a flag holds a targeting rule that doesn't serve traffic until the bandit starts. `variants` lists the flag variants the bandit uses by `feature_flag_variant_id`: `is_active` makes a variant an arm (the default), and `is_fallback` marks the variant served after a scheduled end. The server fills in each variant's `key` and `name` from the flag. A scheduled end needs a fallback. Setting `datadog_flag_configuration` or `variants` needs feature flag and environment read permissions and edit access to the flag. Whether the draft is ready to run is checked when it starts. Validation can return several field errors at once. This endpoint is not idempotent. Bandits must be enabled for the organization.

```sql
INSERT INTO datadog.software_delivery.experiment_bandits (
data
)
SELECT 
'{{ data }}' /* required */
RETURNING
data,
meta
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: experiment_bandits
  props:
    - name: data
      description: |
        Bandit resource to create.
      value:
        attributes:
          aggregation_window_seconds: {{ aggregation_window_seconds }}
          bayesian_prior:
            arm_standard_deviation: {{ arm_standard_deviation }}
            grand_mean: {{ grand_mean }}
            grand_mean_standard_deviation: {{ grand_mean_standard_deviation }}
          datadog_flag_configuration:
            environment_id: "{{ environment_id }}"
            feature_flag_id: "{{ feature_flag_id }}"
            targeting_rules:
              - conditions: "{{ conditions }}"
          description: "{{ description }}"
          exposure_sql_model_id: "{{ exposure_sql_model_id }}"
          lookback_seconds: {{ lookback_seconds }}
          metric_id: "{{ metric_id }}"
          name: "{{ name }}"
          refresh_schedule_id: "{{ refresh_schedule_id }}"
          scheduled_end_at: "{{ scheduled_end_at }}"
          subject_type_id: "{{ subject_type_id }}"
          tags:
            - "{{ tags }}"
          teams:
            - "{{ teams }}"
          variants:
            - feature_flag_variant_id: "{{ feature_flag_variant_id }}"
              is_active: {{ is_active }}
              is_fallback: {{ is_fallback }}
          warmup_seconds: {{ warmup_seconds }}
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="patch_bandit"
    values={[
        { label: 'patch_bandit', value: 'patch_bandit' }
    ]}
>
<TabItem value="patch_bandit">

Update a bandit. Omitted attributes, including omitted fields of `datadog_flag_configuration` and `bayesian_prior`, are unchanged. `variants`, `tags`, and `teams` replace the stored lists. Setting a nullable attribute to `null` clears it; `datadog_flag_configuration: null` takes a draft off its flag. What can change depends on the status. A draft can change anything. A running or paused bandit can change its name, description, refresh schedule, scheduled end, prior, fallback (send the current arms in `variants` with a different `is_fallback`), tags, and teams. A stopped or completed bandit can change only its tags and teams. Values that don't change can be sent again in any status. Setting `datadog_flag_configuration` or `variants` needs feature flag and environment read permissions and edit access to the flag. Validation can return several field errors at once: HTTP 400 if any is about invalid input, or 409 if all are status conflicts. Bandits must be enabled for the organization.

```sql
UPDATE datadog.software_delivery.experiment_bandits
SET 
data = '{{ data }}'
WHERE 
bandit_id = '{{ bandit_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data,
meta;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_bandit"
    values={[
        { label: 'delete_bandit', value: 'delete_bandit' }
    ]}
>
<TabItem value="delete_bandit">

Delete a bandit in any status, with its targeting rule, in one transaction. As with deleting an experiment, a running bandit's rule stops serving and traffic falls through to the flag's other rules; the flag can then be used by another bandit or experiment. After deletion the API no longer returns the bandit. Deleting a bandit cannot be undone. Bandits must be enabled for the organization.

```sql
DELETE FROM datadog.software_delivery.experiment_bandits
WHERE bandit_id = '{{ bandit_id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="pause_bandit"
    values={[
        { label: 'pause_bandit', value: 'pause_bandit' },
        { label: 'refresh_bandit', value: 'refresh_bandit' },
        { label: 'resume_bandit', value: 'resume_bandit' },
        { label: 'start_bandit', value: 'start_bandit' },
        { label: 'stop_bandit', value: 'stop_bandit' }
    ]}
>
<TabItem value="pause_bandit">

Pause a running bandit. Its targeting rule keeps serving the current traffic split, and refreshes stop changing the split until the bandit is resumed. Pausing a bandit that isn't running returns 409. Bandits must be enabled for the organization.

```sql
EXEC datadog.software_delivery.experiment_bandits.pause_bandit 
@bandit_id='{{ bandit_id }}' --required 
;
```
</TabItem>
<TabItem value="refresh_bandit">

Start a refresh of a running bandit now, instead of waiting for its schedule. The refresh reads the bandit's latest data and saves new results. Outside warmup it also serves the traffic split it proposes, so it can change traffic. HTTP 202 confirms the refresh started, not that it finished. The response returns the refresh ID, which the bandit then reports as `latest_refresh`. Bandits must be enabled for the organization.

```sql
EXEC datadog.software_delivery.experiment_bandits.refresh_bandit 
@bandit_id='{{ bandit_id }}' --required, 
@full_refresh={{ full_refresh }}
;
```
</TabItem>
<TabItem value="resume_bandit">

Resume a paused bandit, so refreshes change its traffic split again. Resuming a bandit that isn't paused returns 409. Bandits must be enabled for the organization.

```sql
EXEC datadog.software_delivery.experiment_bandits.resume_bandit 
@bandit_id='{{ bandit_id }}' --required 
;
```
</TabItem>
<TabItem value="start_bandit">

Start a draft bandit. Its targeting rule is published serving every arm equally, and each refresh then shifts traffic toward the arms that do best. The bandit starts exactly as it is configured; set it up with PATCH `/api/v2/experiments/bandits/&#123;bandit_id&#125;` first. It needs a flag, at least two arms, a subject type, a metric, and an exposure SQL model. The request is idempotent: a bandit that is already running still returns 204, so a retry after a timeout is safe. Stop is not idempotent. A start is blocked when the flag environment requires an approval or a pending change request touches the flag's targeting rules; retrying alone does not resolve an approval requirement. Bandits must be enabled for the organization.

```sql
EXEC datadog.software_delivery.experiment_bandits.start_bandit 
@bandit_id='{{ bandit_id }}' --required 
;
```
</TabItem>
<TabItem value="stop_bandit">

Stop a running or paused bandit. From then on its targeting rule serves `served_variant_key` to everyone, overriding any configured fallback, and the bandit stops refreshing. `served_variant_key` can be any of the flag's variants. Stopping can't be reversed and is not idempotent: stopping a bandit that has already stopped or completed returns 409. Bandits must be enabled for the organization.

```sql
EXEC datadog.software_delivery.experiment_bandits.stop_bandit 
@bandit_id='{{ bandit_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
