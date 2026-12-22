--- 
title: error_tracking_issue_team_owners
hide_title: false
hide_table_of_contents: false
keywords:
  - error_tracking_issue_team_owners
  - service_management
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the error_tracking_issue_team_owners resource in the datadog service_management service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>error_tracking_issue_team_owners</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="error_tracking_issue_team_owners" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.service_management.error_tracking_issue_team_owners" /></td></tr>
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
    <td><a href="#add_error_tracking_issue_team_owner"><CopyableCode code="add_error_tracking_issue_team_owner" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-issue_id"><code>issue_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Add a team as an owner of an issue by `issue_id`, with the `manual` reason. Adding a team that already owns the&lt;br /&gt;issue keeps its current reason. The response includes the issue's team owners.</td>
</tr>
<tr>
    <td><a href="#remove_error_tracking_issue_team_owner"><CopyableCode code="remove_error_tracking_issue_team_owner" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-issue_id"><code>issue_id</code></a>, <a href="#parameter-team_id"><code>team_id</code></a></td>
    <td></td>
    <td>Remove a team from the owners of an issue by `issue_id` and `team_id`, whatever its ownership reason. Automatic&lt;br /&gt;ownership does not add the team back. Removing a team that does not own the issue succeeds.</td>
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
<tr id="parameter-issue_id">
    <td><CopyableCode code="issue_id" /></td>
    <td><code>string</code></td>
    <td>The identifier of the issue. (example: c1726a66-1f64-11ee-b338-da7ad0900002)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-team_id">
    <td><CopyableCode code="team_id" /></td>
    <td><code>string</code></td>
    <td>ID of the team to remove from the issue's owners. (example: 221b0179-6447-4d03-91c3-3ca98bf60e8a)</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="add_error_tracking_issue_team_owner"
    values={[
        { label: 'add_error_tracking_issue_team_owner', value: 'add_error_tracking_issue_team_owner' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="add_error_tracking_issue_team_owner">

Add a team as an owner of an issue by `issue_id`, with the `manual` reason. Adding a team that already owns the&lt;br /&gt;issue keeps its current reason. The response includes the issue's team owners.

```sql
INSERT INTO datadog.service_management.error_tracking_issue_team_owners (
data,
issue_id
)
SELECT 
'{{ data }}' /* required */,
'{{ issue_id }}'
RETURNING
data,
included
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: error_tracking_issue_team_owners
  props:
    - name: issue_id
      value: "{{ issue_id }}"
      description: Required parameter for the error_tracking_issue_team_owners resource.
    - name: data
      description: |
        Resource identifier of the team to add.
      value:
        id: "{{ id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="remove_error_tracking_issue_team_owner"
    values={[
        { label: 'remove_error_tracking_issue_team_owner', value: 'remove_error_tracking_issue_team_owner' }
    ]}
>
<TabItem value="remove_error_tracking_issue_team_owner">

Remove a team from the owners of an issue by `issue_id` and `team_id`, whatever its ownership reason. Automatic&lt;br /&gt;ownership does not add the team back. Removing a team that does not own the issue succeeds.

```sql
DELETE FROM datadog.service_management.error_tracking_issue_team_owners
WHERE issue_id = '{{ issue_id }}' --required
AND team_id = '{{ team_id }}' --required
;
```
</TabItem>
</Tabs>
