--- 
title: rum_application_geoip_processings
hide_title: false
hide_table_of_contents: false
keywords:
  - rum_application_geoip_processings
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the rum_application_geoip_processings resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>rum_application_geoip_processings</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="rum_application_geoip_processings" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.rum_application_geoip_processings" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_rumgeo_ipprocessing"
    values={[
        { label: 'get_rumgeo_ipprocessing', value: 'get_rumgeo_ipprocessing' }
    ]}
>
<TabItem value="get_rumgeo_ipprocessing">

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
    <td>RUM application ID. (example: abcd1234-0000-0000-abcd-1234abcd5678)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The GeoIP processing configuration of a RUM application.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The resource type. The value must be `rum_geoip_processing`. (rum_geoip_processing) (default: rum_geoip_processing, example: rum_geoip_processing)</td>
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
    <td><a href="#get_rumgeo_ipprocessing"><CopyableCode code="get_rumgeo_ipprocessing" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-app_id"><code>app_id</code></a></td>
    <td></td>
    <td>Get the GeoIP processing configuration of a RUM application, which controls whether the client IP and the geolocation attributes derived from it are removed from collected events.</td>
</tr>
<tr>
    <td><a href="#update_rumgeo_ipprocessing"><CopyableCode code="update_rumgeo_ipprocessing" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-app_id"><code>app_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update the GeoIP processing configuration of a RUM application.&lt;br /&gt;This is a partial update: only the attributes present in the request are changed. `data.type` must be `rum_geoip_processing` and `data.id` must match the `app_id` path parameter, otherwise `409` is returned. `409` is also returned when the RUM pipelines of the organization change during the update: retry the request. The error `detail` tells the two cases apart.</td>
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
<tr id="parameter-app_id">
    <td><CopyableCode code="app_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>RUM application ID.</td>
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
    defaultValue="get_rumgeo_ipprocessing"
    values={[
        { label: 'get_rumgeo_ipprocessing', value: 'get_rumgeo_ipprocessing' }
    ]}
>
<TabItem value="get_rumgeo_ipprocessing">

Get the GeoIP processing configuration of a RUM application, which controls whether the client IP and the geolocation attributes derived from it are removed from collected events.

```sql
SELECT
id,
attributes,
type
FROM datadog.digital_experience.rum_application_geoip_processings
WHERE app_id = '{{ app_id }}' -- required
;
```
</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_rumgeo_ipprocessing"
    values={[
        { label: 'update_rumgeo_ipprocessing', value: 'update_rumgeo_ipprocessing' }
    ]}
>
<TabItem value="update_rumgeo_ipprocessing">

Update the GeoIP processing configuration of a RUM application.&lt;br /&gt;This is a partial update: only the attributes present in the request are changed. `data.type` must be `rum_geoip_processing` and `data.id` must match the `app_id` path parameter, otherwise `409` is returned. `409` is also returned when the RUM pipelines of the organization change during the update: retry the request. The error `detail` tells the two cases apart.

```sql
UPDATE datadog.digital_experience.rum_application_geoip_processings
SET 
data = '{{ data }}'
WHERE 
app_id = '{{ app_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>
