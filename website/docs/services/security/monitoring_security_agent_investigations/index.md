--- 
title: monitoring_security_agent_investigations
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_security_agent_investigations
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_security_agent_investigations resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_security_agent_investigations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_security_agent_investigations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_security_agent_investigations" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_security_agent_investigation"
    values={[
        { label: 'get_security_agent_investigation', value: 'get_security_agent_investigation' },
        { label: 'list_security_agent_investigations', value: 'list_security_agent_investigations' }
    ]}
>
<TabItem value="get_security_agent_investigation">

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
    <td>The ID of the investigation. (example: 7f3c9a2e-5d14-4e8b-9c61-2a0b4f8d1e53)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an investigation. When `fields&#91;investigations&#93;` is set, only listed attributes are returned. Attributes the investigation doesn't have yet are absent.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the investigation resource. (investigations) (default: investigations, example: investigations)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_security_agent_investigations">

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
    <td>The ID of the investigation. (example: 7f3c9a2e-5d14-4e8b-9c61-2a0b4f8d1e53)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an investigation in a list. To get an investigation's full content, use the get investigation endpoint.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of the investigation resource. (investigations) (default: investigations, example: investigations)</td>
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
    <td><a href="#get_security_agent_investigation"><CopyableCode code="get_security_agent_investigation" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-investigation_id"><code>investigation_id</code></a></td>
    <td><a href="#parameter-fields[investigations]"><code>fields[investigations]</code></a></td>
    <td>Get a Bits Security Analyst investigation by its ID, with its verdict, conclusion, evidence, steps, and&lt;br /&gt;response suggestions. To also get the full reasoning behind the verdict, the analysis of each step, the&lt;br /&gt;process trees, or the context knowledge the verdict used, request `verdict_reasoning`, `step_details`,&lt;br /&gt;`process_lineage`, or `context_knowledge` in `fields&#91;investigations&#93;`. While the investigation is running,&lt;br /&gt;the response has a `Retry-After` header.</td>
</tr>
<tr>
    <td><a href="#list_security_agent_investigations"><CopyableCode code="list_security_agent_investigations" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[signal_id]"><code>filter[signal_id]</code></a>, <a href="#parameter-filter[title]"><code>filter[title]</code></a>, <a href="#parameter-filter[from]"><code>filter[from]</code></a>, <a href="#parameter-filter[to]"><code>filter[to]</code></a>, <a href="#parameter-filter[verdict]"><code>filter[verdict]</code></a>, <a href="#parameter-filter[state]"><code>filter[state]</code></a>, <a href="#parameter-filter[rule_id]"><code>filter[rule_id]</code></a>, <a href="#parameter-filter[rule_type]"><code>filter[rule_type]</code></a>, <a href="#parameter-filter[signal_severity]"><code>filter[signal_severity]</code></a>, <a href="#parameter-filter[signal_source]"><code>filter[signal_source]</code></a>, <a href="#parameter-filter[tags]"><code>filter[tags]</code></a>, <a href="#parameter-filter[entity]"><code>filter[entity]</code></a>, <a href="#parameter-sort"><code>sort</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a>, <a href="#parameter-page[size]"><code>page[size]</code></a></td>
    <td>List Bits Security Analyst investigations.&lt;br /&gt;&lt;br /&gt;Without `filter&#91;signal_id&#93;`, returns the latest investigation of each signal, filtered, sorted, and paginated.&lt;br /&gt;With `filter&#91;signal_id&#93;`, returns every investigation of that signal, newest first. When the signal has no&lt;br /&gt;investigation, the first page carries `meta.reason`, which says why.</td>
</tr>
<tr>
    <td><a href="#create_security_agent_investigation"><CopyableCode code="create_security_agent_investigation" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Start a Bits Security Analyst investigation of a signal, or get its investigation if it already has one.&lt;br /&gt;&lt;br /&gt;If the signal already has an investigation, in any state, the response has its latest investigation.&lt;br /&gt;Otherwise, an investigation starts, and the response has the new investigation in the `investigating` state.&lt;br /&gt;Set `rerun` to `true` to start a new investigation of a signal that already has one. If the signal's&lt;br /&gt;investigation is still running, the response has that investigation, and no new one starts.&lt;br /&gt;While the investigation is `investigating`, the response has a `Retry-After` header.&lt;br /&gt;The investigation is available right away from `GET /api/v2/security_monitoring/security_agent/investigations/&#123;investigation_id&#125;`.&lt;br /&gt;&lt;br /&gt;The response doesn't have the investigation's content: `conclusion`, `signal`, `key_entities`, `key_evidence`,&lt;br /&gt;`steps`, and `response_suggestions`. To get these attributes, get the investigation by its ID.&lt;br /&gt;&lt;br /&gt;This endpoint is rate limited to 30 requests per minute per organization. Every investigation it starts,&lt;br /&gt;including a rerun, counts toward the organization's monthly investigation limit. Starting an investigation&lt;br /&gt;returns `429` with the code `monthly_limit_reached` after the organization reaches that limit.</td>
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
<tr id="parameter-investigation_id">
    <td><CopyableCode code="investigation_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the investigation, as returned by the list. (example: 7f3c9a2e-5d14-4e8b-9c61-2a0b4f8d1e53)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-fields[investigations]">
    <td><CopyableCode code="fields[investigations]" /></td>
    <td><code>array</code></td>
    <td>Attributes to return, comma-separated. Defaults to every attribute except `verdict_reasoning`, `step_details`, `process_lineage`, and `context_knowledge`, which are only returned when requested. (example: &#91;state, verdict, conclusion&#93;)</td>
</tr>
<tr id="parameter-filter[entity]">
    <td><CopyableCode code="filter[entity]" /></td>
    <td><code>string</code></td>
    <td>Only investigations whose signal has all of these entities. Write each entity as `attribute:value`, matching the values returned by the count endpoint with `field=entity`. Comma-separated values; an investigation must have every one of them. (example: @usr.id:jane.doe)</td>
</tr>
<tr id="parameter-filter[from]">
    <td><CopyableCode code="filter[from]" /></td>
    <td><code>string</code></td>
    <td>Only investigations last updated at or after this time, as RFC 3339 or milliseconds since the epoch. (example: 2026-10-01T00:00:00Z)</td>
</tr>
<tr id="parameter-filter[rule_id]">
    <td><CopyableCode code="filter[rule_id]" /></td>
    <td><code>string</code></td>
    <td>Only investigations of signals from one of these detection rule IDs. Comma-separated values; an investigation matches any of them. (example: abc-def-ghi)</td>
</tr>
<tr id="parameter-filter[rule_type]">
    <td><CopyableCode code="filter[rule_type]" /></td>
    <td><code>string</code></td>
    <td>Only investigations of signals from detection rules of one of these types, as returned by the count with `field=rule_type`. Comma-separated values; an investigation matches any of them. (example: log_detection)</td>
</tr>
<tr id="parameter-filter[signal_id]">
    <td><CopyableCode code="filter[signal_id]" /></td>
    <td><code>string</code></td>
    <td>List every investigation of this signal, newest first. Accepts the signal ID in its V1 form, which starts with `AQ`, or in its longer V3 form, which starts with `Aw`. Investigations carry the V1 form, so their `signal_id` can differ from the ID you pass. Can't be combined with other filters or with `sort`. (example: AQAAAaGNHjq4XzqcIQAAAABBWm8xY0wybUFBQmNYSjl1QUFBQUFBQUE)</td>
</tr>
<tr id="parameter-filter[signal_severity]">
    <td><CopyableCode code="filter[signal_severity]" /></td>
    <td><code>string</code></td>
    <td>Only investigations of signals with one of these severities: `info`, `low`, `medium`, `high`, or `critical`. Comma-separated values; an investigation matches any of them. (example: high,critical)</td>
</tr>
<tr id="parameter-filter[signal_source]">
    <td><CopyableCode code="filter[signal_source]" /></td>
    <td><code>string</code></td>
    <td>Only investigations of signals from one of these sources, as returned by the count with `field=signal_source`. Comma-separated values; an investigation matches any of them. (example: okta)</td>
</tr>
<tr id="parameter-filter[state]">
    <td><CopyableCode code="filter[state]" /></td>
    <td><code>string</code></td>
    <td>Only investigations in one of these states: `investigating` or `completed`. Investigations reported as `failed` match `investigating`. Comma-separated values; an investigation matches any of them. (example: completed)</td>
</tr>
<tr id="parameter-filter[tags]">
    <td><CopyableCode code="filter[tags]" /></td>
    <td><code>string</code></td>
    <td>Only investigations whose signal has all of these tags, written `key:value`. Comma-separated values; an investigation must have every one of them. (example: env:prod)</td>
</tr>
<tr id="parameter-filter[title]">
    <td><CopyableCode code="filter[title]" /></td>
    <td><code>string</code></td>
    <td>Only investigations whose signal title contains this text, case-insensitive. (example: login)</td>
</tr>
<tr id="parameter-filter[to]">
    <td><CopyableCode code="filter[to]" /></td>
    <td><code>string</code></td>
    <td>Only investigations last updated at or before this time, as RFC 3339 or milliseconds since the epoch. (example: 2026-10-31T00:00:00Z)</td>
</tr>
<tr id="parameter-filter[verdict]">
    <td><CopyableCode code="filter[verdict]" /></td>
    <td><code>string</code></td>
    <td>Only investigations with one of these verdicts: `benign`, `suspicious`, or `malicious`. Comma-separated values; an investigation matches any of them. (example: suspicious,malicious)</td>
</tr>
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Page number, starting at 1. (example: 1)</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of investigations per page. (example: 25)</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort field, prefixed with `-` for descending: `updated_at`, `severity`, `verdict`, `rule_id`, or `signal_title`. Defaults to `-updated_at`. `verdict` sorts by severity (`benign`, `suspicious`, `malicious`), so `-verdict` puts `malicious` first. (example: -updated_at)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_security_agent_investigation"
    values={[
        { label: 'get_security_agent_investigation', value: 'get_security_agent_investigation' },
        { label: 'list_security_agent_investigations', value: 'list_security_agent_investigations' }
    ]}
>
<TabItem value="get_security_agent_investigation">

Get a Bits Security Analyst investigation by its ID, with its verdict, conclusion, evidence, steps, and&lt;br /&gt;response suggestions. To also get the full reasoning behind the verdict, the analysis of each step, the&lt;br /&gt;process trees, or the context knowledge the verdict used, request `verdict_reasoning`, `step_details`,&lt;br /&gt;`process_lineage`, or `context_knowledge` in `fields&#91;investigations&#93;`. While the investigation is running,&lt;br /&gt;the response has a `Retry-After` header.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_security_agent_investigations
WHERE investigation_id = '{{ investigation_id }}' -- required
AND fields[investigations] = '{{ fields[investigations] }}'
;
```
</TabItem>
<TabItem value="list_security_agent_investigations">

List Bits Security Analyst investigations.&lt;br /&gt;&lt;br /&gt;Without `filter&#91;signal_id&#93;`, returns the latest investigation of each signal, filtered, sorted, and paginated.&lt;br /&gt;With `filter&#91;signal_id&#93;`, returns every investigation of that signal, newest first. When the signal has no&lt;br /&gt;investigation, the first page carries `meta.reason`, which says why.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_security_agent_investigations
WHERE filter[signal_id] = '{{ filter[signal_id] }}'
AND filter[title] = '{{ filter[title] }}'
AND filter[from] = '{{ filter[from] }}'
AND filter[to] = '{{ filter[to] }}'
AND filter[verdict] = '{{ filter[verdict] }}'
AND filter[state] = '{{ filter[state] }}'
AND filter[rule_id] = '{{ filter[rule_id] }}'
AND filter[rule_type] = '{{ filter[rule_type] }}'
AND filter[signal_severity] = '{{ filter[signal_severity] }}'
AND filter[signal_source] = '{{ filter[signal_source] }}'
AND filter[tags] = '{{ filter[tags] }}'
AND filter[entity] = '{{ filter[entity] }}'
AND sort = '{{ sort }}'
AND page[number] = '{{ page[number] }}'
AND page[size] = '{{ page[size] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_security_agent_investigation"
    values={[
        { label: 'create_security_agent_investigation', value: 'create_security_agent_investigation' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_security_agent_investigation">

Start a Bits Security Analyst investigation of a signal, or get its investigation if it already has one.&lt;br /&gt;&lt;br /&gt;If the signal already has an investigation, in any state, the response has its latest investigation.&lt;br /&gt;Otherwise, an investigation starts, and the response has the new investigation in the `investigating` state.&lt;br /&gt;Set `rerun` to `true` to start a new investigation of a signal that already has one. If the signal's&lt;br /&gt;investigation is still running, the response has that investigation, and no new one starts.&lt;br /&gt;While the investigation is `investigating`, the response has a `Retry-After` header.&lt;br /&gt;The investigation is available right away from `GET /api/v2/security_monitoring/security_agent/investigations/&#123;investigation_id&#125;`.&lt;br /&gt;&lt;br /&gt;The response doesn't have the investigation's content: `conclusion`, `signal`, `key_entities`, `key_evidence`,&lt;br /&gt;`steps`, and `response_suggestions`. To get these attributes, get the investigation by its ID.&lt;br /&gt;&lt;br /&gt;This endpoint is rate limited to 30 requests per minute per organization. Every investigation it starts,&lt;br /&gt;including a rerun, counts toward the organization's monthly investigation limit. Starting an investigation&lt;br /&gt;returns `429` with the code `monthly_limit_reached` after the organization reaches that limit.

```sql
INSERT INTO datadog.security.monitoring_security_agent_investigations (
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
- name: monitoring_security_agent_investigations
  props:
    - name: data
      description: |
        The investigation to start.
      value:
        attributes:
          rerun: {{ rerun }}
          signal_id: "{{ signal_id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>
