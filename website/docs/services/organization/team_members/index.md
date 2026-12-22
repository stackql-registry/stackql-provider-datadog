--- 
title: team_members
hide_title: false
hide_table_of_contents: false
keywords:
  - team_members
  - organization
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the team_members resource in the datadog organization service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>team_members</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="team_members" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.organization.team_members" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_team_hierarchy_members"
    values={[
        { label: 'list_team_hierarchy_members', value: 'list_team_hierarchy_members' }
    ]}
>
<TabItem value="list_team_hierarchy_members">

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
    <td>Relationship identifier containing the team UUID and user UUID. (example: UserTeamRelationship:692e8073-12c4-4c71-8408-5090bd44c9c8:00000000-0000-0000-0000-000000000001)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Membership attributes relative to the requested team.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>User and requested team linkage.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Team hierarchy membership resource type. (user_team_relationship) (default: user_team_relationship, example: user_team_relationship)</td>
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
    <td><a href="#list_team_hierarchy_members"><CopyableCode code="list_team_hierarchy_members" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-team_id"><code>team_id</code></a></td>
    <td><a href="#parameter-filter[is_direct_only]"><code>filter[is_direct_only]</code></a>, <a href="#parameter-filter[include_service_accounts]"><code>filter[include_service_accounts]</code></a>, <a href="#parameter-filter[keyword]"><code>filter[keyword]</code></a>, <a href="#parameter-include"><code>include</code></a>, <a href="#parameter-sort"><code>sort</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a>, <a href="#parameter-page[size]"><code>page[size]</code></a></td>
    <td>List the direct and inherited members of a team, deduplicated by user.&lt;br /&gt;Members of descendant teams are included unless `filter&#91;is_direct_only&#93;` is true.&lt;br /&gt;Datadog support users are always excluded.&lt;br /&gt;&lt;br /&gt;Use `page&#91;number&#93;` and `page&#91;size&#93;` to paginate through the results.&lt;br /&gt;Invalid query parameters return a JSON:API error with status 400.&lt;br /&gt;Invalid or unknown team UUIDs return status 404.</td>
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
<tr id="parameter-team_id">
    <td><CopyableCode code="team_id" /></td>
    <td><code>string</code></td>
    <td>UUID of the requested root team.</td>
</tr>
<tr id="parameter-filter[include_service_accounts]">
    <td><CopyableCode code="filter[include_service_accounts]" /></td>
    <td><code>boolean</code></td>
    <td>Include service accounts. Datadog support users are always excluded.</td>
</tr>
<tr id="parameter-filter[is_direct_only]">
    <td><CopyableCode code="filter[is_direct_only]" /></td>
    <td><code>boolean</code></td>
    <td>Return only direct members. By default, members inherited from descendant teams are also returned.</td>
</tr>
<tr id="parameter-filter[keyword]">
    <td><CopyableCode code="filter[keyword]" /></td>
    <td><code>string</code></td>
    <td>Filter by a case-insensitive substring of the user name, handle, or email.</td>
</tr>
<tr id="parameter-include">
    <td><CopyableCode code="include" /></td>
    <td><code>string</code></td>
    <td>Comma-separated resources to include: `user` and `team`. The included team is the requested team. Whitespace is trimmed, and duplicate or empty entries are ignored.</td>
</tr>
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Zero-based page number. Negative values become 0. Defaults to 0.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Requested number of members per page. Defaults to and maxes out at 100.</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Comma-separated sort fields: `name`, `handle`, `is_direct`, and `provisioned_by`. Fields are applied in order, each optionally prefixed with `-` for descending order. By default, team admins come first, followed by other direct members, then inherited members, sorted by name within each group.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_team_hierarchy_members"
    values={[
        { label: 'list_team_hierarchy_members', value: 'list_team_hierarchy_members' }
    ]}
>
<TabItem value="list_team_hierarchy_members">

List the direct and inherited members of a team, deduplicated by user.&lt;br /&gt;Members of descendant teams are included unless `filter&#91;is_direct_only&#93;` is true.&lt;br /&gt;Datadog support users are always excluded.&lt;br /&gt;&lt;br /&gt;Use `page&#91;number&#93;` and `page&#91;size&#93;` to paginate through the results.&lt;br /&gt;Invalid query parameters return a JSON:API error with status 400.&lt;br /&gt;Invalid or unknown team UUIDs return status 404.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.organization.team_members
WHERE team_id = '{{ team_id }}' -- required
AND filter[is_direct_only] = '{{ filter[is_direct_only] }}'
AND filter[include_service_accounts] = '{{ filter[include_service_accounts] }}'
AND filter[keyword] = '{{ filter[keyword] }}'
AND include = '{{ include }}'
AND sort = '{{ sort }}'
AND page[number] = '{{ page[number] }}'
AND page[size] = '{{ page[size] }}'
;
```
</TabItem>
</Tabs>
