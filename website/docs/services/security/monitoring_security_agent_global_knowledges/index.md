--- 
title: monitoring_security_agent_global_knowledges
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_security_agent_global_knowledges
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_security_agent_global_knowledges resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_security_agent_global_knowledges</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_security_agent_global_knowledges" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_security_agent_global_knowledges" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_security_agent_global_knowledge"
    values={[
        { label: 'get_security_agent_global_knowledge', value: 'get_security_agent_global_knowledge' }
    ]}
>
<TabItem value="get_security_agent_global_knowledge">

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
    <td>Attributes of the global knowledge, shown as General Org Context in Datadog.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the global knowledge resource. (global_knowledge) (default: global_knowledge, example: global_knowledge)</td>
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
    <td><a href="#get_security_agent_global_knowledge"><CopyableCode code="get_security_agent_global_knowledge" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Get the organization's global knowledge, shown as General Org Context in Datadog: one free-text document that&lt;br /&gt;Bits Security Analyst reads in every investigation.</td>
</tr>
<tr>
    <td><a href="#update_security_agent_global_knowledge"><CopyableCode code="update_security_agent_global_knowledge" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Replace the whole global knowledge document, shown as General Org Context in Datadog. To change part of it,&lt;br /&gt;get it first and send the full new text.</td>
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
    defaultValue="get_security_agent_global_knowledge"
    values={[
        { label: 'get_security_agent_global_knowledge', value: 'get_security_agent_global_knowledge' }
    ]}
>
<TabItem value="get_security_agent_global_knowledge">

Get the organization's global knowledge, shown as General Org Context in Datadog: one free-text document that&lt;br /&gt;Bits Security Analyst reads in every investigation.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_security_agent_global_knowledges
;
```
</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_security_agent_global_knowledge"
    values={[
        { label: 'update_security_agent_global_knowledge', value: 'update_security_agent_global_knowledge' }
    ]}
>
<TabItem value="update_security_agent_global_knowledge">

Replace the whole global knowledge document, shown as General Org Context in Datadog. To change part of it,&lt;br /&gt;get it first and send the full new text.

```sql
REPLACE datadog.security.monitoring_security_agent_global_knowledges
SET 
data = '{{ data }}'
WHERE 
data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>
