--- 
title: cloud_accounts
hide_title: false
hide_table_of_contents: false
keywords:
  - cloud_accounts
  - cloud_costs
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the cloud_accounts resource in the datadog cloud_costs service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>cloud_accounts</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="cloud_accounts" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.cloud_costs.cloud_accounts" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_cost_cloud_accounts_v2"
    values={[
        { label: 'list_cost_cloud_accounts_v2', value: 'list_cost_cloud_accounts_v2' }
    ]}
>
<TabItem value="list_cost_cloud_accounts_v2">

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
    <td>The Datadog cloud account ID used by the account filters API. (example: 534)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Read-only status and identifiers for a cloud cost account.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of a cloud cost account. (cloud_account) (default: cloud_account, example: cloud_account)</td>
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
    <td><a href="#list_cost_cloud_accounts_v2"><CopyableCode code="list_cost_cloud_accounts_v2" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[cloud]"><code>filter[cloud]</code></a></td>
    <td>List the OCI and AWS CUR 2.0 cloud accounts for your organization, including account IDs, status, and validation errors.&lt;br /&gt;Use `filter&#91;cloud&#93;=oci` or `filter&#91;cloud&#93;=aws_cur2` to return a single cloud. When omitted or empty, both clouds are returned.&lt;br /&gt;AWS CUR 1.0, Azure, and GCP accounts are available through their dedicated configuration endpoints.&lt;br /&gt;Archived accounts are excluded. The response contains all matching accounts and is not paginated.&lt;br /&gt;&lt;br /&gt;This endpoint replaces `GET /api/v2/cost/oci_config`. To migrate, use `filter&#91;cloud&#93;=oci` and update clients to accept&lt;br /&gt;the `cloud_account` resource type instead of `oci_config`. Account IDs and the existing attributes are preserved;&lt;br /&gt;each account also includes the `cloud` attribute.</td>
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
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[cloud]">
    <td><CopyableCode code="filter[cloud]" /></td>
    <td><code>string</code></td>
    <td>Filter by cloud, either `oci` or `aws_cur2` (case insensitive). Omit or leave empty to return both. (example: oci)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_cost_cloud_accounts_v2"
    values={[
        { label: 'list_cost_cloud_accounts_v2', value: 'list_cost_cloud_accounts_v2' }
    ]}
>
<TabItem value="list_cost_cloud_accounts_v2">

List the OCI and AWS CUR 2.0 cloud accounts for your organization, including account IDs, status, and validation errors.&lt;br /&gt;Use `filter&#91;cloud&#93;=oci` or `filter&#91;cloud&#93;=aws_cur2` to return a single cloud. When omitted or empty, both clouds are returned.&lt;br /&gt;AWS CUR 1.0, Azure, and GCP accounts are available through their dedicated configuration endpoints.&lt;br /&gt;Archived accounts are excluded. The response contains all matching accounts and is not paginated.&lt;br /&gt;&lt;br /&gt;This endpoint replaces `GET /api/v2/cost/oci_config`. To migrate, use `filter&#91;cloud&#93;=oci` and update clients to accept&lt;br /&gt;the `cloud_account` resource type instead of `oci_config`. Account IDs and the existing attributes are preserved;&lt;br /&gt;each account also includes the `cloud` attribute.

```sql
SELECT
id,
attributes,
type
FROM datadog.cloud_costs.cloud_accounts
WHERE filter[cloud] = '{{ filter[cloud] }}'
;
```
</TabItem>
</Tabs>
