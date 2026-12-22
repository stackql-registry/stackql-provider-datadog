--- 
title: sourcemaps
hide_title: false
hide_table_of_contents: false
keywords:
  - sourcemaps
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the sourcemaps resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>sourcemaps</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="sourcemaps" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.sourcemaps" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_sourcemaps"
    values={[
        { label: 'list_sourcemaps', value: 'list_sourcemaps' }
    ]}
>
<TabItem value="list_sourcemaps">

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
    <td>The unique identifier of the source map. (example: 5)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a JavaScript source map.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The resource type for source map objects. (sourcemaps) (example: sourcemaps)</td>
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
    <td><a href="#list_sourcemaps"><CopyableCode code="list_sourcemaps" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-search_by"><code>search_by</code></a>, <a href="#parameter-mapkind"><code>mapkind</code></a>, <a href="#parameter-symbol_type"><code>symbol_type</code></a>, <a href="#parameter-page[after]"><code>page[after]</code></a>, <a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a>, <a href="#parameter-filter[service]"><code>filter[service]</code></a>, <a href="#parameter-filter[version]"><code>filter[version]</code></a>, <a href="#parameter-filter[variant]"><code>filter[variant]</code></a>, <a href="#parameter-filter[id]"><code>filter[id]</code></a>, <a href="#parameter-filter[build_id]"><code>filter[build_id]</code></a>, <a href="#parameter-filter[uuid]"><code>filter[uuid]</code></a>, <a href="#parameter-filter[platform]"><code>filter[platform]</code></a>, <a href="#parameter-filter[build_number]"><code>filter[build_number]</code></a>, <a href="#parameter-filter[bundle_name]"><code>filter[bundle_name]</code></a>, <a href="#parameter-filter[arch]"><code>filter[arch]</code></a>, <a href="#parameter-filter[symbol_source]"><code>filter[symbol_source]</code></a>, <a href="#parameter-filter[origin]"><code>filter[origin]</code></a>, <a href="#parameter-filter[origin_version]"><code>filter[origin_version]</code></a>, <a href="#parameter-filter[filename]"><code>filter[filename]</code></a>, <a href="#parameter-filter[debug_id]"><code>filter[debug_id]</code></a>, <a href="#parameter-filter[gnu_build_id]"><code>filter[gnu_build_id]</code></a>, <a href="#parameter-filter[go_build_id]"><code>filter[go_build_id]</code></a>, <a href="#parameter-filter[file_hash]"><code>filter[file_hash]</code></a></td>
    <td>Retrieves a paginated list of source maps. Send filters as query parameters,&lt;br /&gt;not in a JSON request body. `mapkind` defaults to `js`.&lt;br /&gt;&lt;br /&gt;For JavaScript source maps, choose one of the three request shapes below.&lt;br /&gt;&lt;br /&gt;**Examples:** the following commands use the US1 API host. Replace the host with&lt;br /&gt;the API host for your site, and the service, version, debug ID, and cursor with&lt;br /&gt;values from your organization. Use `--get` so curl sends the filters in the query&lt;br /&gt;string; `-X GET` with `--data-urlencode` sends them in the request body instead.&lt;br /&gt;&lt;br /&gt;**1. List by service and version**&lt;br /&gt;&lt;br /&gt;Provide both `filter&#91;service&#93;` and `filter&#91;version&#93;` to search source maps&lt;br /&gt;indexed by service and version. Omit `search_by`.&lt;br /&gt;&lt;br /&gt;**Pagination:** prefer cursor pagination. Omit `page&#91;after&#93;` and `page&#91;number&#93;`&lt;br /&gt;on the first request. To get the next page, pass `meta.page.next_cursor` as&lt;br /&gt;`page&#91;after&#93;`, keeping the same filters. Continue until&lt;br /&gt;`meta.page.has_more_results` is `false`. Do not decode or modify the cursor.&lt;br /&gt;Legacy page-number pagination is also supported, starting at `page&#91;number&#93;=1`.&lt;br /&gt;&lt;br /&gt;```bash&lt;br /&gt;curl -sS --get "https:​//api.datadoghq.com/api/v2/sourcemaps/list" \&lt;br /&gt;  -H "Accept: application/json" \&lt;br /&gt;  -H "Authorization: Bearer $&#123;DD_BEARER_TOKEN&#125;" \&lt;br /&gt;  --data-urlencode "mapkind=js" \&lt;br /&gt;  --data-urlencode "filter&#91;service&#93;=my-web-service" \&lt;br /&gt;  --data-urlencode "filter&#91;version&#93;=1.0.0" \&lt;br /&gt;  --data-urlencode "page&#91;size&#93;=10"&lt;br /&gt;```&lt;br /&gt;&lt;br /&gt;**2. Find a specific JavaScript debug ID**&lt;br /&gt;&lt;br /&gt;Provide `filter&#91;debug_id&#93;` with a UUID. Service and version filters are not&lt;br /&gt;required. Omit `search_by`.&lt;br /&gt;&lt;br /&gt;**Pagination:** the lookup returns at most one result, so no pagination is&lt;br /&gt;needed. `page&#91;after&#93;` is not supported.&lt;br /&gt;&lt;br /&gt;```bash&lt;br /&gt;curl -sS --get "https:​//api.datadoghq.com/api/v2/sourcemaps/list" \&lt;br /&gt;  -H "Accept: application/json" \&lt;br /&gt;  -H "Authorization: Bearer $&#123;DD_BEARER_TOKEN&#125;" \&lt;br /&gt;  --data-urlencode "mapkind=js" \&lt;br /&gt;  --data-urlencode "filter&#91;debug_id&#93;=00000000-0000-4000-8000-000000000001"&lt;br /&gt;```&lt;br /&gt;&lt;br /&gt;**3. Browse source maps indexed by debug ID**&lt;br /&gt;&lt;br /&gt;Set `search_by=debug_id` without specifying a debug ID. Do not send service,&lt;br /&gt;version, or filename filters in this mode.&lt;br /&gt;&lt;br /&gt;**Pagination:** this mode requires cursor pagination; `page&#91;number&#93;` is not&lt;br /&gt;supported. Omit `page&#91;after&#93;` on the first request. To get the next page, pass&lt;br /&gt;`meta.page.next_cursor` as `page&#91;after&#93;`, keeping the same search mode and&lt;br /&gt;filters. Continue until `meta.page.has_more_results` is `false`. Do not decode&lt;br /&gt;or modify the cursor.&lt;br /&gt;&lt;br /&gt;First page:&lt;br /&gt;&lt;br /&gt;```bash&lt;br /&gt;curl -sS --get "https:​//api.datadoghq.com/api/v2/sourcemaps/list" \&lt;br /&gt;  -H "Accept: application/json" \&lt;br /&gt;  -H "Authorization: Bearer $&#123;DD_BEARER_TOKEN&#125;" \&lt;br /&gt;  --data-urlencode "mapkind=js" \&lt;br /&gt;  --data-urlencode "search_by=debug_id" \&lt;br /&gt;  --data-urlencode "page&#91;size&#93;=10"&lt;br /&gt;```&lt;br /&gt;&lt;br /&gt;Next page:&lt;br /&gt;&lt;br /&gt;```bash&lt;br /&gt;curl -sS --get "https:​//api.datadoghq.com/api/v2/sourcemaps/list" \&lt;br /&gt;  -H "Accept: application/json" \&lt;br /&gt;  -H "Authorization: Bearer $&#123;DD_BEARER_TOKEN&#125;" \&lt;br /&gt;  --data-urlencode "mapkind=js" \&lt;br /&gt;  --data-urlencode "search_by=debug_id" \&lt;br /&gt;  --data-urlencode "page&#91;size&#93;=10" \&lt;br /&gt;  --data-urlencode "page&#91;after&#93;=&lt;meta.page.next_cursor&gt;"&lt;br /&gt;```&lt;br /&gt;&lt;br /&gt;For other map kinds, use `page&#91;number&#93;`, starting at 1.</td>
</tr>
<tr>
    <td><a href="#delete_sourcemaps"><CopyableCode code="delete_sourcemaps" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-mapkind"><code>mapkind</code></a>, <a href="#parameter-dry_run"><code>dry_run</code></a></td>
    <td><a href="#parameter-symbol_type"><code>symbol_type</code></a>, <a href="#parameter-filter[service]"><code>filter[service]</code></a>, <a href="#parameter-filter[version]"><code>filter[version]</code></a>, <a href="#parameter-filter[variant]"><code>filter[variant]</code></a>, <a href="#parameter-filter[id]"><code>filter[id]</code></a>, <a href="#parameter-filter[build_id]"><code>filter[build_id]</code></a>, <a href="#parameter-filter[uuid]"><code>filter[uuid]</code></a>, <a href="#parameter-filter[platform]"><code>filter[platform]</code></a>, <a href="#parameter-filter[build_number]"><code>filter[build_number]</code></a>, <a href="#parameter-filter[bundle_name]"><code>filter[bundle_name]</code></a>, <a href="#parameter-filter[arch]"><code>filter[arch]</code></a>, <a href="#parameter-filter[symbol_source]"><code>filter[symbol_source]</code></a>, <a href="#parameter-filter[origin]"><code>filter[origin]</code></a>, <a href="#parameter-filter[origin_version]"><code>filter[origin_version]</code></a>, <a href="#parameter-filter[filename]"><code>filter[filename]</code></a>, <a href="#parameter-filter[debug_id]"><code>filter[debug_id]</code></a>, <a href="#parameter-filter[gnu_build_id]"><code>filter[gnu_build_id]</code></a>, <a href="#parameter-filter[go_build_id]"><code>filter[go_build_id]</code></a>, <a href="#parameter-filter[file_hash]"><code>filter[file_hash]</code></a></td>
    <td>Deletes source maps matching the specified filter criteria. Supports&lt;br /&gt;dry-run mode to preview which source maps would be deleted without&lt;br /&gt;performing the actual deletion.</td>
</tr>
<tr>
    <td><a href="#restore_sourcemaps"><CopyableCode code="restore_sourcemaps" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-mapkind"><code>mapkind</code></a>, <a href="#parameter-dry_run"><code>dry_run</code></a></td>
    <td><a href="#parameter-symbol_type"><code>symbol_type</code></a>, <a href="#parameter-filter[service]"><code>filter[service]</code></a>, <a href="#parameter-filter[version]"><code>filter[version]</code></a>, <a href="#parameter-filter[variant]"><code>filter[variant]</code></a>, <a href="#parameter-filter[id]"><code>filter[id]</code></a>, <a href="#parameter-filter[build_id]"><code>filter[build_id]</code></a>, <a href="#parameter-filter[uuid]"><code>filter[uuid]</code></a>, <a href="#parameter-filter[platform]"><code>filter[platform]</code></a>, <a href="#parameter-filter[build_number]"><code>filter[build_number]</code></a>, <a href="#parameter-filter[bundle_name]"><code>filter[bundle_name]</code></a>, <a href="#parameter-filter[arch]"><code>filter[arch]</code></a>, <a href="#parameter-filter[symbol_source]"><code>filter[symbol_source]</code></a>, <a href="#parameter-filter[origin]"><code>filter[origin]</code></a>, <a href="#parameter-filter[origin_version]"><code>filter[origin_version]</code></a>, <a href="#parameter-filter[filename]"><code>filter[filename]</code></a>, <a href="#parameter-filter[debug_id]"><code>filter[debug_id]</code></a>, <a href="#parameter-filter[gnu_build_id]"><code>filter[gnu_build_id]</code></a>, <a href="#parameter-filter[go_build_id]"><code>filter[go_build_id]</code></a>, <a href="#parameter-filter[file_hash]"><code>filter[file_hash]</code></a></td>
    <td>Restores previously deleted source maps matching the specified filter&lt;br /&gt;criteria. Supports dry-run mode to preview which source maps would be&lt;br /&gt;restored without performing the actual restoration.</td>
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
<tr id="parameter-dry_run">
    <td><CopyableCode code="dry_run" /></td>
    <td><code>boolean</code></td>
    <td>When set to `true`, returns the source maps that would be restored without performing the actual restoration. When set to `false`, performs the restoration.</td>
</tr>
<tr id="parameter-mapkind">
    <td><CopyableCode code="mapkind" /></td>
    <td><code>string</code></td>
    <td>The type of source map. Valid values are `js`, `jvm`, `ios`, `react`, `flutter`, `elf`, `ndk`, `il2cpp`, `wasm`, `portable_pdb`.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[arch]">
    <td><CopyableCode code="filter[arch]" /></td>
    <td><code>array</code></td>
    <td>Filter by architecture values (multiple values allowed). Supported for `flutter`, `elf`, and `ndk`.</td>
</tr>
<tr id="parameter-filter[build_id]">
    <td><CopyableCode code="filter[build_id]" /></td>
    <td><code>array</code></td>
    <td>Filter by build ID values (multiple values allowed). Supported for `jvm`, `ndk`, `il2cpp`, `wasm`, and `portable_pdb`. Required for `wasm` with `symbol_type=dwarf`.</td>
</tr>
<tr id="parameter-filter[build_number]">
    <td><CopyableCode code="filter[build_number]" /></td>
    <td><code>array</code></td>
    <td>Filter by build number values (multiple values allowed). Supported for `react`.</td>
</tr>
<tr id="parameter-filter[bundle_name]">
    <td><CopyableCode code="filter[bundle_name]" /></td>
    <td><code>array</code></td>
    <td>Filter by bundle name values (multiple values allowed). Supported for `react`.</td>
</tr>
<tr id="parameter-filter[debug_id]">
    <td><CopyableCode code="filter[debug_id]" /></td>
    <td><code>string</code></td>
    <td>Filter by debug ID (single value). Supported for `react`.</td>
</tr>
<tr id="parameter-filter[file_hash]">
    <td><CopyableCode code="filter[file_hash]" /></td>
    <td><code>string</code></td>
    <td>Filter by file hash (single value). Supported for `elf`.</td>
</tr>
<tr id="parameter-filter[filename]">
    <td><CopyableCode code="filter[filename]" /></td>
    <td><code>string</code></td>
    <td>Filter by filename (single value). Supported for `js`, `elf`, `ndk`, `wasm`, and `portable_pdb`.</td>
</tr>
<tr id="parameter-filter[gnu_build_id]">
    <td><CopyableCode code="filter[gnu_build_id]" /></td>
    <td><code>string</code></td>
    <td>Filter by GNU build ID (single value). Supported for `elf`.</td>
</tr>
<tr id="parameter-filter[go_build_id]">
    <td><CopyableCode code="filter[go_build_id]" /></td>
    <td><code>string</code></td>
    <td>Filter by Go build ID (single value). Supported for `elf`.</td>
</tr>
<tr id="parameter-filter[id]">
    <td><CopyableCode code="filter[id]" /></td>
    <td><code>array</code></td>
    <td>Filter by source map ID values (multiple values allowed). Supported for all map kinds.</td>
</tr>
<tr id="parameter-filter[origin]">
    <td><CopyableCode code="filter[origin]" /></td>
    <td><code>array</code></td>
    <td>Filter by origin values (multiple values allowed). Supported for `elf`.</td>
</tr>
<tr id="parameter-filter[origin_version]">
    <td><CopyableCode code="filter[origin_version]" /></td>
    <td><code>array</code></td>
    <td>Filter by origin version values (multiple values allowed). Supported for `elf`.</td>
</tr>
<tr id="parameter-filter[platform]">
    <td><CopyableCode code="filter[platform]" /></td>
    <td><code>array</code></td>
    <td>Filter by platform values (multiple values allowed). Supported for `react`.</td>
</tr>
<tr id="parameter-filter[service]">
    <td><CopyableCode code="filter[service]" /></td>
    <td><code>array</code></td>
    <td>Filter by service names (multiple values allowed). Required for `js`, `jvm`, `react`, and `flutter` map kinds, and for `wasm` with `symbol_type=sourcemap`.</td>
</tr>
<tr id="parameter-filter[symbol_source]">
    <td><CopyableCode code="filter[symbol_source]" /></td>
    <td><code>array</code></td>
    <td>Filter by symbol source values (multiple values allowed). Supported for `elf`.</td>
</tr>
<tr id="parameter-filter[uuid]">
    <td><CopyableCode code="filter[uuid]" /></td>
    <td><code>array</code></td>
    <td>Filter by UUID values (multiple values allowed). Supported for `ios`.</td>
</tr>
<tr id="parameter-filter[variant]">
    <td><CopyableCode code="filter[variant]" /></td>
    <td><code>array</code></td>
    <td>Filter by variant values (multiple values allowed). Supported for `jvm`.</td>
</tr>
<tr id="parameter-filter[version]">
    <td><CopyableCode code="filter[version]" /></td>
    <td><code>array</code></td>
    <td>Filter by version values (multiple values allowed, maximum 10). Required for `js`, `jvm`, `react`, and `flutter` map kinds, and for `wasm` with `symbol_type=sourcemap`.</td>
</tr>
<tr id="parameter-mapkind">
    <td><CopyableCode code="mapkind" /></td>
    <td><code>string</code></td>
    <td>The type of source map. Defaults to `js`.</td>
</tr>
<tr id="parameter-page[after]">
    <td><CopyableCode code="page[after]" /></td>
    <td><code>string</code></td>
    <td>Cursor for the next page of a JavaScript listing. Use the value from `meta.page.next_cursor` and keep the same search mode and filters. Omit on the first request. Not supported for other map kinds or for a specific `filter&#91;debug_id&#93;` lookup without `search_by=debug_id`.</td>
</tr>
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Legacy page number, starting from 1. Prefer `page&#91;after&#93;` for JavaScript listings. Not supported with `search_by=debug_id`. Other map kinds default to page 1 when pagination parameters are omitted.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>The number of results per page. Defaults to 100. Must be at least 1; values above 1000 are capped at 1000.</td>
</tr>
<tr id="parameter-search_by">
    <td><CopyableCode code="search_by" /></td>
    <td><code>string</code></td>
    <td>Set to `debug_id` to browse JavaScript source maps indexed by debug ID. Only supported for `mapkind=js`. Omit for service/version searches or a specific `filter&#91;debug_id&#93;` lookup. In debug-ID browse mode, service, version, and filename filters are not supported.</td>
</tr>
<tr id="parameter-symbol_type">
    <td><CopyableCode code="symbol_type" /></td>
    <td><code>string</code></td>
    <td>WASM symbol representation. Only supported for `mapkind=wasm`. Defaults to `dwarf`, which requires `filter&#91;build_id&#93;`. `sourcemap` requires `filter&#91;service&#93;` and `filter&#91;version&#93;`.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_sourcemaps"
    values={[
        { label: 'list_sourcemaps', value: 'list_sourcemaps' }
    ]}
>
<TabItem value="list_sourcemaps">

Retrieves a paginated list of source maps. Send filters as query parameters,&lt;br /&gt;not in a JSON request body. `mapkind` defaults to `js`.&lt;br /&gt;&lt;br /&gt;For JavaScript source maps, choose one of the three request shapes below.&lt;br /&gt;&lt;br /&gt;**Examples:** the following commands use the US1 API host. Replace the host with&lt;br /&gt;the API host for your site, and the service, version, debug ID, and cursor with&lt;br /&gt;values from your organization. Use `--get` so curl sends the filters in the query&lt;br /&gt;string; `-X GET` with `--data-urlencode` sends them in the request body instead.&lt;br /&gt;&lt;br /&gt;**1. List by service and version**&lt;br /&gt;&lt;br /&gt;Provide both `filter&#91;service&#93;` and `filter&#91;version&#93;` to search source maps&lt;br /&gt;indexed by service and version. Omit `search_by`.&lt;br /&gt;&lt;br /&gt;**Pagination:** prefer cursor pagination. Omit `page&#91;after&#93;` and `page&#91;number&#93;`&lt;br /&gt;on the first request. To get the next page, pass `meta.page.next_cursor` as&lt;br /&gt;`page&#91;after&#93;`, keeping the same filters. Continue until&lt;br /&gt;`meta.page.has_more_results` is `false`. Do not decode or modify the cursor.&lt;br /&gt;Legacy page-number pagination is also supported, starting at `page&#91;number&#93;=1`.&lt;br /&gt;&lt;br /&gt;```bash&lt;br /&gt;curl -sS --get "https:​//api.datadoghq.com/api/v2/sourcemaps/list" \&lt;br /&gt;  -H "Accept: application/json" \&lt;br /&gt;  -H "Authorization: Bearer $&#123;DD_BEARER_TOKEN&#125;" \&lt;br /&gt;  --data-urlencode "mapkind=js" \&lt;br /&gt;  --data-urlencode "filter&#91;service&#93;=my-web-service" \&lt;br /&gt;  --data-urlencode "filter&#91;version&#93;=1.0.0" \&lt;br /&gt;  --data-urlencode "page&#91;size&#93;=10"&lt;br /&gt;```&lt;br /&gt;&lt;br /&gt;**2. Find a specific JavaScript debug ID**&lt;br /&gt;&lt;br /&gt;Provide `filter&#91;debug_id&#93;` with a UUID. Service and version filters are not&lt;br /&gt;required. Omit `search_by`.&lt;br /&gt;&lt;br /&gt;**Pagination:** the lookup returns at most one result, so no pagination is&lt;br /&gt;needed. `page&#91;after&#93;` is not supported.&lt;br /&gt;&lt;br /&gt;```bash&lt;br /&gt;curl -sS --get "https:​//api.datadoghq.com/api/v2/sourcemaps/list" \&lt;br /&gt;  -H "Accept: application/json" \&lt;br /&gt;  -H "Authorization: Bearer $&#123;DD_BEARER_TOKEN&#125;" \&lt;br /&gt;  --data-urlencode "mapkind=js" \&lt;br /&gt;  --data-urlencode "filter&#91;debug_id&#93;=00000000-0000-4000-8000-000000000001"&lt;br /&gt;```&lt;br /&gt;&lt;br /&gt;**3. Browse source maps indexed by debug ID**&lt;br /&gt;&lt;br /&gt;Set `search_by=debug_id` without specifying a debug ID. Do not send service,&lt;br /&gt;version, or filename filters in this mode.&lt;br /&gt;&lt;br /&gt;**Pagination:** this mode requires cursor pagination; `page&#91;number&#93;` is not&lt;br /&gt;supported. Omit `page&#91;after&#93;` on the first request. To get the next page, pass&lt;br /&gt;`meta.page.next_cursor` as `page&#91;after&#93;`, keeping the same search mode and&lt;br /&gt;filters. Continue until `meta.page.has_more_results` is `false`. Do not decode&lt;br /&gt;or modify the cursor.&lt;br /&gt;&lt;br /&gt;First page:&lt;br /&gt;&lt;br /&gt;```bash&lt;br /&gt;curl -sS --get "https:​//api.datadoghq.com/api/v2/sourcemaps/list" \&lt;br /&gt;  -H "Accept: application/json" \&lt;br /&gt;  -H "Authorization: Bearer $&#123;DD_BEARER_TOKEN&#125;" \&lt;br /&gt;  --data-urlencode "mapkind=js" \&lt;br /&gt;  --data-urlencode "search_by=debug_id" \&lt;br /&gt;  --data-urlencode "page&#91;size&#93;=10"&lt;br /&gt;```&lt;br /&gt;&lt;br /&gt;Next page:&lt;br /&gt;&lt;br /&gt;```bash&lt;br /&gt;curl -sS --get "https:​//api.datadoghq.com/api/v2/sourcemaps/list" \&lt;br /&gt;  -H "Accept: application/json" \&lt;br /&gt;  -H "Authorization: Bearer $&#123;DD_BEARER_TOKEN&#125;" \&lt;br /&gt;  --data-urlencode "mapkind=js" \&lt;br /&gt;  --data-urlencode "search_by=debug_id" \&lt;br /&gt;  --data-urlencode "page&#91;size&#93;=10" \&lt;br /&gt;  --data-urlencode "page&#91;after&#93;=&lt;meta.page.next_cursor&gt;"&lt;br /&gt;```&lt;br /&gt;&lt;br /&gt;For other map kinds, use `page&#91;number&#93;`, starting at 1.

```sql
SELECT
id,
attributes,
type
FROM datadog.digital_experience.sourcemaps
WHERE search_by = '{{ search_by }}'
AND mapkind = '{{ mapkind }}'
AND symbol_type = '{{ symbol_type }}'
AND page[after] = '{{ page[after] }}'
AND page[size] = '{{ page[size] }}'
AND page[number] = '{{ page[number] }}'
AND filter[service] = '{{ filter[service] }}'
AND filter[version] = '{{ filter[version] }}'
AND filter[variant] = '{{ filter[variant] }}'
AND filter[id] = '{{ filter[id] }}'
AND filter[build_id] = '{{ filter[build_id] }}'
AND filter[uuid] = '{{ filter[uuid] }}'
AND filter[platform] = '{{ filter[platform] }}'
AND filter[build_number] = '{{ filter[build_number] }}'
AND filter[bundle_name] = '{{ filter[bundle_name] }}'
AND filter[arch] = '{{ filter[arch] }}'
AND filter[symbol_source] = '{{ filter[symbol_source] }}'
AND filter[origin] = '{{ filter[origin] }}'
AND filter[origin_version] = '{{ filter[origin_version] }}'
AND filter[filename] = '{{ filter[filename] }}'
AND filter[debug_id] = '{{ filter[debug_id] }}'
AND filter[gnu_build_id] = '{{ filter[gnu_build_id] }}'
AND filter[go_build_id] = '{{ filter[go_build_id] }}'
AND filter[file_hash] = '{{ filter[file_hash] }}'
;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_sourcemaps"
    values={[
        { label: 'delete_sourcemaps', value: 'delete_sourcemaps' }
    ]}
>
<TabItem value="delete_sourcemaps">

Deletes source maps matching the specified filter criteria. Supports&lt;br /&gt;dry-run mode to preview which source maps would be deleted without&lt;br /&gt;performing the actual deletion.

```sql
DELETE FROM datadog.digital_experience.sourcemaps
WHERE mapkind = '{{ mapkind }}' --required
AND dry_run = '{{ dry_run }}' --required
AND symbol_type = '{{ symbol_type }}'
AND filter[service] = '{{ filter[service] }}'
AND filter[version] = '{{ filter[version] }}'
AND filter[variant] = '{{ filter[variant] }}'
AND filter[id] = '{{ filter[id] }}'
AND filter[build_id] = '{{ filter[build_id] }}'
AND filter[uuid] = '{{ filter[uuid] }}'
AND filter[platform] = '{{ filter[platform] }}'
AND filter[build_number] = '{{ filter[build_number] }}'
AND filter[bundle_name] = '{{ filter[bundle_name] }}'
AND filter[arch] = '{{ filter[arch] }}'
AND filter[symbol_source] = '{{ filter[symbol_source] }}'
AND filter[origin] = '{{ filter[origin] }}'
AND filter[origin_version] = '{{ filter[origin_version] }}'
AND filter[filename] = '{{ filter[filename] }}'
AND filter[debug_id] = '{{ filter[debug_id] }}'
AND filter[gnu_build_id] = '{{ filter[gnu_build_id] }}'
AND filter[go_build_id] = '{{ filter[go_build_id] }}'
AND filter[file_hash] = '{{ filter[file_hash] }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="restore_sourcemaps"
    values={[
        { label: 'restore_sourcemaps', value: 'restore_sourcemaps' }
    ]}
>
<TabItem value="restore_sourcemaps">

Restores previously deleted source maps matching the specified filter&lt;br /&gt;criteria. Supports dry-run mode to preview which source maps would be&lt;br /&gt;restored without performing the actual restoration.

```sql
EXEC datadog.digital_experience.sourcemaps.restore_sourcemaps 
@mapkind='{{ mapkind }}' --required, 
@dry_run='{{ dry_run }}' --required, 
@symbol_type='{{ symbol_type }}', 
@filter[service]='{{ filter[service] }}', 
@filter[version]='{{ filter[version] }}', 
@filter[variant]='{{ filter[variant] }}', 
@filter[id]='{{ filter[id] }}', 
@filter[build_id]='{{ filter[build_id] }}', 
@filter[uuid]='{{ filter[uuid] }}', 
@filter[platform]='{{ filter[platform] }}', 
@filter[build_number]='{{ filter[build_number] }}', 
@filter[bundle_name]='{{ filter[bundle_name] }}', 
@filter[arch]='{{ filter[arch] }}', 
@filter[symbol_source]='{{ filter[symbol_source] }}', 
@filter[origin]='{{ filter[origin] }}', 
@filter[origin_version]='{{ filter[origin_version] }}', 
@filter[filename]='{{ filter[filename] }}', 
@filter[debug_id]='{{ filter[debug_id] }}', 
@filter[gnu_build_id]='{{ filter[gnu_build_id] }}', 
@filter[go_build_id]='{{ filter[go_build_id] }}', 
@filter[file_hash]='{{ filter[file_hash] }}'
;
```
</TabItem>
</Tabs>
