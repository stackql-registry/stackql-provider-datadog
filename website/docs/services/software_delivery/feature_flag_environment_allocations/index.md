--- 
title: feature_flag_environment_allocations
hide_title: false
hide_table_of_contents: false
keywords:
  - feature_flag_environment_allocations
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the feature_flag_environment_allocations resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>feature_flag_environment_allocations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="feature_flag_environment_allocations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.feature_flag_environment_allocations" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

`SELECT` not supported for this resource, use `SHOW METHODS` to view available operations for the resource.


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
    <td><a href="#create_allocations_for_feature_flag_in_environment"><CopyableCode code="create_allocations_for_feature_flag_in_environment" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-feature_flag_id"><code>feature_flag_id</code></a>, <a href="#parameter-environment_id"><code>environment_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Creates a new targeting rule (allocation) for a feature flag in an environment.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and this change requires approval, callers without&lt;br /&gt;the Feature Flag Approvals Override permission receive `202 Accepted` with an&lt;br /&gt;`approval-required` resource. No allocation is created and no suggestion is persisted.&lt;br /&gt;The resource ID is the flag ID. Submit its `property`, `action`, `suggestion`, and `environment_id`&lt;br /&gt;to `CreateFlagSuggestion`, together with `notification_rule_targets`, to request approval.&lt;br /&gt;The suggestion value contains the complete desired allocation set, including the new rule.&lt;br /&gt;&lt;br /&gt;While backend approvals are enabled, a conflicting suggestion that is pending, or approved but&lt;br /&gt;not yet applied, returns `409 Conflict`, including for callers with override permission or when&lt;br /&gt;approval is no longer required.</td>
</tr>
<tr>
    <td><a href="#update_allocations_for_feature_flag_in_environment"><CopyableCode code="update_allocations_for_feature_flag_in_environment" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-feature_flag_id"><code>feature_flag_id</code></a>, <a href="#parameter-environment_id"><code>environment_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td><a href="#parameter-default_variant_key"><code>default_variant_key</code></a></td>
    <td>Updates targeting rules (allocations) for a feature flag in an environment. This operation&lt;br /&gt;replaces the existing allocation set with the request payload.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and this change requires approval, callers without&lt;br /&gt;the Feature Flag Approvals Override permission receive `201 Created` with a persisted&lt;br /&gt;suggestion. The change is not applied until the suggestion is approved and applied.&lt;br /&gt;Use the returned suggestion ID with `GetFlagSuggestion`, `ApproveFlagSuggestion`,&lt;br /&gt;`RejectFlagSuggestion`, or `DeleteFlagSuggestion`.&lt;br /&gt;&lt;br /&gt;While backend approvals are enabled, a conflicting suggestion that is pending, or approved but&lt;br /&gt;not yet applied, returns `409 Conflict` without applying the change, including for callers with&lt;br /&gt;override permission or when approval is no longer required.&lt;br /&gt;&lt;br /&gt;When approval is required, combining allocation replacement with `default_variant_key`&lt;br /&gt;returns `400 Bad Request`. Omit that parameter and submit the default variant change&lt;br /&gt;separately with `CreateFlagSuggestion` using the `DEFAULT_VARIANT` property and the variant ID.</td>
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
<tr id="parameter-environment_id">
    <td><CopyableCode code="environment_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The ID of the environment.</td>
</tr>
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
<tr id="parameter-default_variant_key">
    <td><CopyableCode code="default_variant_key" /></td>
    <td><code>string</code></td>
    <td>The key of the default variant to set. When approval is required, omit this parameter and submit a `DEFAULT_VARIANT` suggestion separately.</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="create_allocations_for_feature_flag_in_environment"
    values={[
        { label: 'create_allocations_for_feature_flag_in_environment', value: 'create_allocations_for_feature_flag_in_environment' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_allocations_for_feature_flag_in_environment">

Creates a new targeting rule (allocation) for a feature flag in an environment.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and this change requires approval, callers without&lt;br /&gt;the Feature Flag Approvals Override permission receive `202 Accepted` with an&lt;br /&gt;`approval-required` resource. No allocation is created and no suggestion is persisted.&lt;br /&gt;The resource ID is the flag ID. Submit its `property`, `action`, `suggestion`, and `environment_id`&lt;br /&gt;to `CreateFlagSuggestion`, together with `notification_rule_targets`, to request approval.&lt;br /&gt;The suggestion value contains the complete desired allocation set, including the new rule.&lt;br /&gt;&lt;br /&gt;While backend approvals are enabled, a conflicting suggestion that is pending, or approved but&lt;br /&gt;not yet applied, returns `409 Conflict`, including for callers with override permission or when&lt;br /&gt;approval is no longer required.

```sql
INSERT INTO datadog.software_delivery.feature_flag_environment_allocations (
data,
feature_flag_id,
environment_id
)
SELECT 
'{{ data }}' /* required */,
'{{ feature_flag_id }}',
'{{ environment_id }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: feature_flag_environment_allocations
  props:
    - name: feature_flag_id
      value: "{{ feature_flag_id }}"
      description: Required parameter for the feature_flag_environment_allocations resource.
    - name: environment_id
      value: "{{ environment_id }}"
      description: Required parameter for the feature_flag_environment_allocations resource.
    - name: data
      description: |
        Data wrapper for allocation request payloads.
      value:
        attributes:
          experiment_id: "{{ experiment_id }}"
          exposure_schedule:
            absolute_start_time: "{{ absolute_start_time }}"
            control_variant_id: "{{ control_variant_id }}"
            control_variant_key: "{{ control_variant_key }}"
            id: "{{ id }}"
            rollout_options:
              autostart: {{ autostart }}
              selection_interval_ms: {{ selection_interval_ms }}
              strategy: "{{ strategy }}"
            rollout_steps:
              - exposure_ratio: {{ exposure_ratio }}
                grouped_step_index: {{ grouped_step_index }}
                id: "{{ id }}"
                interval_ms: {{ interval_ms }}
                is_pause_record: {{ is_pause_record }}
          guardrail_metrics:
            - metric_id: "{{ metric_id }}"
              trigger_action: "{{ trigger_action }}"
          id: "{{ id }}"
          key: "{{ key }}"
          name: "{{ name }}"
          targeting_rules:
            - conditions: "{{ conditions }}"
          type: "{{ type }}"
          variant_weights:
            - value: {{ value }}
              variant_id: "{{ variant_id }}"
              variant_key: "{{ variant_key }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_allocations_for_feature_flag_in_environment"
    values={[
        { label: 'update_allocations_for_feature_flag_in_environment', value: 'update_allocations_for_feature_flag_in_environment' }
    ]}
>
<TabItem value="update_allocations_for_feature_flag_in_environment">

Updates targeting rules (allocations) for a feature flag in an environment. This operation&lt;br /&gt;replaces the existing allocation set with the request payload.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and this change requires approval, callers without&lt;br /&gt;the Feature Flag Approvals Override permission receive `201 Created` with a persisted&lt;br /&gt;suggestion. The change is not applied until the suggestion is approved and applied.&lt;br /&gt;Use the returned suggestion ID with `GetFlagSuggestion`, `ApproveFlagSuggestion`,&lt;br /&gt;`RejectFlagSuggestion`, or `DeleteFlagSuggestion`.&lt;br /&gt;&lt;br /&gt;While backend approvals are enabled, a conflicting suggestion that is pending, or approved but&lt;br /&gt;not yet applied, returns `409 Conflict` without applying the change, including for callers with&lt;br /&gt;override permission or when approval is no longer required.&lt;br /&gt;&lt;br /&gt;When approval is required, combining allocation replacement with `default_variant_key`&lt;br /&gt;returns `400 Bad Request`. Omit that parameter and submit the default variant change&lt;br /&gt;separately with `CreateFlagSuggestion` using the `DEFAULT_VARIANT` property and the variant ID.

```sql
REPLACE datadog.software_delivery.feature_flag_environment_allocations
SET 
data = '{{ data }}'
WHERE 
feature_flag_id = '{{ feature_flag_id }}' --required
AND environment_id = '{{ environment_id }}' --required
AND data = '{{ data }}' --required
AND default_variant_key = '{{ default_variant_key}}'
RETURNING
data;
```
</TabItem>
</Tabs>
