--- 
title: monitoring_security_agent_situational_knowledges
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_security_agent_situational_knowledges
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_security_agent_situational_knowledges resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_security_agent_situational_knowledges</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_security_agent_situational_knowledges" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_security_agent_situational_knowledges" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_security_agent_situational_knowledge"
    values={[
        { label: 'get_security_agent_situational_knowledge', value: 'get_security_agent_situational_knowledge' },
        { label: 'list_security_agent_situational_knowledge', value: 'list_security_agent_situational_knowledge' }
    ]}
>
<TabItem value="get_security_agent_situational_knowledge">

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
    <td>The ID of the entry. (example: 9b2c1f4e-6a7d-4e3b-8f21-0c5d9e8a7b61)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a situational knowledge entry (a context entry, shown as Situational Context in Datadog).</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the situational knowledge resource. (situational_knowledge) (default: situational_knowledge, example: situational_knowledge)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_security_agent_situational_knowledge">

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
    <td>The ID of the entry. (example: 9b2c1f4e-6a7d-4e3b-8f21-0c5d9e8a7b61)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a situational knowledge entry (a context entry, shown as Situational Context in Datadog).</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the situational knowledge resource. (situational_knowledge) (default: situational_knowledge, example: situational_knowledge)</td>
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
    <td><a href="#get_security_agent_situational_knowledge"><CopyableCode code="get_security_agent_situational_knowledge" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-knowledge_id"><code>knowledge_id</code></a></td>
    <td></td>
    <td>Get a situational knowledge entry (a context entry, shown as Situational Context in Datadog) by its ID.</td>
</tr>
<tr>
    <td><a href="#list_security_agent_situational_knowledge"><CopyableCode code="list_security_agent_situational_knowledge" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[query]"><code>filter[query]</code></a>, <a href="#parameter-filter[status]"><code>filter[status]</code></a>, <a href="#parameter-filter[id]"><code>filter[id]</code></a>, <a href="#parameter-filter[author_uuid]"><code>filter[author_uuid]</code></a>, <a href="#parameter-filter[expires_before]"><code>filter[expires_before]</code></a>, <a href="#parameter-filter[expires_after]"><code>filter[expires_after]</code></a>, <a href="#parameter-sort"><code>sort</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a>, <a href="#parameter-page[size]"><code>page[size]</code></a></td>
    <td>List the organization's situational knowledge (context entries, shown as Situational Context in Datadog):&lt;br /&gt;short notes Bits Security Analyst reads when they apply to an investigation.</td>
</tr>
<tr>
    <td><a href="#create_security_agent_situational_knowledge"><CopyableCode code="create_security_agent_situational_knowledge" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a situational knowledge entry (a context entry, shown as Situational Context in Datadog).</td>
</tr>
<tr>
    <td><a href="#update_security_agent_situational_knowledge"><CopyableCode code="update_security_agent_situational_knowledge" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-knowledge_id"><code>knowledge_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Replace a situational knowledge entry (a context entry, shown as Situational Context in Datadog). The request&lt;br /&gt;replaces the whole entry: send `content`, `status`, and the optional attributes to keep, and omit the ones&lt;br /&gt;that are unset or that you want to clear. The entry keeps its ID and gets a new version.</td>
</tr>
<tr>
    <td><a href="#delete_security_agent_situational_knowledge"><CopyableCode code="delete_security_agent_situational_knowledge" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-knowledge_id"><code>knowledge_id</code></a></td>
    <td></td>
    <td>Delete a situational knowledge entry (a context entry, shown as Situational Context in Datadog).</td>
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
    <td>The ID of the situational knowledge entry. (example: 9b2c1f4e-6a7d-4e3b-8f21-0c5d9e8a7b61)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[author_uuid]">
    <td><CopyableCode code="filter[author_uuid]" /></td>
    <td><code>array</code></td>
    <td>Only return entries whose current version was saved by one of these users. Repeat the parameter for several users, at most 100. An empty value returns `400`. (example: &#91;3fa85f64-5717-4562-b3fc-2c963f66afa6&#93;)</td>
</tr>
<tr id="parameter-filter[expires_after]">
    <td><CopyableCode code="filter[expires_after]" /></td>
    <td><code>string (date-time)</code></td>
    <td>Only return entries that expire at or after this time, and entries that never expire. (example: 2026-12-10T00:00:00Z)</td>
</tr>
<tr id="parameter-filter[expires_before]">
    <td><CopyableCode code="filter[expires_before]" /></td>
    <td><code>string (date-time)</code></td>
    <td>Only return entries that expire before this time. Entries that never expire are left out. (example: 2027-01-01T00:00:00Z)</td>
</tr>
<tr id="parameter-filter[id]">
    <td><CopyableCode code="filter[id]" /></td>
    <td><code>array</code></td>
    <td>Only return the entries with these IDs. Repeat the parameter for several entries, at most 100. An empty value returns `400`. (example: &#91;9b2c1f4e-6a7d-4e3b-8f21-0c5d9e8a7b61&#93;)</td>
</tr>
<tr id="parameter-filter[query]">
    <td><CopyableCode code="filter[query]" /></td>
    <td><code>string</code></td>
    <td>Keyword filter on title and content, at most 256 characters. An empty value returns `400`. A whitespace-only value is read as no keyword filter. (example: backup)</td>
</tr>
<tr id="parameter-filter[status]">
    <td><CopyableCode code="filter[status]" /></td>
    <td><code>string</code></td>
    <td>Only return entries with this status.</td>
</tr>
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Page number, starting at 1. (example: 1)</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of entries per page, at most 50. Larger values return `400`. (example: 10)</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort field, prefixed with `-` for descending. `title` sorts by title, or by content for entries without a title.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_security_agent_situational_knowledge"
    values={[
        { label: 'get_security_agent_situational_knowledge', value: 'get_security_agent_situational_knowledge' },
        { label: 'list_security_agent_situational_knowledge', value: 'list_security_agent_situational_knowledge' }
    ]}
>
<TabItem value="get_security_agent_situational_knowledge">

Get a situational knowledge entry (a context entry, shown as Situational Context in Datadog) by its ID.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_security_agent_situational_knowledges
WHERE knowledge_id = '{{ knowledge_id }}' -- required
;
```
</TabItem>
<TabItem value="list_security_agent_situational_knowledge">

List the organization's situational knowledge (context entries, shown as Situational Context in Datadog):&lt;br /&gt;short notes Bits Security Analyst reads when they apply to an investigation.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_security_agent_situational_knowledges
WHERE filter[query] = '{{ filter[query] }}'
AND filter[status] = '{{ filter[status] }}'
AND filter[id] = '{{ filter[id] }}'
AND filter[author_uuid] = '{{ filter[author_uuid] }}'
AND filter[expires_before] = '{{ filter[expires_before] }}'
AND filter[expires_after] = '{{ filter[expires_after] }}'
AND sort = '{{ sort }}'
AND page[number] = '{{ page[number] }}'
AND page[size] = '{{ page[size] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_security_agent_situational_knowledge"
    values={[
        { label: 'create_security_agent_situational_knowledge', value: 'create_security_agent_situational_knowledge' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_security_agent_situational_knowledge">

Create a situational knowledge entry (a context entry, shown as Situational Context in Datadog).

```sql
INSERT INTO datadog.security.monitoring_security_agent_situational_knowledges (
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
- name: monitoring_security_agent_situational_knowledges
  props:
    - name: data
      description: |
        The situational knowledge entry to create.
      value:
        attributes:
          applicable_datasource: "{{ applicable_datasource }}"
          content: "{{ content }}"
          expiration_time: "{{ expiration_time }}"
          status: "{{ status }}"
          tags:
            - "{{ tags }}"
          title: "{{ title }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_security_agent_situational_knowledge"
    values={[
        { label: 'update_security_agent_situational_knowledge', value: 'update_security_agent_situational_knowledge' }
    ]}
>
<TabItem value="update_security_agent_situational_knowledge">

Replace a situational knowledge entry (a context entry, shown as Situational Context in Datadog). The request&lt;br /&gt;replaces the whole entry: send `content`, `status`, and the optional attributes to keep, and omit the ones&lt;br /&gt;that are unset or that you want to clear. The entry keeps its ID and gets a new version.

```sql
REPLACE datadog.security.monitoring_security_agent_situational_knowledges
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
    defaultValue="delete_security_agent_situational_knowledge"
    values={[
        { label: 'delete_security_agent_situational_knowledge', value: 'delete_security_agent_situational_knowledge' }
    ]}
>
<TabItem value="delete_security_agent_situational_knowledge">

Delete a situational knowledge entry (a context entry, shown as Situational Context in Datadog).

```sql
DELETE FROM datadog.security.monitoring_security_agent_situational_knowledges
WHERE knowledge_id = '{{ knowledge_id }}' --required
;
```
</TabItem>
</Tabs>
