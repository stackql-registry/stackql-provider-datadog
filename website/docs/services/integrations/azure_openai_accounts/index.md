--- 
title: azure_openai_accounts
hide_title: false
hide_table_of_contents: false
keywords:
  - azure_openai_accounts
  - integrations
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the azure_openai_accounts resource in the datadog integrations service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>azure_openai_accounts</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="azure_openai_accounts" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.integrations.azure_openai_accounts" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_azure_open_aiintegration_account"
    values={[
        { label: 'get_azure_open_aiintegration_account', value: 'get_azure_open_aiintegration_account' },
        { label: 'list_azure_open_aiintegration_accounts', value: 'list_azure_open_aiintegration_accounts' }
    ]}
>
<TabItem value="get_azure_open_aiintegration_account">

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
    <td>Server-generated unique identifier of the Azure OpenAI integration account. (example: 9e2b5d71-3c8a-4f16-b7d4-0a6e1c9f2d58)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an Azure OpenAI integration account returned in responses.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the integration account resource. Always `integration-account`. (integration-account) (default: integration-account, example: integration-account)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_azure_open_aiintegration_accounts">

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
    <td>Server-generated unique identifier of the Azure OpenAI integration account. (example: 9e2b5d71-3c8a-4f16-b7d4-0a6e1c9f2d58)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an Azure OpenAI integration account returned in responses.</td>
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
    <td><a href="#get_azure_open_aiintegration_account"><CopyableCode code="get_azure_open_aiintegration_account" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-account_id"><code>account_id</code></a></td>
    <td></td>
    <td>Get an Azure OpenAI integration account.</td>
</tr>
<tr>
    <td><a href="#list_azure_open_aiintegration_accounts"><CopyableCode code="list_azure_open_aiintegration_accounts" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List Azure OpenAI integration accounts.</td>
</tr>
<tr>
    <td><a href="#create_azure_open_aiintegration_account"><CopyableCode code="create_azure_open_aiintegration_account" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create an Azure OpenAI integration account.</td>
</tr>
<tr>
    <td><a href="#update_azure_open_aiintegration_account"><CopyableCode code="update_azure_open_aiintegration_account" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-account_id"><code>account_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update an Azure OpenAI integration account. Only the fields provided are changed.</td>
</tr>
<tr>
    <td><a href="#delete_azure_open_aiintegration_account"><CopyableCode code="delete_azure_open_aiintegration_account" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-account_id"><code>account_id</code></a></td>
    <td></td>
    <td>Delete an Azure OpenAI integration account.</td>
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
    defaultValue="get_azure_open_aiintegration_account"
    values={[
        { label: 'get_azure_open_aiintegration_account', value: 'get_azure_open_aiintegration_account' },
        { label: 'list_azure_open_aiintegration_accounts', value: 'list_azure_open_aiintegration_accounts' }
    ]}
>
<TabItem value="get_azure_open_aiintegration_account">

Get an Azure OpenAI integration account.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.azure_openai_accounts
WHERE account_id = '{{ account_id }}' -- required
;
```
</TabItem>
<TabItem value="list_azure_open_aiintegration_accounts">

List Azure OpenAI integration accounts.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.azure_openai_accounts
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_azure_open_aiintegration_account"
    values={[
        { label: 'create_azure_open_aiintegration_account', value: 'create_azure_open_aiintegration_account' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_azure_open_aiintegration_account">

Create an Azure OpenAI integration account.

```sql
INSERT INTO datadog.integrations.azure_openai_accounts (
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
- name: azure_openai_accounts
  props:
    - name: data
      description: |
        Data envelope for creating an Azure OpenAI integration account.
      value:
        attributes:
          authentication:
            auth_type: "{{ auth_type }}"
            token: "{{ token }}"
          name: "{{ name }}"
          settings:
            deployment_id: "{{ deployment_id }}"
            model_version: "{{ model_version }}"
            resource_id: "{{ resource_id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_azure_open_aiintegration_account"
    values={[
        { label: 'update_azure_open_aiintegration_account', value: 'update_azure_open_aiintegration_account' }
    ]}
>
<TabItem value="update_azure_open_aiintegration_account">

Update an Azure OpenAI integration account. Only the fields provided are changed.

```sql
UPDATE datadog.integrations.azure_openai_accounts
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
    defaultValue="delete_azure_open_aiintegration_account"
    values={[
        { label: 'delete_azure_open_aiintegration_account', value: 'delete_azure_open_aiintegration_account' }
    ]}
>
<TabItem value="delete_azure_open_aiintegration_account">

Delete an Azure OpenAI integration account.

```sql
DELETE FROM datadog.integrations.azure_openai_accounts
WHERE account_id = '{{ account_id }}' --required
;
```
</TabItem>
</Tabs>
