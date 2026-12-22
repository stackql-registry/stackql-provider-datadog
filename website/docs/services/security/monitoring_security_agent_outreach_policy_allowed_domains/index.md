--- 
title: monitoring_security_agent_outreach_policy_allowed_domains
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_security_agent_outreach_policy_allowed_domains
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_security_agent_outreach_policy_allowed_domains resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_security_agent_outreach_policy_allowed_domains</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_security_agent_outreach_policy_allowed_domains" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_security_agent_outreach_policy_allowed_domains" /></td></tr>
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
    <td><a href="#add_security_agent_outreach_policy_domain"><CopyableCode code="add_security_agent_outreach_policy_domain" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Add one allowed email domain. User outreach is only sent to users whose email domain is allowed. The&lt;br /&gt;domain must be a fully qualified domain name, like `example.com`; it is lowercased before being stored.&lt;br /&gt;An organization can allow at most 20 domains.</td>
</tr>
<tr>
    <td><a href="#remove_security_agent_outreach_policy_domain"><CopyableCode code="remove_security_agent_outreach_policy_domain" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-domain"><code>domain</code></a></td>
    <td></td>
    <td>Remove one allowed email domain, by its name.</td>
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
<tr id="parameter-domain">
    <td><CopyableCode code="domain" /></td>
    <td><code>string</code></td>
    <td>The allowed email domain to remove, for example `example.com`. Case-insensitive. (example: example.com)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="add_security_agent_outreach_policy_domain"
    values={[
        { label: 'add_security_agent_outreach_policy_domain', value: 'add_security_agent_outreach_policy_domain' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="add_security_agent_outreach_policy_domain">

Add one allowed email domain. User outreach is only sent to users whose email domain is allowed. The&lt;br /&gt;domain must be a fully qualified domain name, like `example.com`; it is lowercased before being stored.&lt;br /&gt;An organization can allow at most 20 domains.

```sql
INSERT INTO datadog.security.monitoring_security_agent_outreach_policy_allowed_domains (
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
- name: monitoring_security_agent_outreach_policy_allowed_domains
  props:
    - name: data
      description: |
        The email domain to allow.
      value:
        attributes:
          domain: "{{ domain }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="remove_security_agent_outreach_policy_domain"
    values={[
        { label: 'remove_security_agent_outreach_policy_domain', value: 'remove_security_agent_outreach_policy_domain' }
    ]}
>
<TabItem value="remove_security_agent_outreach_policy_domain">

Remove one allowed email domain, by its name.

```sql
DELETE FROM datadog.security.monitoring_security_agent_outreach_policy_allowed_domains
WHERE domain = '{{ domain }}' --required
;
```
</TabItem>
</Tabs>
