--- 
title: wif_oidc_providers
hide_title: false
hide_table_of_contents: false
keywords:
  - wif_oidc_providers
  - integrations
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the wif_oidc_providers resource in the datadog integrations service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>wif_oidc_providers</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="wif_oidc_providers" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.integrations.wif_oidc_providers" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_oidccloud_auth_provider"
    values={[
        { label: 'get_oidccloud_auth_provider', value: 'get_oidccloud_auth_provider' },
        { label: 'list_oidccloud_auth_providers', value: 'list_oidccloud_auth_providers' }
    ]}
>
<TabItem value="get_oidccloud_auth_provider">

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
    <td>Stored Custom OIDC provider attributes.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Resource type. (custom_oidc_provider_config) (default: custom_oidc_provider_config, example: custom_oidc_provider_config)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_oidccloud_auth_providers">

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
    <td>Stored Custom OIDC provider attributes.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Resource type. (custom_oidc_provider_config) (default: custom_oidc_provider_config, example: custom_oidc_provider_config)</td>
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
    <td><a href="#get_oidccloud_auth_provider"><CopyableCode code="get_oidccloud_auth_provider" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-provider_id"><code>provider_id</code></a></td>
    <td></td>
    <td>Get a Custom OIDC provider by UUID.</td>
</tr>
<tr>
    <td><a href="#list_oidccloud_auth_providers"><CopyableCode code="list_oidccloud_auth_providers" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List all Custom OIDC providers in the organization.</td>
</tr>
<tr>
    <td><a href="#create_oidccloud_auth_provider"><CopyableCode code="create_oidccloud_auth_provider" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Register an OIDC issuer, signing-key discovery configuration, and accepted audiences. Provider names and issuer URLs must be unique within the organization.</td>
</tr>
<tr>
    <td><a href="#delete_oidccloud_auth_provider"><CopyableCode code="delete_oidccloud_auth_provider" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-provider_id"><code>provider_id</code></a></td>
    <td></td>
    <td>Delete a Custom OIDC provider. Delete all persona and intake mappings referencing it first; otherwise the request returns a conflict.</td>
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
<tr id="parameter-provider_id">
    <td><CopyableCode code="provider_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>UUID of the Custom OIDC provider.</td>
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
    defaultValue="get_oidccloud_auth_provider"
    values={[
        { label: 'get_oidccloud_auth_provider', value: 'get_oidccloud_auth_provider' },
        { label: 'list_oidccloud_auth_providers', value: 'list_oidccloud_auth_providers' }
    ]}
>
<TabItem value="get_oidccloud_auth_provider">

Get a Custom OIDC provider by UUID.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.wif_oidc_providers
WHERE provider_id = '{{ provider_id }}' -- required
;
```
</TabItem>
<TabItem value="list_oidccloud_auth_providers">

List all Custom OIDC providers in the organization.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.wif_oidc_providers
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_oidccloud_auth_provider"
    values={[
        { label: 'create_oidccloud_auth_provider', value: 'create_oidccloud_auth_provider' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_oidccloud_auth_provider">

Register an OIDC issuer, signing-key discovery configuration, and accepted audiences. Provider names and issuer URLs must be unique within the organization.

```sql
INSERT INTO datadog.integrations.wif_oidc_providers (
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
- name: wif_oidc_providers
  props:
    - name: data
      description: |
        Custom OIDC provider creation data.
      value:
        attributes:
          audiences:
            - "{{ audiences }}"
          discovery_type: "{{ discovery_type }}"
          identity_claim_name: "{{ identity_claim_name }}"
          issuer_url: "{{ issuer_url }}"
          jwks_url: "{{ jwks_url }}"
          org_uuid_claim_name: "{{ org_uuid_claim_name }}"
          org_uuid_source: "{{ org_uuid_source }}"
          provider_name: "{{ provider_name }}"
          required_claims:
            - claim: "{{ claim }}"
              mode: "{{ mode }}"
              values: "{{ values }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_oidccloud_auth_provider"
    values={[
        { label: 'delete_oidccloud_auth_provider', value: 'delete_oidccloud_auth_provider' }
    ]}
>
<TabItem value="delete_oidccloud_auth_provider">

Delete a Custom OIDC provider. Delete all persona and intake mappings referencing it first; otherwise the request returns a conflict.

```sql
DELETE FROM datadog.integrations.wif_oidc_providers
WHERE provider_id = '{{ provider_id }}' --required
;
```
</TabItem>
</Tabs>
