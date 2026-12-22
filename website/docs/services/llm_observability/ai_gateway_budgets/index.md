--- 
title: ai_gateway_budgets
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_gateway_budgets
  - llm_observability
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_gateway_budgets resource in the datadog llm_observability service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_gateway_budgets</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_gateway_budgets" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.llm_observability.ai_gateway_budgets" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_ai_gateway_budget"
    values={[
        { label: 'get_ai_gateway_budget', value: 'get_ai_gateway_budget' },
        { label: 'list_ai_gateway_budgets', value: 'list_ai_gateway_budgets' }
    ]}
>
<TabItem value="get_ai_gateway_budget">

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
    <td>Resource identifier. (example: 11111111-1111-1111-1111-111111111111)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>AI Gateway budget configuration and metadata.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>AI Gateway budget resource type. (budgets) (example: budgets)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_ai_gateway_budgets">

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
    <td>Resource identifier. (example: 11111111-1111-1111-1111-111111111111)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Budget configuration including spend and capacity for the active accounting window.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>AI Gateway budget resource type. (budgets) (example: budgets)</td>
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
    <td><a href="#get_ai_gateway_budget"><CopyableCode code="get_ai_gateway_budget" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Get a spend budget by ID, including its capacity, scope, reset window, warning threshold, and enforcement mode.&lt;br /&gt;Requires parent-budget View in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404.</td>
</tr>
<tr>
    <td><a href="#list_ai_gateway_budgets"><CopyableCode code="list_ai_gateway_budgets" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List spend budgets for the organization, including active-window spend and effective capacity.&lt;br /&gt;Requires `ai_gateway_config_read` and budget View. Hidden budgets are omitted before loading their detailed usage.&lt;br /&gt;This visible collection must not be used to reconstruct complete organization spend totals.</td>
</tr>
<tr>
    <td><a href="#create_ai_gateway_budget"><CopyableCode code="create_ai_gateway_budget" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a spend budget. Scope tags may include provider, model, and custom dimensions.&lt;br /&gt;Reserved metadata keys are rejected.&lt;br /&gt;Creation uses the existing coarse configuration-write permission.&lt;br /&gt;Supply `bindings` to set initial View/Edit grants before the budget is created. The caller must retain Edit access,&lt;br /&gt;and a failed initial policy write prevents creation. Invalid bindings return HTTP 400; policy-write authorization&lt;br /&gt;denials return HTTP 403. Omit `bindings` or send an empty list to use unrestricted defaults.&lt;br /&gt;To change sharing after creation, update the restriction policy using the returned budget UUID.</td>
</tr>
<tr>
    <td><a href="#update_ai_gateway_budget"><CopyableCode code="update_ai_gateway_budget" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-id"><code>id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a budget's mutable definition. Only the attributes sent are changed. Capacity changes apply to future&lt;br /&gt;accounting periods unless `apply_to_current_period` is true.&lt;br /&gt;&lt;br /&gt;You can change the budget's scope (the requests it covers): `user_id`, `team_id`, and `tags` on a budget&lt;br /&gt;without a selector, or the `values` of each `selector` entry on a template budget. New requests match the&lt;br /&gt;new scope shortly after the update. Spend already counted in the current period is kept unless&lt;br /&gt;`track_existing` is true, which recounts the period with the new scope. If the scope change is saved but its&lt;br /&gt;recount fails (`track_existing_status` is `failed`), finish it with an update that sets `track_existing` to&lt;br /&gt;`true` and passes the `scope_updated_at` from that response as `expected_scope_updated_at`, so the retry&lt;br /&gt;recounts the same scope. The window policy and a template budget's dimensions and `per_value` splits cannot change. To&lt;br /&gt;change them, create a new budget.&lt;br /&gt;&lt;br /&gt;Returns 400 when a scope attribute does not apply to the budget or a selector change alters its dimensions&lt;br /&gt;or `per_value` flags or breaks the list rules described on `selector`. If the request sends a scope&lt;br /&gt;attribute, returns 403 when the current or new scope names a provider or model you cannot view. Returns 409&lt;br /&gt;when the new scope duplicates another budget or the scope changed concurrently, including when&lt;br /&gt;`expected_scope_updated_at` no longer matches. That check detects only scope changes whose timestamps differ&lt;br /&gt;at millisecond precision.&lt;br /&gt;&lt;br /&gt;Requires parent-budget View and Edit in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404. Visible budgets without Edit return 403.</td>
</tr>
<tr>
    <td><a href="#delete_ai_gateway_budget"><CopyableCode code="delete_ai_gateway_budget" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Archive a spend budget by ID while retaining its accounting history.&lt;br /&gt;Requires parent-budget View and Edit in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404. Visible budgets without Edit return 403. Archiving retains the restriction policy and accounting history.</td>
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
<tr id="parameter-id">
    <td><CopyableCode code="id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Budget UUID. (example: 11111111-1111-1111-1111-111111111111)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_ai_gateway_budget"
    values={[
        { label: 'get_ai_gateway_budget', value: 'get_ai_gateway_budget' },
        { label: 'list_ai_gateway_budgets', value: 'list_ai_gateway_budgets' }
    ]}
>
<TabItem value="get_ai_gateway_budget">

Get a spend budget by ID, including its capacity, scope, reset window, warning threshold, and enforcement mode.&lt;br /&gt;Requires parent-budget View in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_budgets
WHERE id = '{{ id }}' -- required
;
```
</TabItem>
<TabItem value="list_ai_gateway_budgets">

List spend budgets for the organization, including active-window spend and effective capacity.&lt;br /&gt;Requires `ai_gateway_config_read` and budget View. Hidden budgets are omitted before loading their detailed usage.&lt;br /&gt;This visible collection must not be used to reconstruct complete organization spend totals.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_budgets
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_ai_gateway_budget"
    values={[
        { label: 'create_ai_gateway_budget', value: 'create_ai_gateway_budget' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_ai_gateway_budget">

Create a spend budget. Scope tags may include provider, model, and custom dimensions.&lt;br /&gt;Reserved metadata keys are rejected.&lt;br /&gt;Creation uses the existing coarse configuration-write permission.&lt;br /&gt;Supply `bindings` to set initial View/Edit grants before the budget is created. The caller must retain Edit access,&lt;br /&gt;and a failed initial policy write prevents creation. Invalid bindings return HTTP 400; policy-write authorization&lt;br /&gt;denials return HTTP 403. Omit `bindings` or send an empty list to use unrestricted defaults.&lt;br /&gt;To change sharing after creation, update the restriction policy using the returned budget UUID.

```sql
INSERT INTO datadog.llm_observability.ai_gateway_budgets (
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
- name: ai_gateway_budgets
  props:
    - name: data
      description: |
        Data used to create an AI Gateway budget.
      value:
        attributes:
          bindings:
            - principals: "{{ principals }}"
              relation: "{{ relation }}"
          capacity_microcents: {{ capacity_microcents }}
          enforcement: "{{ enforcement }}"
          name: "{{ name }}"
          selector:
            - dim: "{{ dim }}"
              per_value: {{ per_value }}
              values: "{{ values }}"
          tags: "{{ tags }}"
          team_id: "{{ team_id }}"
          track_existing: {{ track_existing }}
          user_id: "{{ user_id }}"
          warning_threshold: {{ warning_threshold }}
          window_policy: "{{ window_policy }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_ai_gateway_budget"
    values={[
        { label: 'update_ai_gateway_budget', value: 'update_ai_gateway_budget' }
    ]}
>
<TabItem value="update_ai_gateway_budget">

Update a budget's mutable definition. Only the attributes sent are changed. Capacity changes apply to future&lt;br /&gt;accounting periods unless `apply_to_current_period` is true.&lt;br /&gt;&lt;br /&gt;You can change the budget's scope (the requests it covers): `user_id`, `team_id`, and `tags` on a budget&lt;br /&gt;without a selector, or the `values` of each `selector` entry on a template budget. New requests match the&lt;br /&gt;new scope shortly after the update. Spend already counted in the current period is kept unless&lt;br /&gt;`track_existing` is true, which recounts the period with the new scope. If the scope change is saved but its&lt;br /&gt;recount fails (`track_existing_status` is `failed`), finish it with an update that sets `track_existing` to&lt;br /&gt;`true` and passes the `scope_updated_at` from that response as `expected_scope_updated_at`, so the retry&lt;br /&gt;recounts the same scope. The window policy and a template budget's dimensions and `per_value` splits cannot change. To&lt;br /&gt;change them, create a new budget.&lt;br /&gt;&lt;br /&gt;Returns 400 when a scope attribute does not apply to the budget or a selector change alters its dimensions&lt;br /&gt;or `per_value` flags or breaks the list rules described on `selector`. If the request sends a scope&lt;br /&gt;attribute, returns 403 when the current or new scope names a provider or model you cannot view. Returns 409&lt;br /&gt;when the new scope duplicates another budget or the scope changed concurrently, including when&lt;br /&gt;`expected_scope_updated_at` no longer matches. That check detects only scope changes whose timestamps differ&lt;br /&gt;at millisecond precision.&lt;br /&gt;&lt;br /&gt;Requires parent-budget View and Edit in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404. Visible budgets without Edit return 403.

```sql
UPDATE datadog.llm_observability.ai_gateway_budgets
SET 
data = '{{ data }}'
WHERE 
id = '{{ id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_ai_gateway_budget"
    values={[
        { label: 'delete_ai_gateway_budget', value: 'delete_ai_gateway_budget' }
    ]}
>
<TabItem value="delete_ai_gateway_budget">

Archive a spend budget by ID while retaining its accounting history.&lt;br /&gt;Requires parent-budget View and Edit in addition to the existing coarse permission.&lt;br /&gt;Child counters and historical windows inherit access from the immutable parent budget UUID.&lt;br /&gt;Hidden and absent budgets return 404. Visible budgets without Edit return 403. Archiving retains the restriction policy and accounting history.

```sql
DELETE FROM datadog.llm_observability.ai_gateway_budgets
WHERE id = '{{ id }}' --required
;
```
</TabItem>
</Tabs>
