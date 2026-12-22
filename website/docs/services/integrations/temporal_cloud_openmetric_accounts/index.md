--- 
title: temporal_cloud_openmetric_accounts
hide_title: false
hide_table_of_contents: false
keywords:
  - temporal_cloud_openmetric_accounts
  - integrations
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the temporal_cloud_openmetric_accounts resource in the datadog integrations service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>temporal_cloud_openmetric_accounts</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="temporal_cloud_openmetric_accounts" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.integrations.temporal_cloud_openmetric_accounts" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_temporal_cloud_open_metrics_integration_account"
    values={[
        { label: 'get_temporal_cloud_open_metrics_integration_account', value: 'get_temporal_cloud_open_metrics_integration_account' },
        { label: 'list_temporal_cloud_open_metrics_integration_accounts', value: 'list_temporal_cloud_open_metrics_integration_accounts' }
    ]}
>
<TabItem value="get_temporal_cloud_open_metrics_integration_account">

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
    <td>Server-generated unique identifier of the Temporal Cloud OpenMetrics integration account. (example: 7c2d4e91-5a3b-4f68-b0e2-9d1f6a8c3e57)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a Temporal Cloud OpenMetrics integration account returned in responses.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the integration account resource. Always `integration-account`. (integration-account) (default: integration-account, example: integration-account)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_temporal_cloud_open_metrics_integration_accounts">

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
    <td>Server-generated unique identifier of the Temporal Cloud OpenMetrics integration account. (example: 7c2d4e91-5a3b-4f68-b0e2-9d1f6a8c3e57)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a Temporal Cloud OpenMetrics integration account returned in responses.</td>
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
    <td><a href="#get_temporal_cloud_open_metrics_integration_account"><CopyableCode code="get_temporal_cloud_open_metrics_integration_account" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-account_id"><code>account_id</code></a></td>
    <td></td>
    <td>Get a Temporal Cloud OpenMetrics integration account.</td>
</tr>
<tr>
    <td><a href="#list_temporal_cloud_open_metrics_integration_accounts"><CopyableCode code="list_temporal_cloud_open_metrics_integration_accounts" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List Temporal Cloud OpenMetrics integration accounts.</td>
</tr>
<tr>
    <td><a href="#create_temporal_cloud_open_metrics_integration_account"><CopyableCode code="create_temporal_cloud_open_metrics_integration_account" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a Temporal Cloud OpenMetrics integration account.</td>
</tr>
<tr>
    <td><a href="#update_temporal_cloud_open_metrics_integration_account"><CopyableCode code="update_temporal_cloud_open_metrics_integration_account" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-account_id"><code>account_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a Temporal Cloud OpenMetrics integration account. Only the fields provided are changed.</td>
</tr>
<tr>
    <td><a href="#delete_temporal_cloud_open_metrics_integration_account"><CopyableCode code="delete_temporal_cloud_open_metrics_integration_account" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-account_id"><code>account_id</code></a></td>
    <td></td>
    <td>Delete a Temporal Cloud OpenMetrics integration account.</td>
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
    defaultValue="get_temporal_cloud_open_metrics_integration_account"
    values={[
        { label: 'get_temporal_cloud_open_metrics_integration_account', value: 'get_temporal_cloud_open_metrics_integration_account' },
        { label: 'list_temporal_cloud_open_metrics_integration_accounts', value: 'list_temporal_cloud_open_metrics_integration_accounts' }
    ]}
>
<TabItem value="get_temporal_cloud_open_metrics_integration_account">

Get a Temporal Cloud OpenMetrics integration account.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.temporal_cloud_openmetric_accounts
WHERE account_id = '{{ account_id }}' -- required
;
```
</TabItem>
<TabItem value="list_temporal_cloud_open_metrics_integration_accounts">

List Temporal Cloud OpenMetrics integration accounts.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.temporal_cloud_openmetric_accounts
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_temporal_cloud_open_metrics_integration_account"
    values={[
        { label: 'create_temporal_cloud_open_metrics_integration_account', value: 'create_temporal_cloud_open_metrics_integration_account' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_temporal_cloud_open_metrics_integration_account">

Create a Temporal Cloud OpenMetrics integration account.

```sql
INSERT INTO datadog.integrations.temporal_cloud_openmetric_accounts (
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
- name: temporal_cloud_openmetric_accounts
  props:
    - name: data
      description: |
        Data envelope for creating a Temporal Cloud OpenMetrics integration account.
      value:
        attributes:
          authentication:
            auth_type: "{{ auth_type }}"
            token: "{{ token }}"
          name: "{{ name }}"
          settings:
            include_opt_in_labels: {{ include_opt_in_labels }}
            namespaces_to_include: "{{ namespaces_to_include }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_temporal_cloud_open_metrics_integration_account"
    values={[
        { label: 'update_temporal_cloud_open_metrics_integration_account', value: 'update_temporal_cloud_open_metrics_integration_account' }
    ]}
>
<TabItem value="update_temporal_cloud_open_metrics_integration_account">

Update a Temporal Cloud OpenMetrics integration account. Only the fields provided are changed.

```sql
UPDATE datadog.integrations.temporal_cloud_openmetric_accounts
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
    defaultValue="delete_temporal_cloud_open_metrics_integration_account"
    values={[
        { label: 'delete_temporal_cloud_open_metrics_integration_account', value: 'delete_temporal_cloud_open_metrics_integration_account' }
    ]}
>
<TabItem value="delete_temporal_cloud_open_metrics_integration_account">

Delete a Temporal Cloud OpenMetrics integration account.

```sql
DELETE FROM datadog.integrations.temporal_cloud_openmetric_accounts
WHERE account_id = '{{ account_id }}' --required
;
```
</TabItem>
</Tabs>
