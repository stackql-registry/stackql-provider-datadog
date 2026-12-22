--- 
title: dem_journey_inferred_ignoreds
hide_title: false
hide_table_of_contents: false
keywords:
  - dem_journey_inferred_ignoreds
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the dem_journey_inferred_ignoreds resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>dem_journey_inferred_ignoreds</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="dem_journey_inferred_ignoreds" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.dem_journey_inferred_ignoreds" /></td></tr>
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
    <td><a href="#delete_ignored_inferred_journey"><CopyableCode code="delete_ignored_inferred_journey" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-journey_id"><code>journey_id</code></a></td>
    <td></td>
    <td>Remove an ignored inferred DEM journey, making it eligible to appear as a candidate again.</td>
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
<tr id="parameter-journey_id">
    <td><CopyableCode code="journey_id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier of the ignored inferred journey to delete. (example: inferred-abc123)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## `DELETE` examples

<Tabs
    defaultValue="delete_ignored_inferred_journey"
    values={[
        { label: 'delete_ignored_inferred_journey', value: 'delete_ignored_inferred_journey' }
    ]}
>
<TabItem value="delete_ignored_inferred_journey">

Remove an ignored inferred DEM journey, making it eligible to appear as a candidate again.

```sql
DELETE FROM datadog.digital_experience.dem_journey_inferred_ignoreds
WHERE journey_id = '{{ journey_id }}' --required
;
```
</TabItem>
</Tabs>
