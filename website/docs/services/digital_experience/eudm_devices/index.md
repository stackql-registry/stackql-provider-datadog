--- 
title: eudm_devices
hide_title: false
hide_table_of_contents: false
keywords:
  - eudm_devices
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the eudm_devices resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>eudm_devices</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="eudm_devices" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.eudm_devices" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_eudmdevice"
    values={[
        { label: 'get_eudmdevice', value: 'get_eudmdevice' },
        { label: 'get_eudmdevices', value: 'get_eudmdevices' }
    ]}
>
<TabItem value="get_eudmdevice">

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
    <td>Unique identifier of the device. Matches the Datadog host identifier. (example: LAPTOP-DEMO-001)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Extended set of attributes for a single End User Device Monitoring device, including Cloud Network Monitoring and battery metrics.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Devices resource type. (devices) (default: devices, example: devices)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="get_eudmdevices">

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
    <td>Unique identifier of the device. Matches the Datadog host identifier. (example: LAPTOP-DEMO-001)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Common health and identity attributes shared by every End User Device Monitoring device record.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Devices resource type. (devices) (default: devices, example: devices)</td>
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
    <td><a href="#get_eudmdevice"><CopyableCode code="get_eudmdevice" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-device_id"><code>device_id</code></a></td>
    <td></td>
    <td></td>
</tr>
<tr>
    <td><a href="#get_eudmdevices"><CopyableCode code="get_eudmdevices" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-bssid"><code>bssid</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[cursor]"><code>page[cursor]</code></a></td>
    <td></td>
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
<tr id="parameter-device_id">
    <td><CopyableCode code="device_id" /></td>
    <td><code>string</code></td>
    <td>Unique identifier of the device to fetch. Matches the Datadog host identifier.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-bssid">
    <td><CopyableCode code="bssid" /></td>
    <td><code>array</code></td>
    <td>Filter devices to those currently associated with any of the given BSSID values. Each value must be a MAC-48 address; repeat the parameter to pass several values.</td>
</tr>
<tr id="parameter-page[cursor]">
    <td><CopyableCode code="page[cursor]" /></td>
    <td><code>string</code></td>
    <td>Opaque cursor that selects the next page. Use the `meta.page.after` value of the previous response. Devices are ordered by ID.</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum number of devices to return in one page. Must be a positive integer. If not set, the response contains all matching devices.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_eudmdevice"
    values={[
        { label: 'get_eudmdevice', value: 'get_eudmdevice' },
        { label: 'get_eudmdevices', value: 'get_eudmdevices' }
    ]}
>
<TabItem value="get_eudmdevice">

OK

```sql
SELECT
id,
attributes,
type
FROM datadog.digital_experience.eudm_devices
WHERE device_id = '{{ device_id }}' -- required
;
```
</TabItem>
<TabItem value="get_eudmdevices">

OK

```sql
SELECT
id,
attributes,
type
FROM datadog.digital_experience.eudm_devices
WHERE bssid = '{{ bssid }}'
AND page[limit] = '{{ page[limit] }}'
AND page[cursor] = '{{ page[cursor] }}'
;
```
</TabItem>
</Tabs>
