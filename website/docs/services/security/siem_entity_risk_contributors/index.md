--- 
title: siem_entity_risk_contributors
hide_title: false
hide_table_of_contents: false
keywords:
  - siem_entity_risk_contributors
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the siem_entity_risk_contributors resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>siem_entity_risk_contributors</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="siem_entity_risk_contributors" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.siem_entity_risk_contributors" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_entity_risk_contributors"
    values={[
        { label: 'get_entity_risk_contributors', value: 'get_entity_risk_contributors' }
    ]}
>
<TabItem value="get_entity_risk_contributors">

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
    <td>Unique identifier for the entity. (example: arn:aws:iam::123456789012:user/john.doe)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes describing what contributes to an entity's risk score.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Resource type. (entity_risk_contributors) (example: entity_risk_contributors)</td>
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
    <td><a href="#get_entity_risk_contributors"><CopyableCode code="get_entity_risk_contributors" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-entity_id"><code>entity_id</code></a></td>
    <td><a href="#parameter-limit"><code>limit</code></a>, <a href="#parameter-sort"><code>sort</code></a>, <a href="#parameter-filter[type]"><code>filter[type]</code></a>, <a href="#parameter-filter[severity]"><code>filter[severity]</code></a>, <a href="#parameter-filter[log_source]"><code>filter[log_source]</code></a>, <a href="#parameter-filter[contributing_only]"><code>filter[contributing_only]</code></a></td>
    <td>Get the contributors driving an entity's risk score over a fixed two-week window: the detection rules, misconfigurations, and identity risks behind the score, ranked across types by their score impact. The response also includes the per-type composition of the score and any entity-level score modifiers. Use this endpoint to find what drives an entity's risk score. For deeper investigation of the individual signals or findings, look up the returned `signal_ids` and finding identifiers with the Security Signals and Security Findings APIs.</td>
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
<tr id="parameter-entity_id">
    <td><CopyableCode code="entity_id" /></td>
    <td><code>string</code></td>
    <td>The URL-encoded unique identifier for the entity.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[contributing_only]">
    <td><CopyableCode code="filter[contributing_only]" /></td>
    <td><code>boolean</code></td>
    <td>Return only contributors that add points to the risk score. Defaults to `true`. Set to `false` to also include rules that add zero points, which still contribute through the `rule_diversity` modifier.</td>
</tr>
<tr id="parameter-filter[log_source]">
    <td><CopyableCode code="filter[log_source]" /></td>
    <td><code>array</code></td>
    <td>Restrict detection-rule contributors to those that evaluate the given log sources. Repeat the parameter or separate values with commas.</td>
</tr>
<tr id="parameter-filter[severity]">
    <td><CopyableCode code="filter[severity]" /></td>
    <td><code>array</code></td>
    <td>Restrict results to contributors with the given severities. Repeat the parameter or separate values with commas. Allowed values are `critical`, `high`, `medium`, `low`, and `info`.</td>
</tr>
<tr id="parameter-filter[type]">
    <td><CopyableCode code="filter[type]" /></td>
    <td><code>array</code></td>
    <td>Restrict results to the given contributor types. Repeat the parameter or separate values with commas. Allowed values are `detection_rule`, `misconfiguration`, and `identity_risk`.</td>
</tr>
<tr id="parameter-limit">
    <td><CopyableCode code="limit" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum number of top-ranked contributors to return, capped at 50. The top contributors are selected by score, then severity, then signal count.</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort key for the returned contributors. Sorting changes only the order of the results, not which contributors are selected. Allowed values are `score_contribution.score_impact`, `last_seen_at`, and `severity`. Add a `-` prefix to sort in descending order. When two contributors have equal values for the sort key, they are ordered by the same ranking used to select the top contributors (score impact, then severity, then signal count); any remaining ties resolve deterministically in a stable order. Ties are not otherwise flagged in the response.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_entity_risk_contributors"
    values={[
        { label: 'get_entity_risk_contributors', value: 'get_entity_risk_contributors' }
    ]}
>
<TabItem value="get_entity_risk_contributors">

Get the contributors driving an entity's risk score over a fixed two-week window: the detection rules, misconfigurations, and identity risks behind the score, ranked across types by their score impact. The response also includes the per-type composition of the score and any entity-level score modifiers. Use this endpoint to find what drives an entity's risk score. For deeper investigation of the individual signals or findings, look up the returned `signal_ids` and finding identifiers with the Security Signals and Security Findings APIs.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.siem_entity_risk_contributors
WHERE entity_id = '{{ entity_id }}' -- required
AND limit = '{{ limit }}'
AND sort = '{{ sort }}'
AND filter[type] = '{{ filter[type] }}'
AND filter[severity] = '{{ filter[severity] }}'
AND filter[log_source] = '{{ filter[log_source] }}'
AND filter[contributing_only] = '{{ filter[contributing_only] }}'
;
```
</TabItem>
</Tabs>
