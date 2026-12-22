--- 
title: experiment_holdout_runs
hide_title: false
hide_table_of_contents: false
keywords:
  - experiment_holdout_runs
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiment_holdout_runs resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiment_holdout_runs</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiment_holdout_runs" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiment_holdout_runs" /></td></tr>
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
    <td><a href="#cancel_holdout_run"><CopyableCode code="cancel_holdout_run" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-holdout_id"><code>holdout_id</code></a></td>
    <td></td>
    <td>Cancel the latest analysis run for the holdout's current phase without changing traffic or membership. A temporary pipeline outage returns `503`. Read the current state before retrying: a later request can target a different run.</td>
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
<tr id="parameter-holdout_id">
    <td><CopyableCode code="holdout_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the holdout.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="cancel_holdout_run"
    values={[
        { label: 'cancel_holdout_run', value: 'cancel_holdout_run' }
    ]}
>
<TabItem value="cancel_holdout_run">

Cancel the latest analysis run for the holdout's current phase without changing traffic or membership. A temporary pipeline outage returns `503`. Read the current state before retrying: a later request can target a different run.

```sql
EXEC datadog.software_delivery.experiment_holdout_runs.cancel_holdout_run 
@holdout_id='{{ holdout_id }}' --required 
;
```
</TabItem>
</Tabs>
