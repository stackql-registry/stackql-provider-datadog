--- 
title: feature_flag_environments
hide_title: false
hide_table_of_contents: false
keywords:
  - feature_flag_environments
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the feature_flag_environments resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>feature_flag_environments</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="feature_flag_environments" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.feature_flag_environments" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_feature_flags_environment"
    values={[
        { label: 'get_feature_flags_environment', value: 'get_feature_flags_environment' },
        { label: 'list_feature_flags_environments', value: 'list_feature_flags_environments' }
    ]}
>
<TabItem value="get_feature_flags_environment">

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
    <td>The unique identifier of the environment. (example: 550e8400-e29b-41d4-a716-446655440001)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an environment.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The resource type. (environments) (example: environments)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_feature_flags_environments">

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
    <td>The unique identifier of the environment. (example: 550e8400-e29b-41d4-a716-446655440001)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an environment.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The resource type. (environments) (example: environments)</td>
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
    <td><a href="#get_feature_flags_environment"><CopyableCode code="get_feature_flags_environment" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-environment_id"><code>environment_id</code></a></td>
    <td></td>
    <td>Returns the details of a specific environment.</td>
</tr>
<tr>
    <td><a href="#list_feature_flags_environments"><CopyableCode code="list_feature_flags_environments" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-name"><code>name</code></a>, <a href="#parameter-key"><code>key</code></a>, <a href="#parameter-dd_env"><code>dd_env</code></a>, <a href="#parameter-limit"><code>limit</code></a>, <a href="#parameter-offset"><code>offset</code></a></td>
    <td>Returns a list of environments for the organization.&lt;br /&gt;Use `dd_env` to filter by an exact DD_ENV value in an environment's `queries` list.</td>
</tr>
<tr>
    <td><a href="#create_feature_flags_environment"><CopyableCode code="create_feature_flags_environment" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Creates an environment for organizing feature flags. A non-null subject authorization provider ID&lt;br /&gt;must be registered in the current organization and site, even when authorization is disabled. An unknown&lt;br /&gt;ID returns `400 Bad Request`; an unavailable registry returns `503 Service Unavailable`.</td>
</tr>
<tr>
    <td><a href="#update_feature_flags_environment"><CopyableCode code="update_feature_flags_environment" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-environment_id"><code>environment_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Updates an environment's name, DD_ENV values, and settings.&lt;br /&gt;&lt;br /&gt;Every request must include `name` and `queries`, even when changing only subject authorization or evaluation data settings.&lt;br /&gt;To preserve the current name and DD_ENV values, get the environment first and include those values in the request.&lt;br /&gt;&lt;br /&gt;Omitting `is_production` or `require_feature_flag_approval` resets that setting to `false`.&lt;br /&gt;Include their current values to preserve them. Omitting `observe_full_evaluation_data` preserves its current value. Omitting either subject authorization field preserves its stored value. Set `subject_authorization_oidc_provider_id` to `null` to clear the association while subject authorization is disabled. The following requests return `400 Bad Request`: enabling subject authorization without a provider, an unrecognized `subject_authorization_state` value, a malformed or zero UUID provider ID, or an unregistered provider ID. If the provider registry is unavailable, a new provider ID returns `503 Service Unavailable`. Omitted, cleared, or unchanged provider IDs skip the registry check, including when enabling a retained provider. Saving does not verify provider eligibility or key publication, so a successful save does not mean the environment is ready for assignment requests. Concurrent policy changes return `409 Conflict`; reload the environment and retry.</td>
</tr>
<tr>
    <td><a href="#delete_feature_flags_environment"><CopyableCode code="delete_feature_flags_environment" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-environment_id"><code>environment_id</code></a></td>
    <td></td>
    <td>Deletes an environment. This operation cannot be undone.</td>
</tr>
<tr>
    <td><a href="#disable_feature_flag_environment"><CopyableCode code="disable_feature_flag_environment" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-feature_flag_id"><code>feature_flag_id</code></a>, <a href="#parameter-environment_id"><code>environment_id</code></a></td>
    <td></td>
    <td>Disables a feature flag in a specific environment.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and this change requires approval, callers without&lt;br /&gt;the Feature Flag Approvals Override permission receive `201 Created` with a persisted&lt;br /&gt;suggestion, in the same format as the `GetFlagSuggestion` response. The change is not&lt;br /&gt;applied until the suggestion is approved and applied.&lt;br /&gt;Use the returned suggestion ID with `GetFlagSuggestion`, `ApproveFlagSuggestion`,&lt;br /&gt;`RejectFlagSuggestion`, or `DeleteFlagSuggestion`.&lt;br /&gt;&lt;br /&gt;While backend approvals are enabled, a conflicting suggestion that is pending, or approved but&lt;br /&gt;not yet applied, returns `409 Conflict` without applying the change, including for callers with&lt;br /&gt;override permission or when approval is no longer required.</td>
</tr>
<tr>
    <td><a href="#enable_feature_flag_environment"><CopyableCode code="enable_feature_flag_environment" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-feature_flag_id"><code>feature_flag_id</code></a>, <a href="#parameter-environment_id"><code>environment_id</code></a></td>
    <td></td>
    <td>Enables a feature flag in a specific environment.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and this change requires approval, callers without&lt;br /&gt;the Feature Flag Approvals Override permission receive `201 Created` with a persisted&lt;br /&gt;suggestion, in the same format as the `GetFlagSuggestion` response. The change is not&lt;br /&gt;applied until the suggestion is approved and applied.&lt;br /&gt;Use the returned suggestion ID with `GetFlagSuggestion`, `ApproveFlagSuggestion`,&lt;br /&gt;`RejectFlagSuggestion`, or `DeleteFlagSuggestion`.&lt;br /&gt;&lt;br /&gt;While backend approvals are enabled, a conflicting suggestion that is pending, or approved but&lt;br /&gt;not yet applied, returns `409 Conflict` without applying the change, including for callers with&lt;br /&gt;override permission or when approval is no longer required.</td>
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
<tr id="parameter-dd_env">
    <td><CopyableCode code="dd_env" /></td>
    <td><code>string</code></td>
    <td>Filter environments whose queries list contains an exact match for the provided DD_ENV value. (example: staging)</td>
</tr>
<tr id="parameter-key">
    <td><CopyableCode code="key" /></td>
    <td><code>string</code></td>
    <td>This parameter is currently ignored. Use dd_env to filter environments. (example: env-partial)</td>
</tr>
<tr id="parameter-limit">
    <td><CopyableCode code="limit" /></td>
    <td><code>integer (int64)</code></td>
    <td>This parameter is currently ignored. All matching environments are returned. (example: 10)</td>
</tr>
<tr id="parameter-name">
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>This parameter is currently ignored. Use dd_env to filter environments. (example: env-search-term)</td>
</tr>
<tr id="parameter-offset">
    <td><CopyableCode code="offset" /></td>
    <td><code>integer (int64)</code></td>
    <td>This parameter is currently ignored. All matching environments are returned. (example: 0)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_feature_flags_environment"
    values={[
        { label: 'get_feature_flags_environment', value: 'get_feature_flags_environment' },
        { label: 'list_feature_flags_environments', value: 'list_feature_flags_environments' }
    ]}
>
<TabItem value="get_feature_flags_environment">

Returns the details of a specific environment.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.feature_flag_environments
WHERE environment_id = '{{ environment_id }}' -- required
;
```
</TabItem>
<TabItem value="list_feature_flags_environments">

Returns a list of environments for the organization.&lt;br /&gt;Use `dd_env` to filter by an exact DD_ENV value in an environment's `queries` list.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.feature_flag_environments
WHERE name = '{{ name }}'
AND key = '{{ key }}'
AND dd_env = '{{ dd_env }}'
AND limit = '{{ limit }}'
AND offset = '{{ offset }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_feature_flags_environment"
    values={[
        { label: 'create_feature_flags_environment', value: 'create_feature_flags_environment' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_feature_flags_environment">

Creates an environment for organizing feature flags. A non-null subject authorization provider ID&lt;br /&gt;must be registered in the current organization and site, even when authorization is disabled. An unknown&lt;br /&gt;ID returns `400 Bad Request`; an unavailable registry returns `503 Service Unavailable`.

```sql
INSERT INTO datadog.software_delivery.feature_flag_environments (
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
- name: feature_flag_environments
  props:
    - name: data
      description: |
        Data for creating a new environment.
      value:
        attributes:
          is_production: {{ is_production }}
          name: "{{ name }}"
          observe_full_evaluation_data: {{ observe_full_evaluation_data }}
          queries:
            - "{{ queries }}"
          require_feature_flag_approval: {{ require_feature_flag_approval }}
          subject_authorization_oidc_provider_id: "{{ subject_authorization_oidc_provider_id }}"
          subject_authorization_state: "{{ subject_authorization_state }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_feature_flags_environment"
    values={[
        { label: 'update_feature_flags_environment', value: 'update_feature_flags_environment' }
    ]}
>
<TabItem value="update_feature_flags_environment">

Updates an environment's name, DD_ENV values, and settings.&lt;br /&gt;&lt;br /&gt;Every request must include `name` and `queries`, even when changing only subject authorization or evaluation data settings.&lt;br /&gt;To preserve the current name and DD_ENV values, get the environment first and include those values in the request.&lt;br /&gt;&lt;br /&gt;Omitting `is_production` or `require_feature_flag_approval` resets that setting to `false`.&lt;br /&gt;Include their current values to preserve them. Omitting `observe_full_evaluation_data` preserves its current value. Omitting either subject authorization field preserves its stored value. Set `subject_authorization_oidc_provider_id` to `null` to clear the association while subject authorization is disabled. The following requests return `400 Bad Request`: enabling subject authorization without a provider, an unrecognized `subject_authorization_state` value, a malformed or zero UUID provider ID, or an unregistered provider ID. If the provider registry is unavailable, a new provider ID returns `503 Service Unavailable`. Omitted, cleared, or unchanged provider IDs skip the registry check, including when enabling a retained provider. Saving does not verify provider eligibility or key publication, so a successful save does not mean the environment is ready for assignment requests. Concurrent policy changes return `409 Conflict`; reload the environment and retry.

```sql
REPLACE datadog.software_delivery.feature_flag_environments
SET 
data = '{{ data }}'
WHERE 
environment_id = '{{ environment_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_feature_flags_environment"
    values={[
        { label: 'delete_feature_flags_environment', value: 'delete_feature_flags_environment' }
    ]}
>
<TabItem value="delete_feature_flags_environment">

Deletes an environment. This operation cannot be undone.

```sql
DELETE FROM datadog.software_delivery.feature_flag_environments
WHERE environment_id = '{{ environment_id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="disable_feature_flag_environment"
    values={[
        { label: 'disable_feature_flag_environment', value: 'disable_feature_flag_environment' },
        { label: 'enable_feature_flag_environment', value: 'enable_feature_flag_environment' }
    ]}
>
<TabItem value="disable_feature_flag_environment">

Disables a feature flag in a specific environment.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and this change requires approval, callers without&lt;br /&gt;the Feature Flag Approvals Override permission receive `201 Created` with a persisted&lt;br /&gt;suggestion, in the same format as the `GetFlagSuggestion` response. The change is not&lt;br /&gt;applied until the suggestion is approved and applied.&lt;br /&gt;Use the returned suggestion ID with `GetFlagSuggestion`, `ApproveFlagSuggestion`,&lt;br /&gt;`RejectFlagSuggestion`, or `DeleteFlagSuggestion`.&lt;br /&gt;&lt;br /&gt;While backend approvals are enabled, a conflicting suggestion that is pending, or approved but&lt;br /&gt;not yet applied, returns `409 Conflict` without applying the change, including for callers with&lt;br /&gt;override permission or when approval is no longer required.

```sql
EXEC datadog.software_delivery.feature_flag_environments.disable_feature_flag_environment 
@feature_flag_id='{{ feature_flag_id }}' --required, 
@environment_id='{{ environment_id }}' --required 
;
```
</TabItem>
<TabItem value="enable_feature_flag_environment">

Enables a feature flag in a specific environment.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and this change requires approval, callers without&lt;br /&gt;the Feature Flag Approvals Override permission receive `201 Created` with a persisted&lt;br /&gt;suggestion, in the same format as the `GetFlagSuggestion` response. The change is not&lt;br /&gt;applied until the suggestion is approved and applied.&lt;br /&gt;Use the returned suggestion ID with `GetFlagSuggestion`, `ApproveFlagSuggestion`,&lt;br /&gt;`RejectFlagSuggestion`, or `DeleteFlagSuggestion`.&lt;br /&gt;&lt;br /&gt;While backend approvals are enabled, a conflicting suggestion that is pending, or approved but&lt;br /&gt;not yet applied, returns `409 Conflict` without applying the change, including for callers with&lt;br /&gt;override permission or when approval is no longer required.

```sql
EXEC datadog.software_delivery.feature_flag_environments.enable_feature_flag_environment 
@feature_flag_id='{{ feature_flag_id }}' --required, 
@environment_id='{{ environment_id }}' --required 
;
```
</TabItem>
</Tabs>
