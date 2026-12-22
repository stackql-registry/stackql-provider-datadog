--- 
title: sourcemap_contents
hide_title: false
hide_table_of_contents: false
keywords:
  - sourcemap_contents
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the sourcemap_contents resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>sourcemap_contents</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="sourcemap_contents" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.sourcemap_contents" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_sourcemaps"
    values={[
        { label: 'get_sourcemaps', value: 'get_sourcemaps' }
    ]}
>
<TabItem value="get_sourcemaps">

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
    <td>The unique identifier of the source map file, typically the path to the file. (example: path/to/sourcemap.js.map)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a JavaScript source map file.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The resource type for source map file objects. (sourcemap_files) (example: sourcemap_files)</td>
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
    <td><a href="#get_sourcemaps"><CopyableCode code="get_sourcemaps" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-debug_id"><code>debug_id</code></a>, <a href="#parameter-filename"><code>filename</code></a>, <a href="#parameter-service"><code>service</code></a>, <a href="#parameter-version"><code>version</code></a></td>
    <td>Retrieves the content of a specific JavaScript source map file. Provide either&lt;br /&gt;`debug_id` with a UUID, or all three of `filename`, `service`, and `version`.&lt;br /&gt;When `debug_id` is provided, filename, service, and version are not required&lt;br /&gt;and are ignored.&lt;br /&gt;&lt;br /&gt;**Examples:** the following commands use the US1 API host. Replace the host&lt;br /&gt;with the API host for your site, and the filename, service, version, and&lt;br /&gt;debug ID with values from your organization. Use `--get` so curl sends the&lt;br /&gt;parameters in the query string.&lt;br /&gt;&lt;br /&gt;**1. Retrieve a source map by debug ID**&lt;br /&gt;&lt;br /&gt;Provide `debug_id` with a UUID. No filename, service, or version is required.&lt;br /&gt;&lt;br /&gt;```bash&lt;br /&gt;curl -sS --get "https:​//api.datadoghq.com/api/v2/sourcemaps" \&lt;br /&gt;  -H "Accept: application/json" \&lt;br /&gt;  -H "Authorization: Bearer $&#123;DD_BEARER_TOKEN&#125;" \&lt;br /&gt;  --data-urlencode "debug_id=00000000-0000-4000-8000-000000000001"&lt;br /&gt;```&lt;br /&gt;&lt;br /&gt;**2. Retrieve a source map by service and version**&lt;br /&gt;&lt;br /&gt;Provide `filename` together with `service` and `version`.&lt;br /&gt;&lt;br /&gt;```bash&lt;br /&gt;curl -sS --get "https:​//api.datadoghq.com/api/v2/sourcemaps" \&lt;br /&gt;  -H "Accept: application/json" \&lt;br /&gt;  -H "Authorization: Bearer $&#123;DD_BEARER_TOKEN&#125;" \&lt;br /&gt;  --data-urlencode "filename=js/bundle.min.js.map" \&lt;br /&gt;  --data-urlencode "service=my-web-service" \&lt;br /&gt;  --data-urlencode "version=1.0.0"&lt;br /&gt;```</td>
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
<tr id="parameter-debug_id">
    <td><CopyableCode code="debug_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The debug ID of the JavaScript source map, in UUID format. When provided, filename, service, and version are not required and are ignored.</td>
</tr>
<tr id="parameter-filename">
    <td><CopyableCode code="filename" /></td>
    <td><code>string</code></td>
    <td>The path to the source map file. Required when `debug_id` is omitted.</td>
</tr>
<tr id="parameter-service">
    <td><CopyableCode code="service" /></td>
    <td><code>string</code></td>
    <td>The service name associated with the source map. Required when `debug_id` is omitted.</td>
</tr>
<tr id="parameter-version">
    <td><CopyableCode code="version" /></td>
    <td><code>string</code></td>
    <td>The version of the service associated with the source map. Required when `debug_id` is omitted.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_sourcemaps"
    values={[
        { label: 'get_sourcemaps', value: 'get_sourcemaps' }
    ]}
>
<TabItem value="get_sourcemaps">

Retrieves the content of a specific JavaScript source map file. Provide either&lt;br /&gt;`debug_id` with a UUID, or all three of `filename`, `service`, and `version`.&lt;br /&gt;When `debug_id` is provided, filename, service, and version are not required&lt;br /&gt;and are ignored.&lt;br /&gt;&lt;br /&gt;**Examples:** the following commands use the US1 API host. Replace the host&lt;br /&gt;with the API host for your site, and the filename, service, version, and&lt;br /&gt;debug ID with values from your organization. Use `--get` so curl sends the&lt;br /&gt;parameters in the query string.&lt;br /&gt;&lt;br /&gt;**1. Retrieve a source map by debug ID**&lt;br /&gt;&lt;br /&gt;Provide `debug_id` with a UUID. No filename, service, or version is required.&lt;br /&gt;&lt;br /&gt;```bash&lt;br /&gt;curl -sS --get "https:​//api.datadoghq.com/api/v2/sourcemaps" \&lt;br /&gt;  -H "Accept: application/json" \&lt;br /&gt;  -H "Authorization: Bearer $&#123;DD_BEARER_TOKEN&#125;" \&lt;br /&gt;  --data-urlencode "debug_id=00000000-0000-4000-8000-000000000001"&lt;br /&gt;```&lt;br /&gt;&lt;br /&gt;**2. Retrieve a source map by service and version**&lt;br /&gt;&lt;br /&gt;Provide `filename` together with `service` and `version`.&lt;br /&gt;&lt;br /&gt;```bash&lt;br /&gt;curl -sS --get "https:​//api.datadoghq.com/api/v2/sourcemaps" \&lt;br /&gt;  -H "Accept: application/json" \&lt;br /&gt;  -H "Authorization: Bearer $&#123;DD_BEARER_TOKEN&#125;" \&lt;br /&gt;  --data-urlencode "filename=js/bundle.min.js.map" \&lt;br /&gt;  --data-urlencode "service=my-web-service" \&lt;br /&gt;  --data-urlencode "version=1.0.0"&lt;br /&gt;```

```sql
SELECT
id,
attributes,
type
FROM datadog.digital_experience.sourcemap_contents
WHERE debug_id = '{{ debug_id }}'
AND filename = '{{ filename }}'
AND service = '{{ service }}'
AND version = '{{ version }}'
;
```
</TabItem>
</Tabs>
