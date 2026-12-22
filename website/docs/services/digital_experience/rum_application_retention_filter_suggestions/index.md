--- 
title: rum_application_retention_filter_suggestions
hide_title: false
hide_table_of_contents: false
keywords:
  - rum_application_retention_filter_suggestions
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the rum_application_retention_filter_suggestions resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>rum_application_retention_filter_suggestions</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="rum_application_retention_filter_suggestions" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.rum_application_retention_filter_suggestions" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_rumretention_filter_suggestions"
    values={[
        { label: 'list_rumretention_filter_suggestions', value: 'list_rumretention_filter_suggestions' }
    ]}
>
<TabItem value="list_rumretention_filter_suggestions">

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
    <td>The identifier of the suggestion. (example: 9e2b5d18-674b-53a9-ae03-a42f464438c2)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The filter configuration and coverage information for a suggestion.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The resource type for a RUM retention filter suggestion. (retention_filter_suggestions) (default: retention_filter_suggestions, example: retention_filter_suggestions)</td>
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
    <td><a href="#list_rumretention_filter_suggestions"><CopyableCode code="list_rumretention_filter_suggestions" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-app_id"><code>app_id</code></a></td>
    <td></td>
    <td>List retention filter suggestions for a RUM application. The response includes static suggestions and,&lt;br /&gt;when available, suggestions based on the application's RUM data. If no app-specific suggestions are&lt;br /&gt;available, including for an unknown application ID, the response contains generic suggestions.&lt;br /&gt;When coverage information is available, the response identifies existing filters that cover the suggestions.&lt;br /&gt;The response can also suggest lowering the retention rate of an existing filter.</td>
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
    defaultValue="list_rumretention_filter_suggestions"
    values={[
        { label: 'list_rumretention_filter_suggestions', value: 'list_rumretention_filter_suggestions' }
    ]}
>
<TabItem value="list_rumretention_filter_suggestions">

List retention filter suggestions for a RUM application. The response includes static suggestions and,&lt;br /&gt;when available, suggestions based on the application's RUM data. If no app-specific suggestions are&lt;br /&gt;available, including for an unknown application ID, the response contains generic suggestions.&lt;br /&gt;When coverage information is available, the response identifies existing filters that cover the suggestions.&lt;br /&gt;The response can also suggest lowering the retention rate of an existing filter.

```sql
SELECT
id,
attributes,
type
FROM datadog.digital_experience.rum_application_retention_filter_suggestions
WHERE app_id = '{{ app_id }}' -- required
;
```
</TabItem>
</Tabs>
