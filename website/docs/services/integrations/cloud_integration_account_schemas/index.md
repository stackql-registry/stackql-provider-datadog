--- 
title: cloud_integration_account_schemas
hide_title: false
hide_table_of_contents: false
keywords:
  - cloud_integration_account_schemas
  - integrations
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the cloud_integration_account_schemas resource in the datadog integrations service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>cloud_integration_account_schemas</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="cloud_integration_account_schemas" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.integrations.cloud_integration_account_schemas" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_cloud_integration_account_schema"
    values={[
        { label: 'get_cloud_integration_account_schema', value: 'get_cloud_integration_account_schema' }
    ]}
>
<TabItem value="get_cloud_integration_account_schema">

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
    <td>The integration slug the schema belongs to. (example: nebius-cloud)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a cloud integration schema.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the cloud integration schema resource. Always `integration-schema`. (integration-schema) (default: integration-schema, example: integration-schema)</td>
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
    <td><a href="#get_cloud_integration_account_schema"><CopyableCode code="get_cloud_integration_account_schema" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-integration"><code>integration</code></a></td>
    <td></td>
    <td>Get the draft-07 JSON schema that drives validation and UI forms for an integration's account settings and secrets.</td>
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
    defaultValue="get_cloud_integration_account_schema"
    values={[
        { label: 'get_cloud_integration_account_schema', value: 'get_cloud_integration_account_schema' }
    ]}
>
<TabItem value="get_cloud_integration_account_schema">

Get the draft-07 JSON schema that drives validation and UI forms for an integration's account settings and secrets.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.cloud_integration_account_schemas
WHERE integration = '{{ integration }}' -- required
;
```
</TabItem>
</Tabs>
