--- 
title: monitoring_security_agent_skills
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_security_agent_skills
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_security_agent_skills resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_security_agent_skills</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_security_agent_skills" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_security_agent_skills" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_security_agent_skill"
    values={[
        { label: 'get_security_agent_skill', value: 'get_security_agent_skill' },
        { label: 'list_security_agent_skills', value: 'list_security_agent_skills' }
    ]}
>
<TabItem value="get_security_agent_skill">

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
    <td>The ID of the skill. (example: 5e1d2c3b-4a59-4687-9e0f-1a2b3c4d5e6f)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a skill, also called a playbook.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the skill resource. (skills) (default: skills, example: skills)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_security_agent_skills">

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
    <td>The ID of the skill. (example: 5e1d2c3b-4a59-4687-9e0f-1a2b3c4d5e6f)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a skill, also called a playbook.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the skill resource. (skills) (default: skills, example: skills)</td>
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
    <td><a href="#get_security_agent_skill"><CopyableCode code="get_security_agent_skill" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-knowledge_id"><code>knowledge_id</code></a></td>
    <td></td>
    <td>Get a skill (also called a playbook) by its ID.</td>
</tr>
<tr>
    <td><a href="#list_security_agent_skills"><CopyableCode code="list_security_agent_skills" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[status]"><code>filter[status]</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a>, <a href="#parameter-page[size]"><code>page[size]</code></a></td>
    <td>List the organization's skills: step-by-step guidance, also called playbooks, that Bits&lt;br /&gt;Security Analyst follows in the investigations their tags match.</td>
</tr>
<tr>
    <td><a href="#create_security_agent_skill"><CopyableCode code="create_security_agent_skill" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a skill (also called a playbook).</td>
</tr>
<tr>
    <td><a href="#update_security_agent_skill"><CopyableCode code="update_security_agent_skill" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-knowledge_id"><code>knowledge_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Replace a skill (also called a playbook). The request replaces the whole skill: send `name`,&lt;br /&gt;`content`, `status`, and the tags to keep, and omit `tags` to clear them. The skill keeps its ID and gets&lt;br /&gt;a new version.</td>
</tr>
<tr>
    <td><a href="#delete_security_agent_skill"><CopyableCode code="delete_security_agent_skill" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-knowledge_id"><code>knowledge_id</code></a></td>
    <td></td>
    <td>Delete a skill (also called a playbook).</td>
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
<tr id="parameter-knowledge_id">
    <td><CopyableCode code="knowledge_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the skill. (example: 5e1d2c3b-4a59-4687-9e0f-1a2b3c4d5e6f)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[status]">
    <td><CopyableCode code="filter[status]" /></td>
    <td><code>string</code></td>
    <td>Only return skills with this status.</td>
</tr>
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Page number, starting at 1. (example: 1)</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of skills per page, at most 50. Larger values return `400`. (example: 10)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_security_agent_skill"
    values={[
        { label: 'get_security_agent_skill', value: 'get_security_agent_skill' },
        { label: 'list_security_agent_skills', value: 'list_security_agent_skills' }
    ]}
>
<TabItem value="get_security_agent_skill">

Get a skill (also called a playbook) by its ID.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_security_agent_skills
WHERE knowledge_id = '{{ knowledge_id }}' -- required
;
```
</TabItem>
<TabItem value="list_security_agent_skills">

List the organization's skills: step-by-step guidance, also called playbooks, that Bits&lt;br /&gt;Security Analyst follows in the investigations their tags match.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_security_agent_skills
WHERE filter[status] = '{{ filter[status] }}'
AND page[number] = '{{ page[number] }}'
AND page[size] = '{{ page[size] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_security_agent_skill"
    values={[
        { label: 'create_security_agent_skill', value: 'create_security_agent_skill' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_security_agent_skill">

Create a skill (also called a playbook).

```sql
INSERT INTO datadog.security.monitoring_security_agent_skills (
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
- name: monitoring_security_agent_skills
  props:
    - name: data
      description: |
        The skill to create.
      value:
        attributes:
          content: "{{ content }}"
          name: "{{ name }}"
          status: "{{ status }}"
          tags:
            - "{{ tags }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_security_agent_skill"
    values={[
        { label: 'update_security_agent_skill', value: 'update_security_agent_skill' }
    ]}
>
<TabItem value="update_security_agent_skill">

Replace a skill (also called a playbook). The request replaces the whole skill: send `name`,&lt;br /&gt;`content`, `status`, and the tags to keep, and omit `tags` to clear them. The skill keeps its ID and gets&lt;br /&gt;a new version.

```sql
REPLACE datadog.security.monitoring_security_agent_skills
SET 
data = '{{ data }}'
WHERE 
knowledge_id = '{{ knowledge_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_security_agent_skill"
    values={[
        { label: 'delete_security_agent_skill', value: 'delete_security_agent_skill' }
    ]}
>
<TabItem value="delete_security_agent_skill">

Delete a skill (also called a playbook).

```sql
DELETE FROM datadog.security.monitoring_security_agent_skills
WHERE knowledge_id = '{{ knowledge_id }}' --required
;
```
</TabItem>
</Tabs>
