--- 
title: ci_app_pipeline_events
hide_title: false
hide_table_of_contents: false
keywords:
  - ci_app_pipeline_events
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ci_app_pipeline_events resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>ci_app_pipeline_events</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ci_app_pipeline_events" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.ci_app_pipeline_events" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_ciapp_pipeline_events"
    values={[
        { label: 'list_ciapp_pipeline_events', value: 'list_ciapp_pipeline_events' }
    ]}
>
<TabItem value="list_ciapp_pipeline_events">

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
    <td>Unique ID of the event. (example: AAAAAWgN8Xwgr1vKDQAAAABBV2dOOFh3ZzZobm1mWXJFYTR0OA)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>JSON object containing all event attributes and their associated values.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the event. (cipipeline) (example: cipipeline)</td>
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
    <td><a href="#list_ciapp_pipeline_events"><CopyableCode code="list_ciapp_pipeline_events" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[query]"><code>filter[query]</code></a>, <a href="#parameter-filter[from]"><code>filter[from]</code></a>, <a href="#parameter-filter[to]"><code>filter[to]</code></a>, <a href="#parameter-sort"><code>sort</code></a>, <a href="#parameter-page[cursor]"><code>page[cursor]</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a></td>
    <td>List endpoint returns CI Visibility pipeline events that match a &#91;search query&#93;(https:​//docs.datadoghq.com/continuous_integration/explorer/search_syntax/).&lt;br /&gt;&#91;Results are paginated similarly to logs&#93;(https:​//docs.datadoghq.com/logs/guide/collect-multiple-logs-with-pagination).&lt;br /&gt;&lt;br /&gt;Use this endpoint to see your latest pipeline events.</td>
</tr>
<tr>
    <td><a href="#create_ciapp_pipeline_event"><CopyableCode code="create_ciapp_pipeline_event" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td></td>
    <td></td>
    <td>Send your pipeline event to your Datadog platform over HTTP. For details about how pipeline executions are modeled and what execution types we support, see &#91;Pipeline Data Model And Execution Types&#93;(https:​//docs.datadoghq.com/continuous_integration/guides/pipeline_data_model/).&lt;br /&gt;&lt;br /&gt;Multiple events can be sent in an array (up to 1000).&lt;br /&gt;&lt;br /&gt;Pipeline events can be submitted with a timestamp that is up to 18 hours in the past.&lt;br /&gt;The duration between the event start and end times cannot exceed 1 year.</td>
</tr>
<tr>
    <td><a href="#aggregate_ciapp_pipeline_events"><CopyableCode code="aggregate_ciapp_pipeline_events" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td></td>
    <td></td>
    <td>Use this API endpoint to aggregate CI Visibility pipeline events into buckets of computed metrics and timeseries.</td>
</tr>
<tr>
    <td><a href="#search_ciapp_pipeline_events"><CopyableCode code="search_ciapp_pipeline_events" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td></td>
    <td></td>
    <td>List endpoint returns CI Visibility pipeline events that match a &#91;search query&#93;(https:​//docs.datadoghq.com/continuous_integration/explorer/search_syntax/).&lt;br /&gt;&#91;Results are paginated similarly to logs&#93;(https:​//docs.datadoghq.com/logs/guide/collect-multiple-logs-with-pagination).&lt;br /&gt;&lt;br /&gt;Use this endpoint to build complex events filtering and search.</td>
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
<tr id="parameter-filter[from]">
    <td><CopyableCode code="filter[from]" /></td>
    <td><code>string (date-time)</code></td>
    <td>Minimum timestamp for requested events. (example: 2019-01-02T09:42:36.320Z)</td>
</tr>
<tr id="parameter-filter[query]">
    <td><CopyableCode code="filter[query]" /></td>
    <td><code>string</code></td>
    <td>Search query following log syntax. (example: @ci.provider.name:github @ci.pipeline.name:Pull Request Labeler)</td>
</tr>
<tr id="parameter-filter[to]">
    <td><CopyableCode code="filter[to]" /></td>
    <td><code>string (date-time)</code></td>
    <td>Maximum timestamp for requested events. (example: 2019-01-03T09:42:36.320Z)</td>
</tr>
<tr id="parameter-page[cursor]">
    <td><CopyableCode code="page[cursor]" /></td>
    <td><code>string</code></td>
    <td>List following results with a cursor provided in the previous query. (example: eyJzdGFydEF0IjoiQVFBQUFYS2tMS3pPbm40NGV3QUFBQUJCV0V0clRFdDZVbG8zY3pCRmNsbHJiVmxDWlEifQ==)</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int32)</code></td>
    <td>Maximum number of events in the response. (example: 25)</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Order of events in results.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_ciapp_pipeline_events"
    values={[
        { label: 'list_ciapp_pipeline_events', value: 'list_ciapp_pipeline_events' }
    ]}
>
<TabItem value="list_ciapp_pipeline_events">

List endpoint returns CI Visibility pipeline events that match a &#91;search query&#93;(https:​//docs.datadoghq.com/continuous_integration/explorer/search_syntax/).&lt;br /&gt;&#91;Results are paginated similarly to logs&#93;(https:​//docs.datadoghq.com/logs/guide/collect-multiple-logs-with-pagination).&lt;br /&gt;&lt;br /&gt;Use this endpoint to see your latest pipeline events.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.ci_app_pipeline_events
WHERE filter[query] = '{{ filter[query] }}'
AND filter[from] = '{{ filter[from] }}'
AND filter[to] = '{{ filter[to] }}'
AND sort = '{{ sort }}'
AND page[cursor] = '{{ page[cursor] }}'
AND page[limit] = '{{ page[limit] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_ciapp_pipeline_event"
    values={[
        { label: 'create_ciapp_pipeline_event', value: 'create_ciapp_pipeline_event' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_ciapp_pipeline_event">

Send your pipeline event to your Datadog platform over HTTP. For details about how pipeline executions are modeled and what execution types we support, see &#91;Pipeline Data Model And Execution Types&#93;(https:​//docs.datadoghq.com/continuous_integration/guides/pipeline_data_model/).&lt;br /&gt;&lt;br /&gt;Multiple events can be sent in an array (up to 1000).&lt;br /&gt;&lt;br /&gt;Pipeline events can be submitted with a timestamp that is up to 18 hours in the past.&lt;br /&gt;The duration between the event start and end times cannot exceed 1 year.

```sql
INSERT INTO datadog.software_delivery.ci_app_pipeline_events (
data
)
SELECT 
'{{ data }}'
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: ci_app_pipeline_events
  props:
    - name: data
      description: |
        Data of the pipeline events to create.
      value:
        attributes:
          env: "{{ env }}"
          provider_name: "{{ provider_name }}"
          resource:
            end: "{{ end }}"
            error:
              domain: "{{ domain }}"
              message: "{{ message }}"
              stack: "{{ stack }}"
              type: "{{ type }}"
            git:
              author_email: "{{ author_email }}"
              author_name: "{{ author_name }}"
              author_time: "{{ author_time }}"
              branch: "{{ branch }}"
              commit_time: "{{ commit_time }}"
              committer_email: "{{ committer_email }}"
              committer_name: "{{ committer_name }}"
              default_branch: "{{ default_branch }}"
              message: "{{ message }}"
              repository_url: "{{ repository_url }}"
              sha: "{{ sha }}"
              tag: "{{ tag }}"
            is_manual: {{ is_manual }}
            is_resumed: {{ is_resumed }}
            level: "{{ level }}"
            metrics:
              - "{{ metrics }}"
            name: "{{ name }}"
            node:
              hostname: "{{ hostname }}"
              labels:
                - "{{ labels }}"
              name: "{{ name }}"
              workspace: "{{ workspace }}"
            parameters: "{{ parameters }}"
            parent_pipeline:
              id: "{{ id }}"
              url: "{{ url }}"
            partial_retry: {{ partial_retry }}
            pipeline_id: "{{ pipeline_id }}"
            previous_attempt:
              id: "{{ id }}"
              url: "{{ url }}"
            queue_time: {{ queue_time }}
            start: "{{ start }}"
            status: "{{ status }}"
            tags:
              - "{{ tags }}"
            unique_id: "{{ unique_id }}"
            url: "{{ url }}"
            dependencies:
              - "{{ dependencies }}"
            id: "{{ id }}"
            pipeline_name: "{{ pipeline_name }}"
            pipeline_unique_id: "{{ pipeline_unique_id }}"
            stage_id: "{{ stage_id }}"
            stage_name: "{{ stage_name }}"
            job_id: "{{ job_id }}"
            job_name: "{{ job_name }}"
          service: "{{ service }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="aggregate_ciapp_pipeline_events"
    values={[
        { label: 'aggregate_ciapp_pipeline_events', value: 'aggregate_ciapp_pipeline_events' },
        { label: 'search_ciapp_pipeline_events', value: 'search_ciapp_pipeline_events' }
    ]}
>
<TabItem value="aggregate_ciapp_pipeline_events">

Use this API endpoint to aggregate CI Visibility pipeline events into buckets of computed metrics and timeseries.

```sql
EXEC datadog.software_delivery.ci_app_pipeline_events.aggregate_ciapp_pipeline_events 
@@json=
'{
"compute": "{{ compute }}", 
"filter": "{{ filter }}", 
"group_by": "{{ group_by }}", 
"options": "{{ options }}"
}'
;
```
</TabItem>
<TabItem value="search_ciapp_pipeline_events">

List endpoint returns CI Visibility pipeline events that match a &#91;search query&#93;(https:​//docs.datadoghq.com/continuous_integration/explorer/search_syntax/).&lt;br /&gt;&#91;Results are paginated similarly to logs&#93;(https:​//docs.datadoghq.com/logs/guide/collect-multiple-logs-with-pagination).&lt;br /&gt;&lt;br /&gt;Use this endpoint to build complex events filtering and search.

```sql
EXEC datadog.software_delivery.ci_app_pipeline_events.search_ciapp_pipeline_events 
@@json=
'{
"filter": "{{ filter }}", 
"options": "{{ options }}", 
"page": "{{ page }}", 
"sort": "{{ sort }}"
}'
;
```
</TabItem>
</Tabs>
