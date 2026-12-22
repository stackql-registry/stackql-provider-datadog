--- 
title: monitoring_security_agent_outreach_policy_rules
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_security_agent_outreach_policy_rules
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_security_agent_outreach_policy_rules resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_security_agent_outreach_policy_rules</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_security_agent_outreach_policy_rules" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_security_agent_outreach_policy_rules" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

`SELECT` not supported for this resource, use `SHOW METHODS` to view available operations for the resource.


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
    <td><a href="#update_security_agent_outreach_policy_rules"><CopyableCode code="update_security_agent_outreach_policy_rules" /></a></td>
    <td><CopyableCode code="insert" /></td>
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

## `INSERT` examples

<Tabs
    defaultValue="update_security_agent_outreach_policy_rules"
    values={[
        { label: 'update_security_agent_outreach_policy_rules', value: 'update_security_agent_outreach_policy_rules' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="update_security_agent_outreach_policy_rules">

Upsert the outreach automation state of detection rules. Each rule in the request gets the given state;&lt;br /&gt;rules not in the request keep their state. A rule with `is_enabled: true` auto-sends automated interviews&lt;br /&gt;in `automated` mode.

```sql
INSERT INTO datadog.security.monitoring_security_agent_outreach_policy_rules (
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
- name: monitoring_security_agent_outreach_policy_rules
  props:
    - name: data
      description: |
        The rules to upsert.
      value:
        attributes:
          rules:
            - is_enabled: {{ is_enabled }}
              rule_id: "{{ rule_id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>
