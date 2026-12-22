--- 
title: usage_temporary_grant_requests
hide_title: false
hide_table_of_contents: false
keywords:
  - usage_temporary_grant_requests
  - organization
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the usage_temporary_grant_requests resource in the datadog organization service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>usage_temporary_grant_requests</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="usage_temporary_grant_requests" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.organization.usage_temporary_grant_requests" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_my_temporary_grant_request"
    values={[
        { label: 'get_my_temporary_grant_request', value: 'get_my_temporary_grant_request' },
        { label: 'list_my_temporary_grant_requests', value: 'list_my_temporary_grant_requests' }
    ]}
>
<TabItem value="get_my_temporary_grant_request">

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
<TabItem value="list_my_temporary_grant_requests">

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
    <td><a href="#get_my_temporary_grant_request"><CopyableCode code="get_my_temporary_grant_request" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-request_id"><code>request_id</code></a></td>
    <td></td>
    <td>Read an owned request, its decision, and its linked grant state. Requires an authenticated human user. Service-account credentials are unsupported. Request status remains approved after expiry, revocation, or replacement.</td>
</tr>
<tr>
    <td><a href="#list_my_temporary_grant_requests"><CopyableCode code="list_my_temporary_grant_requests" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[status]"><code>filter[status]</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[cursor]"><code>page[cursor]</code></a></td>
    <td>List the authenticated user's own requests, including decided requests. Other users' requests are never included. Requires an authenticated human user. Service-account credentials aren't supported. Request status remains approved after the grant's expiry, revocation, or replacement.</td>
</tr>
<tr>
    <td><a href="#create_temporary_grant_request"><CopyableCode code="create_temporary_grant_request" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Request a temporary increase to your monthly AI credit limit. Set `total` to the new monthly limit you need, in whole credits, not the number of credits to add. Include a justification and, optionally, an expiry. If you omit the expiry, the grant ends at the next UTC month boundary. A user with the Billing Edit permission approves or denies the request. Requires an authenticated human user. Service-account credentials are unsupported.</td>
</tr>
<tr>
    <td><a href="#delete_temporary_grant_request"><CopyableCode code="delete_temporary_grant_request" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-request_id"><code>request_id</code></a></td>
    <td></td>
    <td>Cancel a pending request that you own. The request history is kept, and no grant is created or revoked. Requires an authenticated human user. Service-account credentials are unsupported.</td>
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
    defaultValue="get_my_temporary_grant_request"
    values={[
        { label: 'get_my_temporary_grant_request', value: 'get_my_temporary_grant_request' },
        { label: 'list_my_temporary_grant_requests', value: 'list_my_temporary_grant_requests' }
    ]}
>
<TabItem value="get_my_temporary_grant_request">

Read an owned request, its decision, and its linked grant state. Requires an authenticated human user. Service-account credentials are unsupported. Request status remains approved after expiry, revocation, or replacement.

```sql
SELECT
id,
attributes,
type
FROM datadog.organization.usage_temporary_grant_requests
WHERE request_id = '{{ request_id }}' -- required
;
```
</TabItem>
<TabItem value="list_my_temporary_grant_requests">

List the authenticated user's own requests, including decided requests. Other users' requests are never included. Requires an authenticated human user. Service-account credentials aren't supported. Request status remains approved after the grant's expiry, revocation, or replacement.

```sql
SELECT
id,
attributes,
type
FROM datadog.organization.usage_temporary_grant_requests
WHERE filter[status] = '{{ filter[status] }}'
AND page[limit] = '{{ page[limit] }}'
AND page[cursor] = '{{ page[cursor] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_temporary_grant_request"
    values={[
        { label: 'create_temporary_grant_request', value: 'create_temporary_grant_request' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_temporary_grant_request">

Request a temporary increase to your monthly AI credit limit. Set `total` to the new monthly limit you need, in whole credits, not the number of credits to add. Include a justification and, optionally, an expiry. If you omit the expiry, the grant ends at the next UTC month boundary. A user with the Billing Edit permission approves or denies the request. Requires an authenticated human user. Service-account credentials are unsupported.

```sql
INSERT INTO datadog.organization.usage_temporary_grant_requests (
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
- name: usage_temporary_grant_requests
  props:
    - name: data
      description: |
        The request resource to create. The server generates its ID.
      value:
        attributes:
          expires_at: "{{ expires_at }}"
          justification: "{{ justification }}"
          total: {{ total }}
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_temporary_grant_request"
    values={[
        { label: 'delete_temporary_grant_request', value: 'delete_temporary_grant_request' }
    ]}
>
<TabItem value="delete_temporary_grant_request">

Cancel a pending request that you own. The request history is kept, and no grant is created or revoked. Requires an authenticated human user. Service-account credentials are unsupported.

```sql
DELETE FROM datadog.organization.usage_temporary_grant_requests
WHERE request_id = '{{ request_id }}' --required
;
```
</TabItem>
</Tabs>
