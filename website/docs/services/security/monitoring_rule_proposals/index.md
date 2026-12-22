--- 
title: monitoring_rule_proposals
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_rule_proposals
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_rule_proposals resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_rule_proposals</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_rule_proposals" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_rule_proposals" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_security_monitoring_rule_proposal"
    values={[
        { label: 'get_security_monitoring_rule_proposal', value: 'get_security_monitoring_rule_proposal' }
    ]}
>
<TabItem value="get_security_monitoring_rule_proposal">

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
    <td>The ID of the rule proposal. (example: c968cf83-56c2-4d54-a993-6c86dfb83527)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of the rule proposal.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The rule proposal resource type. The value is always `rule_proposals`. (rule_proposals) (default: rule_proposals, example: rule_proposals)</td>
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
    <td><a href="#get_security_monitoring_rule_proposal"><CopyableCode code="get_security_monitoring_rule_proposal" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-proposal_id"><code>proposal_id</code></a></td>
    <td></td>
    <td>Get the status of a rule proposal started with the start-a-rule-proposal endpoint.&lt;br /&gt;While the status is `pending` or `in_progress`, the proposed rule is still being&lt;br /&gt;generated. Poll this endpoint again later. If the status is `completed`, the response's `rule` field contains&lt;br /&gt;the proposed Cloud SIEM detection rule. If the status is `failed`, the response's `error` field contains&lt;br /&gt;the reason a rule could not be generated.&lt;br /&gt;&lt;br /&gt;This endpoint does not create or modify any detection rules in Cloud SIEM. To create the&lt;br /&gt;proposed rule, use the create-a-detection-rule endpoint.</td>
</tr>
<tr>
    <td><a href="#start_security_monitoring_rule_proposal"><CopyableCode code="start_security_monitoring_rule_proposal" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Start generating a proposed Cloud SIEM detection rule from a natural-language&lt;br /&gt;description, or from an SPL or KQL rule. The proposal is based on your organization's&lt;br /&gt;log sources, log fields, and existing detection rules. When logs from the matching&lt;br /&gt;source are available, the proposed query is tested against your recent logs.&lt;br /&gt;&lt;br /&gt;The proposed rule is generated asynchronously. This endpoint returns a proposal `id`&lt;br /&gt;with the status `pending`. To get the proposed rule, pass this `id` to the get-a-rule-proposal&lt;br /&gt;endpoint and poll the endpoint until the status is `completed` or `failed`. A proposal&lt;br /&gt;usually takes a few minutes, and up to 10 minutes.&lt;br /&gt;&lt;br /&gt;This endpoint does not create or modify any detection rules in Cloud SIEM. To translate&lt;br /&gt;many rules at once, use batch migrations instead.</td>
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
<tr id="parameter-proposal_id">
    <td><CopyableCode code="proposal_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The ID of the rule proposal, returned by the start a rule proposal endpoint.</td>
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
    defaultValue="get_security_monitoring_rule_proposal"
    values={[
        { label: 'get_security_monitoring_rule_proposal', value: 'get_security_monitoring_rule_proposal' }
    ]}
>
<TabItem value="get_security_monitoring_rule_proposal">

Get the status of a rule proposal started with the start-a-rule-proposal endpoint.&lt;br /&gt;While the status is `pending` or `in_progress`, the proposed rule is still being&lt;br /&gt;generated. Poll this endpoint again later. If the status is `completed`, the response's `rule` field contains&lt;br /&gt;the proposed Cloud SIEM detection rule. If the status is `failed`, the response's `error` field contains&lt;br /&gt;the reason a rule could not be generated.&lt;br /&gt;&lt;br /&gt;This endpoint does not create or modify any detection rules in Cloud SIEM. To create the&lt;br /&gt;proposed rule, use the create-a-detection-rule endpoint.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_rule_proposals
WHERE proposal_id = '{{ proposal_id }}' -- required
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="start_security_monitoring_rule_proposal"
    values={[
        { label: 'start_security_monitoring_rule_proposal', value: 'start_security_monitoring_rule_proposal' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="start_security_monitoring_rule_proposal">

Start generating a proposed Cloud SIEM detection rule from a natural-language&lt;br /&gt;description, or from an SPL or KQL rule. The proposal is based on your organization's&lt;br /&gt;log sources, log fields, and existing detection rules. When logs from the matching&lt;br /&gt;source are available, the proposed query is tested against your recent logs.&lt;br /&gt;&lt;br /&gt;The proposed rule is generated asynchronously. This endpoint returns a proposal `id`&lt;br /&gt;with the status `pending`. To get the proposed rule, pass this `id` to the get-a-rule-proposal&lt;br /&gt;endpoint and poll the endpoint until the status is `completed` or `failed`. A proposal&lt;br /&gt;usually takes a few minutes, and up to 10 minutes.&lt;br /&gt;&lt;br /&gt;This endpoint does not create or modify any detection rules in Cloud SIEM. To translate&lt;br /&gt;many rules at once, use batch migrations instead.

```sql
INSERT INTO datadog.security.monitoring_rule_proposals (
data
)
SELECT 
'{{ data }}' /* required */
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: monitoring_rule_proposals
  props:
    - name: data
      description: |
        Data of the rule proposal to start.
      value:
        attributes:
          input: "{{ input }}"
          inputType: "{{ inputType }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>
