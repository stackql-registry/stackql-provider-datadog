--- 
title: ai_gateway_rate_limits
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_gateway_rate_limits
  - llm_observability
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_gateway_rate_limits resource in the datadog llm_observability service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_gateway_rate_limits</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_gateway_rate_limits" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.llm_observability.ai_gateway_rate_limits" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_ai_gateway_rate_limit"
    values={[
        { label: 'get_ai_gateway_rate_limit', value: 'get_ai_gateway_rate_limit' },
        { label: 'list_ai_gateway_rate_limits', value: 'list_ai_gateway_rate_limits' }
    ]}
>
<TabItem value="get_ai_gateway_rate_limit">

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
    <td>Rate limit UUID. (example: 33333333-3333-3333-3333-333333333333)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an AI Gateway rate limit.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>AI Gateway rate limit resource type. (rate-limits) (example: rate-limits)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_ai_gateway_rate_limits">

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
    <td>Rate limit UUID. (example: 33333333-3333-3333-3333-333333333333)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an AI Gateway rate limit.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>AI Gateway rate limit resource type. (rate-limits) (example: rate-limits)</td>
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
    <td><a href="#get_ai_gateway_rate_limit"><CopyableCode code="get_ai_gateway_rate_limit" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Get a rate limit by ID, including its scope, per-minute request and token limits, and whether it is enabled. Requires View on the rate limit. Returns 404 when the caller can't view the rate limit.</td>
</tr>
<tr>
    <td><a href="#list_ai_gateway_rate_limits"><CopyableCode code="list_ai_gateway_rate_limits" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List the AI Gateway rate limits the caller can view. Protected provider and model references and their monitor links are redacted.</td>
</tr>
<tr>
    <td><a href="#create_ai_gateway_rate_limit"><CopyableCode code="create_ai_gateway_rate_limit" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a rate limit. All requests matching its scope share one allowance, unless a selector makes it a template, which gives each matched user, Team, or value its own allowance. Every matching rate limit applies. Returns 409 when another active rate limit has the same user, Team, tags, and selector, or when the organization already has the maximum number of rate limits. To restrict sharing, use the UUID from the 201 response in a separate POST to `/api/v2/restriction_policy/ai-gateway-rate-limit:&#123;uuid&#125;`. Until a restriction policy is applied, the rate limit has default unrestricted access. If the policy request fails, check the current policy and retry with the same UUID. For alert-mode rate limits, returns 400 (`monitor_rejected`) when the alert monitor violates a monitor tag policy. Fix the tag policy violation before retrying. If alert monitor provisioning is temporarily unavailable, retry later.</td>
</tr>
<tr>
    <td><a href="#update_ai_gateway_rate_limit"><CopyableCode code="update_ai_gateway_rate_limit" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-id"><code>id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a rate limit. Only the attributes sent are changed, and changes never reset current usage. Scope stays editable, except on a template rate limit, whose user_id, team_id, and tags are rejected with 400. Returns 409 when the rule was changed concurrently or the new scope duplicates another rule. Requires Edit. Omit all scope fields to preserve a restricted scope. Attempting to replace a restricted scope returns 403. Returns 404 when the caller can't view the rate limit.</td>
</tr>
<tr>
    <td><a href="#delete_ai_gateway_rate_limit"><CopyableCode code="delete_ai_gateway_rate_limit" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Archive a rate limit by ID. An archived rate limit no longer appears in lists or lookups, and its alert monitor is deleted. Requires Edit. Returns 404 when the caller can't view the rate limit. Archiving retains the restriction policy.</td>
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
    <td>Rate limit UUID. (example: 33333333-3333-3333-3333-333333333333)</td>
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
    defaultValue="get_ai_gateway_rate_limit"
    values={[
        { label: 'get_ai_gateway_rate_limit', value: 'get_ai_gateway_rate_limit' },
        { label: 'list_ai_gateway_rate_limits', value: 'list_ai_gateway_rate_limits' }
    ]}
>
<TabItem value="get_ai_gateway_rate_limit">

Get a rate limit by ID, including its scope, per-minute request and token limits, and whether it is enabled. Requires View on the rate limit. Returns 404 when the caller can't view the rate limit.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_rate_limits
WHERE id = '{{ id }}' -- required
;
```
</TabItem>
<TabItem value="list_ai_gateway_rate_limits">

List the AI Gateway rate limits the caller can view. Protected provider and model references and their monitor links are redacted.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_rate_limits
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_ai_gateway_rate_limit"
    values={[
        { label: 'create_ai_gateway_rate_limit', value: 'create_ai_gateway_rate_limit' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_ai_gateway_rate_limit">

Create a rate limit. All requests matching its scope share one allowance, unless a selector makes it a template, which gives each matched user, Team, or value its own allowance. Every matching rate limit applies. Returns 409 when another active rate limit has the same user, Team, tags, and selector, or when the organization already has the maximum number of rate limits. To restrict sharing, use the UUID from the 201 response in a separate POST to `/api/v2/restriction_policy/ai-gateway-rate-limit:&#123;uuid&#125;`. Until a restriction policy is applied, the rate limit has default unrestricted access. If the policy request fails, check the current policy and retry with the same UUID. For alert-mode rate limits, returns 400 (`monitor_rejected`) when the alert monitor violates a monitor tag policy. Fix the tag policy violation before retrying. If alert monitor provisioning is temporarily unavailable, retry later.

```sql
INSERT INTO datadog.llm_observability.ai_gateway_rate_limits (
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
- name: ai_gateway_rate_limits
  props:
    - name: data
      description: |
        Data used to create an AI Gateway rate limit.
      value:
        attributes:
          cost_microcents_per_minute: {{ cost_microcents_per_minute }}
          input_tokens_per_minute: {{ input_tokens_per_minute }}
          mode: "{{ mode }}"
          name: "{{ name }}"
          output_tokens_per_minute: {{ output_tokens_per_minute }}
          requests_per_minute: {{ requests_per_minute }}
          selector:
            - dim: "{{ dim }}"
              per_value: {{ per_value }}
              values: "{{ values }}"
          tags: "{{ tags }}"
          team_id: "{{ team_id }}"
          user_id: "{{ user_id }}"
          window_limits:
            - amount: {{ amount }}
              metric: "{{ metric }}"
              window: "{{ window }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_ai_gateway_rate_limit"
    values={[
        { label: 'update_ai_gateway_rate_limit', value: 'update_ai_gateway_rate_limit' }
    ]}
>
<TabItem value="update_ai_gateway_rate_limit">

Update a rate limit. Only the attributes sent are changed, and changes never reset current usage. Scope stays editable, except on a template rate limit, whose user_id, team_id, and tags are rejected with 400. Returns 409 when the rule was changed concurrently or the new scope duplicates another rule. Requires Edit. Omit all scope fields to preserve a restricted scope. Attempting to replace a restricted scope returns 403. Returns 404 when the caller can't view the rate limit.

```sql
UPDATE datadog.llm_observability.ai_gateway_rate_limits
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
    defaultValue="delete_ai_gateway_rate_limit"
    values={[
        { label: 'delete_ai_gateway_rate_limit', value: 'delete_ai_gateway_rate_limit' }
    ]}
>
<TabItem value="delete_ai_gateway_rate_limit">

Archive a rate limit by ID. An archived rate limit no longer appears in lists or lookups, and its alert monitor is deleted. Requires Edit. Returns 404 when the caller can't view the rate limit. Archiving retains the restriction policy.

```sql
DELETE FROM datadog.llm_observability.ai_gateway_rate_limits
WHERE id = '{{ id }}' --required
;
```
</TabItem>
</Tabs>
