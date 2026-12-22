--- 
title: cases
hide_title: false
hide_table_of_contents: false
keywords:
  - cases
  - service_management
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the cases resource in the datadog service_management service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>cases</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="cases" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.service_management.cases" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_case"
    values={[
        { label: 'get_case', value: 'get_case' }
    ]}
>
<TabItem value="get_case">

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
    <td>Work item's identifier (example: aeadc05e-98a8-11ec-ac2c-da7ad0900001)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Work item resource attributes</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Resources related to a work item</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>JSON:API resource type for work items. (case) (default: case, example: case)</td>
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
    <td><a href="#get_case"><CopyableCode code="get_case" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-case_id"><code>case_id</code></a></td>
    <td></td>
    <td>Get the details of a work item by `case_id`.</td>
</tr>
<tr>
    <td><a href="#create_case"><CopyableCode code="create_case" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a work item</td>
</tr>
<tr>
    <td><a href="#delete_case_link"><CopyableCode code="delete_case_link" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-link_id"><code>link_id</code></a></td>
    <td></td>
    <td>Deletes an existing link between work items by link ID.</td>
</tr>
<tr>
    <td><a href="#search_cases"><CopyableCode code="search_cases" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td></td>
    <td><a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a>, <a href="#parameter-sort[field]"><code>sort[field]</code></a>, <a href="#parameter-filter"><code>filter</code></a>, <a href="#parameter-sort[asc]"><code>sort[asc]</code></a></td>
    <td>Search work items.</td>
</tr>
<tr>
    <td><a href="#aggregate_cases"><CopyableCode code="aggregate_cases" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td><a href="#parameter-from"><code>from</code></a>, <a href="#parameter-to"><code>to</code></a></td>
    <td>Performs an aggregation query over work items, grouping results by specified fields and returning counts per group along with a total. Useful for dashboards and analytics.</td>
</tr>
<tr>
    <td><a href="#bulk_update_cases"><CopyableCode code="bulk_update_cases" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Applies a single action (such as changing priority, status, assignment, or archiving) to multiple work items at once. The list of work item IDs and the action type with its payload are specified in the request body.</td>
</tr>
<tr>
    <td><a href="#create_case_link"><CopyableCode code="create_case_link" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Creates a directional link between two work items (for example, work item A blocks work item B). The parent and child work items and their relationship type must be specified.</td>
</tr>
<tr>
    <td><a href="#archive_case"><CopyableCode code="archive_case" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-case_id"><code>case_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Archive work item</td>
</tr>
<tr>
    <td><a href="#assign_case"><CopyableCode code="assign_case" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-case_id"><code>case_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Assign work item to a user</td>
</tr>
<tr>
    <td><a href="#update_attributes"><CopyableCode code="update_attributes" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-case_id"><code>case_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Replace the attributes of a work item. Keys that are not in the request are removed. To change one key, get the current `attributes` with the "Get the details of a work item" endpoint and send the full map.</td>
</tr>
<tr>
    <td><a href="#update_case_description"><CopyableCode code="update_case_description" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-case_id"><code>case_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Replace the description of a work item. To add text, get the current description with the "Get the details of a work item" endpoint and send the old and new text together. To post running updates, use the "Add a comment to a work item" endpoint.</td>
</tr>
<tr>
    <td><a href="#update_case_due_date"><CopyableCode code="update_case_due_date" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-case_id"><code>case_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Sets or updates the due date for a work item. The due date is a calendar date (without a time component) indicating when the work item should be resolved.</td>
</tr>
<tr>
    <td><a href="#update_priority"><CopyableCode code="update_priority" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-case_id"><code>case_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update work item priority</td>
</tr>
<tr>
    <td><a href="#update_case_resolved_reason"><CopyableCode code="update_case_resolved_reason" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-case_id"><code>case_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Sets the resolved reason for a security work item (for example, FALSE_POSITIVE, TRUE_POSITIVE). Applicable to security-type work items.</td>
</tr>
<tr>
    <td><a href="#update_status"><CopyableCode code="update_status" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-case_id"><code>case_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update work item status</td>
</tr>
<tr>
    <td><a href="#update_case_title"><CopyableCode code="update_case_title" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-case_id"><code>case_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update work item title</td>
</tr>
<tr>
    <td><a href="#unarchive_case"><CopyableCode code="unarchive_case" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-case_id"><code>case_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Unarchive work item</td>
</tr>
<tr>
    <td><a href="#unassign_case"><CopyableCode code="unassign_case" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-case_id"><code>case_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Unassign work item</td>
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
<tr id="parameter-case_id">
    <td><CopyableCode code="case_id" /></td>
    <td><code>string</code></td>
    <td>Work item's UUID or key (example: f98a5a5b-e0ff-45d4-b2f5-afe6e74de504)</td>
</tr>
<tr id="parameter-link_id">
    <td><CopyableCode code="link_id" /></td>
    <td><code>string</code></td>
    <td>The UUID of the work item link.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter">
    <td><CopyableCode code="filter" /></td>
    <td><code>string</code></td>
    <td>Search query, in the syntax of the Work Management search bar. Insight filters match work items of any type that hold a given resource, for example `security_signal_id:&lt;signal_id&gt;` or `error_tracking_issue_id:&lt;issue_id&gt;`.</td>
</tr>
<tr id="parameter-from">
    <td><CopyableCode code="from" /></td>
    <td><code>integer (int64)</code></td>
    <td>Start of the aggregation time range in Unix milliseconds. Both `from` and `to` must be positive integers with `to` at least 1 second (`1000` milliseconds) after `from`. Omitting either parameter returns a `400` error. (example: 1705315800000)</td>
</tr>
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Specific page number to return.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of items to return per page. The maximum allowed value is 100.</td>
</tr>
<tr id="parameter-sort[asc]">
    <td><CopyableCode code="sort[asc]" /></td>
    <td><code>boolean</code></td>
    <td>Specify if order is ascending or not</td>
</tr>
<tr id="parameter-sort[field]">
    <td><CopyableCode code="sort[field]" /></td>
    <td><code>string</code></td>
    <td>Specify which field to sort</td>
</tr>
<tr id="parameter-to">
    <td><CopyableCode code="to" /></td>
    <td><code>integer (int64)</code></td>
    <td>End of the aggregation time range in Unix milliseconds. Both `from` and `to` must be positive integers with `to` at least 1 second (`1000` milliseconds) after `from`. Omitting either parameter returns a `400` error. (example: 1705402200000)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_case"
    values={[
        { label: 'get_case', value: 'get_case' }
    ]}
>
<TabItem value="get_case">

Get the details of a work item by `case_id`.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.service_management.cases
WHERE case_id = '{{ case_id }}' -- required
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_case"
    values={[
        { label: 'create_case', value: 'create_case' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_case">

Create a work item

```sql
INSERT INTO datadog.service_management.cases (
data
)
SELECT 
'{{ data }}' /* required */
RETURNING
data,
included
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: cases
  props:
    - name: data
      description: |
        Work item creation data
      value:
        attributes:
          attributes: "{{ attributes }}"
          custom_attributes: "{{ custom_attributes }}"
          description: "{{ description }}"
          insights:
            - ref: "{{ ref }}"
              resource_id: "{{ resource_id }}"
              type: "{{ type }}"
          priority: "{{ priority }}"
          status_name: "{{ status_name }}"
          title: "{{ title }}"
          type_id: "{{ type_id }}"
        relationships:
          assignee:
            data:
              id: "{{ id }}"
              type: "{{ type }}"
          project:
            data:
              id: "{{ id }}"
              type: "{{ type }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_case_link"
    values={[
        { label: 'delete_case_link', value: 'delete_case_link' }
    ]}
>
<TabItem value="delete_case_link">

Deletes an existing link between work items by link ID.

```sql
DELETE FROM datadog.service_management.cases
WHERE link_id = '{{ link_id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="search_cases"
    values={[
        { label: 'search_cases', value: 'search_cases' },
        { label: 'aggregate_cases', value: 'aggregate_cases' },
        { label: 'bulk_update_cases', value: 'bulk_update_cases' },
        { label: 'create_case_link', value: 'create_case_link' },
        { label: 'archive_case', value: 'archive_case' },
        { label: 'assign_case', value: 'assign_case' },
        { label: 'update_attributes', value: 'update_attributes' },
        { label: 'update_case_description', value: 'update_case_description' },
        { label: 'update_case_due_date', value: 'update_case_due_date' },
        { label: 'update_priority', value: 'update_priority' },
        { label: 'update_case_resolved_reason', value: 'update_case_resolved_reason' },
        { label: 'update_status', value: 'update_status' },
        { label: 'update_case_title', value: 'update_case_title' },
        { label: 'unarchive_case', value: 'unarchive_case' },
        { label: 'unassign_case', value: 'unassign_case' }
    ]}
>
<TabItem value="search_cases">

Search work items.

```sql
EXEC datadog.service_management.cases.search_cases 
@page[size]='{{ page[size] }}', 
@page[number]='{{ page[number] }}', 
@sort[field]='{{ sort[field] }}', 
@filter='{{ filter }}', 
@sort[asc]={{ sort[asc] }}
;
```
</TabItem>
<TabItem value="aggregate_cases">

Performs an aggregation query over work items, grouping results by specified fields and returning counts per group along with a total. Useful for dashboards and analytics.

```sql
EXEC datadog.service_management.cases.aggregate_cases 
@from='{{ from }}', 
@to='{{ to }}' 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="bulk_update_cases">

Applies a single action (such as changing priority, status, assignment, or archiving) to multiple work items at once. The list of work item IDs and the action type with its payload are specified in the request body.

```sql
EXEC datadog.service_management.cases.bulk_update_cases 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="create_case_link">

Creates a directional link between two work items (for example, work item A blocks work item B). The parent and child work items and their relationship type must be specified.

```sql
EXEC datadog.service_management.cases.create_case_link 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="archive_case">

Archive work item

```sql
EXEC datadog.service_management.cases.archive_case 
@case_id='{{ case_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="assign_case">

Assign work item to a user

```sql
EXEC datadog.service_management.cases.assign_case 
@case_id='{{ case_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="update_attributes">

Replace the attributes of a work item. Keys that are not in the request are removed. To change one key, get the current `attributes` with the "Get the details of a work item" endpoint and send the full map.

```sql
EXEC datadog.service_management.cases.update_attributes 
@case_id='{{ case_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="update_case_description">

Replace the description of a work item. To add text, get the current description with the "Get the details of a work item" endpoint and send the old and new text together. To post running updates, use the "Add a comment to a work item" endpoint.

```sql
EXEC datadog.service_management.cases.update_case_description 
@case_id='{{ case_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="update_case_due_date">

Sets or updates the due date for a work item. The due date is a calendar date (without a time component) indicating when the work item should be resolved.

```sql
EXEC datadog.service_management.cases.update_case_due_date 
@case_id='{{ case_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="update_priority">

Update work item priority

```sql
EXEC datadog.service_management.cases.update_priority 
@case_id='{{ case_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="update_case_resolved_reason">

Sets the resolved reason for a security work item (for example, FALSE_POSITIVE, TRUE_POSITIVE). Applicable to security-type work items.

```sql
EXEC datadog.service_management.cases.update_case_resolved_reason 
@case_id='{{ case_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="update_status">

Update work item status

```sql
EXEC datadog.service_management.cases.update_status 
@case_id='{{ case_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="update_case_title">

Update work item title

```sql
EXEC datadog.service_management.cases.update_case_title 
@case_id='{{ case_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="unarchive_case">

Unarchive work item

```sql
EXEC datadog.service_management.cases.unarchive_case 
@case_id='{{ case_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="unassign_case">

Unassign work item

```sql
EXEC datadog.service_management.cases.unassign_case 
@case_id='{{ case_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
