--- 
title: ai_guards
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_guards
  - llm_observability
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_guards resource in the datadog llm_observability service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_guards</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_guards" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.llm_observability.ai_guards" /></td></tr>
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
    <td><a href="#evaluate_aiguard_request"><CopyableCode code="evaluate_aiguard_request" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Analyzes a conversation for security threats such as prompt injection,&lt;br /&gt;jailbreak attempts, and other AI-specific attacks. Returns an action&lt;br /&gt;recommendation (`ALLOW`, `DENY`, or `ABORT`) along with the detected threat&lt;br /&gt;tags and their confidence scores.&lt;br /&gt;AI Guard must be activated for the organization, and the calling user or&lt;br /&gt;application key requires the `ai_guard_evaluate` permission. The action is a&lt;br /&gt;recommendation for the caller to enforce: ALLOW permits the interaction,&lt;br /&gt;DENY blocks the interaction, and ABORT terminates the workflow.&lt;br /&gt;This endpoint is rate limited to `700` requests per minute per organization.&lt;br /&gt;Organization token limits can also result in a 429 response.&lt;br /&gt;Malformed messages return a 400 response. Requests exceeding the raw-input&lt;br /&gt;limit of 1,000,000 tokens return a 413 response; this limit applies to the&lt;br /&gt;input context, not only the size of the HTTP request body.</td>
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

## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="evaluate_aiguard_request"
    values={[
        { label: 'evaluate_aiguard_request', value: 'evaluate_aiguard_request' }
    ]}
>
<TabItem value="evaluate_aiguard_request">

Analyzes a conversation for security threats such as prompt injection,&lt;br /&gt;jailbreak attempts, and other AI-specific attacks. Returns an action&lt;br /&gt;recommendation (`ALLOW`, `DENY`, or `ABORT`) along with the detected threat&lt;br /&gt;tags and their confidence scores.&lt;br /&gt;AI Guard must be activated for the organization, and the calling user or&lt;br /&gt;application key requires the `ai_guard_evaluate` permission. The action is a&lt;br /&gt;recommendation for the caller to enforce: ALLOW permits the interaction,&lt;br /&gt;DENY blocks the interaction, and ABORT terminates the workflow.&lt;br /&gt;This endpoint is rate limited to `700` requests per minute per organization.&lt;br /&gt;Organization token limits can also result in a 429 response.&lt;br /&gt;Malformed messages return a 400 response. Requests exceeding the raw-input&lt;br /&gt;limit of 1,000,000 tokens return a 413 response; this limit applies to the&lt;br /&gt;input context, not only the size of the HTTP request body.

```sql
EXEC datadog.llm_observability.ai_guards.evaluate_aiguard_request 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
