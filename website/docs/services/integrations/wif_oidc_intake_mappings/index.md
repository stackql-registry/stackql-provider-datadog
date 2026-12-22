--- 
title: wif_oidc_intake_mappings
hide_title: false
hide_table_of_contents: false
keywords:
  - wif_oidc_intake_mappings
  - integrations
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the wif_oidc_intake_mappings resource in the datadog integrations service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>wif_oidc_intake_mappings</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="wif_oidc_intake_mappings" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.integrations.wif_oidc_intake_mappings" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_oidccloud_auth_intake_mapping"
    values={[
        { label: 'get_oidccloud_auth_intake_mapping', value: 'get_oidccloud_auth_intake_mapping' },
        { label: 'list_oidccloud_auth_intake_mappings', value: 'list_oidccloud_auth_intake_mappings' }
    ]}
>
<TabItem value="get_oidccloud_auth_intake_mapping">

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
    <td>Unique resource identifier. (example: 00000000-0000-0000-0000-000000000004)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Stored Custom OIDC intake mapping attributes.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Resource type for a Custom OIDC intake mapping. (custom_oidc_intake_mapping) (default: custom_oidc_intake_mapping, example: custom_oidc_intake_mapping)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_oidccloud_auth_intake_mappings">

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
    <td>Unique resource identifier. (example: 00000000-0000-0000-0000-000000000004)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Stored Custom OIDC intake mapping attributes.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Resource type for a Custom OIDC intake mapping. (custom_oidc_intake_mapping) (default: custom_oidc_intake_mapping, example: custom_oidc_intake_mapping)</td>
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
    <td><a href="#get_oidccloud_auth_intake_mapping"><CopyableCode code="get_oidccloud_auth_intake_mapping" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-intake_mapping_id"><code>intake_mapping_id</code></a></td>
    <td></td>
    <td>Get a Custom OIDC intake mapping by UUID.</td>
</tr>
<tr>
    <td><a href="#list_oidccloud_auth_intake_mappings"><CopyableCode code="list_oidccloud_auth_intake_mappings" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List all Custom OIDC intake mappings in the organization.</td>
</tr>
<tr>
    <td><a href="#create_oidccloud_auth_intake_mapping"><CopyableCode code="create_oidccloud_auth_intake_mapping" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a Custom OIDC intake mapping. An intake mapping lets tokens from a registered Custom OIDC&lt;br /&gt;provider submit telemetry when their claims match the mapping. Custom OIDC authentication&lt;br /&gt;must be enabled for the organization.</td>
</tr>
<tr>
    <td><a href="#delete_oidccloud_auth_intake_mapping"><CopyableCode code="delete_oidccloud_auth_intake_mapping" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-intake_mapping_id"><code>intake_mapping_id</code></a></td>
    <td></td>
    <td>Delete a Custom OIDC intake mapping.</td>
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
<tr id="parameter-intake_mapping_id">
    <td><CopyableCode code="intake_mapping_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>UUID of the Custom OIDC intake mapping.</td>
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
    defaultValue="get_oidccloud_auth_intake_mapping"
    values={[
        { label: 'get_oidccloud_auth_intake_mapping', value: 'get_oidccloud_auth_intake_mapping' },
        { label: 'list_oidccloud_auth_intake_mappings', value: 'list_oidccloud_auth_intake_mappings' }
    ]}
>
<TabItem value="get_oidccloud_auth_intake_mapping">

Get a Custom OIDC intake mapping by UUID.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.wif_oidc_intake_mappings
WHERE intake_mapping_id = '{{ intake_mapping_id }}' -- required
;
```
</TabItem>
<TabItem value="list_oidccloud_auth_intake_mappings">

List all Custom OIDC intake mappings in the organization.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.wif_oidc_intake_mappings
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_oidccloud_auth_intake_mapping"
    values={[
        { label: 'create_oidccloud_auth_intake_mapping', value: 'create_oidccloud_auth_intake_mapping' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_oidccloud_auth_intake_mapping">

Create a Custom OIDC intake mapping. An intake mapping lets tokens from a registered Custom OIDC&lt;br /&gt;provider submit telemetry when their claims match the mapping. Custom OIDC authentication&lt;br /&gt;must be enabled for the organization.

```sql
INSERT INTO datadog.integrations.wif_oidc_intake_mappings (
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
- name: wif_oidc_intake_mappings
  props:
    - name: data
      description: |
        Custom OIDC intake mapping creation data.
      value:
        attributes:
          capabilities:
            - "{{ capabilities }}"
          claim_matchers:
            - claim: "{{ claim }}"
              mode: "{{ mode }}"
              values: "{{ values }}"
          identity_pattern: "{{ identity_pattern }}"
          provider_id: "{{ provider_id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_oidccloud_auth_intake_mapping"
    values={[
        { label: 'delete_oidccloud_auth_intake_mapping', value: 'delete_oidccloud_auth_intake_mapping' }
    ]}
>
<TabItem value="delete_oidccloud_auth_intake_mapping">

Delete a Custom OIDC intake mapping.

```sql
DELETE FROM datadog.integrations.wif_oidc_intake_mappings
WHERE intake_mapping_id = '{{ intake_mapping_id }}' --required
;
```
</TabItem>
</Tabs>
