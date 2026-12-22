--- 
title: rum_recover_requests
hide_title: false
hide_table_of_contents: false
keywords:
  - rum_recover_requests
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the rum_recover_requests resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>rum_recover_requests</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="rum_recover_requests" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.rum_recover_requests" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_rumrecovery_request"
    values={[
        { label: 'get_rumrecovery_request', value: 'get_rumrecovery_request' },
        { label: 'list_rumrecovery_batch_requests', value: 'list_rumrecovery_batch_requests' }
    ]}
>
<TabItem value="get_rumrecovery_request">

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
    <td>Resource identifier. (example: 11111111-1111-4111-8111-111111111111)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Recovery progress. Batch-only attributes are omitted for targeted requests; request_type is also omitted for targeted requests.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>JSON:API resource type. (rum_recovery_request) (example: rum_recovery_request)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_rumrecovery_batch_requests">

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
    <td>Resource identifier. (example: 11111111-1111-4111-8111-111111111111)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Batch recovery progress. Status updates can appear here before they appear in request details.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>JSON:API resource type. (rum_batch_recovery_request) (example: rum_batch_recovery_request)</td>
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
    <td><a href="#get_rumrecovery_request"><CopyableCode code="get_rumrecovery_request" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-request_id"><code>request_id</code></a></td>
    <td></td>
    <td>Get progress for a targeted or batch recovery request. A `COMPLETED` request can include failed sessions; check individual session statuses for targeted recovery.</td>
</tr>
<tr>
    <td><a href="#list_rumrecovery_batch_requests"><CopyableCode code="list_rumrecovery_batch_requests" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-type"><code>type</code></a></td>
    <td><a href="#parameter-limit"><code>limit</code></a>, <a href="#parameter-cursor"><code>cursor</code></a>, <a href="#parameter-from"><code>from</code></a>, <a href="#parameter-to"><code>to</code></a>, <a href="#parameter-query"><code>query</code></a></td>
    <td>List batch recovery requests for your organization. Set `type=batch`. Optional `from` and `to` bounds filter request creation time; `query` filters the queries stored on recovery requests.&lt;br /&gt;A filtered page can be empty or contain fewer than `limit` results and still include `meta.next_cursor`. Continue until the cursor is absent, keeping the filters unchanged between pages.</td>
</tr>
<tr>
    <td><a href="#create_rumrecovery_request"><CopyableCode code="create_rumrecovery_request" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Start targeted or query-based batch recovery. Use the returned `data.id` to poll the recovery request for progress. Batch creation checks a fresh recoverable-session estimate against the configured maximum (100,000 by default), accepting estimates equal to the maximum. Use the count operation to check the current maximum; creation can still reject a changed estimate. Narrow the query or time range if the maximum is exceeded. Returns `429` when rate limited or when the batch recovery queue is full.&lt;br /&gt;&lt;br /&gt;Creation is not idempotent. After an uncertain response, check session search or batch listing before retrying.</td>
</tr>
<tr>
    <td><a href="#update_rumrecovery_batch_request"><CopyableCode code="update_rumrecovery_batch_request" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-request_id"><code>request_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Cancel pending work for a batch recovery request. Work already in progress can finish, and recovered data is not removed. Requests in a terminal state return `409`.</td>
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
    <td>Recovery request UUID.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-type">
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Must equal batch.</td>
</tr>
<tr id="parameter-cursor">
    <td><CopyableCode code="cursor" /></td>
    <td><code>string</code></td>
    <td>Opaque next-page cursor. Keep type, from, to, and query unchanged between pages.</td>
</tr>
<tr id="parameter-from">
    <td><CopyableCode code="from" /></td>
    <td><code>integer (int64)</code></td>
    <td>Start of the request creation-time range in Unix milliseconds, inclusive. This filters created_at, not the time range of the sessions being recovered. Must be earlier than to when both are provided. (example: 1789905600000)</td>
</tr>
<tr id="parameter-limit">
    <td><CopyableCode code="limit" /></td>
    <td><code>integer (int32)</code></td>
    <td>Number of results returned per page, at most 100 (default 50). Omitted, zero, or negative values use 50. Invalid integers return 400.</td>
</tr>
<tr id="parameter-query">
    <td><CopyableCode code="query" /></td>
    <td><code>string</code></td>
    <td>Filter recovery requests whose stored query selects matching facet values. Supports facet:value and facet:(A OR B) terms combined with AND, including * and ? wildcards in filter values. Attribute facets keep their leading @. At most 4096 bytes. Exclusions, repeated facets, free text, ranges, and OR between terms return 400. Stored queries that cannot be matched unambiguously are excluded. Blank values apply no query filter. (example: service:checkout AND @usr.id:(123 OR 456))</td>
</tr>
<tr id="parameter-to">
    <td><CopyableCode code="to" /></td>
    <td><code>integer (int64)</code></td>
    <td>End of the request creation-time range in Unix milliseconds, exclusive. This filters created_at, not the time range of the sessions being recovered. Must be later than from when both are provided. (example: 1789992000000)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_rumrecovery_request"
    values={[
        { label: 'get_rumrecovery_request', value: 'get_rumrecovery_request' },
        { label: 'list_rumrecovery_batch_requests', value: 'list_rumrecovery_batch_requests' }
    ]}
>
<TabItem value="get_rumrecovery_request">

Get progress for a targeted or batch recovery request. A `COMPLETED` request can include failed sessions; check individual session statuses for targeted recovery.

```sql
SELECT
id,
attributes,
type
FROM datadog.digital_experience.rum_recover_requests
WHERE request_id = '{{ request_id }}' -- required
;
```
</TabItem>
<TabItem value="list_rumrecovery_batch_requests">

List batch recovery requests for your organization. Set `type=batch`. Optional `from` and `to` bounds filter request creation time; `query` filters the queries stored on recovery requests.&lt;br /&gt;A filtered page can be empty or contain fewer than `limit` results and still include `meta.next_cursor`. Continue until the cursor is absent, keeping the filters unchanged between pages.

```sql
SELECT
id,
attributes,
type
FROM datadog.digital_experience.rum_recover_requests
WHERE type = '{{ type }}' -- required
AND limit = '{{ limit }}'
AND cursor = '{{ cursor }}'
AND from = '{{ from }}'
AND to = '{{ to }}'
AND query = '{{ query }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_rumrecovery_request"
    values={[
        { label: 'create_rumrecovery_request', value: 'create_rumrecovery_request' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_rumrecovery_request">

Start targeted or query-based batch recovery. Use the returned `data.id` to poll the recovery request for progress. Batch creation checks a fresh recoverable-session estimate against the configured maximum (100,000 by default), accepting estimates equal to the maximum. Use the count operation to check the current maximum; creation can still reject a changed estimate. Narrow the query or time range if the maximum is exceeded. Returns `429` when rate limited or when the batch recovery queue is full.&lt;br /&gt;&lt;br /&gt;Creation is not idempotent. After an uncertain response, check session search or batch listing before retrying.

```sql
INSERT INTO datadog.digital_experience.rum_recover_requests (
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
- name: rum_recover_requests
  props:
    - name: data
      description: |
        JSON:API resource.
      value:
        attributes:
          request_type: "{{ request_type }}"
          sessions:
            - application_id: "{{ application_id }}"
              session_id: "{{ session_id }}"
          estimated_count: {{ estimated_count }}
          from: {{ from }}
          query: "{{ query }}"
          to: {{ to }}
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="update_rumrecovery_batch_request"
    values={[
        { label: 'update_rumrecovery_batch_request', value: 'update_rumrecovery_batch_request' }
    ]}
>
<TabItem value="update_rumrecovery_batch_request">

Cancel pending work for a batch recovery request. Work already in progress can finish, and recovered data is not removed. Requests in a terminal state return `409`.

```sql
EXEC datadog.digital_experience.rum_recover_requests.update_rumrecovery_batch_request 
@request_id='{{ request_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
