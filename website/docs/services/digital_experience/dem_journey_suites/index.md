--- 
title: dem_journey_suites
hide_title: false
hide_table_of_contents: false
keywords:
  - dem_journey_suites
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the dem_journey_suites resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>dem_journey_suites</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="dem_journey_suites" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.dem_journey_suites" /></td></tr>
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
    <td><a href="#create_test_suite_for_journey"><CopyableCode code="create_test_suite_for_journey" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-public_journey_id"><code>public_journey_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Trigger test suite creation for a given DEM journey.</td>
</tr>
<tr>
    <td><a href="#batch_get_journeys_by_test_suite_ids"><CopyableCode code="batch_get_journeys_by_test_suite_ids" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Get the saved DEM journeys associated with the specified Synthetic test suite IDs. To find the journeys associated with a test, pass the IDs of the test suites that contain it. An association doesn't indicate exclusive coverage, a failed test run, or real user impact.</td>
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
<tr id="parameter-public_journey_id">
    <td><CopyableCode code="public_journey_id" /></td>
    <td><code>string</code></td>
    <td>The public identifier of the DEM journey for which to create a test suite. (example: journey-abc123)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="create_test_suite_for_journey"
    values={[
        { label: 'create_test_suite_for_journey', value: 'create_test_suite_for_journey' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_test_suite_for_journey">

Trigger test suite creation for a given DEM journey.

```sql
INSERT INTO datadog.digital_experience.dem_journey_suites (
data,
public_journey_id
)
SELECT 
'{{ data }}' /* required */,
'{{ public_journey_id }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: dem_journey_suites
  props:
    - name: public_journey_id
      value: "{{ public_journey_id }}"
      description: Required parameter for the dem_journey_suites resource.
    - name: data
      description: |
        Data object for a create test suite request.
      value:
        attributes:
          include_tests_from_journey_coverage: {{ include_tests_from_journey_coverage }}
          test_suite_name: "{{ test_suite_name }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="batch_get_journeys_by_test_suite_ids"
    values={[
        { label: 'batch_get_journeys_by_test_suite_ids', value: 'batch_get_journeys_by_test_suite_ids' }
    ]}
>
<TabItem value="batch_get_journeys_by_test_suite_ids">

Get the saved DEM journeys associated with the specified Synthetic test suite IDs. To find the journeys associated with a test, pass the IDs of the test suites that contain it. An association doesn't indicate exclusive coverage, a failed test run, or real user impact.

```sql
EXEC datadog.digital_experience.dem_journey_suites.batch_get_journeys_by_test_suite_ids 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
