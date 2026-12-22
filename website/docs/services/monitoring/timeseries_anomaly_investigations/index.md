--- 
title: timeseries_anomaly_investigations
hide_title: false
hide_table_of_contents: false
keywords:
  - timeseries_anomaly_investigations
  - monitoring
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the timeseries_anomaly_investigations resource in the datadog monitoring service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>timeseries_anomaly_investigations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="timeseries_anomaly_investigations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.monitoring.timeseries_anomaly_investigations" /></td></tr>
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
    <td><a href="#create_timeseries_anomaly_investigation"><CopyableCode code="create_timeseries_anomaly_investigation" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Investigates a metrics timeseries request for its most significant anomalies and returns&lt;br /&gt;deterministic findings. Metrics queries with or without grouping are supported. This&lt;br /&gt;API version accepts exactly one request and returns at most three anomalies.</td>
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
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="create_timeseries_anomaly_investigation"
    values={[
        { label: 'create_timeseries_anomaly_investigation', value: 'create_timeseries_anomaly_investigation' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_timeseries_anomaly_investigation">

Investigates a metrics timeseries request for its most significant anomalies and returns&lt;br /&gt;deterministic findings. Metrics queries with or without grouping are supported. This&lt;br /&gt;API version accepts exactly one request and returns at most three anomalies.

```sql
INSERT INTO datadog.monitoring.timeseries_anomaly_investigations (
data
)
SELECT 
'{{ data }}' /* required */
RETURNING
data,
meta
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: timeseries_anomaly_investigations
  props:
    - name: data
      description: |
        JSON:API resource containing an anomaly investigation request.
      value:
        attributes:
          requests:
            - formulas: "{{ formulas }}"
              from: {{ from }}
              interval: {{ interval }}
              queries: "{{ queries }}"
              to: {{ to }}
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>
