--- 
title: feature_flags
hide_title: false
hide_table_of_contents: false
keywords:
  - feature_flags
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the feature_flags resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>feature_flags</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="feature_flags" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.feature_flags" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_feature_flag"
    values={[
        { label: 'get_feature_flag', value: 'get_feature_flag' },
        { label: 'list_feature_flags', value: 'list_feature_flags' }
    ]}
>
<TabItem value="get_feature_flag">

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
    <td>The unique identifier of the feature flag. (example: 550e8400-e29b-41d4-a716-446655440000)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a feature flag.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The resource type. (feature-flags) (example: feature-flags)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_feature_flags">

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
    <td>The unique identifier of the feature flag. (example: 550e8400-e29b-41d4-a716-446655440000)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a feature flag in list responses.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The resource type. (feature-flags) (example: feature-flags)</td>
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
    <td><a href="#get_feature_flag"><CopyableCode code="get_feature_flag" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-feature_flag_id"><code>feature_flag_id</code></a></td>
    <td></td>
    <td>Returns the details of a specific feature flag&lt;br /&gt;including variants and environment status.</td>
</tr>
<tr>
    <td><a href="#list_feature_flags"><CopyableCode code="list_feature_flags" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-key"><code>key</code></a>, <a href="#parameter-is_archived"><code>is_archived</code></a>, <a href="#parameter-limit"><code>limit</code></a>, <a href="#parameter-offset"><code>offset</code></a>, <a href="#parameter-tags"><code>tags</code></a>, <a href="#parameter-teams"><code>teams</code></a>, <a href="#parameter-production_status"><code>production_status</code></a>, <a href="#parameter-distribution_channel"><code>distribution_channel</code></a>, <a href="#parameter-search"><code>search</code></a>, <a href="#parameter-value_type"><code>value_type</code></a>, <a href="#parameter-created_by"><code>created_by</code></a>, <a href="#parameter-flag_ids"><code>flag_ids</code></a>, <a href="#parameter-staleness_status"><code>staleness_status</code></a>, <a href="#parameter-saved_filter_id"><code>saved_filter_id</code></a>, <a href="#parameter-sort"><code>sort</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a>, <a href="#parameter-page[offset]"><code>page[offset]</code></a></td>
    <td>Returns a paginated list of feature flags for the organization.&lt;br /&gt;Supports filtering by key, tags, teams, SDK availability, production status, and other flag properties.&lt;br /&gt;Use `page&#91;limit&#93;` and `page&#91;offset&#93;` to paginate, or follow the `next` link in the response.</td>
</tr>
<tr>
    <td><a href="#create_feature_flag"><CopyableCode code="create_feature_flag" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td><a href="#parameter-creation_source"><code>creation_source</code></a></td>
    <td>Creates a new feature flag with variants.</td>
</tr>
<tr>
    <td><a href="#update_feature_flag"><CopyableCode code="update_feature_flag" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-feature_flag_id"><code>feature_flag_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td><a href="#parameter-creation_source"><code>creation_source</code></a></td>
    <td>Updates an existing feature flag's metadata, including its name,&lt;br /&gt;description, distribution channel, and tags. Does not modify targeting rules or allocations.&lt;br /&gt;&lt;br /&gt;To change the owning team, update `tags` and include a tag of the form&lt;br /&gt;`team:&lt;team-handle&gt;` in the array. `tags` is a full replacement of the&lt;br /&gt;existing tag set (including any `team:` tag), so include every tag you&lt;br /&gt;want to keep, not just the ones you're adding.&lt;br /&gt;&lt;br /&gt;To change the lifecycle, set `staleness_status` to `ACTIVE` (temporary) or `PERMANENT`.&lt;br /&gt;Either value clears any snooze; omit it to keep the lifecycle. Send `staleness_status` in a&lt;br /&gt;separate request from `distribution_channel` or `variants`. Do not copy the top-level&lt;br /&gt;`staleness_status` from a response into the request: that legacy response field is always&lt;br /&gt;`ACTIVE`, so copying it makes a `PERMANENT` flag temporary.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and a distribution channel change in a request without&lt;br /&gt;`variants` requires approval, callers without the Feature Flag Approvals Override permission&lt;br /&gt;receive `201 Created` with a suggestion instead of an updated flag. No fields in the request&lt;br /&gt;are applied. The suggestion contains only the distribution channel change. To update other&lt;br /&gt;fields, such as name, description, JSON schema, and tags, send a separate request without&lt;br /&gt;`distribution_channel`.&lt;br /&gt;&lt;br /&gt;While backend approvals are enabled, a request that includes `distribution_channel` and not&lt;br /&gt;`variants` returns `409 Conflict` if a distribution channel suggestion for the flag is pending,&lt;br /&gt;or approved but not yet applied. No fields are applied, including for callers with override&lt;br /&gt;permission.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and the flag requires approval, a Terraform-attributed&lt;br /&gt;update requires the Feature Flag Approvals Override permission, even for a metadata-only edit.&lt;br /&gt;Without that permission the request returns 403 and creates no suggestion.&lt;br /&gt;&lt;br /&gt;Include `variants` to replace the flag's variants in the same transaction as the other changes.&lt;br /&gt;While backend approvals are enabled, if the flag requires approval and a request with `variants`&lt;br /&gt;edits or deletes existing variants or changes `distribution_channel`, the request returns 403&lt;br /&gt;unless the caller has the Feature Flag Approvals Override permission. A 403 response creates no&lt;br /&gt;suggestion. Otherwise the request returns 409 when a pending suggestion exists for a changed&lt;br /&gt;`distribution_channel`, or when a variant suggestion is pending and the request edits or deletes&lt;br /&gt;any existing variant. For non-Terraform requests, adding variants needs no approval and does not&lt;br /&gt;conflict with pending suggestions, the same as creating a single variant.</td>
</tr>
<tr>
    <td><a href="#archive_feature_flag"><CopyableCode code="archive_feature_flag" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-feature_flag_id"><code>feature_flag_id</code></a></td>
    <td><a href="#parameter-creation_source"><code>creation_source</code></a></td>
    <td>Archives a feature flag. Archived flags are hidden from the main list but remain accessible&lt;br /&gt;and can be unarchived.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and this change requires approval, callers without&lt;br /&gt;the Feature Flag Approvals Override permission receive `201 Created` with a persisted&lt;br /&gt;suggestion. The change is not applied until the suggestion is approved and applied.&lt;br /&gt;Use the returned suggestion ID with `GetFlagSuggestion`, `ApproveFlagSuggestion`,&lt;br /&gt;`RejectFlagSuggestion`, or `DeleteFlagSuggestion`.&lt;br /&gt;&lt;br /&gt;While backend approvals are enabled, a conflicting suggestion that is pending, or approved but&lt;br /&gt;not yet applied, returns `409 Conflict` without applying the change, including for callers with&lt;br /&gt;override permission or when approval is no longer required.&lt;br /&gt;&lt;br /&gt;If backend approvals are enabled and the flag requires approval, a Terraform-attributed archive&lt;br /&gt;returns 403 instead of creating a suggestion, unless the caller has the Feature Flag Approvals&lt;br /&gt;Override permission.</td>
</tr>
<tr>
    <td><a href="#update_feature_flag_approvals"><CopyableCode code="update_feature_flag_approvals" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-feature_flag_id"><code>feature_flag_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Enables or disables the approval requirement for a feature flag. Requires the Feature&lt;br /&gt;Flag Write permission and contributor or editor access to the flag. Disabling approvals&lt;br /&gt;also requires the Feature Flag Approvals Override permission, even if approvals are already disabled.&lt;br /&gt;This operation updates the setting directly and does not create a suggestion. Changing the setting&lt;br /&gt;returns `409 Conflict` when a pending experiment request or a running approved experiment uses the flag.</td>
</tr>
<tr>
    <td><a href="#unarchive_feature_flag"><CopyableCode code="unarchive_feature_flag" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-feature_flag_id"><code>feature_flag_id</code></a></td>
    <td><a href="#parameter-creation_source"><code>creation_source</code></a></td>
    <td>Unarchives a previously archived feature flag, making it visible in the main list again.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and this change requires approval, callers without&lt;br /&gt;the Feature Flag Approvals Override permission receive `201 Created` with a persisted&lt;br /&gt;suggestion. The change is not applied until the suggestion is approved and applied.&lt;br /&gt;Use the returned suggestion ID with `GetFlagSuggestion`, `ApproveFlagSuggestion`,&lt;br /&gt;`RejectFlagSuggestion`, or `DeleteFlagSuggestion`.&lt;br /&gt;&lt;br /&gt;While backend approvals are enabled, a conflicting suggestion that is pending, or approved but&lt;br /&gt;not yet applied, returns `409 Conflict` without applying the change, including for callers with&lt;br /&gt;override permission or when approval is no longer required.&lt;br /&gt;&lt;br /&gt;If backend approvals are enabled and the flag requires approval, a Terraform-attributed&lt;br /&gt;unarchive returns 403 instead of creating a suggestion, unless the caller has the Feature Flag&lt;br /&gt;Approvals Override permission.</td>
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
<tr id="parameter-feature_flag_id">
    <td><CopyableCode code="feature_flag_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The ID of the feature flag.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-created_by">
    <td><CopyableCode code="created_by" /></td>
    <td><code>array</code></td>
    <td>Filter by creator UUIDs using repeated parameters. A flag must match at least one creator. Empty values are ignored. Invalid UUIDs return a bad request error. (example: &#91;550e8400-e29b-41d4-a716-446655440010&#93;)</td>
</tr>
<tr id="parameter-creation_source">
    <td><CopyableCode code="creation_source" /></td>
    <td><code>string</code></td>
    <td>Caller-reported history attribution. When omitted, requests whose User-Agent starts with `terraform-provider-datadog/` are attributed to `TF`. Other requests with no explicit source have no source recorded. A flag created, updated, or archived with `TF` attribution is marked as managed by Terraform. Values are case-sensitive. Empty, unrecognized, or repeated values return a 400 Bad Request response.</td>
</tr>
<tr id="parameter-distribution_channel">
    <td><CopyableCode code="distribution_channel" /></td>
    <td><code>string</code></td>
    <td>Filter by SDK availability. `CLIENT` returns flags with channel `CLIENT` or `ALL`. `SERVER` returns flags with channel `SERVER` or `ALL`. `ALL`, an empty value, or omission applies no channel restriction; it does not select only flags whose channel is `ALL`. Values are case-insensitive and surrounding white space is ignored. Invalid values return a bad request error.</td>
</tr>
<tr id="parameter-flag_ids">
    <td><CopyableCode code="flag_ids" /></td>
    <td><code>array</code></td>
    <td>Filter by feature flag UUIDs using repeated parameters. A flag must match at least one ID and all other filters. Duplicate IDs return each flag once. Unknown IDs and IDs from other organizations do not match any flags. Empty or invalid UUIDs return a bad request error. Pagination still applies. (example: &#91;550e8400-e29b-41d4-a716-446655440000&#93;)</td>
</tr>
<tr id="parameter-is_archived">
    <td><CopyableCode code="is_archived" /></td>
    <td><code>boolean</code></td>
    <td>Filter by archived status. If `true`, return only archived flags. If `false`, return only flags that are not archived. If omitted, return both. (example: false)</td>
</tr>
<tr id="parameter-key">
    <td><CopyableCode code="key" /></td>
    <td><code>string</code></td>
    <td>Filter feature flags by an exact, case-sensitive key. Use `search` for partial matching. (example: example-feature-flag)</td>
</tr>
<tr id="parameter-limit">
    <td><CopyableCode code="limit" /></td>
    <td><code>integer (int64)</code></td>
    <td>Deprecated alias for `page&#91;limit&#93;`. Use `page&#91;limit&#93;` for new requests. Used only when `page&#91;limit&#93;` is absent. When both parameters are omitted, the server defaults to `25`. Values that exceed `50` are set to `50`; non-positive or empty values use the server default. (example: 10)</td>
</tr>
<tr id="parameter-offset">
    <td><CopyableCode code="offset" /></td>
    <td><code>integer (int64)</code></td>
    <td>Deprecated alias for `page&#91;offset&#93;`. Used only when `page&#91;offset&#93;` is absent. Defaults to `0`. Negative or empty values are set to `0`. (example: 0)</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Maximum number of flags to return. Defaults to `25` and is capped at `50`. Values that exceed `50` are set to `50`. Non-positive or empty values use the default. A non-integer value returns a bad request error. Takes precedence over `limit` when both are present. Pagination applies even when no pagination parameters are supplied. (example: 25)</td>
</tr>
<tr id="parameter-page[offset]">
    <td><CopyableCode code="page[offset]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of matching flags to skip before returning results. Defaults to `0`. Negative or empty values are set to `0`. A non-integer value returns a bad request error. Takes precedence over `offset` when both are present. (example: 0)</td>
</tr>
<tr id="parameter-production_status">
    <td><CopyableCode code="production_status" /></td>
    <td><code>array</code></td>
    <td>Filter by status across production environments. Use repeated parameters to match any selected status. `ENABLED` matches at least one enabled production environment without a variant override. `OVERRIDDEN` matches at least one enabled production environment with a variant override. `DISABLED` matches flags whose associated production environments are all disabled. A flag can match both `ENABLED` and `OVERRIDDEN` in different environments. Flags without associated production environments do not match. This does not filter by a specific environment. Unknown values do not match any status. (example: &#91;ENABLED, OVERRIDDEN&#93;)</td>
</tr>
<tr id="parameter-saved_filter_id">
    <td><CopyableCode code="saved_filter_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Filter to flags that reference this saved filter in their targeting conditions. An empty value or omission applies no restriction. An invalid UUID returns a bad request error. (example: 550e8400-e29b-41d4-a716-446655440020)</td>
</tr>
<tr id="parameter-search">
    <td><CopyableCode code="search" /></td>
    <td><code>string</code></td>
    <td>Case-insensitive substring search on flag names, keys, and tag names. Combined with all other filters. An empty value applies no search restriction. (example: checkout)</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Sort by `name`, `updated_at`, `created_at`, or `evaluations`. Use a comma-separated list for multiple sort fields and prefix a field with `-` for descending order. The default is `updated_at` descending. When favorites are enabled, the authenticated user's favorite flags take precedence over the selected ordering. Unknown fields return a bad request error. (example: -updated_at)</td>
</tr>
<tr id="parameter-staleness_status">
    <td><CopyableCode code="staleness_status" /></td>
    <td><code>string</code></td>
    <td>Filter by the computed staleness status: `ACTIVE`, `STALE`, or `PERMANENT`. Values are case-insensitive and surrounding white space is ignored. An empty value or omission applies no restriction. Invalid values return a bad request error. Read the computed result from `staleness_details.staleness_status`, not the legacy `staleness_status` response field.</td>
</tr>
<tr id="parameter-tags">
    <td><CopyableCode code="tags" /></td>
    <td><code>array</code></td>
    <td>Filter by exact tag values using repeated parameters, such as `tags=env:prod&tags=purpose:sitemap`. A flag must have all ordinary tags. Values of the form `team:&lt;handle&gt;` match any selected team and are combined with `teams` into one set. The result must match all ordinary tags, any selected team, and all other filters. Empty values are ignored. (example: &#91;env:prod, purpose:sitemap&#93;)</td>
</tr>
<tr id="parameter-teams">
    <td><CopyableCode code="teams" /></td>
    <td><code>array</code></td>
    <td>Filter by team handles without the `team:` prefix. Use repeated parameters to filter by multiple team handles, such as `teams=checkout&teams=payments`. A flag must belong to at least one selected team. Team handles from `teams` and `team:&lt;handle&gt;` values from tags are treated as a single set and combined with ordinary tags and other filters using AND logic. Duplicate handles do not duplicate results. Unknown handles do not match any flags. Empty handles, surrounding white space, or using the `team:` prefix return a bad request error. Response tags are unchanged. (example: &#91;checkout, payments&#93;)</td>
</tr>
<tr id="parameter-value_type">
    <td><CopyableCode code="value_type" /></td>
    <td><code>array</code></td>
    <td>Filter by variant value types using repeated parameters. A flag must match at least one selected type. Empty values are ignored. Invalid types return a bad request error. (example: &#91;BOOLEAN, STRING&#93;)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_feature_flag"
    values={[
        { label: 'get_feature_flag', value: 'get_feature_flag' },
        { label: 'list_feature_flags', value: 'list_feature_flags' }
    ]}
>
<TabItem value="get_feature_flag">

Returns the details of a specific feature flag&lt;br /&gt;including variants and environment status.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.feature_flags
WHERE feature_flag_id = '{{ feature_flag_id }}' -- required
;
```
</TabItem>
<TabItem value="list_feature_flags">

Returns a paginated list of feature flags for the organization.&lt;br /&gt;Supports filtering by key, tags, teams, SDK availability, production status, and other flag properties.&lt;br /&gt;Use `page&#91;limit&#93;` and `page&#91;offset&#93;` to paginate, or follow the `next` link in the response.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.feature_flags
WHERE key = '{{ key }}'
AND is_archived = '{{ is_archived }}'
AND limit = '{{ limit }}'
AND offset = '{{ offset }}'
AND tags = '{{ tags }}'
AND teams = '{{ teams }}'
AND production_status = '{{ production_status }}'
AND distribution_channel = '{{ distribution_channel }}'
AND search = '{{ search }}'
AND value_type = '{{ value_type }}'
AND created_by = '{{ created_by }}'
AND flag_ids = '{{ flag_ids }}'
AND staleness_status = '{{ staleness_status }}'
AND saved_filter_id = '{{ saved_filter_id }}'
AND sort = '{{ sort }}'
AND page[limit] = '{{ page[limit] }}'
AND page[offset] = '{{ page[offset] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_feature_flag"
    values={[
        { label: 'create_feature_flag', value: 'create_feature_flag' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_feature_flag">

Creates a new feature flag with variants.

```sql
INSERT INTO datadog.software_delivery.feature_flags (
data,
creation_source
)
SELECT 
'{{ data }}' /* required */,
'{{ creation_source }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: feature_flags
  props:
    - name: data
      description: |
        Data for creating a new feature flag.
      value:
        attributes:
          default_variant_key: "{{ default_variant_key }}"
          description: "{{ description }}"
          distribution_channel: "{{ distribution_channel }}"
          json_schema: "{{ json_schema }}"
          key: "{{ key }}"
          name: "{{ name }}"
          require_approval: {{ require_approval }}
          staleness_status: "{{ staleness_status }}"
          tags:
            - "{{ tags }}"
          value_type: "{{ value_type }}"
          variants:
            - key: "{{ key }}"
              name: "{{ name }}"
              value: "{{ value }}"
        type: "{{ type }}"
    - name: creation_source
      value: "{{ creation_source }}"
      description: Caller-reported history attribution. When omitted, requests whose User-Agent starts with \`terraform-provider-datadog/\` are attributed to \`TF\`. Other requests with no explicit source have no source recorded. A flag created, updated, or archived with \`TF\` attribution is marked as managed by Terraform. Values are case-sensitive. Empty, unrecognized, or repeated values return a 400 Bad Request response.
      description: Caller-reported history attribution. When omitted, requests whose User-Agent starts with \`terraform-provider-datadog/\` are attributed to \`TF\`. Other requests with no explicit source have no source recorded. A flag created, updated, or archived with \`TF\` attribution is marked as managed by Terraform. Values are case-sensitive. Empty, unrecognized, or repeated values return a 400 Bad Request response.
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_feature_flag"
    values={[
        { label: 'update_feature_flag', value: 'update_feature_flag' }
    ]}
>
<TabItem value="update_feature_flag">

Updates an existing feature flag's metadata, including its name,&lt;br /&gt;description, distribution channel, and tags. Does not modify targeting rules or allocations.&lt;br /&gt;&lt;br /&gt;To change the owning team, update `tags` and include a tag of the form&lt;br /&gt;`team:&lt;team-handle&gt;` in the array. `tags` is a full replacement of the&lt;br /&gt;existing tag set (including any `team:` tag), so include every tag you&lt;br /&gt;want to keep, not just the ones you're adding.&lt;br /&gt;&lt;br /&gt;To change the lifecycle, set `staleness_status` to `ACTIVE` (temporary) or `PERMANENT`.&lt;br /&gt;Either value clears any snooze; omit it to keep the lifecycle. Send `staleness_status` in a&lt;br /&gt;separate request from `distribution_channel` or `variants`. Do not copy the top-level&lt;br /&gt;`staleness_status` from a response into the request: that legacy response field is always&lt;br /&gt;`ACTIVE`, so copying it makes a `PERMANENT` flag temporary.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and a distribution channel change in a request without&lt;br /&gt;`variants` requires approval, callers without the Feature Flag Approvals Override permission&lt;br /&gt;receive `201 Created` with a suggestion instead of an updated flag. No fields in the request&lt;br /&gt;are applied. The suggestion contains only the distribution channel change. To update other&lt;br /&gt;fields, such as name, description, JSON schema, and tags, send a separate request without&lt;br /&gt;`distribution_channel`.&lt;br /&gt;&lt;br /&gt;While backend approvals are enabled, a request that includes `distribution_channel` and not&lt;br /&gt;`variants` returns `409 Conflict` if a distribution channel suggestion for the flag is pending,&lt;br /&gt;or approved but not yet applied. No fields are applied, including for callers with override&lt;br /&gt;permission.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and the flag requires approval, a Terraform-attributed&lt;br /&gt;update requires the Feature Flag Approvals Override permission, even for a metadata-only edit.&lt;br /&gt;Without that permission the request returns 403 and creates no suggestion.&lt;br /&gt;&lt;br /&gt;Include `variants` to replace the flag's variants in the same transaction as the other changes.&lt;br /&gt;While backend approvals are enabled, if the flag requires approval and a request with `variants`&lt;br /&gt;edits or deletes existing variants or changes `distribution_channel`, the request returns 403&lt;br /&gt;unless the caller has the Feature Flag Approvals Override permission. A 403 response creates no&lt;br /&gt;suggestion. Otherwise the request returns 409 when a pending suggestion exists for a changed&lt;br /&gt;`distribution_channel`, or when a variant suggestion is pending and the request edits or deletes&lt;br /&gt;any existing variant. For non-Terraform requests, adding variants needs no approval and does not&lt;br /&gt;conflict with pending suggestions, the same as creating a single variant.

```sql
REPLACE datadog.software_delivery.feature_flags
SET 
data = '{{ data }}'
WHERE 
feature_flag_id = '{{ feature_flag_id }}' --required
AND data = '{{ data }}' --required
AND creation_source = '{{ creation_source}}'
RETURNING
data;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="archive_feature_flag"
    values={[
        { label: 'archive_feature_flag', value: 'archive_feature_flag' },
        { label: 'update_feature_flag_approvals', value: 'update_feature_flag_approvals' },
        { label: 'unarchive_feature_flag', value: 'unarchive_feature_flag' }
    ]}
>
<TabItem value="archive_feature_flag">

Archives a feature flag. Archived flags are hidden from the main list but remain accessible&lt;br /&gt;and can be unarchived.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and this change requires approval, callers without&lt;br /&gt;the Feature Flag Approvals Override permission receive `201 Created` with a persisted&lt;br /&gt;suggestion. The change is not applied until the suggestion is approved and applied.&lt;br /&gt;Use the returned suggestion ID with `GetFlagSuggestion`, `ApproveFlagSuggestion`,&lt;br /&gt;`RejectFlagSuggestion`, or `DeleteFlagSuggestion`.&lt;br /&gt;&lt;br /&gt;While backend approvals are enabled, a conflicting suggestion that is pending, or approved but&lt;br /&gt;not yet applied, returns `409 Conflict` without applying the change, including for callers with&lt;br /&gt;override permission or when approval is no longer required.&lt;br /&gt;&lt;br /&gt;If backend approvals are enabled and the flag requires approval, a Terraform-attributed archive&lt;br /&gt;returns 403 instead of creating a suggestion, unless the caller has the Feature Flag Approvals&lt;br /&gt;Override permission.

```sql
EXEC datadog.software_delivery.feature_flags.archive_feature_flag 
@feature_flag_id='{{ feature_flag_id }}' --required, 
@creation_source='{{ creation_source }}'
;
```
</TabItem>
<TabItem value="update_feature_flag_approvals">

Enables or disables the approval requirement for a feature flag. Requires the Feature&lt;br /&gt;Flag Write permission and contributor or editor access to the flag. Disabling approvals&lt;br /&gt;also requires the Feature Flag Approvals Override permission, even if approvals are already disabled.&lt;br /&gt;This operation updates the setting directly and does not create a suggestion. Changing the setting&lt;br /&gt;returns `409 Conflict` when a pending experiment request or a running approved experiment uses the flag.

```sql
EXEC datadog.software_delivery.feature_flags.update_feature_flag_approvals 
@feature_flag_id='{{ feature_flag_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="unarchive_feature_flag">

Unarchives a previously archived feature flag, making it visible in the main list again.&lt;br /&gt;&lt;br /&gt;When backend approvals are enabled and this change requires approval, callers without&lt;br /&gt;the Feature Flag Approvals Override permission receive `201 Created` with a persisted&lt;br /&gt;suggestion. The change is not applied until the suggestion is approved and applied.&lt;br /&gt;Use the returned suggestion ID with `GetFlagSuggestion`, `ApproveFlagSuggestion`,&lt;br /&gt;`RejectFlagSuggestion`, or `DeleteFlagSuggestion`.&lt;br /&gt;&lt;br /&gt;While backend approvals are enabled, a conflicting suggestion that is pending, or approved but&lt;br /&gt;not yet applied, returns `409 Conflict` without applying the change, including for callers with&lt;br /&gt;override permission or when approval is no longer required.&lt;br /&gt;&lt;br /&gt;If backend approvals are enabled and the flag requires approval, a Terraform-attributed&lt;br /&gt;unarchive returns 403 instead of creating a suggestion, unless the caller has the Feature Flag&lt;br /&gt;Approvals Override permission.

```sql
EXEC datadog.software_delivery.feature_flags.unarchive_feature_flag 
@feature_flag_id='{{ feature_flag_id }}' --required, 
@creation_source='{{ creation_source }}'
;
```
</TabItem>
</Tabs>
