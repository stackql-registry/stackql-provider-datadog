--- 
title: coreweave_cloud_accounts
hide_title: false
hide_table_of_contents: false
keywords:
  - coreweave_cloud_accounts
  - integrations
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the coreweave_cloud_accounts resource in the datadog integrations service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>coreweave_cloud_accounts</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="coreweave_cloud_accounts" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.integrations.coreweave_cloud_accounts" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_core_weave_cloud_integration_account"
    values={[
        { label: 'get_core_weave_cloud_integration_account', value: 'get_core_weave_cloud_integration_account' },
        { label: 'list_core_weave_cloud_integration_accounts', value: 'list_core_weave_cloud_integration_accounts' }
    ]}
>
<TabItem value="get_core_weave_cloud_integration_account">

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
    <td>Server-generated unique identifier of the CoreWeave integration account. (example: f7a8b9c0-d1e2-4f3a-9b4c-5d6e7f8091a2)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a CoreWeave integration account returned in responses.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the integration account resource. Always `integration-account`. (integration-account) (default: integration-account, example: integration-account)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_core_weave_cloud_integration_accounts">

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
    <td>Server-generated unique identifier of the CoreWeave integration account. (example: f7a8b9c0-d1e2-4f3a-9b4c-5d6e7f8091a2)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a CoreWeave integration account returned in responses.</td>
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
    <td><a href="#get_core_weave_cloud_integration_account"><CopyableCode code="get_core_weave_cloud_integration_account" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-account_id"><code>account_id</code></a></td>
    <td></td>
    <td>Get a CoreWeave integration account.</td>
</tr>
<tr>
    <td><a href="#list_core_weave_cloud_integration_accounts"><CopyableCode code="list_core_weave_cloud_integration_accounts" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List CoreWeave integration accounts.</td>
</tr>
<tr>
    <td><a href="#create_core_weave_cloud_integration_account"><CopyableCode code="create_core_weave_cloud_integration_account" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a CoreWeave integration account.</td>
</tr>
<tr>
    <td><a href="#update_core_weave_cloud_integration_account"><CopyableCode code="update_core_weave_cloud_integration_account" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-account_id"><code>account_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a CoreWeave integration account. Only the fields provided are changed.</td>
</tr>
<tr>
    <td><a href="#delete_core_weave_cloud_integration_account"><CopyableCode code="delete_core_weave_cloud_integration_account" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-account_id"><code>account_id</code></a></td>
    <td></td>
    <td>Delete a CoreWeave integration account.</td>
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
    defaultValue="get_core_weave_cloud_integration_account"
    values={[
        { label: 'get_core_weave_cloud_integration_account', value: 'get_core_weave_cloud_integration_account' },
        { label: 'list_core_weave_cloud_integration_accounts', value: 'list_core_weave_cloud_integration_accounts' }
    ]}
>
<TabItem value="get_core_weave_cloud_integration_account">

Get a CoreWeave integration account.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.coreweave_cloud_accounts
WHERE account_id = '{{ account_id }}' -- required
;
```
</TabItem>
<TabItem value="list_core_weave_cloud_integration_accounts">

List CoreWeave integration accounts.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.coreweave_cloud_accounts
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_core_weave_cloud_integration_account"
    values={[
        { label: 'create_core_weave_cloud_integration_account', value: 'create_core_weave_cloud_integration_account' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_core_weave_cloud_integration_account">

Create a CoreWeave integration account.

```sql
INSERT INTO datadog.integrations.coreweave_cloud_accounts (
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
- name: coreweave_cloud_accounts
  props:
    - name: data
      description: |
        Data envelope for creating a CoreWeave integration account.
      value:
        attributes:
          authentication:
            api_token: "{{ api_token }}"
            auth_type: "{{ auth_type }}"
          dataflows:
            coreweave-cloud-logs:
              enabled: {{ enabled }}
            coreweave-cloud-metrics:
              enabled: {{ enabled }}
          name: "{{ name }}"
          settings:
            account_tags:
              - "{{ account_tags }}"
            cluster_filters:
              - "{{ cluster_filters }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_core_weave_cloud_integration_account"
    values={[
        { label: 'update_core_weave_cloud_integration_account', value: 'update_core_weave_cloud_integration_account' }
    ]}
>
<TabItem value="update_core_weave_cloud_integration_account">

Update a CoreWeave integration account. Only the fields provided are changed.

```sql
UPDATE datadog.integrations.coreweave_cloud_accounts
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
    defaultValue="delete_core_weave_cloud_integration_account"
    values={[
        { label: 'delete_core_weave_cloud_integration_account', value: 'delete_core_weave_cloud_integration_account' }
    ]}
>
<TabItem value="delete_core_weave_cloud_integration_account">

Delete a CoreWeave integration account.

```sql
DELETE FROM datadog.integrations.coreweave_cloud_accounts
WHERE account_id = '{{ account_id }}' --required
;
```
</TabItem>
</Tabs>
