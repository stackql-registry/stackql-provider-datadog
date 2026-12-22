--- 
title: monitoring_cloud_workload_security_agent_events
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_cloud_workload_security_agent_events
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_cloud_workload_security_agent_events resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_cloud_workload_security_agent_events</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_cloud_workload_security_agent_events" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_cloud_workload_security_agent_events" /></td></tr>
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
    <td><a href="#search_csmthreats_agent_events"><CopyableCode code="search_csmthreats_agent_events" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td></td>
    <td></td>
    <td>Search the events sent by the Workload Protection agent, as shown in the Agent Events explorer.&lt;br /&gt;Results are paginated &#91;similarly to logs&#93;&#91;1&#93;: pass `meta.page.after` from a response as `page.cursor`&lt;br /&gt;to get the next page.&lt;br /&gt;&lt;br /&gt;The query is always scoped to Workload Protection agent events. Internal agent events are excluded&lt;br /&gt;unless `filter.include_internal_events` is `true`. Results respect the caller's data access restrictions.&lt;br /&gt;&lt;br /&gt;&#91;1&#93;: https:​//docs.datadoghq.com/logs/guide/collect-multiple-logs-with-pagination</td>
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
    defaultValue="search_csmthreats_agent_events"
    values={[
        { label: 'search_csmthreats_agent_events', value: 'search_csmthreats_agent_events' }
    ]}
>
<TabItem value="search_csmthreats_agent_events">

Search the events sent by the Workload Protection agent, as shown in the Agent Events explorer.&lt;br /&gt;Results are paginated &#91;similarly to logs&#93;&#91;1&#93;: pass `meta.page.after` from a response as `page.cursor`&lt;br /&gt;to get the next page.&lt;br /&gt;&lt;br /&gt;The query is always scoped to Workload Protection agent events. Internal agent events are excluded&lt;br /&gt;unless `filter.include_internal_events` is `true`. Results respect the caller's data access restrictions.&lt;br /&gt;&lt;br /&gt;&#91;1&#93;: https:​//docs.datadoghq.com/logs/guide/collect-multiple-logs-with-pagination

```sql
EXEC datadog.security.monitoring_cloud_workload_security_agent_events.search_csmthreats_agent_events 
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
