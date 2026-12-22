--- 
title: product_catalog_skus
hide_title: false
hide_table_of_contents: false
keywords:
  - product_catalog_skus
  - organization
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the product_catalog_skus resource in the datadog organization service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>product_catalog_skus</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="product_catalog_skus" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.organization.product_catalog_skus" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_product_catalog_skus"
    values={[
        { label: 'list_product_catalog_skus', value: 'list_product_catalog_skus' }
    ]}
>
<TabItem value="list_product_catalog_skus">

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
    <td>The code that identifies the SKU. (example: HOSTS-PRO)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The pricing and allotment metadata of a SKU.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The SKU resource type. (Sku) (example: Sku)</td>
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
    <td><a href="#list_product_catalog_skus"><CopyableCode code="list_product_catalog_skus" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-version"><code>version</code></a></td>
    <td><a href="#parameter-as_of_date"><code>as_of_date</code></a></td>
    <td>Get every generally available Datadog SKU, with the pricing and allotment metadata that&lt;br /&gt;applies to it, for the Datadog site serving the request. A SKU is generally available&lt;br /&gt;when it is billed through a metered commitment or through automatic billing; SKUs in any&lt;br /&gt;other phase are not returned.&lt;br /&gt;&lt;br /&gt;Prices, allotments, and pricing tiers are returned as they were in effect on&lt;br /&gt;`as_of_date`, which defaults to the date of the request. Prices are public list prices:&lt;br /&gt;they do not reflect discounts, commitments, or negotiated rates on an account.&lt;br /&gt;&lt;br /&gt;Each SKU is a separate resource in `data`, identified by its SKU code, and sorted by&lt;br /&gt;that code in ascending order. The whole catalog is returned in a single response, so&lt;br /&gt;this endpoint is not paginated.</td>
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
<tr id="parameter-version">
    <td><CopyableCode code="version" /></td>
    <td><code>string</code></td>
    <td>The version of the product catalog response contract to return. `v1` is the latest. This is independent of the `/api/v2` path segment, which is the version of the Datadog API itself.</td>
</tr>
<tr id="parameter-as_of_date">
    <td><CopyableCode code="as_of_date" /></td>
    <td><code>string (date)</code></td>
    <td>The date the returned prices, allotments, and pricing tiers are effective as of, in `YYYY-MM-DD` format. Defaults to the date of the request, and must not be later than it. Set it to a date in a past billing period to reconcile that period against the prices that were in effect then, rather than today. (example: 2026-07-01)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_product_catalog_skus"
    values={[
        { label: 'list_product_catalog_skus', value: 'list_product_catalog_skus' }
    ]}
>
<TabItem value="list_product_catalog_skus">

Get every generally available Datadog SKU, with the pricing and allotment metadata that&lt;br /&gt;applies to it, for the Datadog site serving the request. A SKU is generally available&lt;br /&gt;when it is billed through a metered commitment or through automatic billing; SKUs in any&lt;br /&gt;other phase are not returned.&lt;br /&gt;&lt;br /&gt;Prices, allotments, and pricing tiers are returned as they were in effect on&lt;br /&gt;`as_of_date`, which defaults to the date of the request. Prices are public list prices:&lt;br /&gt;they do not reflect discounts, commitments, or negotiated rates on an account.&lt;br /&gt;&lt;br /&gt;Each SKU is a separate resource in `data`, identified by its SKU code, and sorted by&lt;br /&gt;that code in ascending order. The whole catalog is returned in a single response, so&lt;br /&gt;this endpoint is not paginated.

```sql
SELECT
id,
attributes,
type
FROM datadog.organization.product_catalog_skus
WHERE version = '{{ version }}' -- required
AND as_of_date = '{{ as_of_date }}'
;
```
</TabItem>
</Tabs>
