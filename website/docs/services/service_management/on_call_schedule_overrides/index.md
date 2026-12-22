--- 
title: on_call_schedule_overrides
hide_title: false
hide_table_of_contents: false
keywords:
  - on_call_schedule_overrides
  - service_management
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the on_call_schedule_overrides resource in the datadog service_management service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>on_call_schedule_overrides</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="on_call_schedule_overrides" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.service_management.on_call_schedule_overrides" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_schedule_overrides"
    values={[
        { label: 'list_schedule_overrides', value: 'list_schedule_overrides' }
    ]}
>
<TabItem value="list_schedule_overrides">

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
    <td>The unique identifier of the override. (example: 00000000-0000-0000-0000-000000000000)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes for an on-call schedule override.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Relationships for an on-call schedule override.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Indicates that the resource is of type `overrides`. (overrides) (default: overrides, example: overrides)</td>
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
    <td><a href="#list_schedule_overrides"><CopyableCode code="list_schedule_overrides" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-schedule_id"><code>schedule_id</code></a>, <a href="#parameter-filter[start]"><code>filter[start]</code></a>, <a href="#parameter-filter[end]"><code>filter[end]</code></a></td>
    <td><a href="#parameter-include"><code>include</code></a>, <a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a></td>
    <td>Retrieve a list of overrides for the specified On-Call schedule within a given time range.</td>
</tr>
<tr>
    <td><a href="#create_schedule_overrides"><CopyableCode code="create_schedule_overrides" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-schedule_id"><code>schedule_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td><a href="#parameter-include"><code>include</code></a></td>
    <td>Create one or more overrides for the specified On-Call schedule.</td>
</tr>
<tr>
    <td><a href="#delete_schedule_override"><CopyableCode code="delete_schedule_override" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-schedule_id"><code>schedule_id</code></a>, <a href="#parameter-override_id"><code>override_id</code></a></td>
    <td></td>
    <td>Delete an override from the specified On-Call schedule.</td>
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
<tr id="parameter-filter[end]">
    <td><CopyableCode code="filter[end]" /></td>
    <td><code>string (date-time)</code></td>
    <td>End of the time range to retrieve overrides for, in RFC3339 format (for example, `2025-05-07T02:53:01Z` or `2025-05-07T02:53:01+00:00`). If you use a time zone offset with `+`, URL-encode the `+` as `%2B`. The time range cannot exceed 45 days.</td>
</tr>
<tr id="parameter-filter[start]">
    <td><CopyableCode code="filter[start]" /></td>
    <td><code>string (date-time)</code></td>
    <td>Start of the time range to retrieve overrides for, in RFC3339 format (for example, `2025-05-07T02:53:01Z` or `2025-05-07T02:53:01+00:00`). If you use a time zone offset with `+`, URL-encode the `+` as `%2B`.</td>
</tr>
<tr id="parameter-override_id">
    <td><CopyableCode code="override_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the override.</td>
</tr>
<tr id="parameter-schedule_id">
    <td><CopyableCode code="schedule_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the schedule.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-include">
    <td><CopyableCode code="include" /></td>
    <td><code>string</code></td>
    <td>Comma-separated list of included relationships to be returned. Allowed values: `user`, `overridden_user`, `user.color`.</td>
</tr>
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Specific page number to return.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of overrides to return per page. The maximum allowed value is 50.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_schedule_overrides"
    values={[
        { label: 'list_schedule_overrides', value: 'list_schedule_overrides' }
    ]}
>
<TabItem value="list_schedule_overrides">

Retrieve a list of overrides for the specified On-Call schedule within a given time range.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.service_management.on_call_schedule_overrides
WHERE schedule_id = '{{ schedule_id }}' -- required
AND filter[start] = '{{ filter[start] }}' -- required
AND filter[end] = '{{ filter[end] }}' -- required
AND include = '{{ include }}'
AND page[size] = '{{ page[size] }}'
AND page[number] = '{{ page[number] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_schedule_overrides"
    values={[
        { label: 'create_schedule_overrides', value: 'create_schedule_overrides' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_schedule_overrides">

Create one or more overrides for the specified On-Call schedule.

```sql
INSERT INTO datadog.service_management.on_call_schedule_overrides (
data,
schedule_id,
include
)
SELECT 
'{{ data }}' /* required */,
'{{ schedule_id }}',
'{{ include }}'
RETURNING
data,
included
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: on_call_schedule_overrides
  props:
    - name: schedule_id
      value: "{{ schedule_id }}"
      description: Required parameter for the on_call_schedule_overrides resource.
    - name: data
      description: |
        A list of on-call schedule overrides to create.
      value:
        - attributes:
            end: "{{ end }}"
            start: "{{ start }}"
          relationships:
            overridden_user:
              data:
                id: "{{ id }}"
                type: "{{ type }}"
            user:
              data:
                id: "{{ id }}"
                type: "{{ type }}"
          type: "{{ type }}"
    - name: include
      value: "{{ include }}"
      description: Comma-separated list of included relationships to be returned. Allowed values: \`user\`, \`overridden_user\`, \`user.color\`.
      description: Comma-separated list of included relationships to be returned. Allowed values: \`user\`, \`overridden_user\`, \`user.color\`.
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_schedule_override"
    values={[
        { label: 'delete_schedule_override', value: 'delete_schedule_override' }
    ]}
>
<TabItem value="delete_schedule_override">

Delete an override from the specified On-Call schedule.

```sql
DELETE FROM datadog.service_management.on_call_schedule_overrides
WHERE schedule_id = '{{ schedule_id }}' --required
AND override_id = '{{ override_id }}' --required
;
```
</TabItem>
</Tabs>
