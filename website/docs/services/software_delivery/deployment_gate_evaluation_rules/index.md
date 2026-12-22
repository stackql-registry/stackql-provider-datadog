--- 
title: deployment_gate_evaluation_rules
hide_title: false
hide_table_of_contents: false
keywords:
  - deployment_gate_evaluation_rules
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the deployment_gate_evaluation_rules resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>deployment_gate_evaluation_rules</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="deployment_gate_evaluation_rules" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.deployment_gate_evaluation_rules" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_deployment_rule_evaluations"
    values={[
        { label: 'list_deployment_rule_evaluations', value: 'list_deployment_rule_evaluations' }
    ]}
>
<TabItem value="list_deployment_rule_evaluations">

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
    <td><code>string (uuid)</code></td>
    <td>Rule evaluation UUID. (example: 4f66c1c6-8346-59e5-be44-238214133260)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a deployment gate rule evaluation.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>JSON:API type for a deployment gate rule evaluation. (deployment_gate_rule_evaluation) (default: deployment_gate_rule_evaluation, example: deployment_gate_rule_evaluation)</td>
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
    <td><a href="#list_deployment_rule_evaluations"><CopyableCode code="list_deployment_rule_evaluations" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[from]"><code>filter[from]</code></a>, <a href="#parameter-filter[to]"><code>filter[to]</code></a>, <a href="#parameter-filter[gate_evaluation_id]"><code>filter[gate_evaluation_id]</code></a>, <a href="#parameter-filter[evaluation_id]"><code>filter[evaluation_id]</code></a>, <a href="#parameter-filter[gate_id]"><code>filter[gate_id]</code></a>, <a href="#parameter-filter[rule_id]"><code>filter[rule_id]</code></a>, <a href="#parameter-filter[service]"><code>filter[service]</code></a>, <a href="#parameter-filter[env]"><code>filter[env]</code></a>, <a href="#parameter-filter[identifier]"><code>filter[identifier]</code></a>, <a href="#parameter-filter[version]"><code>filter[version]</code></a>, <a href="#parameter-filter[status]"><code>filter[status]</code></a>, <a href="#parameter-filter[type]"><code>filter[type]</code></a>, <a href="#parameter-filter[dry_run]"><code>filter[dry_run]</code></a>, <a href="#parameter-filter[gate_dry_run]"><code>filter[gate_dry_run]</code></a>, <a href="#parameter-filter[name]"><code>filter[name]</code></a>, <a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[cursor]"><code>page[cursor]</code></a></td>
    <td>Returns rule evaluations whose gate evaluation started in a maximum 30-day window (the default is the previous 24 hours).&lt;br /&gt;Filter by gate, rule, gate evaluation, or rule evaluation ID; omit IDs for cross-evaluation searches.&lt;br /&gt;Results are ordered by start time, newest first.&lt;br /&gt;In-progress state is near-real-time and mutable. Finished state is eventually consistent.&lt;br /&gt;Gate-level and rule-level dry-run states are independent.&lt;br /&gt;Pagination is deterministic but not snapshot isolated; clients should deduplicate by rule evaluation ID.</td>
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
<tr id="parameter-filter[dry_run]">
    <td><CopyableCode code="filter[dry_run]" /></td>
    <td><code>boolean</code></td>
    <td>Rule-level dry-run state. A failed dry-run rule is ignored when computing the gate outcome.</td>
</tr>
<tr id="parameter-filter[env]">
    <td><CopyableCode code="filter[env]" /></td>
    <td><code>array</code></td>
    <td>Evaluated environment values. Repeated or comma-separated values are combined with OR.</td>
</tr>
<tr id="parameter-filter[evaluation_id]">
    <td><CopyableCode code="filter[evaluation_id]" /></td>
    <td><code>string (uuid)</code></td>
    <td>Rule evaluation UUID. No match returns an empty list.</td>
</tr>
<tr id="parameter-filter[from]">
    <td><CopyableCode code="filter[from]" /></td>
    <td><code>string (date-time)</code></td>
    <td>Inclusive gate evaluation start time. Defaults to 24 hours before the request. Together with `filter&#91;to&#93;`, the window may span no more than 30 days.</td>
</tr>
<tr id="parameter-filter[gate_dry_run]">
    <td><CopyableCode code="filter[gate_dry_run]" /></td>
    <td><code>boolean</code></td>
    <td>Gate-level dry-run state. A failed dry-run gate blocks but does not stop deployment.</td>
</tr>
<tr id="parameter-filter[gate_evaluation_id]">
    <td><CopyableCode code="filter[gate_evaluation_id]" /></td>
    <td><code>string (uuid)</code></td>
    <td>Gate evaluation UUID. No match returns an empty list.</td>
</tr>
<tr id="parameter-filter[gate_id]">
    <td><CopyableCode code="filter[gate_id]" /></td>
    <td><code>string (uuid)</code></td>
    <td>Configured gate UUID. Just-in-time evaluations have no gate ID.</td>
</tr>
<tr id="parameter-filter[identifier]">
    <td><CopyableCode code="filter[identifier]" /></td>
    <td><code>array</code></td>
    <td>Gate identifier values. Repeated or comma-separated values are combined with OR.</td>
</tr>
<tr id="parameter-filter[name]">
    <td><CopyableCode code="filter[name]" /></td>
    <td><code>array</code></td>
    <td>Rule names. Repeated or comma-separated values are combined with OR.</td>
</tr>
<tr id="parameter-filter[rule_id]">
    <td><CopyableCode code="filter[rule_id]" /></td>
    <td><code>string (uuid)</code></td>
    <td>Configured rule UUID. Just-in-time rules have no rule ID.</td>
</tr>
<tr id="parameter-filter[service]">
    <td><CopyableCode code="filter[service]" /></td>
    <td><code>array</code></td>
    <td>Evaluated service values. Repeated or comma-separated values are combined with OR.</td>
</tr>
<tr id="parameter-filter[status]">
    <td><CopyableCode code="filter[status]" /></td>
    <td><code>array</code></td>
    <td>Rule statuses. Repeated or comma-separated values are combined with OR.</td>
</tr>
<tr id="parameter-filter[to]">
    <td><CopyableCode code="filter[to]" /></td>
    <td><code>string (date-time)</code></td>
    <td>Exclusive gate evaluation start time. Defaults to the request time. Must be after `filter&#91;from&#93;`; the window may span no more than 30 days.</td>
</tr>
<tr id="parameter-filter[type]">
    <td><CopyableCode code="filter[type]" /></td>
    <td><code>array</code></td>
    <td>Rule types. Repeated or comma-separated values are combined with OR. Defaults to all rule types.</td>
</tr>
<tr id="parameter-filter[version]">
    <td><CopyableCode code="filter[version]" /></td>
    <td><code>array</code></td>
    <td>Evaluated deployment version values. Repeated or comma-separated values are combined with OR.</td>
</tr>
<tr id="parameter-page[cursor]">
    <td><CopyableCode code="page[cursor]" /></td>
    <td><code>string</code></td>
    <td>Opaque cursor returned in `meta.page.next_cursor` by the previous page. Invalid cursors return 400.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum rule evaluations returned.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_deployment_rule_evaluations"
    values={[
        { label: 'list_deployment_rule_evaluations', value: 'list_deployment_rule_evaluations' }
    ]}
>
<TabItem value="list_deployment_rule_evaluations">

Returns rule evaluations whose gate evaluation started in a maximum 30-day window (the default is the previous 24 hours).&lt;br /&gt;Filter by gate, rule, gate evaluation, or rule evaluation ID; omit IDs for cross-evaluation searches.&lt;br /&gt;Results are ordered by start time, newest first.&lt;br /&gt;In-progress state is near-real-time and mutable. Finished state is eventually consistent.&lt;br /&gt;Gate-level and rule-level dry-run states are independent.&lt;br /&gt;Pagination is deterministic but not snapshot isolated; clients should deduplicate by rule evaluation ID.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.deployment_gate_evaluation_rules
WHERE filter[from] = '{{ filter[from] }}'
AND filter[to] = '{{ filter[to] }}'
AND filter[gate_evaluation_id] = '{{ filter[gate_evaluation_id] }}'
AND filter[evaluation_id] = '{{ filter[evaluation_id] }}'
AND filter[gate_id] = '{{ filter[gate_id] }}'
AND filter[rule_id] = '{{ filter[rule_id] }}'
AND filter[service] = '{{ filter[service] }}'
AND filter[env] = '{{ filter[env] }}'
AND filter[identifier] = '{{ filter[identifier] }}'
AND filter[version] = '{{ filter[version] }}'
AND filter[status] = '{{ filter[status] }}'
AND filter[type] = '{{ filter[type] }}'
AND filter[dry_run] = '{{ filter[dry_run] }}'
AND filter[gate_dry_run] = '{{ filter[gate_dry_run] }}'
AND filter[name] = '{{ filter[name] }}'
AND page[size] = '{{ page[size] }}'
AND page[cursor] = '{{ page[cursor] }}'
;
```
</TabItem>
</Tabs>
