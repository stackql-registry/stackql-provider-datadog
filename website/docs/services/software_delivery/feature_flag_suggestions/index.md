--- 
title: feature_flag_suggestions
hide_title: false
hide_table_of_contents: false
keywords:
  - feature_flag_suggestions
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the feature_flag_suggestions resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>feature_flag_suggestions</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="feature_flag_suggestions" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.feature_flag_suggestions" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_flag_suggestion"
    values={[
        { label: 'get_flag_suggestion', value: 'get_flag_suggestion' }
    ]}
>
<TabItem value="get_flag_suggestion">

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
    <td>The unique identifier of the suggestion. (example: 550e8400-e29b-41d4-a716-446655440020)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a feature flag change suggestion.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The resource type for feature flag suggestions. (flag-suggestions) (example: flag-suggestions)</td>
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
    <td><a href="#get_flag_suggestion"><CopyableCode code="get_flag_suggestion" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-suggestion_id"><code>suggestion_id</code></a></td>
    <td></td>
    <td>Returns a feature flag change suggestion by ID. Use `lifecycle_status` to distinguish&lt;br /&gt;pending, approved, applied, rejected, and discarded suggestions. An approved suggestion&lt;br /&gt;has not yet been applied; an applied suggestion has changed the flag.</td>
</tr>
<tr>
    <td><a href="#create_flag_suggestion"><CopyableCode code="create_flag_suggestion" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-feature_flag_id"><code>feature_flag_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Creates a persisted suggestion for a feature flag change that requires approval.&lt;br /&gt;The change is not applied until the suggestion is approved and applied. Requires&lt;br /&gt;contributor or editor access to the flag. The request must contain at least one&lt;br /&gt;`notification_rule_targets` handle for review notifications.&lt;br /&gt;&lt;br /&gt;Use this endpoint to submit the proposed change from the `202 Accepted` approval-required&lt;br /&gt;response of `CreateAllocationsForFeatureFlagInEnvironment`. Other approval-gated mutation endpoints&lt;br /&gt;return `201 Created` with a persisted suggestion. Do not submit those suggestions again.&lt;br /&gt;&lt;br /&gt;An `environment_id` is required for `ALLOCATIONS`, `DEFAULT_VARIANT`, and `OVERRIDE_VARIANT`.&lt;br /&gt;For allocation and variant changes, `suggestion` is a JSON-encoded string, not a nested&lt;br /&gt;JSON object. Conflicting suggestions that are pending, or approved but not yet applied,&lt;br /&gt;return `409 Conflict`.&lt;br /&gt;&lt;br /&gt;The allocations in an `ALLOCATIONS` suggestion are validated with the rules that&lt;br /&gt;`UpdateAllocationsForFeatureFlagInEnvironment` applies to a change that requires approval, including the&lt;br /&gt;rules for request fields, targeting rules and their `ONE_OF` and `NOT_ONE_OF` value limits, variant and&lt;br /&gt;metric references, draft allocations, and exposure schedules. A schedule with `apm_retention` that has not&lt;br /&gt;started must be started with the exposure schedule start endpoint, not with `autostart` or an&lt;br /&gt;`absolute_start_time`. That endpoint's Product Analytics Experiments Write permission checks also apply.&lt;br /&gt;If that endpoint would reject the allocations, this endpoint returns the same error: `400 Bad Request` for&lt;br /&gt;invalid allocations, for example a `UNIFORM_INTERVALS` schedule with a `selection_interval_ms` of `0`,&lt;br /&gt;`403 Forbidden` when the caller lacks the Experiments Write permission the lineup needs, and&lt;br /&gt;`409 Conflict` for a lineup that changes or omits a draft allocation.</td>
</tr>
<tr>
    <td><a href="#delete_flag_suggestion"><CopyableCode code="delete_flag_suggestion" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-suggestion_id"><code>suggestion_id</code></a></td>
    <td></td>
    <td>Deletes a pending suggestion or discards an approved suggestion that has not been&lt;br /&gt;applied. Requires editor access to the flag, or contributor access for the suggestion's&lt;br /&gt;creator. Applied and rejected suggestions return `409 Conflict`. A missing or already&lt;br /&gt;discarded suggestion returns `204 No Content`.</td>
</tr>
<tr>
    <td><a href="#apply_flag_suggestion"><CopyableCode code="apply_flag_suggestion" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-suggestion_id"><code>suggestion_id</code></a></td>
    <td></td>
    <td>Applies a previously approved feature flag change suggestion. Requires contributor or&lt;br /&gt;editor access to the flag. Pending, rejected, or discarded suggestions return `409 Conflict`.&lt;br /&gt;An already applied suggestion also returns `409 Conflict`, except that retrying an applied&lt;br /&gt;experiment action succeeds. This endpoint does not require a request body.&lt;br /&gt;&lt;br /&gt;When an `ALLOCATIONS` suggestion is applied, either by this endpoint or by an approval that applies it,&lt;br /&gt;each exposure schedule with `autostart` set to `true`, no `absolute_start_time`, and no future&lt;br /&gt;`scheduled_start_time` starts at apply time. This includes a schedule that is already running, so a&lt;br /&gt;suggestion that omits its `absolute_start_time` restarts its rollout. If its `selection_interval_ms` is&lt;br /&gt;greater than `0`, every step except the last uses that interval. An `absolute_start_time` in the&lt;br /&gt;suggestion is kept, including one set by the allocations request that built the suggestion, so time spent&lt;br /&gt;waiting for approval counts toward its rollout steps.&lt;br /&gt;Schedules with `apm_retention`, in the suggestion or on the saved schedule, are the exception: apply does&lt;br /&gt;not start them, and they start only through the exposure schedule start endpoint. When the suggestion omits&lt;br /&gt;`apm_retention` or `absolute_start_time` for a saved schedule with `apm_retention`, apply keeps the saved&lt;br /&gt;values, so a running schedule keeps its start, unless the suggestion changes its rollout strategy, which&lt;br /&gt;stops it.</td>
</tr>
<tr>
    <td><a href="#approve_flag_suggestion"><CopyableCode code="approve_flag_suggestion" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-suggestion_id"><code>suggestion_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Approves a feature flag change suggestion and applies the change immediately by default.&lt;br /&gt;Set `apply` to `false` to approve without applying, then call `ApplyFlagSuggestion` later.&lt;br /&gt;Until it is applied or deleted, an approved suggestion still blocks conflicting changes.&lt;br /&gt;Requires editor access to the flag or the Feature Flag Approvals Override permission.&lt;br /&gt;A creator cannot approve their own suggestion unless they have override permission.&lt;br /&gt;Applied or discarded suggestions return `409 Conflict`. Retrying approval of an already&lt;br /&gt;applied experiment action with `apply` set to `true` succeeds.</td>
</tr>
<tr>
    <td><a href="#reject_flag_suggestion"><CopyableCode code="reject_flag_suggestion" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-suggestion_id"><code>suggestion_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Rejects a pending feature flag change suggestion without applying the change. Requires&lt;br /&gt;editor access to the flag or the Feature Flag Approvals Override permission. Rejecting&lt;br /&gt;an already rejected suggestion succeeds. Approved, applied, or discarded suggestions&lt;br /&gt;return `409 Conflict`.</td>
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
<tr id="parameter-feature_flag_id">
    <td><CopyableCode code="feature_flag_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The ID of the feature flag.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-suggestion_id">
    <td><CopyableCode code="suggestion_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The ID of the feature flag change suggestion.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_flag_suggestion"
    values={[
        { label: 'get_flag_suggestion', value: 'get_flag_suggestion' }
    ]}
>
<TabItem value="get_flag_suggestion">

Returns a feature flag change suggestion by ID. Use `lifecycle_status` to distinguish&lt;br /&gt;pending, approved, applied, rejected, and discarded suggestions. An approved suggestion&lt;br /&gt;has not yet been applied; an applied suggestion has changed the flag.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.feature_flag_suggestions
WHERE suggestion_id = '{{ suggestion_id }}' -- required
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_flag_suggestion"
    values={[
        { label: 'create_flag_suggestion', value: 'create_flag_suggestion' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_flag_suggestion">

Creates a persisted suggestion for a feature flag change that requires approval.&lt;br /&gt;The change is not applied until the suggestion is approved and applied. Requires&lt;br /&gt;contributor or editor access to the flag. The request must contain at least one&lt;br /&gt;`notification_rule_targets` handle for review notifications.&lt;br /&gt;&lt;br /&gt;Use this endpoint to submit the proposed change from the `202 Accepted` approval-required&lt;br /&gt;response of `CreateAllocationsForFeatureFlagInEnvironment`. Other approval-gated mutation endpoints&lt;br /&gt;return `201 Created` with a persisted suggestion. Do not submit those suggestions again.&lt;br /&gt;&lt;br /&gt;An `environment_id` is required for `ALLOCATIONS`, `DEFAULT_VARIANT`, and `OVERRIDE_VARIANT`.&lt;br /&gt;For allocation and variant changes, `suggestion` is a JSON-encoded string, not a nested&lt;br /&gt;JSON object. Conflicting suggestions that are pending, or approved but not yet applied,&lt;br /&gt;return `409 Conflict`.&lt;br /&gt;&lt;br /&gt;The allocations in an `ALLOCATIONS` suggestion are validated with the rules that&lt;br /&gt;`UpdateAllocationsForFeatureFlagInEnvironment` applies to a change that requires approval, including the&lt;br /&gt;rules for request fields, targeting rules and their `ONE_OF` and `NOT_ONE_OF` value limits, variant and&lt;br /&gt;metric references, draft allocations, and exposure schedules. A schedule with `apm_retention` that has not&lt;br /&gt;started must be started with the exposure schedule start endpoint, not with `autostart` or an&lt;br /&gt;`absolute_start_time`. That endpoint's Product Analytics Experiments Write permission checks also apply.&lt;br /&gt;If that endpoint would reject the allocations, this endpoint returns the same error: `400 Bad Request` for&lt;br /&gt;invalid allocations, for example a `UNIFORM_INTERVALS` schedule with a `selection_interval_ms` of `0`,&lt;br /&gt;`403 Forbidden` when the caller lacks the Experiments Write permission the lineup needs, and&lt;br /&gt;`409 Conflict` for a lineup that changes or omits a draft allocation.

```sql
INSERT INTO datadog.software_delivery.feature_flag_suggestions (
data,
feature_flag_id
)
SELECT 
'{{ data }}' /* required */,
'{{ feature_flag_id }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: feature_flag_suggestions
  props:
    - name: feature_flag_id
      value: "{{ feature_flag_id }}"
      description: Required parameter for the feature_flag_suggestions resource.
    - name: data
      description: |
        The suggestion to create.
      value:
        attributes:
          action: "{{ action }}"
          comment: "{{ comment }}"
          environment_id: "{{ environment_id }}"
          notification_rule_targets:
            - "{{ notification_rule_targets }}"
          property: "{{ property }}"
          suggestion: "{{ suggestion }}"
          suggestion_metadata:
            variant_id: "{{ variant_id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_flag_suggestion"
    values={[
        { label: 'delete_flag_suggestion', value: 'delete_flag_suggestion' }
    ]}
>
<TabItem value="delete_flag_suggestion">

Deletes a pending suggestion or discards an approved suggestion that has not been&lt;br /&gt;applied. Requires editor access to the flag, or contributor access for the suggestion's&lt;br /&gt;creator. Applied and rejected suggestions return `409 Conflict`. A missing or already&lt;br /&gt;discarded suggestion returns `204 No Content`.

```sql
DELETE FROM datadog.software_delivery.feature_flag_suggestions
WHERE suggestion_id = '{{ suggestion_id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="apply_flag_suggestion"
    values={[
        { label: 'apply_flag_suggestion', value: 'apply_flag_suggestion' },
        { label: 'approve_flag_suggestion', value: 'approve_flag_suggestion' },
        { label: 'reject_flag_suggestion', value: 'reject_flag_suggestion' }
    ]}
>
<TabItem value="apply_flag_suggestion">

Applies a previously approved feature flag change suggestion. Requires contributor or&lt;br /&gt;editor access to the flag. Pending, rejected, or discarded suggestions return `409 Conflict`.&lt;br /&gt;An already applied suggestion also returns `409 Conflict`, except that retrying an applied&lt;br /&gt;experiment action succeeds. This endpoint does not require a request body.&lt;br /&gt;&lt;br /&gt;When an `ALLOCATIONS` suggestion is applied, either by this endpoint or by an approval that applies it,&lt;br /&gt;each exposure schedule with `autostart` set to `true`, no `absolute_start_time`, and no future&lt;br /&gt;`scheduled_start_time` starts at apply time. This includes a schedule that is already running, so a&lt;br /&gt;suggestion that omits its `absolute_start_time` restarts its rollout. If its `selection_interval_ms` is&lt;br /&gt;greater than `0`, every step except the last uses that interval. An `absolute_start_time` in the&lt;br /&gt;suggestion is kept, including one set by the allocations request that built the suggestion, so time spent&lt;br /&gt;waiting for approval counts toward its rollout steps.&lt;br /&gt;Schedules with `apm_retention`, in the suggestion or on the saved schedule, are the exception: apply does&lt;br /&gt;not start them, and they start only through the exposure schedule start endpoint. When the suggestion omits&lt;br /&gt;`apm_retention` or `absolute_start_time` for a saved schedule with `apm_retention`, apply keeps the saved&lt;br /&gt;values, so a running schedule keeps its start, unless the suggestion changes its rollout strategy, which&lt;br /&gt;stops it.

```sql
EXEC datadog.software_delivery.feature_flag_suggestions.apply_flag_suggestion 
@suggestion_id='{{ suggestion_id }}' --required 
;
```
</TabItem>
<TabItem value="approve_flag_suggestion">

Approves a feature flag change suggestion and applies the change immediately by default.&lt;br /&gt;Set `apply` to `false` to approve without applying, then call `ApplyFlagSuggestion` later.&lt;br /&gt;Until it is applied or deleted, an approved suggestion still blocks conflicting changes.&lt;br /&gt;Requires editor access to the flag or the Feature Flag Approvals Override permission.&lt;br /&gt;A creator cannot approve their own suggestion unless they have override permission.&lt;br /&gt;Applied or discarded suggestions return `409 Conflict`. Retrying approval of an already&lt;br /&gt;applied experiment action with `apply` set to `true` succeeds.

```sql
EXEC datadog.software_delivery.feature_flag_suggestions.approve_flag_suggestion 
@suggestion_id='{{ suggestion_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="reject_flag_suggestion">

Rejects a pending feature flag change suggestion without applying the change. Requires&lt;br /&gt;editor access to the flag or the Feature Flag Approvals Override permission. Rejecting&lt;br /&gt;an already rejected suggestion succeeds. Approved, applied, or discarded suggestions&lt;br /&gt;return `409 Conflict`.

```sql
EXEC datadog.software_delivery.feature_flag_suggestions.reject_flag_suggestion 
@suggestion_id='{{ suggestion_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
