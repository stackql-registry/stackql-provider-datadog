--- 
title: rum_recover_sessions
hide_title: false
hide_table_of_contents: false
keywords:
  - rum_recover_sessions
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the rum_recover_sessions resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>rum_recover_sessions</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="rum_recover_sessions" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.rum_recover_sessions" /></td></tr>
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
    <td><a href="#search_rumarchive_sessions"><CopyableCode code="search_rumarchive_sessions" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Search archived RUM sessions. Use `meta.page.next_cursor` to retrieve the next page.</td>
</tr>
<tr>
    <td><a href="#get_rumrecovery_session_count"><CopyableCode code="get_rumrecovery_session_count" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Return the full estimated number of recoverable sessions and the configured maximum per batch. The estimate is not capped at that maximum. This endpoint does not create a recovery request. Narrow the query or time range if the estimate exceeds max_recoverable_sessions. Creation checks a fresh estimate and returns 400 if it exceeds the configured maximum.</td>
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
    defaultValue="search_rumarchive_sessions"
    values={[
        { label: 'search_rumarchive_sessions', value: 'search_rumarchive_sessions' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="search_rumarchive_sessions">

Search archived RUM sessions. Use `meta.page.next_cursor` to retrieve the next page.

```sql
INSERT INTO datadog.digital_experience.rum_recover_sessions (
data
)
SELECT 
'{{ data }}' /* required */
RETURNING
data,
meta
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: rum_recover_sessions
  props:
    - name: data
      description: |
        JSON:API resource.
      value:
        attributes:
          cursor: "{{ cursor }}"
          from: {{ from }}
          hide_retained: {{ hide_retained }}
          limit: {{ limit }}
          query: "{{ query }}"
          to: {{ to }}
        id: "{{ id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="get_rumrecovery_session_count"
    values={[
        { label: 'get_rumrecovery_session_count', value: 'get_rumrecovery_session_count' }
    ]}
>
<TabItem value="get_rumrecovery_session_count">

Return the full estimated number of recoverable sessions and the configured maximum per batch. The estimate is not capped at that maximum. This endpoint does not create a recovery request. Narrow the query or time range if the estimate exceeds max_recoverable_sessions. Creation checks a fresh estimate and returns 400 if it exceeds the configured maximum.

```sql
EXEC datadog.digital_experience.rum_recover_sessions.get_rumrecovery_session_count 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
