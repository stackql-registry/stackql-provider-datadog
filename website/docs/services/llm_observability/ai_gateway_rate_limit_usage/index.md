--- 
title: ai_gateway_rate_limit_usage
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_gateway_rate_limit_usage
  - llm_observability
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_gateway_rate_limit_usage resource in the datadog llm_observability service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_gateway_rate_limit_usage</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_gateway_rate_limit_usage" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.llm_observability.ai_gateway_rate_limit_usage" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_ai_gateway_rate_limit_usage"
    values={[
        { label: 'get_ai_gateway_rate_limit_usage', value: 'get_ai_gateway_rate_limit_usage' }
    ]}
>
<TabItem value="get_ai_gateway_rate_limit_usage">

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
    <td>Rate limit UUID, `untracked` for traffic no enforced rate limit covers, or `total` for all gateway traffic. (example: 33333333-3333-3333-3333-333333333333)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Live consumption of one AI Gateway rate limit.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>AI Gateway rate limit usage resource type. (rate-limit-usage) (example: rate-limit-usage)</td>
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
    <td><a href="#get_ai_gateway_rate_limit_usage"><CopyableCode code="get_ai_gateway_rate_limit_usage" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Get live usage for the rate limits the caller can view. Returns requests and tokens counted in the rolling one-minute window, and requests that exceeded the limit in the last 15 minutes, for each enabled rate limit. When the caller can view all rate limits and their scopes, the response also includes `total` (all gateway traffic) and `untracked` (traffic that no enforced rate limit covers). Otherwise, both entries are omitted. Rate limits can overlap, so adding their counters together doesn't give a count of distinct traffic.</td>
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
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_ai_gateway_rate_limit_usage"
    values={[
        { label: 'get_ai_gateway_rate_limit_usage', value: 'get_ai_gateway_rate_limit_usage' }
    ]}
>
<TabItem value="get_ai_gateway_rate_limit_usage">

Get live usage for the rate limits the caller can view. Returns requests and tokens counted in the rolling one-minute window, and requests that exceeded the limit in the last 15 minutes, for each enabled rate limit. When the caller can view all rate limits and their scopes, the response also includes `total` (all gateway traffic) and `untracked` (traffic that no enforced rate limit covers). Otherwise, both entries are omitted. Rate limits can overlap, so adding their counters together doesn't give a count of distinct traffic.

```sql
SELECT
id,
attributes,
type
FROM datadog.llm_observability.ai_gateway_rate_limit_usage
;
```
</TabItem>
</Tabs>
