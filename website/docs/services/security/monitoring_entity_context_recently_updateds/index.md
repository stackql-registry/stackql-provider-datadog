--- 
title: monitoring_entity_context_recently_updateds
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_entity_context_recently_updateds
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_entity_context_recently_updateds resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_entity_context_recently_updateds</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_entity_context_recently_updateds" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_entity_context_recently_updateds" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_entity_context_recently_updated"
    values={[
        { label: 'get_entity_context_recently_updated', value: 'get_entity_context_recently_updated' }
    ]}
>
<TabItem value="get_entity_context_recently_updated">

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
    <td>The unique identifier of the entity. (example: user@example.com)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The attributes of an entity context entry, grouping all the historical revisions of the entity.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the entity. Reflects the underlying entity kind from the entity context store (for example, `siem_entity_identity` for identities). Defaults to `entity` when the kind is unknown. (default: entity, example: siem_entity_identity)</td>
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
    <td><a href="#get_entity_context_recently_updated"><CopyableCode code="get_entity_context_recently_updated" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-query"><code>query</code></a>, <a href="#parameter-entity_type"><code>entity_type</code></a>, <a href="#parameter-from"><code>from</code></a>, <a href="#parameter-to"><code>to</code></a>, <a href="#parameter-limit"><code>limit</code></a>, <a href="#parameter-revisions"><code>revisions</code></a></td>
    <td>Get the entities with the most recent updates in the Cloud SIEM entity context store. Entities are ranked&lt;br /&gt;by the time of their most recent revision in the requested time range, and the top `limit` entities are&lt;br /&gt;returned in that order. This endpoint is not paginated.</td>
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
<tr id="parameter-entity_type">
    <td><CopyableCode code="entity_type" /></td>
    <td><code>string</code></td>
    <td>The type of entity to retrieve. Only `siem_entity_identity` is currently supported. Defaults to `siem_entity_identity`.</td>
</tr>
<tr id="parameter-from">
    <td><CopyableCode code="from" /></td>
    <td><code>string</code></td>
    <td>The start of the time range to query, as an RFC3339 timestamp or a relative time (for example, `now-7d`). Defaults to `now-7d`.</td>
</tr>
<tr id="parameter-limit">
    <td><CopyableCode code="limit" /></td>
    <td><code>integer (int64)</code></td>
    <td>The number of entities to return. Must be between 1 and 100. (example: 50)</td>
</tr>
<tr id="parameter-query">
    <td><CopyableCode code="query" /></td>
    <td><code>string</code></td>
    <td>A free-text query (for example, an email address or principal ID) used to filter the entities returned. (example: user@example.com)</td>
</tr>
<tr id="parameter-revisions">
    <td><CopyableCode code="revisions" /></td>
    <td><code>string</code></td>
    <td>Which revisions to return for each entity: `latest` returns only the latest revision of each entity as of `to`, and `all` returns every revision in the requested time range.</td>
</tr>
<tr id="parameter-to">
    <td><CopyableCode code="to" /></td>
    <td><code>string</code></td>
    <td>The end of the time range to query, as an RFC3339 timestamp or a relative time (for example, `now`). Defaults to `now`. Entities are ranked by their most recent revision within `&#91;from, to&#93;`.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_entity_context_recently_updated"
    values={[
        { label: 'get_entity_context_recently_updated', value: 'get_entity_context_recently_updated' }
    ]}
>
<TabItem value="get_entity_context_recently_updated">

Get the entities with the most recent updates in the Cloud SIEM entity context store. Entities are ranked&lt;br /&gt;by the time of their most recent revision in the requested time range, and the top `limit` entities are&lt;br /&gt;returned in that order. This endpoint is not paginated.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_entity_context_recently_updateds
WHERE query = '{{ query }}'
AND entity_type = '{{ entity_type }}'
AND from = '{{ from }}'
AND to = '{{ to }}'
AND limit = '{{ limit }}'
AND revisions = '{{ revisions }}'
;
```
</TabItem>
</Tabs>
