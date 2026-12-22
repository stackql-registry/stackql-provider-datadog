--- 
title: wif_github_persona_mappings
hide_title: false
hide_table_of_contents: false
keywords:
  - wif_github_persona_mappings
  - integrations
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the wif_github_persona_mappings resource in the datadog integrations service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>wif_github_persona_mappings</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="wif_github_persona_mappings" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.integrations.wif_github_persona_mappings" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_git_hub_cloud_auth_persona_mapping"
    values={[
        { label: 'get_git_hub_cloud_auth_persona_mapping', value: 'get_git_hub_cloud_auth_persona_mapping' },
        { label: 'list_git_hub_cloud_auth_persona_mappings', value: 'list_git_hub_cloud_auth_persona_mappings' }
    ]}
>
<TabItem value="get_git_hub_cloud_auth_persona_mapping">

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
    <td>Unique identifier for the persona mapping. (example: c5c758c6-18c2-4484-ae3f-46b84128404a)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes for GitHub cloud authentication persona mapping response.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type identifier for GitHub cloud authentication persona mapping. (github_oidc_auth_config) (example: github_oidc_auth_config)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_git_hub_cloud_auth_persona_mappings">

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
    <td>Unique identifier for the persona mapping. (example: c5c758c6-18c2-4484-ae3f-46b84128404a)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes for GitHub cloud authentication persona mapping response.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type identifier for GitHub cloud authentication persona mapping. (github_oidc_auth_config) (example: github_oidc_auth_config)</td>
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
    <td><a href="#get_git_hub_cloud_auth_persona_mapping"><CopyableCode code="get_git_hub_cloud_auth_persona_mapping" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-persona_mapping_id"><code>persona_mapping_id</code></a></td>
    <td></td>
    <td>Get a specific GitHub cloud authentication persona mapping by ID. This endpoint retrieves a single configured persona mapping that associates a GitHub Actions OIDC principal with a Datadog user. The mapped principal can request an impersonation token.</td>
</tr>
<tr>
    <td><a href="#list_git_hub_cloud_auth_persona_mappings"><CopyableCode code="list_git_hub_cloud_auth_persona_mappings" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List all GitHub cloud authentication persona mappings. This endpoint retrieves all configured persona mappings that associate GitHub Actions OpenID Connect (OIDC) principals with Datadog users. Mapped principals can request impersonation tokens.</td>
</tr>
<tr>
    <td><a href="#create_git_hub_cloud_auth_persona_mapping"><CopyableCode code="create_git_hub_cloud_auth_persona_mapping" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a GitHub cloud authentication persona mapping. This endpoint associates a GitHub Actions OIDC principal with a Datadog user. The mapped principal can request an impersonation token.</td>
</tr>
<tr>
    <td><a href="#delete_git_hub_cloud_auth_persona_mapping"><CopyableCode code="delete_git_hub_cloud_auth_persona_mapping" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-persona_mapping_id"><code>persona_mapping_id</code></a></td>
    <td></td>
    <td>Delete a GitHub cloud authentication persona mapping by ID. This removes the association between a GitHub Actions OIDC principal and a Datadog user.</td>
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
    defaultValue="get_git_hub_cloud_auth_persona_mapping"
    values={[
        { label: 'get_git_hub_cloud_auth_persona_mapping', value: 'get_git_hub_cloud_auth_persona_mapping' },
        { label: 'list_git_hub_cloud_auth_persona_mappings', value: 'list_git_hub_cloud_auth_persona_mappings' }
    ]}
>
<TabItem value="get_git_hub_cloud_auth_persona_mapping">

Get a specific GitHub cloud authentication persona mapping by ID. This endpoint retrieves a single configured persona mapping that associates a GitHub Actions OIDC principal with a Datadog user. The mapped principal can request an impersonation token.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.wif_github_persona_mappings
WHERE persona_mapping_id = '{{ persona_mapping_id }}' -- required
;
```
</TabItem>
<TabItem value="list_git_hub_cloud_auth_persona_mappings">

List all GitHub cloud authentication persona mappings. This endpoint retrieves all configured persona mappings that associate GitHub Actions OpenID Connect (OIDC) principals with Datadog users. Mapped principals can request impersonation tokens.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.wif_github_persona_mappings
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_git_hub_cloud_auth_persona_mapping"
    values={[
        { label: 'create_git_hub_cloud_auth_persona_mapping', value: 'create_git_hub_cloud_auth_persona_mapping' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_git_hub_cloud_auth_persona_mapping">

Create a GitHub cloud authentication persona mapping. This endpoint associates a GitHub Actions OIDC principal with a Datadog user. The mapped principal can request an impersonation token.

```sql
INSERT INTO datadog.integrations.wif_github_persona_mappings (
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
- name: wif_github_persona_mappings
  props:
    - name: data
      description: |
        Data for creating a GitHub cloud authentication persona mapping.
      value:
        attributes:
          account_identifier: "{{ account_identifier }}"
          claim_matchers:
            actor: "{{ actor }}"
            actor_id: "{{ actor_id }}"
            enterprise: "{{ enterprise }}"
            enterprise_id: "{{ enterprise_id }}"
            environment: "{{ environment }}"
            event_name: "{{ event_name }}"
            job_workflow_ref: "{{ job_workflow_ref }}"
            ref: "{{ ref }}"
            ref_type: "{{ ref_type }}"
            repository: "{{ repository }}"
            repository_id: "{{ repository_id }}"
            repository_owner: "{{ repository_owner }}"
            repository_owner_id: "{{ repository_owner_id }}"
            repository_visibility: "{{ repository_visibility }}"
            runner_environment: "{{ runner_environment }}"
            sub: "{{ sub }}"
            workflow: "{{ workflow }}"
            workflow_ref: "{{ workflow_ref }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_git_hub_cloud_auth_persona_mapping"
    values={[
        { label: 'delete_git_hub_cloud_auth_persona_mapping', value: 'delete_git_hub_cloud_auth_persona_mapping' }
    ]}
>
<TabItem value="delete_git_hub_cloud_auth_persona_mapping">

Delete a GitHub cloud authentication persona mapping by ID. This removes the association between a GitHub Actions OIDC principal and a Datadog user.

```sql
DELETE FROM datadog.integrations.wif_github_persona_mappings
WHERE persona_mapping_id = '{{ persona_mapping_id }}' --required
;
```
</TabItem>
</Tabs>
