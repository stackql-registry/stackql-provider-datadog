--- 
title: dem_journeys
hide_title: false
hide_table_of_contents: false
keywords:
  - dem_journeys
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the dem_journeys resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>dem_journeys</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="dem_journeys" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.dem_journeys" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_journey"
    values={[
        { label: 'get_journey', value: 'get_journey' },
        { label: 'search_journeys', value: 'search_journeys' }
    ]}
>
<TabItem value="get_journey">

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
    <td>The unique identifier of the DEM journey. (example: journey-abc123)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes returned in a DEM journey response. The saved RUM boundaries, global filter, and nested variants are in `journey_rum`. `test_suite` contains the active Synthetic test suite associated with the journey. This field is omitted when no active suite is found or when the association can't be retrieved, so its absence doesn't confirm that the journey has no associated test suite.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type identifier for DEM journeys. (journeys) (example: journeys)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="search_journeys">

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
    <td>The unique identifier of the DEM journey. (example: journey-abc123)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes returned in a DEM journey response. The saved RUM boundaries, global filter, and nested variants are in `journey_rum`. `test_suite` contains the active Synthetic test suite associated with the journey. This field is omitted when no active suite is found or when the association can't be retrieved, so its absence doesn't confirm that the journey has no associated test suite.</td>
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
    <td><a href="#get_journey"><CopyableCode code="get_journey" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-journey_id"><code>journey_id</code></a></td>
    <td></td>
    <td>Get a saved DEM journey and its technical health, evaluated from composite SLOs. The response includes `journey_rum`, which contains the global filter, the ordered start and stop boundaries, and the saved variants. Each variant adds intermediate steps between the boundaries. The response also includes `test_suite`, if available. `state.signals` lists the contributing SLOs. For each signal, `signal_ref` is the SLO ID and `signal_type` is either `test_suite_slo` or `operation_slo`. An unhealthy operation SLO indicates a problem relative to that operation's configured objective. To investigate, review the SLO definition and its telemetry. Technical health doesn't measure journey conversion or observed user impact. A `No Data` status doesn't indicate a specific cause, missing RUM or test data, or zero users.</td>
</tr>
<tr>
    <td><a href="#search_journeys"><CopyableCode code="search_journeys" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-query"><code>query</code></a>, <a href="#parameter-page[offset]"><code>page[offset]</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-creator"><code>creator</code></a>, <a href="#parameter-team"><code>team</code></a>, <a href="#parameter-app_id"><code>app_id</code></a></td>
    <td>Search saved DEM journeys with optional filtering by query, creator, team, and application. Results are paginated, so retrieve all pages to get the complete list. Each journey includes its saved RUM boundaries, global filter, and nested variants in `journey_rum`. The returned `state` and `signals` summarize technical health based on Synthetic test suite SLOs and RUM operation SLOs. Technical health is separate from journey conversion and user counts. A `No Data` status doesn't mean there are zero users or that RUM or test data is missing. To get detailed signal information, use the get journey endpoint.</td>
</tr>
<tr>
    <td><a href="#create_journey"><CopyableCode code="create_journey" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a DEM journey.</td>
</tr>
<tr>
    <td><a href="#update_journey"><CopyableCode code="update_journey" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-journey_id"><code>journey_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update an existing DEM journey by its ID.</td>
</tr>
<tr>
    <td><a href="#delete_journey"><CopyableCode code="delete_journey" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-journey_id"><code>journey_id</code></a></td>
    <td></td>
    <td>Delete a DEM journey by its ID.</td>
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
    <td>The unique identifier of the DEM journey to delete. (example: journey-abc123)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-app_id">
    <td><CopyableCode code="app_id" /></td>
    <td><code>string</code></td>
    <td>Filter journeys by application ID.</td>
</tr>
<tr id="parameter-creator">
    <td><CopyableCode code="creator" /></td>
    <td><code>string</code></td>
    <td>Filter journeys by creator handle.</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>The maximum number of results to return, from 1 to 100. Defaults to 50. Values outside this range use the default.</td>
</tr>
<tr id="parameter-page[offset]">
    <td><CopyableCode code="page[offset]" /></td>
    <td><code>integer (int64)</code></td>
    <td>The offset for pagination.</td>
</tr>
<tr id="parameter-query">
    <td><CopyableCode code="query" /></td>
    <td><code>string</code></td>
    <td>A search query string to filter journeys by name.</td>
</tr>
<tr id="parameter-team">
    <td><CopyableCode code="team" /></td>
    <td><code>string</code></td>
    <td>Filter journeys by team tag.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_journey"
    values={[
        { label: 'get_journey', value: 'get_journey' },
        { label: 'search_journeys', value: 'search_journeys' }
    ]}
>
<TabItem value="get_journey">

Get a saved DEM journey and its technical health, evaluated from composite SLOs. The response includes `journey_rum`, which contains the global filter, the ordered start and stop boundaries, and the saved variants. Each variant adds intermediate steps between the boundaries. The response also includes `test_suite`, if available. `state.signals` lists the contributing SLOs. For each signal, `signal_ref` is the SLO ID and `signal_type` is either `test_suite_slo` or `operation_slo`. An unhealthy operation SLO indicates a problem relative to that operation's configured objective. To investigate, review the SLO definition and its telemetry. Technical health doesn't measure journey conversion or observed user impact. A `No Data` status doesn't indicate a specific cause, missing RUM or test data, or zero users.

```sql
SELECT
id,
attributes,
type
FROM datadog.digital_experience.dem_journeys
WHERE journey_id = '{{ journey_id }}' -- required
;
```
</TabItem>
<TabItem value="search_journeys">

Search saved DEM journeys with optional filtering by query, creator, team, and application. Results are paginated, so retrieve all pages to get the complete list. Each journey includes its saved RUM boundaries, global filter, and nested variants in `journey_rum`. The returned `state` and `signals` summarize technical health based on Synthetic test suite SLOs and RUM operation SLOs. Technical health is separate from journey conversion and user counts. A `No Data` status doesn't mean there are zero users or that RUM or test data is missing. To get detailed signal information, use the get journey endpoint.

```sql
SELECT
id,
attributes,
type
FROM datadog.digital_experience.dem_journeys
WHERE query = '{{ query }}'
AND page[offset] = '{{ page[offset] }}'
AND page[limit] = '{{ page[limit] }}'
AND creator = '{{ creator }}'
AND team = '{{ team }}'
AND app_id = '{{ app_id }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_journey"
    values={[
        { label: 'create_journey', value: 'create_journey' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_journey">

Create a DEM journey.

```sql
INSERT INTO datadog.digital_experience.dem_journeys (
data
)
SELECT 
'{{ data }}' /* required */
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: dem_journeys
  props:
    - name: data
      description: |
        Data object for a DEM journey create or update request.
      value:
        attributes:
          description: "{{ description }}"
          journey_rum:
            filter: "{{ filter }}"
            rum_steps:
              - nodes: "{{ nodes }}"
                type: "{{ type }}"
            variants:
              - filter: "{{ filter }}"
                id: "{{ id }}"
                name: "{{ name }}"
                rum_steps: "{{ rum_steps }}"
          name: "{{ name }}"
          tags:
            - "{{ tags }}"
          variants:
            - filter: "{{ filter }}"
              id: "{{ id }}"
              name: "{{ name }}"
              rum_steps: "{{ rum_steps }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_journey"
    values={[
        { label: 'update_journey', value: 'update_journey' }
    ]}
>
<TabItem value="update_journey">

Update an existing DEM journey by its ID.

```sql
REPLACE datadog.digital_experience.dem_journeys
SET 
data = '{{ data }}'
WHERE 
journey_id = '{{ journey_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_journey"
    values={[
        { label: 'delete_journey', value: 'delete_journey' }
    ]}
>
<TabItem value="delete_journey">

Delete a DEM journey by its ID.

```sql
DELETE FROM datadog.digital_experience.dem_journeys
WHERE journey_id = '{{ journey_id }}' --required
;
```
</TabItem>
</Tabs>
