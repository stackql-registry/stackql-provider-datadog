--- 
title: governance_telemetry_quotas
hide_title: false
hide_table_of_contents: false
keywords:
  - governance_telemetry_quotas
  - organization
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the governance_telemetry_quotas resource in the datadog organization service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>governance_telemetry_quotas</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="governance_telemetry_quotas" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.organization.governance_telemetry_quotas" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_telemetry_quota"
    values={[
        { label: 'get_telemetry_quota', value: 'get_telemetry_quota' },
        { label: 'list_telemetry_quotas', value: 'list_telemetry_quotas' }
    ]}
>
<TabItem value="get_telemetry_quota">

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
    <td>The unique identifier of the telemetry quota. (example: 3fa85f64-5717-4562-b3fc-2c963f66afa6)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The attributes of a telemetry quota.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>JSON:API resource type for a telemetry quota. (telemetry_quota) (default: telemetry_quota, example: telemetry_quota)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_telemetry_quotas">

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
    <td>The unique identifier of the telemetry quota. (example: 3fa85f64-5717-4562-b3fc-2c963f66afa6)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The attributes of a telemetry quota.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>JSON:API resource type for a telemetry quota. (telemetry_quota) (default: telemetry_quota, example: telemetry_quota)</td>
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
    <td><a href="#get_telemetry_quota"><CopyableCode code="get_telemetry_quota" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-quota_id"><code>quota_id</code></a></td>
    <td></td>
    <td>Retrieve a single telemetry quota by its unique identifier, with its current enforcement&lt;br /&gt;status. Requires the `telemetry_quota_read` permission.</td>
</tr>
<tr>
    <td><a href="#list_telemetry_quotas"><CopyableCode code="list_telemetry_quotas" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Retrieve all telemetry quotas configured for the organization, with the current&lt;br /&gt;enforcement status of each quota. Requires the `telemetry_quota_read` permission.</td>
</tr>
<tr>
    <td><a href="#create_telemetry_quota"><CopyableCode code="create_telemetry_quota" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a telemetry quota that caps how many events of one telemetry origin the&lt;br /&gt;organization ingests in each daily or monthly window. Once usage passes the configured&lt;br /&gt;thresholds, the quota can send notifications, sample events, or drop events.&lt;br /&gt;&lt;br /&gt;An organization can have one quota for each combination of origin and granularity; creating&lt;br /&gt;another returns `409 Conflict`. An organization can have at most 100 quotas.&lt;br /&gt;&lt;br /&gt;Requires the `telemetry_quota_write` permission. Creating a quota that samples or drops events&lt;br /&gt;(with `sampling_rate` and `sampling_threshold`, or `dropping_threshold`) also requires the&lt;br /&gt;`telemetry_quotas_enforce` permission.</td>
</tr>
<tr>
    <td><a href="#update_telemetry_quota"><CopyableCode code="update_telemetry_quota" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-quota_id"><code>quota_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a telemetry quota. Only the attributes present in the request are changed. The&lt;br /&gt;`origin` and `granularity` of a quota can't be changed; requests that include them are&lt;br /&gt;rejected. Send `0` for both `sampling_rate` and `sampling_threshold` to turn off sampling, or&lt;br /&gt;`0` for `dropping_threshold` to turn off dropping. `notification_thresholds` replaces the&lt;br /&gt;whole list.&lt;br /&gt;&lt;br /&gt;Requires the `telemetry_quota_write` permission. Adding sampling or dropping to a quota, or&lt;br /&gt;re-enabling a quota that samples or drops events, also requires the `telemetry_quotas_enforce`&lt;br /&gt;permission.</td>
</tr>
<tr>
    <td><a href="#delete_telemetry_quota"><CopyableCode code="delete_telemetry_quota" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-quota_id"><code>quota_id</code></a></td>
    <td></td>
    <td>Delete a telemetry quota. The quota stops being enforced. Requires the&lt;br /&gt;`telemetry_quota_write` permission.</td>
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
<tr id="parameter-quota_id">
    <td><CopyableCode code="quota_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The unique identifier (UUID) of the telemetry quota. (example: 3fa85f64-5717-4562-b3fc-2c963f66afa6)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_telemetry_quota"
    values={[
        { label: 'get_telemetry_quota', value: 'get_telemetry_quota' },
        { label: 'list_telemetry_quotas', value: 'list_telemetry_quotas' }
    ]}
>
<TabItem value="get_telemetry_quota">

Retrieve a single telemetry quota by its unique identifier, with its current enforcement&lt;br /&gt;status. Requires the `telemetry_quota_read` permission.

```sql
SELECT
id,
attributes,
type
FROM datadog.organization.governance_telemetry_quotas
WHERE quota_id = '{{ quota_id }}' -- required
;
```
</TabItem>
<TabItem value="list_telemetry_quotas">

Retrieve all telemetry quotas configured for the organization, with the current&lt;br /&gt;enforcement status of each quota. Requires the `telemetry_quota_read` permission.

```sql
SELECT
id,
attributes,
type
FROM datadog.organization.governance_telemetry_quotas
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_telemetry_quota"
    values={[
        { label: 'create_telemetry_quota', value: 'create_telemetry_quota' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_telemetry_quota">

Create a telemetry quota that caps how many events of one telemetry origin the&lt;br /&gt;organization ingests in each daily or monthly window. Once usage passes the configured&lt;br /&gt;thresholds, the quota can send notifications, sample events, or drop events.&lt;br /&gt;&lt;br /&gt;An organization can have one quota for each combination of origin and granularity; creating&lt;br /&gt;another returns `409 Conflict`. An organization can have at most 100 quotas.&lt;br /&gt;&lt;br /&gt;Requires the `telemetry_quota_write` permission. Creating a quota that samples or drops events&lt;br /&gt;(with `sampling_rate` and `sampling_threshold`, or `dropping_threshold`) also requires the&lt;br /&gt;`telemetry_quotas_enforce` permission.

```sql
INSERT INTO datadog.organization.governance_telemetry_quotas (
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
- name: governance_telemetry_quotas
  props:
    - name: data
      description: |
        The data of a telemetry quota creation request.
      value:
        attributes:
          dropping_threshold: {{ dropping_threshold }}
          enabled: {{ enabled }}
          granularity: "{{ granularity }}"
          limit: {{ limit }}
          name: "{{ name }}"
          notification_thresholds:
            - targets: "{{ targets }}"
              threshold: {{ threshold }}
          origin: "{{ origin }}"
          sampling_rate: {{ sampling_rate }}
          sampling_threshold: {{ sampling_threshold }}
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_telemetry_quota"
    values={[
        { label: 'update_telemetry_quota', value: 'update_telemetry_quota' }
    ]}
>
<TabItem value="update_telemetry_quota">

Update a telemetry quota. Only the attributes present in the request are changed. The&lt;br /&gt;`origin` and `granularity` of a quota can't be changed; requests that include them are&lt;br /&gt;rejected. Send `0` for both `sampling_rate` and `sampling_threshold` to turn off sampling, or&lt;br /&gt;`0` for `dropping_threshold` to turn off dropping. `notification_thresholds` replaces the&lt;br /&gt;whole list.&lt;br /&gt;&lt;br /&gt;Requires the `telemetry_quota_write` permission. Adding sampling or dropping to a quota, or&lt;br /&gt;re-enabling a quota that samples or drops events, also requires the `telemetry_quotas_enforce`&lt;br /&gt;permission.

```sql
UPDATE datadog.organization.governance_telemetry_quotas
SET 
data = '{{ data }}'
WHERE 
quota_id = '{{ quota_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_telemetry_quota"
    values={[
        { label: 'delete_telemetry_quota', value: 'delete_telemetry_quota' }
    ]}
>
<TabItem value="delete_telemetry_quota">

Delete a telemetry quota. The quota stops being enforced. Requires the&lt;br /&gt;`telemetry_quota_write` permission.

```sql
DELETE FROM datadog.organization.governance_telemetry_quotas
WHERE quota_id = '{{ quota_id }}' --required
;
```
</TabItem>
</Tabs>
