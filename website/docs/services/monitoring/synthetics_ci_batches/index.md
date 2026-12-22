--- 
title: synthetics_ci_batches
hide_title: false
hide_table_of_contents: false
keywords:
  - synthetics_ci_batches
  - monitoring
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the synthetics_ci_batches resource in the datadog monitoring service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>synthetics_ci_batches</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="synthetics_ci_batches" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.monitoring.synthetics_ci_batches" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_synthetics_cibatch"
    values={[
        { label: 'get_synthetics_cibatch', value: 'get_synthetics_cibatch' }
    ]}
>
<TabItem value="get_synthetics_cibatch">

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
    <td><CopyableCode code="metadata" /></td>
    <td><code>object</code></td>
    <td>Metadata for the Synthetic tests run.</td>
</tr>
<tr>
    <td><CopyableCode code="results" /></td>
    <td><code>array</code></td>
    <td>List of results for the batch.</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>Status of a CI batch or an individual run. A batch status is `in_progress`, `passed`, or `failed`. An individual run status can also be `skipped`. (passed, skipped, failed, in_progress)</td>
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
    <td><a href="#get_synthetics_cibatch"><CopyableCode code="get_synthetics_cibatch" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-batch_id"><code>batch_id</code></a></td>
    <td></td>
    <td>Get the status and individual results of a CI batch. Use the `batch_id`&lt;br /&gt;returned by the Trigger tests from CI/CD pipelines endpoint.&lt;br /&gt;&lt;br /&gt;Poll while `data.status` is `in_progress`. The batch has finished when&lt;br /&gt;`data.status` is `passed` or `failed`. Read `data.results` for individual&lt;br /&gt;run statuses.</td>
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
<tr id="parameter-batch_id">
    <td><CopyableCode code="batch_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the batch.</td>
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
    defaultValue="get_synthetics_cibatch"
    values={[
        { label: 'get_synthetics_cibatch', value: 'get_synthetics_cibatch' }
    ]}
>
<TabItem value="get_synthetics_cibatch">

Get the status and individual results of a CI batch. Use the `batch_id`&lt;br /&gt;returned by the Trigger tests from CI/CD pipelines endpoint.&lt;br /&gt;&lt;br /&gt;Poll while `data.status` is `in_progress`. The batch has finished when&lt;br /&gt;`data.status` is `passed` or `failed`. Read `data.results` for individual&lt;br /&gt;run statuses.

```sql
SELECT
metadata,
results,
status
FROM datadog.monitoring.synthetics_ci_batches
WHERE batch_id = '{{ batch_id }}' -- required
;
```
</TabItem>
</Tabs>
