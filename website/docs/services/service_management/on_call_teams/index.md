--- 
title: on_call_teams
hide_title: false
hide_table_of_contents: false
keywords:
  - on_call_teams
  - service_management
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the on_call_teams resource in the datadog service_management service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>on_call_teams</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="on_call_teams" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.service_management.on_call_teams" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_on_call_team"
    values={[
        { label: 'get_on_call_team', value: 'get_on_call_team' },
        { label: 'list_on_call_teams', value: 'list_on_call_teams' }
    ]}
>
<TabItem value="get_on_call_team">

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
    <td>The team's unique identifier. (example: 27590dae-47be-4a7d-9abf-8f4e45124020)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a team that has On-Call configured.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>On-Call team resource type. (teams) (default: teams, example: teams)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_on_call_teams">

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
    <td>The team's unique identifier. (example: 27590dae-47be-4a7d-9abf-8f4e45124020)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a team that has On-Call configured.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>On-Call team resource type. (teams) (default: teams, example: teams)</td>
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
    <td><a href="#get_on_call_team"><CopyableCode code="get_on_call_team" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-team_id"><code>team_id</code></a></td>
    <td></td>
    <td>Get a team that has On-Call configured. Returns `404` if the team doesn't exist or doesn't have On-Call configured.</td>
</tr>
<tr>
    <td><a href="#list_on_call_teams"><CopyableCode code="list_on_call_teams" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List all teams in the organization that have On-Call configured.</td>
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
    <td>The team ID</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_on_call_team"
    values={[
        { label: 'get_on_call_team', value: 'get_on_call_team' },
        { label: 'list_on_call_teams', value: 'list_on_call_teams' }
    ]}
>
<TabItem value="get_on_call_team">

Get a team that has On-Call configured. Returns `404` if the team doesn't exist or doesn't have On-Call configured.

```sql
SELECT
id,
attributes,
type
FROM datadog.service_management.on_call_teams
WHERE team_id = '{{ team_id }}' -- required
;
```
</TabItem>
<TabItem value="list_on_call_teams">

List all teams in the organization that have On-Call configured.

```sql
SELECT
id,
attributes,
type
FROM datadog.service_management.on_call_teams
;
```
</TabItem>
</Tabs>
