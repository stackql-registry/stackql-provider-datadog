--- 
title: remediation_groups
hide_title: false
hide_table_of_contents: false
keywords:
  - remediation_groups
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the remediation_groups resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>remediation_groups</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="remediation_groups" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.remediation_groups" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_remediation_group"
    values={[
        { label: 'get_remediation_group', value: 'get_remediation_group' },
        { label: 'search_remediation_groups', value: 'search_remediation_groups' }
    ]}
>
<TabItem value="get_remediation_group">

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
    <td>Unique identifier of the group, which stays the same across searches. The get remediation group endpoint takes it as `remediation_group_id`. Treat it as an opaque string. (example: sca.package_update:eyJlY29zeXN0ZW0iOiJucG0iLCJyZWNvbW1lbmRlZF9uYW1lIjoibG9kYXNoIiwicmVwb3NpdG9yeV9pZCI6ImdpdGh1Yi5jb20vYWNtZS9hcGkifQ)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a remediation group. Each group includes one remediation details object, which describes the change to make: `package_update` for library vulnerabilities, or `image_update` for host and container vulnerabilities.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Relationships of a remediation group.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Remediation groups resource type. (remediation_groups) (default: remediation_groups, example: remediation_groups)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="search_remediation_groups">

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
    <td>Unique identifier of the group, which stays the same across searches. The get remediation group endpoint takes it as `remediation_group_id`. Treat it as an opaque string. (example: sca.package_update:eyJlY29zeXN0ZW0iOiJucG0iLCJyZWNvbW1lbmRlZF9uYW1lIjoibG9kYXNoIiwicmVwb3NpdG9yeV9pZCI6ImdpdGh1Yi5jb20vYWNtZS9hcGkifQ)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a remediation group. Each group includes one remediation details object, which describes the change to make: `package_update` for library vulnerabilities, or `image_update` for host and container vulnerabilities.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Relationships of a remediation group.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Remediation groups resource type. (remediation_groups) (default: remediation_groups, example: remediation_groups)</td>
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
    <td><a href="#get_remediation_group"><CopyableCode code="get_remediation_group" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-remediation_group_id"><code>remediation_group_id</code></a></td>
    <td></td>
    <td>Get a remediation group of your organization. A remediation group gathers the security findings that one&lt;br /&gt;change fixes, such as updating a package in a repository or upgrading an image.&lt;br /&gt;&lt;br /&gt;To identify the group, use the `id` that the&lt;br /&gt;&#91;search remediation groups endpoint&#93;(https:​//docs.datadoghq.com/api/latest/security-monitoring/#search-remediation-groups)&lt;br /&gt;returns for it.&lt;br /&gt;&lt;br /&gt;The group has the same attributes as in a search, with these differences:&lt;br /&gt;&lt;br /&gt;- The group's case is always added to `included`.&lt;br /&gt;- Its owner lists include up to 100 owners instead of 5.&lt;br /&gt;- When the group has no open findings left, its counts and its details object cover its auto-closed findings.&lt;br /&gt;- When the group has no findings left, open or auto-closed, but has a case, it is returned with zero counts.&lt;br /&gt;  Its details object has zero counts and no `target_version`.&lt;br /&gt;- When the group has neither findings nor a case, the request returns 404.&lt;br /&gt;&lt;br /&gt;This endpoint requires the `cases_read` permission and one of the permissions listed below.</td>
</tr>
<tr>
    <td><a href="#search_remediation_groups"><CopyableCode code="search_remediation_groups" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-filter[finding_type]"><code>filter[finding_type]</code></a>, <a href="#parameter-filter[query]"><code>filter[query]</code></a>, <a href="#parameter-filter[status]"><code>filter[status]</code></a>, <a href="#parameter-filter[assignee_id]"><code>filter[assignee_id]</code></a>, <a href="#parameter-sort"><code>sort</code></a>, <a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a>, <a href="#parameter-include"><code>include</code></a></td>
    <td>Search the remediation groups of your organization. A remediation group gathers the open security findings&lt;br /&gt;that one change fixes, such as updating a package in a repository or upgrading an image.&lt;br /&gt;&lt;br /&gt;Each group includes one remediation details object, which describes the change to make: `package_update` for&lt;br /&gt;library vulnerabilities (`library_vulnerability`), or `image_update` for host and container vulnerabilities&lt;br /&gt;(`host_and_container_vulnerability`).&lt;br /&gt;&lt;br /&gt;Groups are computed from the attributes of security findings, described in the&lt;br /&gt;&#91;security findings schema&#93;(https:​//docs.datadoghq.com/security/guide/findings-schema/). The description of&lt;br /&gt;each remediation details object lists the findings that the group gathers and the attribute each field comes&lt;br /&gt;from.&lt;br /&gt;&lt;br /&gt;For a closed group with no open findings, the counts and query cover its auto-closed findings.&lt;br /&gt;&lt;br /&gt;In addition to one of the permissions listed below, this endpoint requires the `cases_read` permission.</td>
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
<tr id="parameter-remediation_group_id">
    <td><CopyableCode code="remediation_group_id" /></td>
    <td><code>string</code></td>
    <td>ID of the remediation group, the `id` that the search remediation groups endpoint returns in `data&#91;&#93;.id`. Treat it as an opaque string. (example: sca.package_update:eyJlY29zeXN0ZW0iOiJucG0iLCJyZWNvbW1lbmRlZF9uYW1lIjoibG9kYXNoIiwicmVwb3NpdG9yeV9pZCI6ImdpdGh1Yi5jb20vYWNtZS9hcGkifQ)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[assignee_id]">
    <td><CopyableCode code="filter[assignee_id]" /></td>
    <td><code>array</code></td>
    <td>Returns only groups whose case is assigned to this user, given as a user UUID. `unassigned` returns the groups whose case has no assignee and the groups with no case. To match more than one assignee, repeat the parameter, with at most 50 distinct values. (example: &#91;6a1f0c3e-8b2d-4e5f-9a7c-1d2e3f4a5b6c, unassigned&#93;)</td>
</tr>
<tr id="parameter-filter[finding_type]">
    <td><CopyableCode code="filter[finding_type]" /></td>
    <td><code>array</code></td>
    <td>Returns only groups of findings with this `@finding_type` value. To match more than one finding type, repeat the parameter. (example: &#91;library_vulnerability&#93;)</td>
</tr>
<tr id="parameter-filter[query]">
    <td><CopyableCode code="filter[query]" /></td>
    <td><code>string</code></td>
    <td>Returns only groups with at least one open finding that matches the query. Use the security findings search syntax with attributes from the &#91;security findings schema&#93;(https:​//docs.datadoghq.com/security/guide/findings-schema/), prefixed by `@`. For example, `@severity:(critical OR high)` returns groups with at least one critical or high finding. The group's counts still include every finding in the group. The query can be at most 2048 bytes after JSON encoding, and the parameter can appear only once. (example: @severity:(critical OR high))</td>
</tr>
<tr id="parameter-filter[status]">
    <td><CopyableCode code="filter[status]" /></td>
    <td><code>array</code></td>
    <td>Returns only groups with this status. To match more than one status, repeat the parameter. Without it, groups of every status are returned. A closed group with neither open nor auto-closed findings is returned with zero counts, unless the request has `filter&#91;query&#93;`. (example: &#91;triage, open&#93;)</td>
</tr>
<tr id="parameter-include">
    <td><CopyableCode code="include" /></td>
    <td><code>string</code></td>
    <td>Adds each group's case to `included`. `case` is the only supported value.</td>
</tr>
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Page to return, starting at 1. (example: 1)</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Number of groups in a page. (example: 50)</td>
</tr>
<tr id="parameter-sort">
    <td><CopyableCode code="sort" /></td>
    <td><code>string</code></td>
    <td>Comma-separated list of sort fields. Prefix a field with `-` to sort in descending order. `findings.by_severity` sorts by the critical count, then high, medium, low, info, none, and unknown. `findings.total` sorts by the total finding count. By default, groups are sorted by critical count, then high count, then total finding count, all in descending order. Closed groups with no open findings come after the other groups, the group whose case changed most recently first. (example: -findings.by_severity,-findings.total)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_remediation_group"
    values={[
        { label: 'get_remediation_group', value: 'get_remediation_group' },
        { label: 'search_remediation_groups', value: 'search_remediation_groups' }
    ]}
>
<TabItem value="get_remediation_group">

Get a remediation group of your organization. A remediation group gathers the security findings that one&lt;br /&gt;change fixes, such as updating a package in a repository or upgrading an image.&lt;br /&gt;&lt;br /&gt;To identify the group, use the `id` that the&lt;br /&gt;&#91;search remediation groups endpoint&#93;(https:​//docs.datadoghq.com/api/latest/security-monitoring/#search-remediation-groups)&lt;br /&gt;returns for it.&lt;br /&gt;&lt;br /&gt;The group has the same attributes as in a search, with these differences:&lt;br /&gt;&lt;br /&gt;- The group's case is always added to `included`.&lt;br /&gt;- Its owner lists include up to 100 owners instead of 5.&lt;br /&gt;- When the group has no open findings left, its counts and its details object cover its auto-closed findings.&lt;br /&gt;- When the group has no findings left, open or auto-closed, but has a case, it is returned with zero counts.&lt;br /&gt;  Its details object has zero counts and no `target_version`.&lt;br /&gt;- When the group has neither findings nor a case, the request returns 404.&lt;br /&gt;&lt;br /&gt;This endpoint requires the `cases_read` permission and one of the permissions listed below.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.security.remediation_groups
WHERE remediation_group_id = '{{ remediation_group_id }}' -- required
;
```
</TabItem>
<TabItem value="search_remediation_groups">

Search the remediation groups of your organization. A remediation group gathers the open security findings&lt;br /&gt;that one change fixes, such as updating a package in a repository or upgrading an image.&lt;br /&gt;&lt;br /&gt;Each group includes one remediation details object, which describes the change to make: `package_update` for&lt;br /&gt;library vulnerabilities (`library_vulnerability`), or `image_update` for host and container vulnerabilities&lt;br /&gt;(`host_and_container_vulnerability`).&lt;br /&gt;&lt;br /&gt;Groups are computed from the attributes of security findings, described in the&lt;br /&gt;&#91;security findings schema&#93;(https:​//docs.datadoghq.com/security/guide/findings-schema/). The description of&lt;br /&gt;each remediation details object lists the findings that the group gathers and the attribute each field comes&lt;br /&gt;from.&lt;br /&gt;&lt;br /&gt;For a closed group with no open findings, the counts and query cover its auto-closed findings.&lt;br /&gt;&lt;br /&gt;In addition to one of the permissions listed below, this endpoint requires the `cases_read` permission.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.security.remediation_groups
WHERE filter[finding_type] = '{{ filter[finding_type] }}'
AND filter[query] = '{{ filter[query] }}'
AND filter[status] = '{{ filter[status] }}'
AND filter[assignee_id] = '{{ filter[assignee_id] }}'
AND sort = '{{ sort }}'
AND page[size] = '{{ page[size] }}'
AND page[number] = '{{ page[number] }}'
AND include = '{{ include }}'
;
```
</TabItem>
</Tabs>
