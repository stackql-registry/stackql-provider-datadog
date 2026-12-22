--- 
title: wif_github_intake_mappings
hide_title: false
hide_table_of_contents: false
keywords:
  - wif_github_intake_mappings
  - integrations
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the wif_github_intake_mappings resource in the datadog integrations service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>wif_github_intake_mappings</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="wif_github_intake_mappings" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.integrations.wif_github_intake_mappings" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_git_hub_cloud_auth_intake_mapping"
    values={[
        { label: 'get_git_hub_cloud_auth_intake_mapping', value: 'get_git_hub_cloud_auth_intake_mapping' },
        { label: 'list_git_hub_cloud_auth_intake_mappings', value: 'list_git_hub_cloud_auth_intake_mappings' }
    ]}
>
<TabItem value="get_git_hub_cloud_auth_intake_mapping">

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
    <td>Unique identifier for the intake mapping. (example: d6d869d7-29d3-5595-bf40-57c95235cf5b)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes for GitHub cloud authentication intake mapping response.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type identifier for GitHub cloud authentication intake mapping. (github_oidc_auth_intake_mapping) (example: github_oidc_auth_intake_mapping)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_git_hub_cloud_auth_intake_mappings">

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
    <td>Unique identifier for the intake mapping. (example: d6d869d7-29d3-5595-bf40-57c95235cf5b)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes for GitHub cloud authentication intake mapping response.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type identifier for GitHub cloud authentication intake mapping. (github_oidc_auth_intake_mapping) (example: github_oidc_auth_intake_mapping)</td>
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
    <td><a href="#get_git_hub_cloud_auth_intake_mapping"><CopyableCode code="get_git_hub_cloud_auth_intake_mapping" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-intake_mapping_id"><code>intake_mapping_id</code></a></td>
    <td></td>
    <td>Get a specific GitHub cloud authentication intake mapping by ID. This endpoint retrieves a single configured intake mapping that entitles a matching GitHub Actions OIDC principal to request Datadog API keys.</td>
</tr>
<tr>
    <td><a href="#list_git_hub_cloud_auth_intake_mappings"><CopyableCode code="list_git_hub_cloud_auth_intake_mappings" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List all GitHub cloud authentication intake mappings. This endpoint retrieves all configured intake mappings that entitle matching GitHub Actions OIDC principals to request Datadog API keys.</td>
</tr>
<tr>
    <td><a href="#create_git_hub_cloud_auth_intake_mapping"><CopyableCode code="create_git_hub_cloud_auth_intake_mapping" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a GitHub cloud authentication intake mapping. This endpoint entitles a matching GitHub Actions OIDC principal to request Datadog API keys.</td>
</tr>
<tr>
    <td><a href="#delete_git_hub_cloud_auth_intake_mapping"><CopyableCode code="delete_git_hub_cloud_auth_intake_mapping" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-intake_mapping_id"><code>intake_mapping_id</code></a></td>
    <td></td>
    <td>Delete a GitHub cloud authentication intake mapping by ID. This removes a GitHub Actions OIDC principal's entitlement to request Datadog API keys.</td>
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
    <td><code>string</code></td>
    <td>The ID of the intake mapping (example: d6d869d7-29d3-5595-bf40-57c95235cf5b)</td>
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
    defaultValue="get_git_hub_cloud_auth_intake_mapping"
    values={[
        { label: 'get_git_hub_cloud_auth_intake_mapping', value: 'get_git_hub_cloud_auth_intake_mapping' },
        { label: 'list_git_hub_cloud_auth_intake_mappings', value: 'list_git_hub_cloud_auth_intake_mappings' }
    ]}
>
<TabItem value="get_git_hub_cloud_auth_intake_mapping">

Get a specific GitHub cloud authentication intake mapping by ID. This endpoint retrieves a single configured intake mapping that entitles a matching GitHub Actions OIDC principal to request Datadog API keys.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.wif_github_intake_mappings
WHERE intake_mapping_id = '{{ intake_mapping_id }}' -- required
;
```
</TabItem>
<TabItem value="list_git_hub_cloud_auth_intake_mappings">

List all GitHub cloud authentication intake mappings. This endpoint retrieves all configured intake mappings that entitle matching GitHub Actions OIDC principals to request Datadog API keys.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.wif_github_intake_mappings
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_git_hub_cloud_auth_intake_mapping"
    values={[
        { label: 'create_git_hub_cloud_auth_intake_mapping', value: 'create_git_hub_cloud_auth_intake_mapping' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_git_hub_cloud_auth_intake_mapping">

Create a GitHub cloud authentication intake mapping. This endpoint entitles a matching GitHub Actions OIDC principal to request Datadog API keys.

```sql
INSERT INTO datadog.integrations.wif_github_intake_mappings (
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
- name: wif_github_intake_mappings
  props:
    - name: data
      description: |
        Data for creating a GitHub cloud authentication intake mapping.
      value:
        attributes:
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
    defaultValue="delete_git_hub_cloud_auth_intake_mapping"
    values={[
        { label: 'delete_git_hub_cloud_auth_intake_mapping', value: 'delete_git_hub_cloud_auth_intake_mapping' }
    ]}
>
<TabItem value="delete_git_hub_cloud_auth_intake_mapping">

Delete a GitHub cloud authentication intake mapping by ID. This removes a GitHub Actions OIDC principal's entitlement to request Datadog API keys.

```sql
DELETE FROM datadog.integrations.wif_github_intake_mappings
WHERE intake_mapping_id = '{{ intake_mapping_id }}' --required
;
```
</TabItem>
</Tabs>
