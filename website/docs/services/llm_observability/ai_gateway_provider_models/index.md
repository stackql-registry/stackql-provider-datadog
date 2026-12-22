--- 
title: ai_gateway_provider_models
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_gateway_provider_models
  - llm_observability
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_gateway_provider_models resource in the datadog llm_observability service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_gateway_provider_models</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_gateway_provider_models" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.llm_observability.ai_gateway_provider_models" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_ai_gateway_models"
    values={[
        { label: 'list_ai_gateway_models', value: 'list_ai_gateway_models' },
        { label: 'list_ai_gateway_provider_models', value: 'list_ai_gateway_provider_models' }
    ]}
>
<TabItem value="list_ai_gateway_models">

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
    <td>Resource identifier. (example: 101)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Model catalog entry configuration and metadata.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Model catalog entry resource type. (model-catalog-entries) (example: model-catalog-entries)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_ai_gateway_provider_models">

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
    <td>Resource identifier. (example: gpt-5.2-codex)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Model discovered from a provider integration account.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Discovered provider model resource type. (provider-models) (example: provider-models)</td>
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
    <td><a href="#list_ai_gateway_models"><CopyableCode code="list_ai_gateway_models" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-provider_id"><code>provider_id</code></a></td>
    <td></td>
    <td>List all model catalog entries for a provider. Requires `ai_gateway_config_read` and provider View. Catalog and pricing metadata inherit provider access. Lists omit hidden entries; direct reads of hidden resources return 404.</td>
</tr>
<tr>
    <td><a href="#list_ai_gateway_provider_models"><CopyableCode code="list_ai_gateway_provider_models" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-integration_type"><code>integration_type</code></a>, <a href="#parameter-integration_account_id"><code>integration_account_id</code></a></td>
    <td><a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-location"><code>location</code></a>, <a href="#parameter-bedrock_region"><code>bedrock_region</code></a>, <a href="#parameter-foundry_resource_id"><code>foundry_resource_id</code></a></td>
    <td>List live models available to a provider integration account that supports model discovery.</td>
</tr>
<tr>
    <td><a href="#create_ai_gateway_model"><CopyableCode code="create_ai_gateway_model" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-provider_id"><code>provider_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.&lt;br /&gt;Add a manually managed model catalog entry to a provider. Manually managed entries are not modified by&lt;br /&gt;automatic catalog synchronization.</td>
</tr>
<tr>
    <td><a href="#update_ai_gateway_model"><CopyableCode code="update_ai_gateway_model" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-provider_id"><code>provider_id</code></a>, <a href="#parameter-canonical"><code>canonical</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a manually managed model catalog entry. Discovered entries are read-only. A canonical ID that contains `/` can't be sent in the path; use the `/api/v2/providers/&#123;provider_id&#125;/model` endpoint with the `canonical` query parameter instead. Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.</td>
</tr>
<tr>
    <td><a href="#delete_ai_gateway_model"><CopyableCode code="delete_ai_gateway_model" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-provider_id"><code>provider_id</code></a>, <a href="#parameter-canonical"><code>canonical</code></a></td>
    <td></td>
    <td>Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.&lt;br /&gt;Delete a manually managed model catalog entry by its canonical model ID. Discovered entries are read-only.&lt;br /&gt;A canonical ID that contains `/` can't be sent in the path; use the `/api/v2/providers/&#123;provider_id&#125;/model` endpoint with the `canonical` query parameter instead.</td>
</tr>
<tr>
    <td><a href="#delete_aigateway_model_by_canonical"><CopyableCode code="delete_aigateway_model_by_canonical" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-provider_id"><code>provider_id</code></a>, <a href="#parameter-canonical"><code>canonical</code></a></td>
    <td></td>
    <td>Delete a manually managed model catalog entry, naming the model in the `canonical` query parameter. Discovered entries are read-only. Unlike the endpoint that takes the canonical ID in the path, this one accepts canonical IDs that contain `/`. Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.</td>
</tr>
<tr>
    <td><a href="#update_aigateway_model_by_canonical"><CopyableCode code="update_aigateway_model_by_canonical" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-provider_id"><code>provider_id</code></a>, <a href="#parameter-canonical"><code>canonical</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a manually managed model catalog entry, naming the model in the `canonical` query parameter. Discovered entries are read-only. Unlike the endpoint that takes the canonical ID in the path, this one accepts canonical IDs that contain `/`. Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.</td>
</tr>
<tr>
    <td><a href="#bulk_create_ai_gateway_models"><CopyableCode code="bulk_create_ai_gateway_models" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-provider_id"><code>provider_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.&lt;br /&gt;Add multiple manually managed model catalog entries to a provider in a single request. Manually managed&lt;br /&gt;entries are not modified by automatic catalog synchronization.</td>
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
<tr id="parameter-canonical">
    <td><CopyableCode code="canonical" /></td>
    <td><code>string</code></td>
    <td>Canonical model identifier. It can contain `/`, such as `openai/gpt-4o`. (example: openai/gpt-4o)</td>
</tr>
<tr id="parameter-integration_account_id">
    <td><CopyableCode code="integration_account_id" /></td>
    <td><code>string</code></td>
    <td>Provider integration account ID. (example: account-123)</td>
</tr>
<tr id="parameter-integration_type">
    <td><CopyableCode code="integration_type" /></td>
    <td><code>string</code></td>
    <td>Provider integration type. (example: openai)</td>
</tr>
<tr id="parameter-provider_id">
    <td><CopyableCode code="provider_id" /></td>
    <td><code>integer (int64)</code></td>
    <td>Provider ID. (example: 42)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-bedrock_region">
    <td><CopyableCode code="bedrock_region" /></td>
    <td><code>string</code></td>
    <td>AWS region used for Bedrock model discovery. Required for Amazon Bedrock integrations. (example: us-east-1)</td>
</tr>
<tr id="parameter-foundry_resource_id">
    <td><CopyableCode code="foundry_resource_id" /></td>
    <td><code>string</code></td>
    <td>ARM resource ID of the Azure AI Foundry resource used for model discovery. Required for Azure AI Foundry integrations. (example: /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/ai/providers/Microsoft.CognitiveServices/accounts/my-foundry)</td>
</tr>
<tr id="parameter-location">
    <td><CopyableCode code="location" /></td>
    <td><code>string</code></td>
    <td>Optional GCP location used for Gemini model discovery. Defaults to global. (example: us-central1)</td>
</tr>
<tr id="parameter-project_id">
    <td><CopyableCode code="project_id" /></td>
    <td><code>string</code></td>
    <td>GCP project ID used for Gemini model discovery. Required for Gemini integrations. (example: my-project)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_ai_gateway_models"
    values={[
        { label: 'list_ai_gateway_models', value: 'list_ai_gateway_models' },
        { label: 'list_ai_gateway_provider_models', value: 'list_ai_gateway_provider_models' }
    ]}
>
<TabItem value="list_ai_gateway_models">

List all model catalog entries for a provider. Requires `ai_gateway_config_read` and provider View. Catalog and pricing metadata inherit provider access. Lists omit hidden entries; direct reads of hidden resources return 404.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_provider_models
WHERE provider_id = '{{ provider_id }}' -- required
;
```
</TabItem>
<TabItem value="list_ai_gateway_provider_models">

List live models available to a provider integration account that supports model discovery.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_provider_models
WHERE integration_type = '{{ integration_type }}' -- required
AND integration_account_id = '{{ integration_account_id }}' -- required
AND project_id = '{{ project_id }}'
AND location = '{{ location }}'
AND bedrock_region = '{{ bedrock_region }}'
AND foundry_resource_id = '{{ foundry_resource_id }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_ai_gateway_model"
    values={[
        { label: 'create_ai_gateway_model', value: 'create_ai_gateway_model' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_ai_gateway_model">

Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.&lt;br /&gt;Add a manually managed model catalog entry to a provider. Manually managed entries are not modified by&lt;br /&gt;automatic catalog synchronization.

```sql
INSERT INTO datadog.llm_observability.ai_gateway_provider_models (
data,
provider_id
)
SELECT 
'{{ data }}' /* required */,
'{{ provider_id }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: ai_gateway_provider_models
  props:
    - name: provider_id
      value: "{{ provider_id }}"
      description: Required parameter for the ai_gateway_provider_models resource.
    - name: data
      description: |
        Data used to create a model catalog entry.
      value:
        attributes:
          model_id_canonical: "{{ model_id_canonical }}"
          model_id_wire: "{{ model_id_wire }}"
          supported_operations:
            - "{{ supported_operations }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_ai_gateway_model"
    values={[
        { label: 'update_ai_gateway_model', value: 'update_ai_gateway_model' }
    ]}
>
<TabItem value="update_ai_gateway_model">

Update a manually managed model catalog entry. Discovered entries are read-only. A canonical ID that contains `/` can't be sent in the path; use the `/api/v2/providers/&#123;provider_id&#125;/model` endpoint with the `canonical` query parameter instead. Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.

```sql
UPDATE datadog.llm_observability.ai_gateway_provider_models
SET 
data = '{{ data }}'
WHERE 
provider_id = '{{ provider_id }}' --required
AND canonical = '{{ canonical }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_ai_gateway_model"
    values={[
        { label: 'delete_ai_gateway_model', value: 'delete_ai_gateway_model' }
    ]}
>
<TabItem value="delete_ai_gateway_model">

Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.&lt;br /&gt;Delete a manually managed model catalog entry by its canonical model ID. Discovered entries are read-only.&lt;br /&gt;A canonical ID that contains `/` can't be sent in the path; use the `/api/v2/providers/&#123;provider_id&#125;/model` endpoint with the `canonical` query parameter instead.

```sql
DELETE FROM datadog.llm_observability.ai_gateway_provider_models
WHERE provider_id = '{{ provider_id }}' --required
AND canonical = '{{ canonical }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="delete_aigateway_model_by_canonical"
    values={[
        { label: 'delete_aigateway_model_by_canonical', value: 'delete_aigateway_model_by_canonical' },
        { label: 'update_aigateway_model_by_canonical', value: 'update_aigateway_model_by_canonical' },
        { label: 'bulk_create_ai_gateway_models', value: 'bulk_create_ai_gateway_models' }
    ]}
>
<TabItem value="delete_aigateway_model_by_canonical">

Delete a manually managed model catalog entry, naming the model in the `canonical` query parameter. Discovered entries are read-only. Unlike the endpoint that takes the canonical ID in the path, this one accepts canonical IDs that contain `/`. Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.

```sql
EXEC datadog.llm_observability.ai_gateway_provider_models.delete_aigateway_model_by_canonical 
@provider_id='{{ provider_id }}' --required, 
@canonical='{{ canonical }}' --required 
;
```
</TabItem>
<TabItem value="update_aigateway_model_by_canonical">

Update a manually managed model catalog entry, naming the model in the `canonical` query parameter. Discovered entries are read-only. Unlike the endpoint that takes the canonical ID in the path, this one accepts canonical IDs that contain `/`. Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.

```sql
EXEC datadog.llm_observability.ai_gateway_provider_models.update_aigateway_model_by_canonical 
@provider_id='{{ provider_id }}' --required, 
@canonical='{{ canonical }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="bulk_create_ai_gateway_models">

Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.&lt;br /&gt;Add multiple manually managed model catalog entries to a provider in a single request. Manually managed&lt;br /&gt;entries are not modified by automatic catalog synchronization.

```sql
EXEC datadog.llm_observability.ai_gateway_provider_models.bulk_create_ai_gateway_models 
@provider_id='{{ provider_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
