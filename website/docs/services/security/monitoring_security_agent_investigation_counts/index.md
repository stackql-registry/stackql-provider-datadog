--- 
title: monitoring_security_agent_investigation_counts
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_security_agent_investigation_counts
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_security_agent_investigation_counts resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_security_agent_investigation_counts</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_security_agent_investigation_counts" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_security_agent_investigation_counts" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="count_security_agent_investigations"
    values={[
        { label: 'count_security_agent_investigations', value: 'count_security_agent_investigations' }
    ]}
>
<TabItem value="count_security_agent_investigations">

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
    <td>The counted field. (example: verdict)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The counts of each value of the field.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the investigation counts resource. (investigation_counts) (default: investigation_counts, example: investigation_counts)</td>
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
    <td><a href="#count_security_agent_investigations"><CopyableCode code="count_security_agent_investigations" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-field"><code>field</code></a></td>
    <td><a href="#parameter-filter[title]"><code>filter[title]</code></a>, <a href="#parameter-filter[from]"><code>filter[from]</code></a>, <a href="#parameter-filter[to]"><code>filter[to]</code></a>, <a href="#parameter-filter[verdict]"><code>filter[verdict]</code></a>, <a href="#parameter-filter[rule_id]"><code>filter[rule_id]</code></a>, <a href="#parameter-filter[rule_type]"><code>filter[rule_type]</code></a>, <a href="#parameter-filter[signal_severity]"><code>filter[signal_severity]</code></a>, <a href="#parameter-filter[signal_source]"><code>filter[signal_source]</code></a>, <a href="#parameter-filter[tags]"><code>filter[tags]</code></a>, <a href="#parameter-filter[entity]"><code>filter[entity]</code></a></td>
    <td>Count completed Bits Security Analyst investigations by the values of one field. Buckets are sorted by&lt;br /&gt;ascending count. With `field=entity` or `field=signal_source`, an investigation counts in the bucket of&lt;br /&gt;each of its entities or sources.</td>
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
<tr id="parameter-field">
    <td><CopyableCode code="field" /></td>
    <td><code>string</code></td>
    <td>Field to count completed investigations by.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[entity]">
    <td><CopyableCode code="filter[entity]" /></td>
    <td><code>string</code></td>
    <td>Only investigations whose signal has all of these entities. Write each entity as `attribute:value`, matching the values returned by the count endpoint with `field=entity`. Comma-separated values; an investigation must have every one of them. (example: @usr.id:jane.doe)</td>
</tr>
<tr id="parameter-filter[from]">
    <td><CopyableCode code="filter[from]" /></td>
    <td><code>string</code></td>
    <td>Only investigations last updated at or after this time, as RFC 3339 or milliseconds since the epoch. (example: 2026-10-01T00:00:00Z)</td>
</tr>
<tr id="parameter-filter[rule_id]">
    <td><CopyableCode code="filter[rule_id]" /></td>
    <td><code>string</code></td>
    <td>Only investigations of signals from one of these detection rule IDs. Comma-separated values; an investigation matches any of them. (example: abc-def-ghi)</td>
</tr>
<tr id="parameter-filter[rule_type]">
    <td><CopyableCode code="filter[rule_type]" /></td>
    <td><code>string</code></td>
    <td>Only investigations of signals from detection rules of one of these types, as returned by the count with `field=rule_type`. Comma-separated values; an investigation matches any of them. (example: log_detection)</td>
</tr>
<tr id="parameter-filter[signal_severity]">
    <td><CopyableCode code="filter[signal_severity]" /></td>
    <td><code>string</code></td>
    <td>Only investigations of signals with one of these severities: `info`, `low`, `medium`, `high`, or `critical`. Comma-separated values; an investigation matches any of them. (example: high,critical)</td>
</tr>
<tr id="parameter-filter[signal_source]">
    <td><CopyableCode code="filter[signal_source]" /></td>
    <td><code>string</code></td>
    <td>Only investigations of signals from one of these sources, as returned by the count with `field=signal_source`. Comma-separated values; an investigation matches any of them. (example: okta)</td>
</tr>
<tr id="parameter-filter[tags]">
    <td><CopyableCode code="filter[tags]" /></td>
    <td><code>string</code></td>
    <td>Only investigations whose signal has all of these tags, written `key:value`. Comma-separated values; an investigation must have every one of them. (example: env:prod)</td>
</tr>
<tr id="parameter-filter[title]">
    <td><CopyableCode code="filter[title]" /></td>
    <td><code>string</code></td>
    <td>Only investigations whose signal title contains this text, case-insensitive. (example: login)</td>
</tr>
<tr id="parameter-filter[to]">
    <td><CopyableCode code="filter[to]" /></td>
    <td><code>string</code></td>
    <td>Only investigations last updated at or before this time, as RFC 3339 or milliseconds since the epoch. (example: 2026-10-31T00:00:00Z)</td>
</tr>
<tr id="parameter-filter[verdict]">
    <td><CopyableCode code="filter[verdict]" /></td>
    <td><code>string</code></td>
    <td>Only investigations with one of these verdicts: `benign`, `suspicious`, or `malicious`. Comma-separated values; an investigation matches any of them. (example: suspicious,malicious)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="count_security_agent_investigations"
    values={[
        { label: 'count_security_agent_investigations', value: 'count_security_agent_investigations' }
    ]}
>
<TabItem value="count_security_agent_investigations">

Count completed Bits Security Analyst investigations by the values of one field. Buckets are sorted by&lt;br /&gt;ascending count. With `field=entity` or `field=signal_source`, an investigation counts in the bucket of&lt;br /&gt;each of its entities or sources.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_security_agent_investigation_counts
WHERE field = '{{ field }}' -- required
AND filter[title] = '{{ filter[title] }}'
AND filter[from] = '{{ filter[from] }}'
AND filter[to] = '{{ filter[to] }}'
AND filter[verdict] = '{{ filter[verdict] }}'
AND filter[rule_id] = '{{ filter[rule_id] }}'
AND filter[rule_type] = '{{ filter[rule_type] }}'
AND filter[signal_severity] = '{{ filter[signal_severity] }}'
AND filter[signal_source] = '{{ filter[signal_source] }}'
AND filter[tags] = '{{ filter[tags] }}'
AND filter[entity] = '{{ filter[entity] }}'
;
```
</TabItem>
</Tabs>
