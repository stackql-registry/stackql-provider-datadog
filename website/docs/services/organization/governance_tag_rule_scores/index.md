--- 
title: governance_tag_rule_scores
hide_title: false
hide_table_of_contents: false
keywords:
  - governance_tag_rule_scores
  - organization
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the governance_tag_rule_scores resource in the datadog organization service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>governance_tag_rule_scores</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="governance_tag_rule_scores" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.organization.governance_tag_rule_scores" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_tag_rule_score"
    values={[
        { label: 'get_tag_rule_score', value: 'get_tag_rule_score' }
    ]}
>
<TabItem value="get_tag_rule_score">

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
    <td>The unique identifier of the compliance score resource. (example: 123-v1-1779315066097-1779401466097)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a tag rule compliance score.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>JSON:API resource type for a tag rule compliance score. Responses use `tag_policy_score`. (tag_rule_score, tag_policy_score) (example: tag_policy_score)</td>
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
    <td><a href="#get_tag_rule_score"><CopyableCode code="get_tag_rule_score" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-rule_id"><code>rule_id</code></a></td>
    <td><a href="#parameter-ts_start"><code>ts_start</code></a>, <a href="#parameter-ts_end"><code>ts_end</code></a></td>
    <td>Retrieve the compliance score for a single tag rule. The score is computed over the&lt;br /&gt;requested time window (or a source-appropriate default) and represents the percentage of&lt;br /&gt;telemetry within that window that conforms to the rule. A `null` score indicates that&lt;br /&gt;no relevant telemetry was found.</td>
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
<tr id="parameter-rule_id">
    <td><CopyableCode code="rule_id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier of the tag rule. (example: 123)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-ts_end">
    <td><CopyableCode code="ts_end" /></td>
    <td><code>integer (int64)</code></td>
    <td>End of the time window used for compliance score computation, as a Unix timestamp in milliseconds. Must be in the past and greater than `ts_start`. (example: 1779401466097)</td>
</tr>
<tr id="parameter-ts_start">
    <td><CopyableCode code="ts_start" /></td>
    <td><code>integer (int64)</code></td>
    <td>Start of the time window used for compliance score computation, as a Unix timestamp in milliseconds. Defaults to approximately 4 hours before the current time for metrics, or 24 hours before the current time for other sources. The API clamps earlier values to this default, regardless of `ts_end`. (example: 1779315066097)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_tag_rule_score"
    values={[
        { label: 'get_tag_rule_score', value: 'get_tag_rule_score' }
    ]}
>
<TabItem value="get_tag_rule_score">

Retrieve the compliance score for a single tag rule. The score is computed over the&lt;br /&gt;requested time window (or a source-appropriate default) and represents the percentage of&lt;br /&gt;telemetry within that window that conforms to the rule. A `null` score indicates that&lt;br /&gt;no relevant telemetry was found.

```sql
SELECT
id,
attributes,
type
FROM datadog.organization.governance_tag_rule_scores
WHERE rule_id = '{{ rule_id }}' -- required
AND ts_start = '{{ ts_start }}'
AND ts_end = '{{ ts_end }}'
;
```
</TabItem>
</Tabs>
