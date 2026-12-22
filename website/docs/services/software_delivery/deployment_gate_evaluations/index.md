--- 
title: deployment_gate_evaluations
hide_title: false
hide_table_of_contents: false
keywords:
  - deployment_gate_evaluations
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the deployment_gate_evaluations resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>deployment_gate_evaluations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="deployment_gate_evaluations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.deployment_gate_evaluations" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_deployment_gates_evaluation_result"
    values={[
        { label: 'get_deployment_gates_evaluation_result', value: 'get_deployment_gates_evaluation_result' },
        { label: 'list_deployment_gate_evaluations', value: 'list_deployment_gate_evaluations' }
    ]}
>
<TabItem value="get_deployment_gates_evaluation_result">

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
    <td>The unique identifier of the evaluation. (example: e9d2f04f-4f4b-494b-86e5-52f03e10c8e9)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes for a deployment gate evaluation result response.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>JSON:API type for a deployment gate evaluation result response. (deployment_gates_evaluation_result_response) (default: deployment_gates_evaluation_result_response, example: deployment_gates_evaluation_result_response)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_deployment_gate_evaluations">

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
    <td>Deployment gate evaluation UUID. (example: 7853af70-e6bf-49d8-a6cc-1b9b50ef0537)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a deployment gate evaluation.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>JSON:API type for a deployment gate evaluation. (deployment_gate_evaluation) (default: deployment_gate_evaluation, example: deployment_gate_evaluation)</td>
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
    <td><a href="#get_deployment_gates_evaluation_result"><CopyableCode code="get_deployment_gates_evaluation_result" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Retrieves the result of a deployment gate evaluation by its evaluation ID.&lt;br /&gt;If the evaluation is still in progress, `data.attributes.gate_status` will be `in_progress`;&lt;br /&gt;continue polling until it returns `pass` or `fail`.&lt;br /&gt;Polling every 10-20 seconds is recommended.&lt;br /&gt;The endpoint may return a 404 if called too soon after triggering; retry after a few seconds.</td>
</tr>
<tr>
    <td><a href="#list_deployment_gate_evaluations"><CopyableCode code="list_deployment_gate_evaluations" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[from]"><code>filter[from]</code></a>, <a href="#parameter-filter[to]"><code>filter[to]</code></a>, <a href="#parameter-filter[service]"><code>filter[service]</code></a>, <a href="#parameter-filter[env]"><code>filter[env]</code></a>, <a href="#parameter-filter[identifier]"><code>filter[identifier]</code></a>, <a href="#parameter-filter[status]"><code>filter[status]</code></a>, <a href="#parameter-filter[dry_run]"><code>filter[dry_run]</code></a>, <a href="#parameter-filter[evaluation_id]"><code>filter[evaluation_id]</code></a>, <a href="#parameter-filter[gate_id]"><code>filter[gate_id]</code></a>, <a href="#parameter-filter[version]"><code>filter[version]</code></a>, <a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[cursor]"><code>page[cursor]</code></a></td>
    <td>Returns deployment gate evaluations started in a maximum 30-day window (the default is the previous 24 hours).&lt;br /&gt;Results are ordered by start time, newest first.&lt;br /&gt;In-progress state is near-real-time and mutable. Finished state is eventually consistent.</td>
</tr>
<tr>
    <td><a href="#trigger_deployment_gates_evaluation"><CopyableCode code="trigger_deployment_gates_evaluation" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Triggers an asynchronous deployment gate evaluation for the given service and environment.&lt;br /&gt;Returns an evaluation ID that can be used to poll for the result via the&lt;br /&gt;`GET /api/v2/deployments/gates/evaluation/&#123;id&#125;` endpoint.&lt;br /&gt;&lt;br /&gt;When the `configuration` attribute is provided, rules are evaluated inline from that configuration&lt;br /&gt;and no pre-configured gate is required. When `configuration` is omitted, rules are resolved from the&lt;br /&gt;gate pre-configured for the given service and environment through the Datadog UI, API, or Terraform.</td>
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
<tr id="parameter-id">
    <td><CopyableCode code="id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The evaluation ID returned by the trigger endpoint.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[dry_run]">
    <td><CopyableCode code="filter[dry_run]" /></td>
    <td><code>boolean</code></td>
    <td>Gate-level dry-run state.</td>
</tr>
<tr id="parameter-filter[env]">
    <td><CopyableCode code="filter[env]" /></td>
    <td><code>array</code></td>
    <td>Environment values. Repeated or comma-separated values are combined with OR.</td>
</tr>
<tr id="parameter-filter[evaluation_id]">
    <td><CopyableCode code="filter[evaluation_id]" /></td>
    <td><code>string (uuid)</code></td>
    <td>Gate evaluation UUID. No match returns an empty list.</td>
</tr>
<tr id="parameter-filter[from]">
    <td><CopyableCode code="filter[from]" /></td>
    <td><code>string (date-time)</code></td>
    <td>Inclusive evaluation start time. Defaults to 24 hours before the request. Together with `filter&#91;to&#93;`, the window may span no more than 30 days.</td>
</tr>
<tr id="parameter-filter[gate_id]">
    <td><CopyableCode code="filter[gate_id]" /></td>
    <td><code>string (uuid)</code></td>
    <td>Configured gate UUID. Just-in-time evaluations have no gate ID.</td>
</tr>
<tr id="parameter-filter[identifier]">
    <td><CopyableCode code="filter[identifier]" /></td>
    <td><code>array</code></td>
    <td>Gate identifier values. Repeated or comma-separated values are combined with OR.</td>
</tr>
<tr id="parameter-filter[service]">
    <td><CopyableCode code="filter[service]" /></td>
    <td><code>array</code></td>
    <td>Service values. Repeated or comma-separated values are combined with OR.</td>
</tr>
<tr id="parameter-filter[status]">
    <td><CopyableCode code="filter[status]" /></td>
    <td><code>array</code></td>
    <td>Gate outcomes. Repeated or comma-separated values are combined with OR.</td>
</tr>
<tr id="parameter-filter[to]">
    <td><CopyableCode code="filter[to]" /></td>
    <td><code>string (date-time)</code></td>
    <td>Exclusive evaluation start time. Defaults to the request time. Must be after `filter&#91;from&#93;`; the window may span no more than 30 days.</td>
</tr>
<tr id="parameter-filter[version]">
    <td><CopyableCode code="filter[version]" /></td>
    <td><code>array</code></td>
    <td>Deployment version values. Repeated or comma-separated values are combined with OR.</td>
</tr>
<tr id="parameter-page[cursor]">
    <td><CopyableCode code="page[cursor]" /></td>
    <td><code>string</code></td>
    <td>Opaque cursor returned in `meta.page.next_cursor` by the previous page. Invalid cursors return 400.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum evaluations returned.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_deployment_gates_evaluation_result"
    values={[
        { label: 'get_deployment_gates_evaluation_result', value: 'get_deployment_gates_evaluation_result' },
        { label: 'list_deployment_gate_evaluations', value: 'list_deployment_gate_evaluations' }
    ]}
>
<TabItem value="get_deployment_gates_evaluation_result">

Retrieves the result of a deployment gate evaluation by its evaluation ID.&lt;br /&gt;If the evaluation is still in progress, `data.attributes.gate_status` will be `in_progress`;&lt;br /&gt;continue polling until it returns `pass` or `fail`.&lt;br /&gt;Polling every 10-20 seconds is recommended.&lt;br /&gt;The endpoint may return a 404 if called too soon after triggering; retry after a few seconds.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.deployment_gate_evaluations
WHERE id = '{{ id }}' -- required
;
```
</TabItem>
<TabItem value="list_deployment_gate_evaluations">

Returns deployment gate evaluations started in a maximum 30-day window (the default is the previous 24 hours).&lt;br /&gt;Results are ordered by start time, newest first.&lt;br /&gt;In-progress state is near-real-time and mutable. Finished state is eventually consistent.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.deployment_gate_evaluations
WHERE filter[from] = '{{ filter[from] }}'
AND filter[to] = '{{ filter[to] }}'
AND filter[service] = '{{ filter[service] }}'
AND filter[env] = '{{ filter[env] }}'
AND filter[identifier] = '{{ filter[identifier] }}'
AND filter[status] = '{{ filter[status] }}'
AND filter[dry_run] = '{{ filter[dry_run] }}'
AND filter[evaluation_id] = '{{ filter[evaluation_id] }}'
AND filter[gate_id] = '{{ filter[gate_id] }}'
AND filter[version] = '{{ filter[version] }}'
AND page[size] = '{{ page[size] }}'
AND page[cursor] = '{{ page[cursor] }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="trigger_deployment_gates_evaluation"
    values={[
        { label: 'trigger_deployment_gates_evaluation', value: 'trigger_deployment_gates_evaluation' }
    ]}
>
<TabItem value="trigger_deployment_gates_evaluation">

Triggers an asynchronous deployment gate evaluation for the given service and environment.&lt;br /&gt;Returns an evaluation ID that can be used to poll for the result via the&lt;br /&gt;`GET /api/v2/deployments/gates/evaluation/&#123;id&#125;` endpoint.&lt;br /&gt;&lt;br /&gt;When the `configuration` attribute is provided, rules are evaluated inline from that configuration&lt;br /&gt;and no pre-configured gate is required. When `configuration` is omitted, rules are resolved from the&lt;br /&gt;gate pre-configured for the given service and environment through the Datadog UI, API, or Terraform.

```sql
EXEC datadog.software_delivery.deployment_gate_evaluations.trigger_deployment_gates_evaluation 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
