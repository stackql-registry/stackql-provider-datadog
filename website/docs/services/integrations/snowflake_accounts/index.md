--- 
title: snowflake_accounts
hide_title: false
hide_table_of_contents: false
keywords:
  - snowflake_accounts
  - integrations
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the snowflake_accounts resource in the datadog integrations service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>snowflake_accounts</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="snowflake_accounts" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.integrations.snowflake_accounts" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_snowflake_integration_account"
    values={[
        { label: 'get_snowflake_integration_account', value: 'get_snowflake_integration_account' },
        { label: 'list_snowflake_integration_accounts', value: 'list_snowflake_integration_accounts' }
    ]}
>
<TabItem value="get_snowflake_integration_account">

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
    <td>Server-generated unique identifier of the Snowflake integration account. (example: a1b2c3d4-e5f6-7890-abcd-ef1234567890)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a Snowflake integration account returned in responses.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the integration account resource. Always `integration-account`. (integration-account) (default: integration-account, example: integration-account)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_snowflake_integration_accounts">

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
    <td>Server-generated unique identifier of the Snowflake integration account. (example: a1b2c3d4-e5f6-7890-abcd-ef1234567890)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a Snowflake integration account returned in responses.</td>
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
    <td><a href="#get_snowflake_integration_account"><CopyableCode code="get_snowflake_integration_account" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-account_id"><code>account_id</code></a></td>
    <td></td>
    <td>Get a Snowflake integration account.</td>
</tr>
<tr>
    <td><a href="#list_snowflake_integration_accounts"><CopyableCode code="list_snowflake_integration_accounts" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List Snowflake integration accounts.</td>
</tr>
<tr>
    <td><a href="#create_snowflake_integration_account"><CopyableCode code="create_snowflake_integration_account" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a Snowflake integration account.</td>
</tr>
<tr>
    <td><a href="#update_snowflake_integration_account"><CopyableCode code="update_snowflake_integration_account" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-account_id"><code>account_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a Snowflake integration account. Only the fields provided are changed.</td>
</tr>
<tr>
    <td><a href="#delete_snowflake_integration_account"><CopyableCode code="delete_snowflake_integration_account" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-account_id"><code>account_id</code></a></td>
    <td></td>
    <td>Delete a Snowflake integration account.</td>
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
    defaultValue="get_snowflake_integration_account"
    values={[
        { label: 'get_snowflake_integration_account', value: 'get_snowflake_integration_account' },
        { label: 'list_snowflake_integration_accounts', value: 'list_snowflake_integration_accounts' }
    ]}
>
<TabItem value="get_snowflake_integration_account">

Get a Snowflake integration account.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.snowflake_accounts
WHERE account_id = '{{ account_id }}' -- required
;
```
</TabItem>
<TabItem value="list_snowflake_integration_accounts">

List Snowflake integration accounts.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.snowflake_accounts
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_snowflake_integration_account"
    values={[
        { label: 'create_snowflake_integration_account', value: 'create_snowflake_integration_account' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_snowflake_integration_account">

Create a Snowflake integration account.

```sql
INSERT INTO datadog.integrations.snowflake_accounts (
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
- name: snowflake_accounts
  props:
    - name: data
      description: |
        Data envelope for creating a Snowflake integration account.
      value:
        attributes:
          authentication:
            auth_type: "{{ auth_type }}"
            private_key: "{{ private_key }}"
            private_key_name: "{{ private_key_name }}"
            private_key_passphrase: "{{ private_key_passphrase }}"
          dataflows:
            snowflake-account-usage-metrics:
              enabled: {{ enabled }}
              settings:
                account_usage_metrics_aggregate_last_24h: {{ account_usage_metrics_aggregate_last_24h }}
            snowflake-cloud-cost-metrics:
              enabled: {{ enabled }}
              settings:
                query_tags: "{{ query_tags }}"
            snowflake-data-observability-quality-monitoring:
              enabled: {{ enabled }}
              settings:
                do_table_crawler_cron: "{{ do_table_crawler_cron }}"
                sync_snowflake_system_database: {{ sync_snowflake_system_database }}
            snowflake-event-table-logs:
              enabled: {{ enabled }}
              settings:
                event_table_events_enabled: {{ event_table_events_enabled }}
                event_table_logs_enabled: {{ event_table_logs_enabled }}
                event_table_logs_interval_min: {{ event_table_logs_interval_min }}
                event_table_span_events_enabled: {{ event_table_span_events_enabled }}
                event_table_spans_enabled: {{ event_table_spans_enabled }}
            snowflake-organization-usage-metrics:
              enabled: {{ enabled }}
              settings:
                organization_usage_metrics_aggregate_last_24h: {{ organization_usage_metrics_aggregate_last_24h }}
            snowflake-query-history-logs:
              enabled: {{ enabled }}
              settings:
                join_query_history_with_access_history_enabled: {{ join_query_history_with_access_history_enabled }}
                query_history_logs_interval_min: {{ query_history_logs_interval_min }}
            snowflake-security-logs:
              enabled: {{ enabled }}
              settings:
                security_logs_interval_min: {{ security_logs_interval_min }}
            snowflake-task-history-logs:
              enabled: {{ enabled }}
              settings:
                task_history_logs_interval_min: {{ task_history_logs_interval_min }}
          name: "{{ name }}"
          settings:
            snowflake_account_identifier: "{{ snowflake_account_identifier }}"
            username: "{{ username }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_snowflake_integration_account"
    values={[
        { label: 'update_snowflake_integration_account', value: 'update_snowflake_integration_account' }
    ]}
>
<TabItem value="update_snowflake_integration_account">

Update a Snowflake integration account. Only the fields provided are changed.

```sql
UPDATE datadog.integrations.snowflake_accounts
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
    defaultValue="delete_snowflake_integration_account"
    values={[
        { label: 'delete_snowflake_integration_account', value: 'delete_snowflake_integration_account' }
    ]}
>
<TabItem value="delete_snowflake_integration_account">

Delete a Snowflake integration account.

```sql
DELETE FROM datadog.integrations.snowflake_accounts
WHERE account_id = '{{ account_id }}' --required
;
```
</TabItem>
</Tabs>
