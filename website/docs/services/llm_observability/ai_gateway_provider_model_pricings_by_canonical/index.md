--- 
title: ai_gateway_provider_model_pricings_by_canonical
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_gateway_provider_model_pricings_by_canonical
  - llm_observability
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_gateway_provider_model_pricings_by_canonical resource in the datadog llm_observability service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_gateway_provider_model_pricings_by_canonical</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_gateway_provider_model_pricings_by_canonical" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.llm_observability.ai_gateway_provider_model_pricings_by_canonical" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_aigateway_model_pricing_by_canonical"
    values={[
        { label: 'get_aigateway_model_pricing_by_canonical', value: 'get_aigateway_model_pricing_by_canonical' }
    ]}
>
<TabItem value="get_aigateway_model_pricing_by_canonical">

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
    <td>Resource identifier. (example: gpt-4o)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a model pricing resource.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Model pricing resource type. (model-pricing) (example: model-pricing)</td>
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
    <td><a href="#get_aigateway_model_pricing_by_canonical"><CopyableCode code="get_aigateway_model_pricing_by_canonical" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-provider_id"><code>provider_id</code></a>, <a href="#parameter-canonical"><code>canonical</code></a></td>
    <td></td>
    <td>Get a provider model's pricing override and effective pricing source, naming the model in the `canonical` query parameter. Unlike the endpoint that takes the canonical ID in the path, this one accepts canonical IDs that contain `/`. Requires `ai_gateway_config_read` and provider View. Catalog and pricing metadata inherit provider access. Direct reads of hidden resources return 404.</td>
</tr>
<tr>
    <td><a href="#update_aigateway_model_pricing_by_canonical"><CopyableCode code="update_aigateway_model_pricing_by_canonical" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-provider_id"><code>provider_id</code></a>, <a href="#parameter-canonical"><code>canonical</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Set a provider model's pricing override, naming the model in the `canonical` query parameter. Unlike the endpoint that takes the canonical ID in the path, this one accepts canonical IDs that contain `/`. Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.</td>
</tr>
<tr>
    <td><a href="#delete_aigateway_model_pricing_by_canonical"><CopyableCode code="delete_aigateway_model_pricing_by_canonical" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-provider_id"><code>provider_id</code></a>, <a href="#parameter-canonical"><code>canonical</code></a></td>
    <td></td>
    <td>Clear a provider model's pricing override, naming the model in the `canonical` query parameter. Unlike the endpoint that takes the canonical ID in the path, this one accepts canonical IDs that contain `/`. Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.</td>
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
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_aigateway_model_pricing_by_canonical"
    values={[
        { label: 'get_aigateway_model_pricing_by_canonical', value: 'get_aigateway_model_pricing_by_canonical' }
    ]}
>
<TabItem value="get_aigateway_model_pricing_by_canonical">

Get a provider model's pricing override and effective pricing source, naming the model in the `canonical` query parameter. Unlike the endpoint that takes the canonical ID in the path, this one accepts canonical IDs that contain `/`. Requires `ai_gateway_config_read` and provider View. Catalog and pricing metadata inherit provider access. Direct reads of hidden resources return 404.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_provider_model_pricings_by_canonical
WHERE provider_id = '{{ provider_id }}' -- required
AND canonical = '{{ canonical }}' -- required
;
```
</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_aigateway_model_pricing_by_canonical"
    values={[
        { label: 'update_aigateway_model_pricing_by_canonical', value: 'update_aigateway_model_pricing_by_canonical' }
    ]}
>
<TabItem value="update_aigateway_model_pricing_by_canonical">

Set a provider model's pricing override, naming the model in the `canonical` query parameter. Unlike the endpoint that takes the canonical ID in the path, this one accepts canonical IDs that contain `/`. Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.

```sql
REPLACE datadog.llm_observability.ai_gateway_provider_model_pricings_by_canonical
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
    defaultValue="delete_aigateway_model_pricing_by_canonical"
    values={[
        { label: 'delete_aigateway_model_pricing_by_canonical', value: 'delete_aigateway_model_pricing_by_canonical' }
    ]}
>
<TabItem value="delete_aigateway_model_pricing_by_canonical">

Clear a provider model's pricing override, naming the model in the `canonical` query parameter. Unlike the endpoint that takes the canonical ID in the path, this one accepts canonical IDs that contain `/`. Requires `ai_gateway_config_write` and provider Edit. Models and pricing inherit provider access.

```sql
DELETE FROM datadog.llm_observability.ai_gateway_provider_model_pricings_by_canonical
WHERE provider_id = '{{ provider_id }}' --required
AND canonical = '{{ canonical }}' --required
;
```
</TabItem>
</Tabs>
