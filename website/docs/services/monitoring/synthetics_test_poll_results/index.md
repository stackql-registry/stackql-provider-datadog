--- 
title: synthetics_test_poll_results
hide_title: false
hide_table_of_contents: false
keywords:
  - synthetics_test_poll_results
  - monitoring
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the synthetics_test_poll_results resource in the datadog monitoring service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>synthetics_test_poll_results</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="synthetics_test_poll_results" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.monitoring.synthetics_test_poll_results" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="poll_synthetics_test_results"
    values={[
        { label: 'poll_synthetics_test_results', value: 'poll_synthetics_test_results' }
    ]}
>
<TabItem value="poll_synthetics_test_results">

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
    <td>The result ID. (example: 5158904793181869365)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a Synthetic test result.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Relationships for a Synthetic test result.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the Synthetic test result resource, `result`. (result) (default: result, example: result)</td>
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
    <td><a href="#poll_synthetics_test_results"><CopyableCode code="poll_synthetics_test_results" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-result_ids"><code>result_ids</code></a></td>
    <td></td>
    <td>Get results for runs started with the Trigger Synthetic tests or Trigger&lt;br /&gt;tests from CI/CD pipelines endpoints. Pass the returned run IDs in&lt;br /&gt;`result_ids` as a JSON-encoded array of strings.&lt;br /&gt;&lt;br /&gt;A pending run can appear in the response without `attributes.result.status`.&lt;br /&gt;Keep the finished results and poll the remaining run IDs until each has a&lt;br /&gt;final status or your deadline expires. If any requested run ID can't be&lt;br /&gt;found, the request can return `404`.</td>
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
<tr id="parameter-result_ids">
    <td><CopyableCode code="result_ids" /></td>
    <td><code>string</code></td>
    <td>A JSON-encoded array of result IDs to poll for. (example: &#91;"id1","id2","id3"&#93;)</td>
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
    defaultValue="poll_synthetics_test_results"
    values={[
        { label: 'poll_synthetics_test_results', value: 'poll_synthetics_test_results' }
    ]}
>
<TabItem value="poll_synthetics_test_results">

Get results for runs started with the Trigger Synthetic tests or Trigger&lt;br /&gt;tests from CI/CD pipelines endpoints. Pass the returned run IDs in&lt;br /&gt;`result_ids` as a JSON-encoded array of strings.&lt;br /&gt;&lt;br /&gt;A pending run can appear in the response without `attributes.result.status`.&lt;br /&gt;Keep the finished results and poll the remaining run IDs until each has a&lt;br /&gt;final status or your deadline expires. If any requested run ID can't be&lt;br /&gt;found, the request can return `404`.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.monitoring.synthetics_test_poll_results
WHERE result_ids = '{{ result_ids }}' -- required
;
```
</TabItem>
</Tabs>
