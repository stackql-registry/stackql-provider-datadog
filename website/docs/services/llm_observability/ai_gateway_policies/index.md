--- 
title: ai_gateway_policies
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_gateway_policies
  - llm_observability
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_gateway_policies resource in the datadog llm_observability service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_gateway_policies</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_gateway_policies" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.llm_observability.ai_gateway_policies" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_ai_gateway_policy"
    values={[
        { label: 'get_ai_gateway_policy', value: 'get_ai_gateway_policy' },
        { label: 'list_ai_gateway_policies', value: 'list_ai_gateway_policies' }
    ]}
>
<TabItem value="get_ai_gateway_policy">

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
    <td>Resource identifier. (example: coding-agent)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Routing policy configuration.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>AI Gateway routing policy resource type. (routing-documents) (example: routing-documents)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_ai_gateway_policies">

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
    <td>Resource identifier. (example: coding-agent)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Routing policy configuration.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>AI Gateway routing policy resource type. (routing-documents) (example: routing-documents)</td>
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
    <td><a href="#get_ai_gateway_policy"><CopyableCode code="get_ai_gateway_policy" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-inbound"><code>inbound</code></a></td>
    <td><a href="#parameter-user_id"><code>user_id</code></a></td>
    <td>Get the routing policy document for a specific inbound pattern.</td>
</tr>
<tr>
    <td><a href="#list_ai_gateway_policies"><CopyableCode code="list_ai_gateway_policies" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-user_id"><code>user_id</code></a></td>
    <td>List all routing policy documents for the organization. Pass user_id to filter by user scope.</td>
</tr>
<tr>
    <td><a href="#upsert_ai_gateway_policy"><CopyableCode code="upsert_ai_gateway_policy" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td><a href="#parameter-user_id"><code>user_id</code></a></td>
    <td>Create or replace the routing policy document for an inbound pattern. Pass user_id to scope the policy to a user.</td>
</tr>
<tr>
    <td><a href="#delete_ai_gateway_policy"><CopyableCode code="delete_ai_gateway_policy" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-inbound"><code>inbound</code></a></td>
    <td><a href="#parameter-user_id"><code>user_id</code></a></td>
    <td>Delete the routing policy document for a specific inbound pattern.</td>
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
<tr id="parameter-inbound">
    <td><CopyableCode code="inbound" /></td>
    <td><code>string</code></td>
    <td>Inbound routing pattern. (example: coding-agent)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-user_id">
    <td><CopyableCode code="user_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Filter or scope policies to a specific user. Omit for organization-wide policies.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_ai_gateway_policy"
    values={[
        { label: 'get_ai_gateway_policy', value: 'get_ai_gateway_policy' },
        { label: 'list_ai_gateway_policies', value: 'list_ai_gateway_policies' }
    ]}
>
<TabItem value="get_ai_gateway_policy">

Get the routing policy document for a specific inbound pattern.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_policies
WHERE inbound = '{{ inbound }}' -- required
AND user_id = '{{ user_id }}'
;
```
</TabItem>
<TabItem value="list_ai_gateway_policies">

List all routing policy documents for the organization. Pass user_id to filter by user scope.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_policies
WHERE user_id = '{{ user_id }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="upsert_ai_gateway_policy"
    values={[
        { label: 'upsert_ai_gateway_policy', value: 'upsert_ai_gateway_policy' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="upsert_ai_gateway_policy">

Create or replace the routing policy document for an inbound pattern. Pass user_id to scope the policy to a user.

```sql
INSERT INTO datadog.llm_observability.ai_gateway_policies (
data,
user_id
)
SELECT 
'{{ data }}' /* required */,
'{{ user_id }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: ai_gateway_policies
  props:
    - name: data
      description: |
        Data used to create or replace a routing policy document.
      value:
        attributes:
          inbound: "{{ inbound }}"
          priority: {{ priority }}
          tiers:
            - priority: {{ priority }}
              targets: "{{ targets }}"
        type: "{{ type }}"
    - name: user_id
      value: "{{ user_id }}"
      description: Filter or scope policies to a specific user. Omit for organization-wide policies.
      description: Filter or scope policies to a specific user. Omit for organization-wide policies.
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_ai_gateway_policy"
    values={[
        { label: 'delete_ai_gateway_policy', value: 'delete_ai_gateway_policy' }
    ]}
>
<TabItem value="delete_ai_gateway_policy">

Delete the routing policy document for a specific inbound pattern.

```sql
DELETE FROM datadog.llm_observability.ai_gateway_policies
WHERE inbound = '{{ inbound }}' --required
AND user_id = '{{ user_id }}'
;
```
</TabItem>
</Tabs>
