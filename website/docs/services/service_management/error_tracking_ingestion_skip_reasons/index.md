--- 
title: error_tracking_ingestion_skip_reasons
hide_title: false
hide_table_of_contents: false
keywords:
  - error_tracking_ingestion_skip_reasons
  - service_management
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the error_tracking_ingestion_skip_reasons resource in the datadog service_management service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>error_tracking_ingestion_skip_reasons</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="error_tracking_ingestion_skip_reasons" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.service_management.error_tracking_ingestion_skip_reasons" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_error_tracking_skip_reasons"
    values={[
        { label: 'list_error_tracking_skip_reasons', value: 'list_error_tracking_skip_reasons' }
    ]}
>
<TabItem value="list_error_tracking_skip_reasons">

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
    <td>Identifier of the skip reason stored on skipped events. (example: excluded)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an Error Tracking skip reason.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the skip reason resource. (error_tracking_skip_reason) (example: error_tracking_skip_reason)</td>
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
    <td><a href="#list_error_tracking_skip_reasons"><CopyableCode code="list_error_tracking_skip_reasons" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[id]"><code>filter[id]</code></a>, <a href="#parameter-filter[source]"><code>filter[source]</code></a></td>
    <td>List the reasons Error Tracking can skip errors. Each skip reason includes its category, severity, the settings page&lt;br /&gt;where it's managed, and per-source explanations, resolutions, and links.</td>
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
<tr id="parameter-filter[id]">
    <td><CopyableCode code="filter[id]" /></td>
    <td><code>array</code></td>
    <td>Comma-separated list of skip reason IDs to return.</td>
</tr>
<tr id="parameter-filter[source]">
    <td><CopyableCode code="filter[source]" /></td>
    <td><code>array</code></td>
    <td>Comma-separated list of sources to include. Allowed values are `apm`, `logs`, `rum`, and `llmobs`.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_error_tracking_skip_reasons"
    values={[
        { label: 'list_error_tracking_skip_reasons', value: 'list_error_tracking_skip_reasons' }
    ]}
>
<TabItem value="list_error_tracking_skip_reasons">

List the reasons Error Tracking can skip errors. Each skip reason includes its category, severity, the settings page&lt;br /&gt;where it's managed, and per-source explanations, resolutions, and links.

```sql
SELECT
id,
attributes,
type
FROM datadog.service_management.error_tracking_ingestion_skip_reasons
WHERE filter[id] = '{{ filter[id] }}'
AND filter[source] = '{{ filter[source] }}'
;
```
</TabItem>
</Tabs>
