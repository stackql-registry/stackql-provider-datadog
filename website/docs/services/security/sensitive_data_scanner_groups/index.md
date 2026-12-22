--- 
title: sensitive_data_scanner_groups
hide_title: false
hide_table_of_contents: false
keywords:
  - sensitive_data_scanner_groups
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the sensitive_data_scanner_groups resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>sensitive_data_scanner_groups</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="sensitive_data_scanner_groups" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.sensitive_data_scanner_groups" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_scanning_group"
    values={[
        { label: 'get_scanning_group', value: 'get_scanning_group' },
        { label: 'list_target_scanning_groups', value: 'list_target_scanning_groups' }
    ]}
>
<TabItem value="get_scanning_group">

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
    <td>ID of the group. (example: 6f1c2a4e-3b5d-4e8f-9a7b-1c2d3e4f5a6b)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a scanning group of a target.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Relationships of a scanning group of a target.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Sensitive Data Scanner group type. (sensitive_data_scanner_group) (default: sensitive_data_scanner_group, example: sensitive_data_scanner_group)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_target_scanning_groups">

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
    <td>ID of the group. (example: 6f1c2a4e-3b5d-4e8f-9a7b-1c2d3e4f5a6b)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a scanning group of a target.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Relationships of a scanning group of a target.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Sensitive Data Scanner group type. (sensitive_data_scanner_group) (default: sensitive_data_scanner_group, example: sensitive_data_scanner_group)</td>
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
    <td><a href="#get_scanning_group"><CopyableCode code="get_scanning_group" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-group_id"><code>group_id</code></a></td>
    <td></td>
    <td>Get an Agent Observability, AI Guard, or Code Security scanning group, with its rules included.&lt;br /&gt;Scanning groups of logs, RUM, events, and APM are reported as not found.</td>
</tr>
<tr>
    <td><a href="#list_target_scanning_groups"><CopyableCode code="list_target_scanning_groups" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-filter[target]"><code>filter[target]</code></a></td>
    <td></td>
    <td>List the scanning groups of a target, such as Agent Observability, AI Guard, or Code Security, with their rules included.&lt;br /&gt;The list always includes the default scanning groups of the target.&lt;br /&gt;Scanning groups of logs, RUM, events, and APM are listed by the List Scanning Groups endpoint.</td>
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
<tr id="parameter-filter[target]">
    <td><CopyableCode code="filter[target]" /></td>
    <td><code>string</code></td>
    <td>Target whose scanning groups are listed.</td>
</tr>
<tr id="parameter-group_id">
    <td><CopyableCode code="group_id" /></td>
    <td><code>string</code></td>
    <td>The ID of a group of rules.</td>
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
    defaultValue="get_scanning_group"
    values={[
        { label: 'get_scanning_group', value: 'get_scanning_group' },
        { label: 'list_target_scanning_groups', value: 'list_target_scanning_groups' }
    ]}
>
<TabItem value="get_scanning_group">

Get an Agent Observability, AI Guard, or Code Security scanning group, with its rules included.&lt;br /&gt;Scanning groups of logs, RUM, events, and APM are reported as not found.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.security.sensitive_data_scanner_groups
WHERE group_id = '{{ group_id }}' -- required
;
```
</TabItem>
<TabItem value="list_target_scanning_groups">

List the scanning groups of a target, such as Agent Observability, AI Guard, or Code Security, with their rules included.&lt;br /&gt;The list always includes the default scanning groups of the target.&lt;br /&gt;Scanning groups of logs, RUM, events, and APM are listed by the List Scanning Groups endpoint.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.security.sensitive_data_scanner_groups
WHERE filter[target] = '{{ filter[target] }}' -- required
;
```
</TabItem>
</Tabs>
