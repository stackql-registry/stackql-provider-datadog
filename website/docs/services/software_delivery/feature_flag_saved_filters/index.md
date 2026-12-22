--- 
title: feature_flag_saved_filters
hide_title: false
hide_table_of_contents: false
keywords:
  - feature_flag_saved_filters
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the feature_flag_saved_filters resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>feature_flag_saved_filters</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="feature_flag_saved_filters" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.feature_flag_saved_filters" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_saved_filter"
    values={[
        { label: 'get_saved_filter', value: 'get_saved_filter' },
        { label: 'list_saved_filters', value: 'list_saved_filters' }
    ]}
>
<TabItem value="get_saved_filter">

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
    <td>The ID of the saved filter. (example: 550e8400-e29b-41d4-a716-446655440090)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Saved filter details, including the full targeting rules and conditions.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The saved filter resource type. (saved-filters) (example: saved-filters)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_saved_filters">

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
    <td>The ID of the saved filter. (example: 550e8400-e29b-41d4-a716-446655440090)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Saved filter details in a list response, including how many feature flags reference the filter. Targeting rules are included only when the request sets `include_rules` to true.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The saved filter resource type. (saved-filters) (example: saved-filters)</td>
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
    <td><a href="#get_saved_filter"><CopyableCode code="get_saved_filter" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-saved_filter_id"><code>saved_filter_id</code></a></td>
    <td></td>
    <td>Returns a saved filter by ID, including its full targeting rules, conditions, and values.&lt;br /&gt;Supports both saved lists and saved rules. Targeting rules are combined with OR,&lt;br /&gt;and conditions within each rule are combined with AND.&lt;br /&gt;Returns the stored filter definition rather than evaluating it against users or organizations.&lt;br /&gt;Archived filters can be retrieved. Filters that are deleted or belong to another organization return a not found error.</td>
</tr>
<tr>
    <td><a href="#list_saved_filters"><CopyableCode code="list_saved_filters" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-search"><code>search</code></a>, <a href="#parameter-offset"><code>offset</code></a>, <a href="#parameter-include_archived"><code>include_archived</code></a>, <a href="#parameter-include_rules"><code>include_rules</code></a></td>
    <td>Returns a page of saved filters for the organization, each with the number of feature flags that reference it.&lt;br /&gt;Page size is fixed at 50; paginate by stepping `offset`. The `meta.total` field carries the full count.&lt;br /&gt;Each item includes `migration_metadata` when present, which lets a migration tool match filters against its&lt;br /&gt;source system without fetching each one individually.</td>
</tr>
<tr>
    <td><a href="#create_saved_filter"><CopyableCode code="create_saved_filter" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Creates a saved filter: a reusable set of targeting conditions that many feature flags can reference.&lt;br /&gt;Datadog generates the saved filter ID; use the `data.id` returned in the response to reference the filter&lt;br /&gt;from dependent operations.&lt;br /&gt;Supports both `RULES` and `LIST` filters. Must contain at least one targeting rule.&lt;br /&gt;Filter names are unique within an organization, so a name that is already in use returns `409 Conflict`.&lt;br /&gt;Saved filters cannot reference other saved filters; a condition carrying a saved filter reference returns&lt;br /&gt;`400 Bad Request`. A saved filter can be referenced from a feature flag's allocation targeting rules and&lt;br /&gt;from experiment protocol targeting rules.&lt;br /&gt;The optional `migration_metadata` attribute is returned by this operation and by the list operation, which&lt;br /&gt;lets a migration tool recognize the filters it has already imported and make a re-run idempotent.</td>
</tr>
<tr>
    <td><a href="#update_saved_filter_attributes"><CopyableCode code="update_saved_filter_attributes" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-saved_filter_id"><code>saved_filter_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Partially updates a saved filter. Supports both `LIST` and `RULES` filters.&lt;br /&gt;Supply at least one of `name`, `description`, or `targeting_rules`. Omitted or null fields&lt;br /&gt;are preserved. Supplying `targeting_rules` replaces the entire collection and propagates&lt;br /&gt;changes to every feature flag that references the saved filter.&lt;br /&gt;Metadata-only updates do not require edit permission or approval on those feature flags.&lt;br /&gt;Rule updates require edit permission on all consumer flags and are rejected when approval&lt;br /&gt;is required, unless the caller has the `feature_flag_approvals_override` permission.&lt;br /&gt;The optional `last_updated_at` field detects stale updates. It does not set the update time.</td>
</tr>
<tr>
    <td><a href="#archive_saved_filter"><CopyableCode code="archive_saved_filter" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-saved_filter_id"><code>saved_filter_id</code></a></td>
    <td></td>
    <td>Archives a saved filter. Archived saved filters are hidden from the default saved-filter list and cannot be newly referenced by feature flags.&lt;br /&gt;Feature flags that already reference the filter continue to evaluate it. Archived saved filters remain retrievable by ID.&lt;br /&gt;&lt;br /&gt;Archiving an already archived saved filter succeeds without changing its original archive timestamp.&lt;br /&gt;Saved filters that are deleted or belong to another organization return a not found error.&lt;br /&gt;No request body is required. A successful request returns no response body.</td>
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
<tr id="parameter-saved_filter_id">
    <td><CopyableCode code="saved_filter_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The ID of the saved filter to archive. (example: 550e8400-e29b-41d4-a716-446655440090)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-include_archived">
    <td><CopyableCode code="include_archived" /></td>
    <td><code>boolean</code></td>
    <td>If `true`, include archived saved filters. Defaults to `false`. (example: false)</td>
</tr>
<tr id="parameter-include_rules">
    <td><CopyableCode code="include_rules" /></td>
    <td><code>boolean</code></td>
    <td>If `true`, include the full targeting rules and conditions for each saved filter. Defaults to `false`. (example: false)</td>
</tr>
<tr id="parameter-offset">
    <td><CopyableCode code="offset" /></td>
    <td><code>integer (int64)</code></td>
    <td>The page offset. Must be zero or greater. Page size is fixed at 50. (example: 0)</td>
</tr>
<tr id="parameter-search">
    <td><CopyableCode code="search" /></td>
    <td><code>string</code></td>
    <td>Filter saved filters by a case-insensitive substring match on the name. (example: early access)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_saved_filter"
    values={[
        { label: 'get_saved_filter', value: 'get_saved_filter' },
        { label: 'list_saved_filters', value: 'list_saved_filters' }
    ]}
>
<TabItem value="get_saved_filter">

Returns a saved filter by ID, including its full targeting rules, conditions, and values.&lt;br /&gt;Supports both saved lists and saved rules. Targeting rules are combined with OR,&lt;br /&gt;and conditions within each rule are combined with AND.&lt;br /&gt;Returns the stored filter definition rather than evaluating it against users or organizations.&lt;br /&gt;Archived filters can be retrieved. Filters that are deleted or belong to another organization return a not found error.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.feature_flag_saved_filters
WHERE saved_filter_id = '{{ saved_filter_id }}' -- required
;
```
</TabItem>
<TabItem value="list_saved_filters">

Returns a page of saved filters for the organization, each with the number of feature flags that reference it.&lt;br /&gt;Page size is fixed at 50; paginate by stepping `offset`. The `meta.total` field carries the full count.&lt;br /&gt;Each item includes `migration_metadata` when present, which lets a migration tool match filters against its&lt;br /&gt;source system without fetching each one individually.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.feature_flag_saved_filters
WHERE search = '{{ search }}'
AND offset = '{{ offset }}'
AND include_archived = '{{ include_archived }}'
AND include_rules = '{{ include_rules }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_saved_filter"
    values={[
        { label: 'create_saved_filter', value: 'create_saved_filter' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_saved_filter">

Creates a saved filter: a reusable set of targeting conditions that many feature flags can reference.&lt;br /&gt;Datadog generates the saved filter ID; use the `data.id` returned in the response to reference the filter&lt;br /&gt;from dependent operations.&lt;br /&gt;Supports both `RULES` and `LIST` filters. Must contain at least one targeting rule.&lt;br /&gt;Filter names are unique within an organization, so a name that is already in use returns `409 Conflict`.&lt;br /&gt;Saved filters cannot reference other saved filters; a condition carrying a saved filter reference returns&lt;br /&gt;`400 Bad Request`. A saved filter can be referenced from a feature flag's allocation targeting rules and&lt;br /&gt;from experiment protocol targeting rules.&lt;br /&gt;The optional `migration_metadata` attribute is returned by this operation and by the list operation, which&lt;br /&gt;lets a migration tool recognize the filters it has already imported and make a re-run idempotent.

```sql
INSERT INTO datadog.software_delivery.feature_flag_saved_filters (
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
- name: feature_flag_saved_filters
  props:
    - name: data
      description: |
        The saved filter to create.
      value:
        attributes:
          creation_type: "{{ creation_type }}"
          description: "{{ description }}"
          migration_metadata: "{{ migration_metadata }}"
          name: "{{ name }}"
          targeting_rules:
            - conditions: "{{ conditions }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_saved_filter_attributes"
    values={[
        { label: 'update_saved_filter_attributes', value: 'update_saved_filter_attributes' }
    ]}
>
<TabItem value="update_saved_filter_attributes">

Partially updates a saved filter. Supports both `LIST` and `RULES` filters.&lt;br /&gt;Supply at least one of `name`, `description`, or `targeting_rules`. Omitted or null fields&lt;br /&gt;are preserved. Supplying `targeting_rules` replaces the entire collection and propagates&lt;br /&gt;changes to every feature flag that references the saved filter.&lt;br /&gt;Metadata-only updates do not require edit permission or approval on those feature flags.&lt;br /&gt;Rule updates require edit permission on all consumer flags and are rejected when approval&lt;br /&gt;is required, unless the caller has the `feature_flag_approvals_override` permission.&lt;br /&gt;The optional `last_updated_at` field detects stale updates. It does not set the update time.

```sql
UPDATE datadog.software_delivery.feature_flag_saved_filters
SET 
data = '{{ data }}'
WHERE 
saved_filter_id = '{{ saved_filter_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="archive_saved_filter"
    values={[
        { label: 'archive_saved_filter', value: 'archive_saved_filter' }
    ]}
>
<TabItem value="archive_saved_filter">

Archives a saved filter. Archived saved filters are hidden from the default saved-filter list and cannot be newly referenced by feature flags.&lt;br /&gt;Feature flags that already reference the filter continue to evaluate it. Archived saved filters remain retrievable by ID.&lt;br /&gt;&lt;br /&gt;Archiving an already archived saved filter succeeds without changing its original archive timestamp.&lt;br /&gt;Saved filters that are deleted or belong to another organization return a not found error.&lt;br /&gt;No request body is required. A successful request returns no response body.

```sql
EXEC datadog.software_delivery.feature_flag_saved_filters.archive_saved_filter 
@saved_filter_id='{{ saved_filter_id }}' --required 
;
```
</TabItem>
</Tabs>
