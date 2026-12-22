--- 
title: event_pipelines
hide_title: false
hide_table_of_contents: false
keywords:
  - event_pipelines
  - service_management
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the event_pipelines resource in the datadog service_management service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>event_pipelines</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="event_pipelines" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.service_management.event_pipelines" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_event_pipeline"
    values={[
        { label: 'get_event_pipeline', value: 'get_event_pipeline' },
        { label: 'list_event_pipelines', value: 'list_event_pipelines' }
    ]}
>
<TabItem value="get_event_pipeline">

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
    <td>The ID of the event pipeline. (example: Pt1fhF71dcYQo9kGyhGPnw)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an event pipeline.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the resource. The value should always be `event_pipeline`. (event_pipeline) (default: event_pipeline, example: event_pipeline)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_event_pipelines">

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
    <td>The ID of the event pipeline. (example: Pt1fhF71dcYQo9kGyhGPnw)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an event pipeline.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the resource. The value should always be `event_pipeline`. (event_pipeline) (default: event_pipeline, example: event_pipeline)</td>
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
    <td><a href="#get_event_pipeline"><CopyableCode code="get_event_pipeline" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-pipeline_id"><code>pipeline_id</code></a></td>
    <td></td>
    <td>Get an event pipeline of your organization, with its processors.</td>
</tr>
<tr>
    <td><a href="#list_event_pipelines"><CopyableCode code="list_event_pipelines" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Get every event pipeline of your organization, in processing order.&lt;br /&gt;The list includes read-only integration pipelines.</td>
</tr>
<tr>
    <td><a href="#create_event_pipeline"><CopyableCode code="create_event_pipeline" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create an event pipeline, with its processors, at the end of the pipeline order.&lt;br /&gt;The `events_write_pipelines` permission also grants writing the pipeline's processors.</td>
</tr>
<tr>
    <td><a href="#update_event_pipeline"><CopyableCode code="update_event_pipeline" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-pipeline_id"><code>pipeline_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Replace an event pipeline, including its full ordered list of processors.&lt;br /&gt;Any omitted optional attribute is reset, and omitting `processors` removes every processor.&lt;br /&gt;The `events_write_pipelines` permission also grants writing the pipeline's processors.&lt;br /&gt;Updating a read-only integration pipeline returns 403.</td>
</tr>
<tr>
    <td><a href="#delete_event_pipeline"><CopyableCode code="delete_event_pipeline" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-pipeline_id"><code>pipeline_id</code></a></td>
    <td></td>
    <td>Delete an event pipeline and its processors. Deleting a read-only integration pipeline returns 403.</td>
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
<tr id="parameter-pipeline_id">
    <td><CopyableCode code="pipeline_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the event pipeline. (example: Pt1fhF71dcYQo9kGyhGPnw)</td>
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
    defaultValue="get_event_pipeline"
    values={[
        { label: 'get_event_pipeline', value: 'get_event_pipeline' },
        { label: 'list_event_pipelines', value: 'list_event_pipelines' }
    ]}
>
<TabItem value="get_event_pipeline">

Get an event pipeline of your organization, with its processors.

```sql
SELECT
id,
attributes,
type
FROM datadog.service_management.event_pipelines
WHERE pipeline_id = '{{ pipeline_id }}' -- required
;
```
</TabItem>
<TabItem value="list_event_pipelines">

Get every event pipeline of your organization, in processing order.&lt;br /&gt;The list includes read-only integration pipelines.

```sql
SELECT
id,
attributes,
type
FROM datadog.service_management.event_pipelines
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_event_pipeline"
    values={[
        { label: 'create_event_pipeline', value: 'create_event_pipeline' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_event_pipeline">

Create an event pipeline, with its processors, at the end of the pipeline order.&lt;br /&gt;The `events_write_pipelines` permission also grants writing the pipeline's processors.

```sql
INSERT INTO datadog.service_management.event_pipelines (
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
- name: event_pipelines
  props:
    - name: data
      description: |
        The event pipeline to create.
      value:
        attributes:
          description: "{{ description }}"
          filter:
            query: "{{ query }}"
          is_enabled: {{ is_enabled }}
          name: "{{ name }}"
          processors:
            - is_enabled: {{ is_enabled }}
              name: "{{ name }}"
              overwrite_existing: {{ overwrite_existing }}
              sources: "{{ sources }}"
              type: "{{ type }}"
              expression: "{{ expression }}"
              is_replace_missing: {{ is_replace_missing }}
              target: "{{ target }}"
              override_on_conflict: {{ override_on_conflict }}
              preserve_source: {{ preserve_source }}
              source_type: "{{ source_type }}"
              target_format: "{{ target_format }}"
              target_type: "{{ target_type }}"
              categories: "{{ categories }}"
              grok:
                match_rules: "{{ match_rules }}"
                support_rules: "{{ support_rules }}"
              samples: "{{ samples }}"
              source: "{{ source }}"
              default_lookup: "{{ default_lookup }}"
              lookup_table: "{{ lookup_table }}"
              lookup_enrichment_table: "{{ lookup_enrichment_table }}"
              template: "{{ template }}"
              script: "{{ script }}"
          tags:
            - "{{ tags }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_event_pipeline"
    values={[
        { label: 'update_event_pipeline', value: 'update_event_pipeline' }
    ]}
>
<TabItem value="update_event_pipeline">

Replace an event pipeline, including its full ordered list of processors.&lt;br /&gt;Any omitted optional attribute is reset, and omitting `processors` removes every processor.&lt;br /&gt;The `events_write_pipelines` permission also grants writing the pipeline's processors.&lt;br /&gt;Updating a read-only integration pipeline returns 403.

```sql
REPLACE datadog.service_management.event_pipelines
SET 
data = '{{ data }}'
WHERE 
pipeline_id = '{{ pipeline_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_event_pipeline"
    values={[
        { label: 'delete_event_pipeline', value: 'delete_event_pipeline' }
    ]}
>
<TabItem value="delete_event_pipeline">

Delete an event pipeline and its processors. Deleting a read-only integration pipeline returns 403.

```sql
DELETE FROM datadog.service_management.event_pipelines
WHERE pipeline_id = '{{ pipeline_id }}' --required
;
```
</TabItem>
</Tabs>
