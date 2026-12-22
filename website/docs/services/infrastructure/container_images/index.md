--- 
title: container_images
hide_title: false
hide_table_of_contents: false
keywords:
  - container_images
  - infrastructure
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the container_images resource in the datadog infrastructure service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>container_images</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="container_images" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.infrastructure.container_images" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_container_images"
    values={[
        { label: 'list_container_images', value: 'list_container_images' }
    ]}
>
<TabItem value="list_container_images">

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
    <td>Opaque Container Image ID. Often contains a registry, repository, and digest, but the format varies by collection source. Preserve the returned value rather than constructing an ID.</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes for a Container Image.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Relationships inside a Container Image Group.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type of Container Image. (container_image) (default: container_image, example: container_image)</td>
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
    <td><a href="#list_container_images"><CopyableCode code="list_container_images" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[tags]"><code>filter[tags]</code></a>, <a href="#parameter-group_by"><code>group_by</code></a>, <a href="#parameter-sort"><code>sort</code></a>, <a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[cursor]"><code>page[cursor]</code></a></td>
    <td>Get all container images for your organization. This endpoint queries current&lt;br /&gt;inventory and does not support time-range parameters.&lt;br /&gt;&lt;br /&gt;Use `group_by` to return image groups with counts. Grouped results are limited&lt;br /&gt;by `page&#91;size&#93;`, may be incomplete, and do not support pagination.&lt;br /&gt;&lt;br /&gt;**Note**: To enrich the data returned by this endpoint with security scans, see the new &#91;api/v2/security/scanned-assets-metadata&#93;(https:​//docs.datadoghq.com/api/latest/security-monitoring/#list-scanned-assets-metadata) endpoint.</td>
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
<tr id="parameter-filter[tags]">
    <td><CopyableCode code="filter[tags]" /></td>
    <td><code>string</code></td>
    <td>Comma-separated `key:value` tags. An image must match every tag. Use keys such as `short_image`, `image_tag`, `image_registry`, and `image_repository`. Each tag starts with a letter and contains only letters, digits, `_`, `-`, `.`, `/`, `@`, and `:`. Values match exactly and are case-sensitive (`short_image:Redis` matches nothing if the image is `redis`). In a value, `*` matches any run of characters, including none. It can appear anywhere in the value and more than once, and it can't be escaped. For example, `short_image:redis*` matches `redis` and `redis-stack`, and `image_tag:v1.*` matches `v1.2.0`. These return `400 Bad Request`, with the reason in `errors&#91;0&#93;.detail`: a `*` in a key or in a tag without `:` (`image_*:latest`, `*:latest`, `redis*`), a `?`, a leading `-` (negation), spaces (so `OR` and `IN (...)` can't be used), an empty value (`image_tag:`), and more than 1024 characters in total. A `*` in the value of the numeric and date keys `size`, `container_count`, `built_at`, `published_at`, and `vulnerability_scan_at` also returns 400, but its `detail` is only `Bad Request`. To match unrelated values of one key, make one request per value. (example: short_image:redis*,status:running)</td>
</tr>
<tr id="parameter-group_by">
    <td><CopyableCode code="group_by" /></td>
    <td><code>string</code></td>
    <td>Comma-separated list of up to three tag keys, such as `image_registry,image_tag`. Returns `container_image_group` objects with counts and tags. Grouped results ignore `sort` and do not support pagination. Images missing a grouping key are excluded. An image with multiple values for a grouping tag can appear in multiple groups. Grouped results may be incomplete. Compare counts only within the returned groups; they do not establish the most common tags or proportions across the inventory. For inventory-wide comparisons, omit `group_by`, keep the same filters, paginate all results, and deduplicate by returned image ID. For an inventory total, use `meta.pagination.total` from a query without grouping. (example: image_registry,image_tag)</td>
</tr>
<tr id="parameter-page[cursor]">
    <td><CopyableCode code="page[cursor]" /></td>
    <td><code>string</code></td>
    <td>Opaque cursor from `meta.pagination.next_cursor` for individual images. Keep the same filters and sort order. Stop when absent or empty. Grouped queries do not support pagination.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int32)</code></td>
    <td>Maximum number of results returned. Grouped queries default to `100`, with a maximum of `1000` groups. Without grouping, queries default to `1000`, with a maximum of `10000` images. Minimum is `1`.</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Attribute to sort individual images by, such as `size` or `container_count`. Defaults to `image_name` in ascending order. Prefix the attribute with `-` for descending order, such as `-size`. Ignored when `group_by` is specified. (example: -container_count)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_container_images"
    values={[
        { label: 'list_container_images', value: 'list_container_images' }
    ]}
>
<TabItem value="list_container_images">

Get all container images for your organization. This endpoint queries current&lt;br /&gt;inventory and does not support time-range parameters.&lt;br /&gt;&lt;br /&gt;Use `group_by` to return image groups with counts. Grouped results are limited&lt;br /&gt;by `page&#91;size&#93;`, may be incomplete, and do not support pagination.&lt;br /&gt;&lt;br /&gt;**Note**: To enrich the data returned by this endpoint with security scans, see the new &#91;api/v2/security/scanned-assets-metadata&#93;(https:​//docs.datadoghq.com/api/latest/security-monitoring/#list-scanned-assets-metadata) endpoint.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.infrastructure.container_images
WHERE filter[tags] = '{{ filter[tags] }}'
AND group_by = '{{ group_by }}'
AND sort = '{{ sort }}'
AND page[size] = '{{ page[size] }}'
AND page[cursor] = '{{ page[cursor] }}'
;
```
</TabItem>
</Tabs>
