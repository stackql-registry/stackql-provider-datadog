--- 
title: nebius_cloud_accounts
hide_title: false
hide_table_of_contents: false
keywords:
  - nebius_cloud_accounts
  - integrations
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the nebius_cloud_accounts resource in the datadog integrations service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>nebius_cloud_accounts</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="nebius_cloud_accounts" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.integrations.nebius_cloud_accounts" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_nebius_cloud_integration_account"
    values={[
        { label: 'get_nebius_cloud_integration_account', value: 'get_nebius_cloud_integration_account' },
        { label: 'list_nebius_cloud_integration_accounts', value: 'list_nebius_cloud_integration_accounts' }
    ]}
>
<TabItem value="get_nebius_cloud_integration_account">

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
    <td>Server-generated unique identifier of the Nebius Cloud integration account. (example: e5f6a7b8-c9d0-4e1f-8a2b-3c4d5e6f7081)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a Nebius Cloud integration account returned in responses.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the integration account resource. Always `integration-account`. (integration-account) (default: integration-account, example: integration-account)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_nebius_cloud_integration_accounts">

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
    <td>Server-generated unique identifier of the Nebius Cloud integration account. (example: e5f6a7b8-c9d0-4e1f-8a2b-3c4d5e6f7081)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a Nebius Cloud integration account returned in responses.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the integration account resource. Always `integration-account`. (integration-account) (default: integration-account, example: integration-account)</td>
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
    <td><a href="#get_nebius_cloud_integration_account"><CopyableCode code="get_nebius_cloud_integration_account" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-account_id"><code>account_id</code></a></td>
    <td></td>
    <td>Get a Nebius Cloud integration account.</td>
</tr>
<tr>
    <td><a href="#list_nebius_cloud_integration_accounts"><CopyableCode code="list_nebius_cloud_integration_accounts" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List Nebius Cloud integration accounts.</td>
</tr>
<tr>
    <td><a href="#create_nebius_cloud_integration_account"><CopyableCode code="create_nebius_cloud_integration_account" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a Nebius Cloud integration account.</td>
</tr>
<tr>
    <td><a href="#update_nebius_cloud_integration_account"><CopyableCode code="update_nebius_cloud_integration_account" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-account_id"><code>account_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a Nebius Cloud integration account. Only the fields provided are changed.</td>
</tr>
<tr>
    <td><a href="#delete_nebius_cloud_integration_account"><CopyableCode code="delete_nebius_cloud_integration_account" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-account_id"><code>account_id</code></a></td>
    <td></td>
    <td>Delete a Nebius Cloud integration account.</td>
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
<tr id="parameter-account_id">
    <td><CopyableCode code="account_id" /></td>
    <td><code>string</code></td>
    <td>Unique identifier of the integration account.</td>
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
    defaultValue="get_nebius_cloud_integration_account"
    values={[
        { label: 'get_nebius_cloud_integration_account', value: 'get_nebius_cloud_integration_account' },
        { label: 'list_nebius_cloud_integration_accounts', value: 'list_nebius_cloud_integration_accounts' }
    ]}
>
<TabItem value="get_nebius_cloud_integration_account">

Get a Nebius Cloud integration account.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.nebius_cloud_accounts
WHERE account_id = '{{ account_id }}' -- required
;
```
</TabItem>
<TabItem value="list_nebius_cloud_integration_accounts">

List Nebius Cloud integration accounts.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.nebius_cloud_accounts
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_nebius_cloud_integration_account"
    values={[
        { label: 'create_nebius_cloud_integration_account', value: 'create_nebius_cloud_integration_account' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_nebius_cloud_integration_account">

Create a Nebius Cloud integration account.

```sql
INSERT INTO datadog.integrations.nebius_cloud_accounts (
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
- name: nebius_cloud_accounts
  props:
    - name: data
      description: |
        Data envelope for creating a Nebius Cloud integration account.
      value:
        attributes:
          authentication:
            auth_type: "{{ auth_type }}"
            private_key: "{{ private_key }}"
            public_key_id: "{{ public_key_id }}"
            service_account_id: "{{ service_account_id }}"
            static_api_key: "{{ static_api_key }}"
          dataflows:
            nebius-cloud-cost-collection:
              enabled: {{ enabled }}
              settings:
                access_key_id: "{{ access_key_id }}"
                access_key_secret: "{{ access_key_secret }}"
                bucket_name: "{{ bucket_name }}"
                bucket_prefix_path: "{{ bucket_prefix_path }}"
                bucket_region: "{{ bucket_region }}"
            nebius-cloud-logs:
              enabled: {{ enabled }}
              settings:
                enabled_services: "{{ enabled_services }}"
            nebius-cloud-resources:
              enabled: {{ enabled }}
            nebius-cloud-service-quota-collection:
              enabled: {{ enabled }}
          name: "{{ name }}"
          settings:
            account_tags:
              - "{{ account_tags }}"
            metrics_config:
              cluster_filters:
                - "{{ cluster_filters }}"
            tenant_id: "{{ tenant_id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_nebius_cloud_integration_account"
    values={[
        { label: 'update_nebius_cloud_integration_account', value: 'update_nebius_cloud_integration_account' }
    ]}
>
<TabItem value="update_nebius_cloud_integration_account">

Update a Nebius Cloud integration account. Only the fields provided are changed.

```sql
UPDATE datadog.integrations.nebius_cloud_accounts
SET 
data = '{{ data }}'
WHERE 
account_id = '{{ account_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_nebius_cloud_integration_account"
    values={[
        { label: 'delete_nebius_cloud_integration_account', value: 'delete_nebius_cloud_integration_account' }
    ]}
>
<TabItem value="delete_nebius_cloud_integration_account">

Delete a Nebius Cloud integration account.

```sql
DELETE FROM datadog.integrations.nebius_cloud_accounts
WHERE account_id = '{{ account_id }}' --required
;
```
</TabItem>
</Tabs>
