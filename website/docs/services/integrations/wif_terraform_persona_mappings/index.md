--- 
title: wif_terraform_persona_mappings
hide_title: false
hide_table_of_contents: false
keywords:
  - wif_terraform_persona_mappings
  - integrations
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the wif_terraform_persona_mappings resource in the datadog integrations service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>wif_terraform_persona_mappings</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="wif_terraform_persona_mappings" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.integrations.wif_terraform_persona_mappings" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_terraform_cloud_auth_persona_mapping"
    values={[
        { label: 'get_terraform_cloud_auth_persona_mapping', value: 'get_terraform_cloud_auth_persona_mapping' },
        { label: 'list_terraform_cloud_auth_persona_mappings', value: 'list_terraform_cloud_auth_persona_mappings' }
    ]}
>
<TabItem value="get_terraform_cloud_auth_persona_mapping">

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
    <td>Unique identifier of the persona mapping. (example: 6f1c7a52-3d2e-4f8b-9a41-0c5d8e7b2f19)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Stored HCP Terraform persona mapping attributes.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type identifier for an HCP Terraform persona mapping. (terraform_cloud_auth_config) (default: terraform_cloud_auth_config, example: terraform_cloud_auth_config)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_terraform_cloud_auth_persona_mappings">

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
    <td>Unique identifier of the persona mapping. (example: 6f1c7a52-3d2e-4f8b-9a41-0c5d8e7b2f19)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Stored HCP Terraform persona mapping attributes.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type identifier for an HCP Terraform persona mapping. (terraform_cloud_auth_config) (default: terraform_cloud_auth_config, example: terraform_cloud_auth_config)</td>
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
    <td><a href="#get_terraform_cloud_auth_persona_mapping"><CopyableCode code="get_terraform_cloud_auth_persona_mapping" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-persona_mapping_id"><code>persona_mapping_id</code></a></td>
    <td></td>
    <td>Get an HCP Terraform persona mapping by ID.</td>
</tr>
<tr>
    <td><a href="#list_terraform_cloud_auth_persona_mappings"><CopyableCode code="list_terraform_cloud_auth_persona_mappings" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List all HCP Terraform persona mappings in the organization. Each mapping associates an HCP Terraform workload identity token issuer and `sub` claim pattern with a Datadog user or service account.</td>
</tr>
<tr>
    <td><a href="#create_terraform_cloud_auth_persona_mapping"><CopyableCode code="create_terraform_cloud_auth_persona_mapping" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create an HCP Terraform persona mapping. The mapping associates a Datadog user or service account with workload identity tokens from an HCP Terraform issuer whose `sub` claim matches `sub_pattern`.&lt;br /&gt;&lt;br /&gt;The response includes the `audience` value to set as the `TFC_WORKLOAD_IDENTITY_AUDIENCE_DATADOG` environment variable in HCP Terraform. The API returns a 409 error if the pattern duplicates an existing mapping, or if it can match the same token as an existing mapping for a different account.</td>
</tr>
<tr>
    <td><a href="#delete_terraform_cloud_auth_persona_mapping"><CopyableCode code="delete_terraform_cloud_auth_persona_mapping" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-persona_mapping_id"><code>persona_mapping_id</code></a></td>
    <td></td>
    <td>Delete an HCP Terraform persona mapping by ID. Workload identity tokens that matched only this mapping can no longer be exchanged.</td>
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
<tr id="parameter-persona_mapping_id">
    <td><CopyableCode code="persona_mapping_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the persona mapping (example: c5c758c6-18c2-4484-ae3f-46b84128404a)</td>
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
    defaultValue="get_terraform_cloud_auth_persona_mapping"
    values={[
        { label: 'get_terraform_cloud_auth_persona_mapping', value: 'get_terraform_cloud_auth_persona_mapping' },
        { label: 'list_terraform_cloud_auth_persona_mappings', value: 'list_terraform_cloud_auth_persona_mappings' }
    ]}
>
<TabItem value="get_terraform_cloud_auth_persona_mapping">

Get an HCP Terraform persona mapping by ID.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.wif_terraform_persona_mappings
WHERE persona_mapping_id = '{{ persona_mapping_id }}' -- required
;
```
</TabItem>
<TabItem value="list_terraform_cloud_auth_persona_mappings">

List all HCP Terraform persona mappings in the organization. Each mapping associates an HCP Terraform workload identity token issuer and `sub` claim pattern with a Datadog user or service account.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.wif_terraform_persona_mappings
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_terraform_cloud_auth_persona_mapping"
    values={[
        { label: 'create_terraform_cloud_auth_persona_mapping', value: 'create_terraform_cloud_auth_persona_mapping' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_terraform_cloud_auth_persona_mapping">

Create an HCP Terraform persona mapping. The mapping associates a Datadog user or service account with workload identity tokens from an HCP Terraform issuer whose `sub` claim matches `sub_pattern`.&lt;br /&gt;&lt;br /&gt;The response includes the `audience` value to set as the `TFC_WORKLOAD_IDENTITY_AUDIENCE_DATADOG` environment variable in HCP Terraform. The API returns a 409 error if the pattern duplicates an existing mapping, or if it can match the same token as an existing mapping for a different account.

```sql
INSERT INTO datadog.integrations.wif_terraform_persona_mappings (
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
- name: wif_terraform_persona_mappings
  props:
    - name: data
      description: |
        Data for creating an HCP Terraform persona mapping.
      value:
        attributes:
          account_identifier: "{{ account_identifier }}"
          issuer_url: "{{ issuer_url }}"
          sub_pattern: "{{ sub_pattern }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_terraform_cloud_auth_persona_mapping"
    values={[
        { label: 'delete_terraform_cloud_auth_persona_mapping', value: 'delete_terraform_cloud_auth_persona_mapping' }
    ]}
>
<TabItem value="delete_terraform_cloud_auth_persona_mapping">

Delete an HCP Terraform persona mapping by ID. Workload identity tokens that matched only this mapping can no longer be exchanged.

```sql
DELETE FROM datadog.integrations.wif_terraform_persona_mappings
WHERE persona_mapping_id = '{{ persona_mapping_id }}' --required
;
```
</TabItem>
</Tabs>
