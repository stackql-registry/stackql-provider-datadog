--- 
title: usage_admin_temporary_grant_requests
hide_title: false
hide_table_of_contents: false
keywords:
  - usage_admin_temporary_grant_requests
  - organization
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the usage_admin_temporary_grant_requests resource in the datadog organization service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>usage_admin_temporary_grant_requests</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="usage_admin_temporary_grant_requests" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.organization.usage_admin_temporary_grant_requests" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_temporary_grant_request"
    values={[
        { label: 'get_temporary_grant_request', value: 'get_temporary_grant_request' },
        { label: 'list_temporary_grant_requests', value: 'list_temporary_grant_requests' }
    ]}
>
<TabItem value="get_temporary_grant_request">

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
    <td><code>string (uuid)</code></td>
    <td>Server-generated request UUID. (example: 12345678-1234-1234-1234-123456789012)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Request history and the linked grant state. List and detail reads include grant_state for approved requests. Decision responses record the decision. Read the request for current grant state.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The temporary grant request resource type. (temporary_grant_requests) (default: temporary_grant_requests, example: temporary_grant_requests)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_temporary_grant_requests">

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
    <td><code>string (uuid)</code></td>
    <td>Server-generated request UUID. (example: 12345678-1234-1234-1234-123456789012)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Request history and the linked grant state. List and detail reads include grant_state for approved requests. Decision responses record the decision. Read the request for current grant state.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The temporary grant request resource type. (temporary_grant_requests) (default: temporary_grant_requests, example: temporary_grant_requests)</td>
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
    <td><a href="#get_temporary_grant_request"><CopyableCode code="get_temporary_grant_request" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-request_id"><code>request_id</code></a></td>
    <td></td>
    <td>Read an organization request, justification, decision, and linked grant state. Requires Billing Edit. Requires an authenticated human user. Service-account credentials are unsupported. Request status remains approved after expiry, revocation, or replacement.</td>
</tr>
<tr>
    <td><a href="#list_temporary_grant_requests"><CopyableCode code="list_temporary_grant_requests" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[status]"><code>filter[status]</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[cursor]"><code>page[cursor]</code></a>, <a href="#parameter-filter[requested_by_user_id]"><code>filter[requested_by_user_id]</code></a></td>
    <td>List all request statuses within the authenticated organization. Filter by pending status for the review queue. Requires Billing Edit, including for reads. Requires an authenticated human user. Service-account credentials are unsupported. Request status remains approved after expiry, revocation, or replacement.</td>
</tr>
<tr>
    <td><a href="#update_temporary_grant_request"><CopyableCode code="update_temporary_grant_request" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-request_id"><code>request_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Approve or deny the submitted terms, which are immutable. Approval atomically writes the grant, audit record, and request decision. An expired request can't be approved. Requires the Billing Edit permission. Requires an authenticated human user. Service-account credentials aren't supported. Request status remains approved after the grant's expiry, revocation, or replacement.</td>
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
<tr id="parameter-request_id">
    <td><CopyableCode code="request_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The temporary grant request UUID.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[requested_by_user_id]">
    <td><CopyableCode code="filter[requested_by_user_id]" /></td>
    <td><code>string (uuid)</code></td>
    <td>Filter by requester UUID within the authenticated organization.</td>
</tr>
<tr id="parameter-filter[status]">
    <td><CopyableCode code="filter[status]" /></td>
    <td><code>string</code></td>
    <td>Optional status. Defaults to all statuses.</td>
</tr>
<tr id="parameter-page[cursor]">
    <td><CopyableCode code="page[cursor]" /></td>
    <td><code>string (uuid)</code></td>
    <td>UUID cursor from meta.page.next_cursor.</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Page size, from 1 to 100.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_temporary_grant_request"
    values={[
        { label: 'get_temporary_grant_request', value: 'get_temporary_grant_request' },
        { label: 'list_temporary_grant_requests', value: 'list_temporary_grant_requests' }
    ]}
>
<TabItem value="get_temporary_grant_request">

Read an organization request, justification, decision, and linked grant state. Requires Billing Edit. Requires an authenticated human user. Service-account credentials are unsupported. Request status remains approved after expiry, revocation, or replacement.

```sql
SELECT
id,
attributes,
type
FROM datadog.organization.usage_admin_temporary_grant_requests
WHERE request_id = '{{ request_id }}' -- required
;
```
</TabItem>
<TabItem value="list_temporary_grant_requests">

List all request statuses within the authenticated organization. Filter by pending status for the review queue. Requires Billing Edit, including for reads. Requires an authenticated human user. Service-account credentials are unsupported. Request status remains approved after expiry, revocation, or replacement.

```sql
SELECT
id,
attributes,
type
FROM datadog.organization.usage_admin_temporary_grant_requests
WHERE filter[status] = '{{ filter[status] }}'
AND page[limit] = '{{ page[limit] }}'
AND page[cursor] = '{{ page[cursor] }}'
AND filter[requested_by_user_id] = '{{ filter[requested_by_user_id] }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="update_temporary_grant_request"
    values={[
        { label: 'update_temporary_grant_request', value: 'update_temporary_grant_request' }
    ]}
>
<TabItem value="update_temporary_grant_request">

Approve or deny the submitted terms, which are immutable. Approval atomically writes the grant, audit record, and request decision. An expired request can't be approved. Requires the Billing Edit permission. Requires an authenticated human user. Service-account credentials aren't supported. Request status remains approved after the grant's expiry, revocation, or replacement.

```sql
EXEC datadog.organization.usage_admin_temporary_grant_requests.update_temporary_grant_request 
@request_id='{{ request_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
