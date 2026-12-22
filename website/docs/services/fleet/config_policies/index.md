--- 
title: config_policies
hide_title: false
hide_table_of_contents: false
keywords:
  - config_policies
  - fleet
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the config_policies resource in the datadog fleet service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>config_policies</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="config_policies" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.fleet.config_policies" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_fleet_config_policy_v2"
    values={[
        { label: 'get_fleet_config_policy_v2', value: 'get_fleet_config_policy_v2' },
        { label: 'list_fleet_config_policies_v2', value: 'list_fleet_config_policies_v2' }
    ]}
>
<TabItem value="get_fleet_config_policy_v2">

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
    <td>Unique identifier of the configuration policy. (example: abcd-abcde-abcd)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a Fleet Automation configuration policy returned on read.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the configuration policy resource. (config_policy) (default: config_policy, example: config_policy)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_fleet_config_policies_v2">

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
    <td>Unique identifier of the configuration policy. (example: abcd-abcde-abcd)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a Fleet Automation configuration policy returned on read.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the configuration policy resource. (config_policy) (default: config_policy, example: config_policy)</td>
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
    <td><a href="#get_fleet_config_policy_v2"><CopyableCode code="get_fleet_config_policy_v2" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Retrieve a single configuration policy and its latest reconciliation summary in the&lt;br /&gt;authenticated organization. Missing IDs and IDs belonging to another organization return&lt;br /&gt;`404`. Secret values are returned as `SEC&#91;uuid&#93;` references, never plain text.</td>
</tr>
<tr>
    <td><a href="#list_fleet_config_policies_v2"><CopyableCode code="list_fleet_config_policies_v2" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Retrieve all configuration policies in the authenticated organization, ordered by most&lt;br /&gt;recent update. This endpoint does not support pagination or filtering. Secret values are&lt;br /&gt;always returned as `SEC&#91;uuid&#93;` references, never plain text.</td>
</tr>
<tr>
    <td><a href="#create_fleet_config_policy_v2"><CopyableCode code="create_fleet_config_policy_v2" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a reusable host query and set of configuration operations in the authenticated&lt;br /&gt;organization. The server assigns the policy ID and version `1`; supplying a non-empty&lt;br /&gt;`data.id` returns `400` and server-owned fields are ignored. Omitted optional fields use&lt;br /&gt;defaults (`active` status, empty description and query, empty packages and tags). Creating a&lt;br /&gt;policy does not deploy configuration to hosts.</td>
</tr>
<tr>
    <td><a href="#update_fleet_config_policy_v2"><CopyableCode code="update_fleet_config_policy_v2" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-id"><code>id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Replace all mutable fields of a configuration policy while preserving creation metadata and&lt;br /&gt;increasing the version. Omitted optional fields reset to their defaults (`active` status,&lt;br /&gt;empty description and query, empty packages and tags). Supply `version` for optimistic&lt;br /&gt;concurrency control (`409` on mismatch). Retaining the exact unchanged set of `SEC&#91;uuid&#93;`&lt;br /&gt;references reuses the existing secret revision; modifying managed secrets while retaining&lt;br /&gt;existing `SEC&#91;uuid&#93;` references requires organization-matching secret access and returns&lt;br /&gt;`403` without saving if denied. Replacing a&lt;br /&gt;policy does not deploy configuration to hosts.</td>
</tr>
<tr>
    <td><a href="#delete_fleet_config_policy_v2"><CopyableCode code="delete_fleet_config_policy_v2" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Delete a configuration policy in the authenticated organization. Historical deployment&lt;br /&gt;records and immutable secret snapshots are retained. Deleting a missing policy or one in&lt;br /&gt;another organization returns `404`.</td>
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
    <td>Configuration policy ID in the authenticated organization. (example: abcd-abcde-abcd)</td>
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
    defaultValue="get_fleet_config_policy_v2"
    values={[
        { label: 'get_fleet_config_policy_v2', value: 'get_fleet_config_policy_v2' },
        { label: 'list_fleet_config_policies_v2', value: 'list_fleet_config_policies_v2' }
    ]}
>
<TabItem value="get_fleet_config_policy_v2">

Retrieve a single configuration policy and its latest reconciliation summary in the&lt;br /&gt;authenticated organization. Missing IDs and IDs belonging to another organization return&lt;br /&gt;`404`. Secret values are returned as `SEC&#91;uuid&#93;` references, never plain text.

```sql
SELECT
id,
attributes,
type
FROM datadog.fleet.config_policies
WHERE id = '{{ id }}' -- required
;
```
</TabItem>
<TabItem value="list_fleet_config_policies_v2">

Retrieve all configuration policies in the authenticated organization, ordered by most&lt;br /&gt;recent update. This endpoint does not support pagination or filtering. Secret values are&lt;br /&gt;always returned as `SEC&#91;uuid&#93;` references, never plain text.

```sql
SELECT
id,
attributes,
type
FROM datadog.fleet.config_policies
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_fleet_config_policy_v2"
    values={[
        { label: 'create_fleet_config_policy_v2', value: 'create_fleet_config_policy_v2' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_fleet_config_policy_v2">

Create a reusable host query and set of configuration operations in the authenticated&lt;br /&gt;organization. The server assigns the policy ID and version `1`; supplying a non-empty&lt;br /&gt;`data.id` returns `400` and server-owned fields are ignored. Omitted optional fields use&lt;br /&gt;defaults (`active` status, empty description and query, empty packages and tags). Creating a&lt;br /&gt;policy does not deploy configuration to hosts.

```sql
INSERT INTO datadog.fleet.config_policies (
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
- name: config_policies
  props:
    - name: data
      description: |
        Configuration policy payload for a create request.
      value:
        attributes:
          config_operations: "{{ config_operations }}"
          description: "{{ description }}"
          name: "{{ name }}"
          query: "{{ query }}"
          status: "{{ status }}"
          tags:
            - "{{ tags }}"
          target_packages:
            - name: "{{ name }}"
              version: "{{ version }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_fleet_config_policy_v2"
    values={[
        { label: 'update_fleet_config_policy_v2', value: 'update_fleet_config_policy_v2' }
    ]}
>
<TabItem value="update_fleet_config_policy_v2">

Replace all mutable fields of a configuration policy while preserving creation metadata and&lt;br /&gt;increasing the version. Omitted optional fields reset to their defaults (`active` status,&lt;br /&gt;empty description and query, empty packages and tags). Supply `version` for optimistic&lt;br /&gt;concurrency control (`409` on mismatch). Retaining the exact unchanged set of `SEC&#91;uuid&#93;`&lt;br /&gt;references reuses the existing secret revision; modifying managed secrets while retaining&lt;br /&gt;existing `SEC&#91;uuid&#93;` references requires organization-matching secret access and returns&lt;br /&gt;`403` without saving if denied. Replacing a&lt;br /&gt;policy does not deploy configuration to hosts.

```sql
REPLACE datadog.fleet.config_policies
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
    defaultValue="delete_fleet_config_policy_v2"
    values={[
        { label: 'delete_fleet_config_policy_v2', value: 'delete_fleet_config_policy_v2' }
    ]}
>
<TabItem value="delete_fleet_config_policy_v2">

Delete a configuration policy in the authenticated organization. Historical deployment&lt;br /&gt;records and immutable secret snapshots are retained. Deleting a missing policy or one in&lt;br /&gt;another organization returns `404`.

```sql
DELETE FROM datadog.fleet.config_policies
WHERE id = '{{ id }}' --required
;
```
</TabItem>
</Tabs>
