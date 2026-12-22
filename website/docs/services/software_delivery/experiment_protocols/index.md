--- 
title: experiment_protocols
hide_title: false
hide_table_of_contents: false
keywords:
  - experiment_protocols
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiment_protocols resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiment_protocols</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiment_protocols" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiment_protocols" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_experiment_protocol"
    values={[
        { label: 'get_experiment_protocol', value: 'get_experiment_protocol' },
        { label: 'list_experiment_protocols', value: 'list_experiment_protocols' }
    ]}
>
<TabItem value="get_experiment_protocol">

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
    <td>ID of the protocol. (example: 550e8400-e29b-41d4-a716-446655440000)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Settings and defaults supplied by the protocol.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Protocols resource type. (protocols) (default: protocols, example: protocols)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_experiment_protocols">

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
    <td>ID of the protocol. (example: 550e8400-e29b-41d4-a716-446655440000)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Summary of the protocol and its selected subject type and primary metric.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Protocols resource type. (protocols) (default: protocols, example: protocols)</td>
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
    <td><a href="#get_experiment_protocol"><CopyableCode code="get_experiment_protocol" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-protocol_id"><code>protocol_id</code></a></td>
    <td></td>
    <td>Get a draft, published, or archived experiment protocol by ID.</td>
</tr>
<tr>
    <td><a href="#list_experiment_protocols"><CopyableCode code="list_experiment_protocols" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[status]"><code>filter[status]</code></a>, <a href="#parameter-filter[primary_metric_id]"><code>filter[primary_metric_id]</code></a>, <a href="#parameter-filter[query]"><code>filter[query]</code></a>, <a href="#parameter-filter[subject_type_id]"><code>filter[subject_type_id]</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[offset]"><code>page[offset]</code></a>, <a href="#parameter-sort"><code>sort</code></a></td>
    <td>List draft, published, and archived experiment protocols. Omit filter&#91;status&#93; to return all statuses. Only published protocols can be used to create experiments.</td>
</tr>
<tr>
    <td><a href="#create_experiment_protocol"><CopyableCode code="create_experiment_protocol" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a draft protocol with a name and optional description and migration metadata. The organization's default subject type is selected. Use PATCH to configure the draft, then publish it before creating experiments from it.</td>
</tr>
<tr>
    <td><a href="#patch_experiment_protocol"><CopyableCode code="patch_experiment_protocol" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-protocol_id"><code>protocol_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update the supplied fields of a draft protocol. Published protocols accept only name, description, and migration_metadata changes through PATCH. Use PUT to replace their settings. Archived protocols cannot be edited.&lt;br /&gt;&lt;br /&gt;Omitted fields keep their current values, including fields inside analysis_plan, exposure_schedule, and enforcement. Arrays replace the stored arrays. Supported null values clear fields; see the request schema. Use primary_metric_id to select the primary metric and default_duration_days to set the experiment analysis duration. Nested metric is_primary and analysis_plan.target_duration_days fields are rejected.</td>
</tr>
<tr>
    <td><a href="#replace_experiment_protocol"><CopyableCode code="replace_experiment_protocol" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-protocol_id"><code>protocol_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td><a href="#parameter-expected_updated_at"><code>expected_updated_at</code></a></td>
    <td>Replace the template of a published protocol. Draft and archived protocols return 409. Send subject_type_id, all four required boolean settings, and metric_groups. Omitted optional template fields are cleared. Omitted enforcement keeps the existing locks.&lt;br /&gt;&lt;br /&gt;Use primary_metric_id to select the primary metric. Use default_duration_days to set target_duration_days on experiments created from the protocol. The nested metric is_primary and analysis_plan.target_duration_days fields are rejected. An unchanged GET response can be sent as the request body. Response-only fields are ignored.&lt;br /&gt;&lt;br /&gt;Independent configuration errors are returned together in the JSON:API errors array. Each error identifies the field in source.pointer. Earlier request and reference checks can stop on the first error. A failed request leaves the protocol unchanged. Changes apply to future experiments; existing experiments keep their settings.</td>
</tr>
<tr>
    <td><a href="#delete_experiment_protocol"><CopyableCode code="delete_experiment_protocol" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-protocol_id"><code>protocol_id</code></a></td>
    <td><a href="#parameter-expected_updated_at"><code>expected_updated_at</code></a></td>
    <td>Delete a protocol with no linked experiments. Draft, published, and archived protocols can be deleted. Returns 204 with no response body.</td>
</tr>
<tr>
    <td><a href="#archive_experiment_protocol"><CopyableCode code="archive_experiment_protocol" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-protocol_id"><code>protocol_id</code></a></td>
    <td><a href="#parameter-expected_updated_at"><code>expected_updated_at</code></a></td>
    <td>Archive a draft or published protocol. Archived protocols cannot be edited or used to create new experiments. Existing experiments keep their settings. Archiving an already archived protocol returns 409.</td>
</tr>
<tr>
    <td><a href="#publish_experiment_protocol"><CopyableCode code="publish_experiment_protocol" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-protocol_id"><code>protocol_id</code></a></td>
    <td></td>
    <td>Publish a valid draft protocol. The protocol must have a name and subject type. Supplied references and settings must be valid. An exposure schedule or targeting rules require an environment. Enabled limits require their values. Configurable template fields must have a value before they can be locked.&lt;br /&gt;&lt;br /&gt;Independent configuration errors are returned together in the JSON:API errors array with source.pointer values that identify the fields. Earlier request and reference checks can stop on the first error. A failed request leaves the protocol unchanged.</td>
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
<tr id="parameter-protocol_id">
    <td><CopyableCode code="protocol_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the protocol.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-expected_updated_at">
    <td><CopyableCode code="expected_updated_at" /></td>
    <td><code>string</code></td>
    <td>The updated_at value from the last read. Include the full timestamp, with fractional seconds. Returns 409 if another write changed the protocol. Omit to skip this check.</td>
</tr>
<tr id="parameter-filter[primary_metric_id]">
    <td><CopyableCode code="filter[primary_metric_id]" /></td>
    <td><code>string (uuid)</code></td>
    <td>Filter by the UUID of the primary metric in the protocol template.</td>
</tr>
<tr id="parameter-filter[query]">
    <td><CopyableCode code="filter[query]" /></td>
    <td><code>string</code></td>
    <td>Find protocols whose names contain the search text, regardless of case. Leading and trailing spaces are ignored. Blank values apply no filter. The maximum length is 1024 UTF-8 bytes.</td>
</tr>
<tr id="parameter-filter[status]">
    <td><CopyableCode code="filter[status]" /></td>
    <td><code>array</code></td>
    <td>Filter by protocol status. Repeat this parameter to select more than one status.</td>
</tr>
<tr id="parameter-filter[subject_type_id]">
    <td><CopyableCode code="filter[subject_type_id]" /></td>
    <td><code>string (uuid)</code></td>
    <td>Filter by the UUID of the subject type in the protocol template.</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of results per page. The default is 25. Values above 50 are reduced to 50.</td>
</tr>
<tr id="parameter-page[offset]">
    <td><CopyableCode code="page[offset]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of results to skip before returning this page.</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort by `name`, `subject_type_name`, `primary_metric_name`, or `updated_at`. Prefix with `-` for descending order. The default is `-updated_at`.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_experiment_protocol"
    values={[
        { label: 'get_experiment_protocol', value: 'get_experiment_protocol' },
        { label: 'list_experiment_protocols', value: 'list_experiment_protocols' }
    ]}
>
<TabItem value="get_experiment_protocol">

Get a draft, published, or archived experiment protocol by ID.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_protocols
WHERE protocol_id = '{{ protocol_id }}' -- required
;
```
</TabItem>
<TabItem value="list_experiment_protocols">

List draft, published, and archived experiment protocols. Omit filter[status] to return all statuses. Only published protocols can be used to create experiments.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_protocols
WHERE filter[status] = '{{ filter[status] }}'
AND filter[primary_metric_id] = '{{ filter[primary_metric_id] }}'
AND filter[query] = '{{ filter[query] }}'
AND filter[subject_type_id] = '{{ filter[subject_type_id] }}'
AND page[limit] = '{{ page[limit] }}'
AND page[offset] = '{{ page[offset] }}'
AND sort = '{{ sort }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_experiment_protocol"
    values={[
        { label: 'create_experiment_protocol', value: 'create_experiment_protocol' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_experiment_protocol">

Create a draft protocol with a name and optional description and migration metadata. The organization's default subject type is selected. Use PATCH to configure the draft, then publish it before creating experiments from it.

```sql
INSERT INTO datadog.software_delivery.experiment_protocols (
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
- name: experiment_protocols
  props:
    - name: data
      description: |
        JSON:API protocol request resource.
      value:
        attributes:
          description: "{{ description }}"
          migration_metadata: "{{ migration_metadata }}"
          name: "{{ name }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="patch_experiment_protocol"
    values={[
        { label: 'patch_experiment_protocol', value: 'patch_experiment_protocol' }
    ]}
>
<TabItem value="patch_experiment_protocol">

Update the supplied fields of a draft protocol. Published protocols accept only name, description, and migration_metadata changes through PATCH. Use PUT to replace their settings. Archived protocols cannot be edited.&lt;br /&gt;&lt;br /&gt;Omitted fields keep their current values, including fields inside analysis_plan, exposure_schedule, and enforcement. Arrays replace the stored arrays. Supported null values clear fields; see the request schema. Use primary_metric_id to select the primary metric and default_duration_days to set the experiment analysis duration. Nested metric is_primary and analysis_plan.target_duration_days fields are rejected.

```sql
UPDATE datadog.software_delivery.experiment_protocols
SET 
data = '{{ data }}'
WHERE 
protocol_id = '{{ protocol_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="replace_experiment_protocol"
    values={[
        { label: 'replace_experiment_protocol', value: 'replace_experiment_protocol' }
    ]}
>
<TabItem value="replace_experiment_protocol">

Replace the template of a published protocol. Draft and archived protocols return 409. Send subject_type_id, all four required boolean settings, and metric_groups. Omitted optional template fields are cleared. Omitted enforcement keeps the existing locks.&lt;br /&gt;&lt;br /&gt;Use primary_metric_id to select the primary metric. Use default_duration_days to set target_duration_days on experiments created from the protocol. The nested metric is_primary and analysis_plan.target_duration_days fields are rejected. An unchanged GET response can be sent as the request body. Response-only fields are ignored.&lt;br /&gt;&lt;br /&gt;Independent configuration errors are returned together in the JSON:API errors array. Each error identifies the field in source.pointer. Earlier request and reference checks can stop on the first error. A failed request leaves the protocol unchanged. Changes apply to future experiments; existing experiments keep their settings.

```sql
REPLACE datadog.software_delivery.experiment_protocols
SET 
data = '{{ data }}'
WHERE 
protocol_id = '{{ protocol_id }}' --required
AND data = '{{ data }}' --required
AND expected_updated_at = '{{ expected_updated_at}}'
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_experiment_protocol"
    values={[
        { label: 'delete_experiment_protocol', value: 'delete_experiment_protocol' }
    ]}
>
<TabItem value="delete_experiment_protocol">

Delete a protocol with no linked experiments. Draft, published, and archived protocols can be deleted. Returns 204 with no response body.

```sql
DELETE FROM datadog.software_delivery.experiment_protocols
WHERE protocol_id = '{{ protocol_id }}' --required
AND expected_updated_at = '{{ expected_updated_at }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="archive_experiment_protocol"
    values={[
        { label: 'archive_experiment_protocol', value: 'archive_experiment_protocol' },
        { label: 'publish_experiment_protocol', value: 'publish_experiment_protocol' }
    ]}
>
<TabItem value="archive_experiment_protocol">

Archive a draft or published protocol. Archived protocols cannot be edited or used to create new experiments. Existing experiments keep their settings. Archiving an already archived protocol returns 409.

```sql
EXEC datadog.software_delivery.experiment_protocols.archive_experiment_protocol 
@protocol_id='{{ protocol_id }}' --required, 
@expected_updated_at='{{ expected_updated_at }}'
;
```
</TabItem>
<TabItem value="publish_experiment_protocol">

Publish a valid draft protocol. The protocol must have a name and subject type. Supplied references and settings must be valid. An exposure schedule or targeting rules require an environment. Enabled limits require their values. Configurable template fields must have a value before they can be locked.&lt;br /&gt;&lt;br /&gt;Independent configuration errors are returned together in the JSON:API errors array with source.pointer values that identify the fields. Earlier request and reference checks can stop on the first error. A failed request leaves the protocol unchanged.

```sql
EXEC datadog.software_delivery.experiment_protocols.publish_experiment_protocol 
@protocol_id='{{ protocol_id }}' --required 
;
```
</TabItem>
</Tabs>
