--- 
title: cloud_integration_accounts
hide_title: false
hide_table_of_contents: false
keywords:
  - cloud_integration_accounts
  - integrations
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the cloud_integration_accounts resource in the datadog integrations service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>cloud_integration_accounts</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="cloud_integration_accounts" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.integrations.cloud_integration_accounts" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_cloud_integration_account"
    values={[
        { label: 'get_cloud_integration_account', value: 'get_cloud_integration_account' },
        { label: 'list_cloud_integration_accounts', value: 'list_cloud_integration_accounts' }
    ]}
>
<TabItem value="get_cloud_integration_account">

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
    <td>Server-generated unique identifier of the cloud integration account. (example: 1af25599-a5ca-4885-9aca-f4b7ee3f7e01)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a cloud integration account returned in responses. Secrets are never returned.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the cloud integration account resource. Always `account`. (account) (default: account, example: account)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_cloud_integration_accounts">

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
    <td>Server-generated unique identifier of the cloud integration account. (example: 1af25599-a5ca-4885-9aca-f4b7ee3f7e01)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a cloud integration account returned in responses. Secrets are never returned.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the cloud integration account resource. Always `account`. (account) (default: account, example: account)</td>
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
    <td><a href="#get_cloud_integration_account"><CopyableCode code="get_cloud_integration_account" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-integration"><code>integration</code></a>, <a href="#parameter-account_id"><code>account_id</code></a></td>
    <td></td>
    <td>Get a cloud integration account.</td>
</tr>
<tr>
    <td><a href="#list_cloud_integration_accounts"><CopyableCode code="list_cloud_integration_accounts" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-integration"><code>integration</code></a></td>
    <td></td>
    <td>List all cloud integration accounts for an integration.</td>
</tr>
<tr>
    <td><a href="#create_cloud_integration_account"><CopyableCode code="create_cloud_integration_account" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-integration"><code>integration</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a cloud integration account.</td>
</tr>
<tr>
    <td><a href="#update_cloud_integration_account"><CopyableCode code="update_cloud_integration_account" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-integration"><code>integration</code></a>, <a href="#parameter-account_id"><code>account_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a cloud integration account. Only the attributes provided are changed.</td>
</tr>
<tr>
    <td><a href="#delete_cloud_integration_account"><CopyableCode code="delete_cloud_integration_account" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-integration"><code>integration</code></a>, <a href="#parameter-account_id"><code>account_id</code></a></td>
    <td></td>
    <td>Delete a cloud integration account.</td>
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
    <td>Unique identifier of the cloud integration account.</td>
</tr>
<tr id="parameter-integration">
    <td><CopyableCode code="integration" /></td>
    <td><code>string</code></td>
    <td>The integration slug the account belongs to, for example `nebius-cloud`. (example: nebius-cloud)</td>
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
    defaultValue="get_cloud_integration_account"
    values={[
        { label: 'get_cloud_integration_account', value: 'get_cloud_integration_account' },
        { label: 'list_cloud_integration_accounts', value: 'list_cloud_integration_accounts' }
    ]}
>
<TabItem value="get_cloud_integration_account">

Get a cloud integration account.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.cloud_integration_accounts
WHERE integration = '{{ integration }}' -- required
AND account_id = '{{ account_id }}' -- required
;
```
</TabItem>
<TabItem value="list_cloud_integration_accounts">

List all cloud integration accounts for an integration.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.cloud_integration_accounts
WHERE integration = '{{ integration }}' -- required
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_cloud_integration_account"
    values={[
        { label: 'create_cloud_integration_account', value: 'create_cloud_integration_account' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_cloud_integration_account">

Create a cloud integration account.

```sql
INSERT INTO datadog.integrations.cloud_integration_accounts (
data,
integration
)
SELECT 
'{{ data }}' /* required */,
'{{ integration }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: cloud_integration_accounts
  props:
    - name: integration
      value: "{{ integration }}"
      description: Required parameter for the cloud_integration_accounts resource.
    - name: data
      description: |
        Data envelope for creating a cloud integration account.
      value:
        attributes:
          name: "{{ name }}"
          secrets: "{{ secrets }}"
          settings: "{{ settings }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_cloud_integration_account"
    values={[
        { label: 'update_cloud_integration_account', value: 'update_cloud_integration_account' }
    ]}
>
<TabItem value="update_cloud_integration_account">

Update a cloud integration account. Only the attributes provided are changed.

```sql
UPDATE datadog.integrations.cloud_integration_accounts
SET 
data = '{{ data }}'
WHERE 
integration = '{{ integration }}' --required
AND account_id = '{{ account_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_cloud_integration_account"
    values={[
        { label: 'delete_cloud_integration_account', value: 'delete_cloud_integration_account' }
    ]}
>
<TabItem value="delete_cloud_integration_account">

Delete a cloud integration account.

```sql
DELETE FROM datadog.integrations.cloud_integration_accounts
WHERE integration = '{{ integration }}' --required
AND account_id = '{{ account_id }}' --required
;
```
</TabItem>
</Tabs>
