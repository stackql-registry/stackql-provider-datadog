--- 
title: dem_journey_inferreds
hide_title: false
hide_table_of_contents: false
keywords:
  - dem_journey_inferreds
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the dem_journey_inferreds resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>dem_journey_inferreds</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="dem_journey_inferreds" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.dem_journey_inferreds" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="search_inferred_journeys"
    values={[
        { label: 'search_inferred_journeys', value: 'search_inferred_journeys' }
    ]}
>
<TabItem value="search_inferred_journeys">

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
    <td>The unique identifier of the inferred journey. (example: inferred-journey-abc123)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an inferred journey candidate, including its proposed RUM predicates and nested variants, if available. A candidate isn't a saved journey.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type identifier for DEM journeys. (journeys) (example: journeys)</td>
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
    <td><a href="#search_inferred_journeys"><CopyableCode code="search_inferred_journeys" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-status"><code>status</code></a>, <a href="#parameter-q"><code>q</code></a>, <a href="#parameter-app_id"><code>app_id</code></a></td>
    <td>Search inferred DEM journeys by status, with optional fuzzy name and application filtering. `status=candidate` (default) returns proposed journeys, and `status=ignored` returns suggestions that the current user dismissed. Candidates can include RUM predicates and variants, but they aren't saved journeys. A dismissal applies only to the current user, not to the whole team. The rank of a result doesn't reflect business impact or a display threshold.</td>
</tr>
<tr>
    <td><a href="#ignore_inferred_journey"><CopyableCode code="ignore_inferred_journey" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-journey_id"><code>journey_id</code></a></td>
    <td></td>
    <td>Mark an inferred DEM journey as ignored so it no longer appears in the candidate list.</td>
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
    <td>The unique identifier of the inferred journey to ignore. (example: inferred-abc123)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-app_id">
    <td><CopyableCode code="app_id" /></td>
    <td><code>string</code></td>
    <td>Filter inferred journeys by application ID.</td>
</tr>
<tr id="parameter-q">
    <td><CopyableCode code="q" /></td>
    <td><code>string</code></td>
    <td>Fuzzy search query to filter inferred journeys by name.</td>
</tr>
<tr id="parameter-status">
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>Filter by inferred journey status. Use `candidate` (default) to retrieve proposed journeys, or `ignored` to retrieve suggestions dismissed by the current user.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="search_inferred_journeys"
    values={[
        { label: 'search_inferred_journeys', value: 'search_inferred_journeys' }
    ]}
>
<TabItem value="search_inferred_journeys">

Search inferred DEM journeys by status, with optional fuzzy name and application filtering. `status=candidate` (default) returns proposed journeys, and `status=ignored` returns suggestions that the current user dismissed. Candidates can include RUM predicates and variants, but they aren't saved journeys. A dismissal applies only to the current user, not to the whole team. The rank of a result doesn't reflect business impact or a display threshold.

```sql
SELECT
id,
attributes,
type
FROM datadog.digital_experience.dem_journey_inferreds
WHERE status = '{{ status }}'
AND q = '{{ q }}'
AND app_id = '{{ app_id }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="ignore_inferred_journey"
    values={[
        { label: 'ignore_inferred_journey', value: 'ignore_inferred_journey' }
    ]}
>
<TabItem value="ignore_inferred_journey">

Mark an inferred DEM journey as ignored so it no longer appears in the candidate list.

```sql
EXEC datadog.digital_experience.dem_journey_inferreds.ignore_inferred_journey 
@journey_id='{{ journey_id }}' --required 
;
```
</TabItem>
</Tabs>
