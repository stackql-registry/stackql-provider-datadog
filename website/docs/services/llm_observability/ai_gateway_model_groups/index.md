--- 
title: ai_gateway_model_groups
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_gateway_model_groups
  - llm_observability
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_gateway_model_groups resource in the datadog llm_observability service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_gateway_model_groups</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_gateway_model_groups" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.llm_observability.ai_gateway_model_groups" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_ai_gateway_model_group"
    values={[
        { label: 'get_ai_gateway_model_group', value: 'get_ai_gateway_model_group' },
        { label: 'list_ai_gateway_model_groups', value: 'list_ai_gateway_model_groups' }
    ]}
>
<TabItem value="get_ai_gateway_model_group">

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
    <td><code>string</code></td>
    <td>Resource identifier. (example: 7)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Complete AI Gateway model group configuration.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>AI Gateway model group resource type. (model-groups) (example: model-groups)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_ai_gateway_model_groups">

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
    <td><code>string</code></td>
    <td>Resource identifier. (example: 7)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Complete AI Gateway model group configuration.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>AI Gateway model group resource type. (model-groups) (example: model-groups)</td>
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
    <td><a href="#get_ai_gateway_model_group"><CopyableCode code="get_ai_gateway_model_group" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Get a named policy or the explicit organization-wide policy by id "default". Requires configuration read permission and policy View, including for the default policy. Hidden policies are omitted from lists and return the same not-found response as missing policies. Provider selections cover current and future models and are returned separately from individual model selections.</td>
</tr>
<tr>
    <td><a href="#list_ai_gateway_model_groups"><CopyableCode code="list_ai_gateway_model_groups" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List model groups the user can view. The organization-wide policy has id "default" and explicit model, provider, and route selections. Missing or empty selections grant no organization-wide access. Its audience is fixed to the organization; it cannot be renamed or deleted. Named policies retain their access bindings. Requires configuration read permission and policy View, including for the default policy. Hidden policies are omitted from lists and return the same not-found response as missing policies.</td>
</tr>
<tr>
    <td><a href="#create_ai_gateway_model_group"><CopyableCode code="create_ai_gateway_model_group" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create an AI Gateway model group from a name and any combination of model catalog entries, providers, and&lt;br /&gt;routing rules, with optional fast-mode and reasoning limits. Include initial access bindings when creating a&lt;br /&gt;restricted policy. If the bindings cannot be applied, the policy is not created. To update sharing on an&lt;br /&gt;existing policy, use the restriction policy API. If a creation request fails without confirming whether the&lt;br /&gt;policy was created, check the policy list before retrying to avoid duplicates.</td>
</tr>
<tr>
    <td><a href="#update_ai_gateway_model_group"><CopyableCode code="update_ai_gateway_model_group" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-id"><code>id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a model group. For id "default", save membership and request options atomically with expected_revision. Empty selections grant no organization-wide access. Applicable authorized named policies override organization-wide request options; a rejected named-policy request cannot fall back to organization-wide options. The organization-wide audience is fixed and grants resource use only. Requires configuration write permission and policy View and Edit, including for the default policy. Management visibility does not change the inference audience or Run access.</td>
</tr>
<tr>
    <td><a href="#delete_ai_gateway_model_group"><CopyableCode code="delete_ai_gateway_model_group" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Delete a named model group. The organization-wide policy cannot be deleted. Requires configuration write permission and edit access to the group.</td>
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
    <td><code>string</code></td>
    <td>Model group ID, or "default" for the explicit organization-wide access policy. (example: 7)</td>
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
    defaultValue="get_ai_gateway_model_group"
    values={[
        { label: 'get_ai_gateway_model_group', value: 'get_ai_gateway_model_group' },
        { label: 'list_ai_gateway_model_groups', value: 'list_ai_gateway_model_groups' }
    ]}
>
<TabItem value="get_ai_gateway_model_group">

Get a named policy or the explicit organization-wide policy by id "default". Requires configuration read permission and policy View, including for the default policy. Hidden policies are omitted from lists and return the same not-found response as missing policies. Provider selections cover current and future models and are returned separately from individual model selections.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_model_groups
WHERE id = '{{ id }}' -- required
;
```
</TabItem>
<TabItem value="list_ai_gateway_model_groups">

List model groups the user can view. The organization-wide policy has id "default" and explicit model, provider, and route selections. Missing or empty selections grant no organization-wide access. Its audience is fixed to the organization; it cannot be renamed or deleted. Named policies retain their access bindings. Requires configuration read permission and policy View, including for the default policy. Hidden policies are omitted from lists and return the same not-found response as missing policies.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_model_groups
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_ai_gateway_model_group"
    values={[
        { label: 'create_ai_gateway_model_group', value: 'create_ai_gateway_model_group' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_ai_gateway_model_group">

Create an AI Gateway model group from a name and any combination of model catalog entries, providers, and&lt;br /&gt;routing rules, with optional fast-mode and reasoning limits. Include initial access bindings when creating a&lt;br /&gt;restricted policy. If the bindings cannot be applied, the policy is not created. To update sharing on an&lt;br /&gt;existing policy, use the restriction policy API. If a creation request fails without confirming whether the&lt;br /&gt;policy was created, check the policy list before retrying to avoid duplicates.

```sql
INSERT INTO datadog.llm_observability.ai_gateway_model_groups (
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
- name: ai_gateway_model_groups
  props:
    - name: data
      description: |
        Data used to create an AI Gateway model group.
      value:
        attributes:
          allow_fast_mode: {{ allow_fast_mode }}
          bindings:
            - principals: "{{ principals }}"
              relation: "{{ relation }}"
          expires_at: "{{ expires_at }}"
          max_reasoning_level: "{{ max_reasoning_level }}"
          model_ids:
            - {{ model_ids }}
          name: "{{ name }}"
          provider_ids:
            - {{ provider_ids }}
          routing_rule_slugs:
            - "{{ routing_rule_slugs }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_ai_gateway_model_group"
    values={[
        { label: 'update_ai_gateway_model_group', value: 'update_ai_gateway_model_group' }
    ]}
>
<TabItem value="update_ai_gateway_model_group">

Update a model group. For id "default", save membership and request options atomically with expected_revision. Empty selections grant no organization-wide access. Applicable authorized named policies override organization-wide request options; a rejected named-policy request cannot fall back to organization-wide options. The organization-wide audience is fixed and grants resource use only. Requires configuration write permission and policy View and Edit, including for the default policy. Management visibility does not change the inference audience or Run access.

```sql
UPDATE datadog.llm_observability.ai_gateway_model_groups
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
    defaultValue="delete_ai_gateway_model_group"
    values={[
        { label: 'delete_ai_gateway_model_group', value: 'delete_ai_gateway_model_group' }
    ]}
>
<TabItem value="delete_ai_gateway_model_group">

Delete a named model group. The organization-wide policy cannot be deleted. Requires configuration write permission and edit access to the group.

```sql
DELETE FROM datadog.llm_observability.ai_gateway_model_groups
WHERE id = '{{ id }}' --required
;
```
</TabItem>
</Tabs>
