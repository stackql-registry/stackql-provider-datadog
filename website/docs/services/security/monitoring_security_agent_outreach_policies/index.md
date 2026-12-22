--- 
title: monitoring_security_agent_outreach_policies
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_security_agent_outreach_policies
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_security_agent_outreach_policies resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_security_agent_outreach_policies</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_security_agent_outreach_policies" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_security_agent_outreach_policies" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_security_agent_outreach_policy"
    values={[
        { label: 'get_security_agent_outreach_policy', value: 'get_security_agent_outreach_policy' }
    ]}
>
<TabItem value="get_security_agent_outreach_policy">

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
    <td>The organization ID. (example: 1234567)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of the organization's outreach policy.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the outreach policy resource. (outreach_policy) (default: outreach_policy, example: outreach_policy)</td>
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
    <td><a href="#get_security_agent_outreach_policy"><CopyableCode code="get_security_agent_outreach_policy" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Get the organization's user outreach policy for Bits Security Analyst: the outreach mode, the per-rule&lt;br /&gt;automation state, the allowed email domains that user outreach can be sent to, and, for the caller, domains&lt;br /&gt;that could be allowed next.</td>
</tr>
<tr>
    <td><a href="#update_security_agent_outreach_mode"><CopyableCode code="update_security_agent_outreach_mode" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Set the organization's outreach mode: `off` (no user outreach), `manual` (outreach is only sent when an&lt;br /&gt;analyst triggers it), or `automated` (rules with outreach enabled auto-send automated interviews to users&lt;br /&gt;whose email domain is allowed).</td>
</tr>
<tr>
    <td><a href="#update_security_agent_outreach_policy_rules"><CopyableCode code="update_security_agent_outreach_policy_rules" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Upsert the outreach automation state of detection rules. Each rule in the request gets the given state;&lt;br /&gt;rules not in the request keep their state. A rule with `is_enabled: true` auto-sends automated interviews&lt;br /&gt;in `automated` mode.</td>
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
    defaultValue="get_security_agent_outreach_policy"
    values={[
        { label: 'get_security_agent_outreach_policy', value: 'get_security_agent_outreach_policy' }
    ]}
>
<TabItem value="get_security_agent_outreach_policy">

Get the organization's user outreach policy for Bits Security Analyst: the outreach mode, the per-rule&lt;br /&gt;automation state, the allowed email domains that user outreach can be sent to, and, for the caller, domains&lt;br /&gt;that could be allowed next.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_security_agent_outreach_policies
;
```
</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_security_agent_outreach_mode"
    values={[
        { label: 'update_security_agent_outreach_mode', value: 'update_security_agent_outreach_mode' }
    ]}
>
<TabItem value="update_security_agent_outreach_mode">

Set the organization's outreach mode: `off` (no user outreach), `manual` (outreach is only sent when an&lt;br /&gt;analyst triggers it), or `automated` (rules with outreach enabled auto-send automated interviews to users&lt;br /&gt;whose email domain is allowed).

```sql
REPLACE datadog.security.monitoring_security_agent_outreach_policies
SET 
data = '{{ data }}'
WHERE 
data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="update_security_agent_outreach_policy_rules"
    values={[
        { label: 'update_security_agent_outreach_policy_rules', value: 'update_security_agent_outreach_policy_rules' }
    ]}
>
<TabItem value="update_security_agent_outreach_policy_rules">

Upsert the outreach automation state of detection rules. Each rule in the request gets the given state;&lt;br /&gt;rules not in the request keep their state. A rule with `is_enabled: true` auto-sends automated interviews&lt;br /&gt;in `automated` mode.

```sql
EXEC datadog.security.monitoring_security_agent_outreach_policies.update_security_agent_outreach_policy_rules 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
