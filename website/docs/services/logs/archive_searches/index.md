--- 
title: archive_searches
hide_title: false
hide_table_of_contents: false
keywords:
  - archive_searches
  - logs
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the archive_searches resource in the datadog logs service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>archive_searches</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="archive_searches" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.logs.archive_searches" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_archive_search"
    values={[
        { label: 'get_archive_search', value: 'get_archive_search' },
        { label: 'list_archive_searches', value: 'list_archive_searches' }
    ]}
>
<TabItem value="get_archive_search">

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
    <td>Unique identifier of the Archive Search. (example: nv2eu4srgyzdkulggjzg2zkmmzifa2rum5iq)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an Archive Search.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Archive Search resource type. (archive_search) (default: archive_search, example: archive_search)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_archive_searches">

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
    <td>Unique identifier of the Archive Search. (example: nv2eu4srgyzdkulggjzg2zkmmzifa2rum5iq)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of an Archive Search.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Archive Search resource type. (archive_search) (default: archive_search, example: archive_search)</td>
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
    <td><a href="#get_archive_search"><CopyableCode code="get_archive_search" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-archive_search_id"><code>archive_search_id</code></a></td>
    <td></td>
    <td>Get a single Archive Search, including its status and the amount of archive data scanned when the search finishes.</td>
</tr>
<tr>
    <td><a href="#list_archive_searches"><CopyableCode code="list_archive_searches" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List the organization's Archive Searches that haven't expired, up to 5,000. When more&lt;br /&gt;exist, `meta.truncated` is `true`.</td>
</tr>
<tr>
    <td><a href="#create_archive_search"><CopyableCode code="create_archive_search" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Start a search over the logs stored in an archive.&lt;br /&gt;&lt;br /&gt;Without a `rehydration` object, the search only scans the archive and reports how much data&lt;br /&gt;matched. With one, the matched logs are also indexed into a retained historical view, which&lt;br /&gt;requires the `logs_write_historical_view` permission.&lt;br /&gt;&lt;br /&gt;The public API does not provide a scan-size estimate before creating an Archive Search.&lt;br /&gt;After the search completes, use the &#91;Get an Archive Search&#93;&#91;1&#93;&lt;br /&gt;endpoint to retrieve the final `bytes_scanned` and `events_scanned` totals, which report the actual data scanned.&lt;br /&gt;&lt;br /&gt;&#91;1&#93;: https:​//docs.datadoghq.com/api/latest/logs-archive-searches/get-an-archive-search/</td>
</tr>
<tr>
    <td><a href="#rehydrate_archive_search"><CopyableCode code="rehydrate_archive_search" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-archive_search_id"><code>archive_search_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Turn a plain Archive Search into a Search & Rehydration by indexing the matched logs into a&lt;br /&gt;retained historical view. Rehydration is the only thing this endpoint can change, and it only&lt;br /&gt;applies to a search that has already finished scanning.</td>
</tr>
<tr>
    <td><a href="#cancel_archive_search"><CopyableCode code="cancel_archive_search" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-archive_search_id"><code>archive_search_id</code></a></td>
    <td></td>
    <td>Cancel a running Archive Search. Cancelling an Archive Search that has already finished is a&lt;br /&gt;no-op: it returns the resource unchanged instead of returning an error.</td>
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
<tr id="parameter-archive_search_id">
    <td><CopyableCode code="archive_search_id" /></td>
    <td><code>string</code></td>
    <td>Unique identifier of the Archive Search. (example: nv2eu4srgyzdkulggjzg2zkmmzifa2rum5iq)</td>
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
    defaultValue="get_archive_search"
    values={[
        { label: 'get_archive_search', value: 'get_archive_search' },
        { label: 'list_archive_searches', value: 'list_archive_searches' }
    ]}
>
<TabItem value="get_archive_search">

Get a single Archive Search, including its status and the amount of archive data scanned when the search finishes.

```sql
SELECT
id,
attributes,
type
FROM datadog.logs.archive_searches
WHERE archive_search_id = '{{ archive_search_id }}' -- required
;
```
</TabItem>
<TabItem value="list_archive_searches">

List the organization's Archive Searches that haven't expired, up to 5,000. When more&lt;br /&gt;exist, `meta.truncated` is `true`.

```sql
SELECT
id,
attributes,
type
FROM datadog.logs.archive_searches
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_archive_search"
    values={[
        { label: 'create_archive_search', value: 'create_archive_search' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_archive_search">

Start a search over the logs stored in an archive.&lt;br /&gt;&lt;br /&gt;Without a `rehydration` object, the search only scans the archive and reports how much data&lt;br /&gt;matched. With one, the matched logs are also indexed into a retained historical view, which&lt;br /&gt;requires the `logs_write_historical_view` permission.&lt;br /&gt;&lt;br /&gt;The public API does not provide a scan-size estimate before creating an Archive Search.&lt;br /&gt;After the search completes, use the &#91;Get an Archive Search&#93;&#91;1&#93;&lt;br /&gt;endpoint to retrieve the final `bytes_scanned` and `events_scanned` totals, which report the actual data scanned.&lt;br /&gt;&lt;br /&gt;&#91;1&#93;: https:​//docs.datadoghq.com/api/latest/logs-archive-searches/get-an-archive-search/

```sql
INSERT INTO datadog.logs.archive_searches (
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
- name: archive_searches
  props:
    - name: data
      description: |
        Archive Search object to create.
      value:
        attributes:
          archive_id: "{{ archive_id }}"
          description: "{{ description }}"
          from: "{{ from }}"
          name: "{{ name }}"
          query: "{{ query }}"
          rehydration:
            max_rehydrated_events: {{ max_rehydrated_events }}
            retention_days: {{ retention_days }}
            tier: "{{ tier }}"
          to: "{{ to }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="rehydrate_archive_search"
    values={[
        { label: 'rehydrate_archive_search', value: 'rehydrate_archive_search' }
    ]}
>
<TabItem value="rehydrate_archive_search">

Turn a plain Archive Search into a Search & Rehydration by indexing the matched logs into a&lt;br /&gt;retained historical view. Rehydration is the only thing this endpoint can change, and it only&lt;br /&gt;applies to a search that has already finished scanning.

```sql
UPDATE datadog.logs.archive_searches
SET 
data = '{{ data }}'
WHERE 
archive_search_id = '{{ archive_search_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="cancel_archive_search"
    values={[
        { label: 'cancel_archive_search', value: 'cancel_archive_search' }
    ]}
>
<TabItem value="cancel_archive_search">

Cancel a running Archive Search. Cancelling an Archive Search that has already finished is a&lt;br /&gt;no-op: it returns the resource unchanged instead of returning an error.

```sql
EXEC datadog.logs.archive_searches.cancel_archive_search 
@archive_search_id='{{ archive_search_id }}' --required 
;
```
</TabItem>
</Tabs>
