--- 
title: ai_gateway_providers
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_gateway_providers
  - llm_observability
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_gateway_providers resource in the datadog llm_observability service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_gateway_providers</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_gateway_providers" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.llm_observability.ai_gateway_providers" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_ai_gateway_provider"
    values={[
        { label: 'get_ai_gateway_provider', value: 'get_ai_gateway_provider' },
        { label: 'list_ai_gateway_providers', value: 'list_ai_gateway_providers' }
    ]}
>
<TabItem value="get_ai_gateway_provider">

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
    <td>Resource identifier. (example: 42)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>AI Gateway provider configuration and metadata.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Provider relationships.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>AI Gateway provider resource type. (providers) (example: providers)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_ai_gateway_providers">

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
    <td>Resource identifier. (example: 42)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>AI Gateway provider configuration and metadata.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Provider relationships.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>AI Gateway provider resource type. (providers) (example: providers)</td>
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
    <td><a href="#get_ai_gateway_provider"><CopyableCode code="get_ai_gateway_provider" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Get a provider by ID, including its routing slug, integration account, and cost multiplier. Credentials stay in the integration account and are never returned. Requires `ai_gateway_config_read` and provider View. Catalog and pricing metadata inherit provider access. Lists omit hidden entries; direct reads of hidden resources return 404.</td>
</tr>
<tr>
    <td><a href="#list_ai_gateway_providers"><CopyableCode code="list_ai_gateway_providers" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List the model providers connected to the organization. Credentials stay in each provider's integration account and are never returned. Requires `ai_gateway_config_read` and provider View. Catalog and pricing metadata inherit provider access. Lists omit hidden entries; direct reads of hidden resources return 404.</td>
</tr>
<tr>
    <td><a href="#create_ai_gateway_provider"><CopyableCode code="create_ai_gateway_provider" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Creating a provider requires `ai_gateway_config_write`. No provider View check applies before creation.&lt;br /&gt;Create a provider and its initial model catalog. All discovered models are enabled; optional models are&lt;br /&gt;added as manually managed entries. The slug is the immutable routing identifier.&lt;br /&gt;Provider and initial catalog rows are saved in one transaction. Initial sharing is unavailable:&lt;br /&gt;supplying initial_bindings returns 503 with stage initial_permissions and outcome not_saved.&lt;br /&gt;A failed database commit can return 503 with stage database_commit and outcome unknown; check the&lt;br /&gt;provider list before retrying. Creation without initial_bindings keeps normal unrestricted defaults.</td>
</tr>
<tr>
    <td><a href="#update_ai_gateway_provider"><CopyableCode code="update_ai_gateway_provider" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-id"><code>id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a provider's display name or cost multiplier. Provider type, integration settings, and slug are immutable. Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.</td>
</tr>
<tr>
    <td><a href="#delete_ai_gateway_provider"><CopyableCode code="delete_ai_gateway_provider" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td><a href="#parameter-force"><code>force</code></a></td>
    <td>Requires `ai_gateway_config_write` and provider View/Edit. Models and pricing inherit provider access. Every affected route and policy membership requires the corresponding Edit permission; force=true never bypasses authorization. Providers used by routing rules return provider_in_use with HTTP 409. Each JSON:API error item's `meta` contains blocked, restricted_dependencies, policies, rules_to_delete, and rules_to_update. Visible policy entries contain id, name, and editable; visible route entries contain id, slug, and editable. Hidden dependencies are omitted from every collection and reported only by restricted_dependencies. A blocked response changes no configuration; an authorized editor must first remove the blocking references. Retry with force=true to confirm an authorized cascade that removes provider targets and deletes rules left without targets. Surviving tiers keep their ordering and weights. A deletion that would rewrite a surviving tier with an unknown ordering_issue fails with HTTP 409 and code routing_rule_unknown_ordering until that rule is replaced or deleted.</td>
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
    <td><code>integer (int64)</code></td>
    <td>Provider ID. (example: 42)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-force">
    <td><CopyableCode code="force" /></td>
    <td><code>boolean</code></td>
    <td>Apply the routing rule changes returned by provider_in_use. Defaults to false.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_ai_gateway_provider"
    values={[
        { label: 'get_ai_gateway_provider', value: 'get_ai_gateway_provider' },
        { label: 'list_ai_gateway_providers', value: 'list_ai_gateway_providers' }
    ]}
>
<TabItem value="get_ai_gateway_provider">

Get a provider by ID, including its routing slug, integration account, and cost multiplier. Credentials stay in the integration account and are never returned. Requires `ai_gateway_config_read` and provider View. Catalog and pricing metadata inherit provider access. Lists omit hidden entries; direct reads of hidden resources return 404.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.llm_observability.ai_gateway_providers
WHERE id = '{{ id }}' -- required
;
```
</TabItem>
<TabItem value="list_ai_gateway_providers">

List the model providers connected to the organization. Credentials stay in each provider's integration account and are never returned. Requires `ai_gateway_config_read` and provider View. Catalog and pricing metadata inherit provider access. Lists omit hidden entries; direct reads of hidden resources return 404.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.llm_observability.ai_gateway_providers
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_ai_gateway_provider"
    values={[
        { label: 'create_ai_gateway_provider', value: 'create_ai_gateway_provider' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_ai_gateway_provider">

Creating a provider requires `ai_gateway_config_write`. No provider View check applies before creation.&lt;br /&gt;Create a provider and its initial model catalog. All discovered models are enabled; optional models are&lt;br /&gt;added as manually managed entries. The slug is the immutable routing identifier.&lt;br /&gt;Provider and initial catalog rows are saved in one transaction. Initial sharing is unavailable:&lt;br /&gt;supplying initial_bindings returns 503 with stage initial_permissions and outcome not_saved.&lt;br /&gt;A failed database commit can return 503 with stage database_commit and outcome unknown; check the&lt;br /&gt;provider list before retrying. Creation without initial_bindings keeps normal unrestricted defaults.

```sql
INSERT INTO datadog.llm_observability.ai_gateway_providers (
data
)
SELECT 
'{{ data }}' /* required */
RETURNING
data,
included
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: ai_gateway_providers
  props:
    - name: data
      description: |
        Data used to create an AI Gateway provider.
      value:
        attributes:
          cost_multiplier: {{ cost_multiplier }}
          credential_source: "{{ credential_source }}"
          initial_bindings:
            - principals: "{{ principals }}"
              relation: "{{ relation }}"
          integration_account_id: "{{ integration_account_id }}"
          integration_config:
            bedrock_region: "{{ bedrock_region }}"
            foundry_project: "{{ foundry_project }}"
            foundry_resource_id: "{{ foundry_resource_id }}"
            location: "{{ location }}"
            project_id: "{{ project_id }}"
            supported_operations:
              - "{{ supported_operations }}"
          known_provider: "{{ known_provider }}"
          models:
            - model_id_canonical: "{{ model_id_canonical }}"
              model_id_wire: "{{ model_id_wire }}"
              supported_operations: "{{ supported_operations }}"
          name: "{{ name }}"
          slug: "{{ slug }}"
          zdr_eligible: {{ zdr_eligible }}
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_ai_gateway_provider"
    values={[
        { label: 'update_ai_gateway_provider', value: 'update_ai_gateway_provider' }
    ]}
>
<TabItem value="update_ai_gateway_provider">

Update a provider's display name or cost multiplier. Provider type, integration settings, and slug are immutable. Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.

```sql
UPDATE datadog.llm_observability.ai_gateway_providers
SET 
data = '{{ data }}'
WHERE 
id = '{{ id }}' --required
AND data = '{{ data }}' --required
RETURNING
data,
included;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_ai_gateway_provider"
    values={[
        { label: 'delete_ai_gateway_provider', value: 'delete_ai_gateway_provider' }
    ]}
>
<TabItem value="delete_ai_gateway_provider">

Requires `ai_gateway_config_write` and provider View/Edit. Models and pricing inherit provider access. Every affected route and policy membership requires the corresponding Edit permission; force=true never bypasses authorization. Providers used by routing rules return provider_in_use with HTTP 409. Each JSON:API error item's `meta` contains blocked, restricted_dependencies, policies, rules_to_delete, and rules_to_update. Visible policy entries contain id, name, and editable; visible route entries contain id, slug, and editable. Hidden dependencies are omitted from every collection and reported only by restricted_dependencies. A blocked response changes no configuration; an authorized editor must first remove the blocking references. Retry with force=true to confirm an authorized cascade that removes provider targets and deletes rules left without targets. Surviving tiers keep their ordering and weights. A deletion that would rewrite a surviving tier with an unknown ordering_issue fails with HTTP 409 and code routing_rule_unknown_ordering until that rule is replaced or deleted.

```sql
DELETE FROM datadog.llm_observability.ai_gateway_providers
WHERE id = '{{ id }}' --required
AND force = '{{ force }}'
;
```
</TabItem>
</Tabs>
