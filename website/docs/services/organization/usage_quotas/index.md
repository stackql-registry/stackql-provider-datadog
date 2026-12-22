--- 
title: usage_quotas
hide_title: false
hide_table_of_contents: false
keywords:
  - usage_quotas
  - organization
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the usage_quotas resource in the datadog organization service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>usage_quotas</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="usage_quotas" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.organization.usage_quotas" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_quota"
    values={[
        { label: 'get_quota', value: 'get_quota' },
        { label: 'list_quotas', value: 'list_quotas' }
    ]}
>
<TabItem value="get_quota">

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
    <td>An opaque usage quota identifier. Clients must pass this value back verbatim in update and delete requests and must not infer any structure from it. (example: MTIzNB9haV9jcmVkaXRzH3VzZXJfaGFuZGxlOl9fQUxMX18)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a usage quota.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API resource type for a usage quota. (quotas) (example: quotas)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_quotas">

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
    <td>An opaque usage quota identifier. Clients must pass this value back verbatim in update and delete requests and must not infer any structure from it. (example: MTIzNB9haV9jcmVkaXRzH3VzZXJfaGFuZGxlOl9fQUxMX18)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a usage quota.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API resource type for a usage quota. (quotas) (example: quotas)</td>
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
    <td><a href="#get_quota"><CopyableCode code="get_quota" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-quota_namespace"><code>quota_namespace</code></a>, <a href="#parameter-id"><code>id</code></a></td>
    <td><a href="#parameter-include_descendants"><code>include_descendants</code></a></td>
    <td>Returns a usage quota's current configuration by its opaque identifier. Scheduled limits are returned separately until they take effect, after which they are returned as the current limit.&lt;br /&gt;&lt;br /&gt;By default, you can retrieve quotas from your organization and authorized descendant organizations in the same data center. Set `include_descendants=false` to restrict access to your organization.&lt;br /&gt;&lt;br /&gt;A quota remains readable after its associated user, role, or team is deleted. Requires `billing_read` or `billing_edit`.</td>
</tr>
<tr>
    <td><a href="#list_quotas"><CopyableCode code="list_quotas" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-quota_namespace"><code>quota_namespace</code></a></td>
    <td><a href="#parameter-include_descendants"><code>include_descendants</code></a>, <a href="#parameter-page[cursor]"><code>page[cursor]</code></a>, <a href="#parameter-page[limit]"><code>page[limit]</code></a></td>
    <td>Lists usage quotas for the caller's organization in a quota namespace. You can optionally include&lt;br /&gt;descendant organizations in the same data center as the caller. Requires the `billing_read` or&lt;br /&gt;`billing_edit` permission.</td>
</tr>
<tr>
    <td><a href="#create_quotas"><CopyableCode code="create_quotas" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-quota_namespace"><code>quota_namespace</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td><a href="#parameter-include_descendants"><code>include_descendants</code></a>, <a href="#parameter-create_only"><code>create_only</code></a></td>
    <td>Creates or updates one or more usage quotas by scope. If a quota already exists for a supplied scope, it is updated.&lt;br /&gt;Otherwise, a quota is created only when `usage_limit` and `enforced` are provided.&lt;br /&gt;Set `create_only=true` to atomically create exactly one quota in the caller's organization and reject an&lt;br /&gt;existing quota with `409` instead of updating it. This mode does not support pending limits or descendant writes.&lt;br /&gt;Repeated create-only requests do not replay the original response. If a response is lost, a retry can return `409`&lt;br /&gt;even if the first request succeeded; reconcile the outcome before retrying or importing the quota.&lt;br /&gt;For the organization-wide quota, `pending_usage_limit` schedules a limit for the next usage period and can&lt;br /&gt;accompany an immediate limit or update an existing quota by itself.&lt;br /&gt;Scheduled changes follow `include_descendants` like the other fields. Requires the `billing_edit` permission.&lt;br /&gt;&lt;br /&gt;### Quota namespaces and scope keys&lt;br /&gt;&lt;br /&gt;The `quota_namespace` path parameter selects the product whose usage quotas are managed. Each namespace&lt;br /&gt;supports its own scope keys, described below. Omit `scope` for the organization-wide quota.&lt;br /&gt;&lt;br /&gt;#### `ai_credits` scope keys&lt;br /&gt;&lt;br /&gt;Each item's `scope` contains exactly one of the following keys.&lt;br /&gt;&lt;br /&gt;**`user_handle`**&lt;br /&gt;&lt;br /&gt;- **Value:** One of the following:&lt;br /&gt;  - A user's handle, such as `jane@example.com`. User handles are returned in the&lt;br /&gt;    `data&#91;&#93;.attributes.handle` field by the&lt;br /&gt;    &#91;Users API&#93;(https:​//docs.datadoghq.com/api/latest/users/#list-all-users).&lt;br /&gt;  - `"*"`, the default quota applied to users without a specific quota.&lt;br /&gt;  - `"*agents*"`, the quota shared by all autonomous agents.&lt;br /&gt;- **Validation:** A specific handle must identify an existing user in the caller's organization when&lt;br /&gt;  `include_descendants` is false. When `include_descendants` is true, the handle must exist in the caller's&lt;br /&gt;  organization or in at least one targeted descendant organization. The quota is then applied only to the&lt;br /&gt;  organizations where the handle exists, and the item fails only if the handle exists in none of them.&lt;br /&gt;&lt;br /&gt;**`role_uuid`**&lt;br /&gt;&lt;br /&gt;- **Value:** The UUID of a role, for example `12345678-1234-1234-1234-123456789012`. `"*"` is not accepted&lt;br /&gt;  because there is no default role quota. Role UUIDs are returned in the `data&#91;&#93;.id` field by the&lt;br /&gt;  &#91;Roles API&#93;(https:​//docs.datadoghq.com/api/latest/roles/#list-roles).&lt;br /&gt;- **Validation:** The role must exist in the caller's organization. Role UUIDs are unique, so&lt;br /&gt;  `include_descendants` has no effect on a `role_uuid` scope: the role is validated against the caller's&lt;br /&gt;  organization only.&lt;br /&gt;&lt;br /&gt;**`team_id`** (private preview)&lt;br /&gt;&lt;br /&gt;- **Value:** The ID of a team. Team IDs are returned in the `data&#91;&#93;.id` field by the&lt;br /&gt;  &#91;Teams API&#93;(https:​//docs.datadoghq.com/api/latest/teams/get-all-teams/).&lt;br /&gt;- **Availability:** Quotas on `team_id` are in private preview. Contact your Datadog account team to request access.</td>
</tr>
<tr>
    <td><a href="#update_quota"><CopyableCode code="update_quota" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-quota_namespace"><code>quota_namespace</code></a>, <a href="#parameter-id"><code>id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td><a href="#parameter-include_descendants"><code>include_descendants</code></a></td>
    <td>Updates the supplied fields on a usage quota. Setting `enforced=false` clears any pending change atomically, including when enforcement is already disabled. Other immediate updates preserve future pending changes when `pending_usage_limit` is omitted. For an organization-wide quota, `pending_usage_limit` schedules a limit for the next usage period. The quota must belong to the caller's organization or one of its descendants, and its opaque identifier must belong to the requested quota namespace. Requires the `billing_edit` permission.</td>
</tr>
<tr>
    <td><a href="#delete_quota"><CopyableCode code="delete_quota" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-quota_namespace"><code>quota_namespace</code></a>, <a href="#parameter-id"><code>id</code></a></td>
    <td><a href="#parameter-include_descendants"><code>include_descendants</code></a></td>
    <td>Deletes a usage quota by its opaque identifier. The quota must belong to the caller's organization or one of its descendants, and its opaque identifier must belong to the requested quota namespace. Requires the `billing_edit` permission.</td>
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
<tr id="parameter-id">
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>The opaque quota identifier returned by a previous list or create request. Clients must pass this value verbatim.</td>
</tr>
<tr id="parameter-quota_namespace">
    <td><CopyableCode code="quota_namespace" /></td>
    <td><code>string</code></td>
    <td>The product-specific namespace whose usage quotas are being managed.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-create_only">
    <td><CopyableCode code="create_only" /></td>
    <td><code>boolean</code></td>
    <td>Create one quota without updating an existing quota. Requires exactly one item that specifies `usage_limit` and `enforced`, omits `pending_usage_limit`, and sets `include_descendants=false`. The quota belongs to the caller's organization. An existing quota returns `409` without being modified.</td>
</tr>
<tr id="parameter-include_descendants">
    <td><CopyableCode code="include_descendants" /></td>
    <td><code>boolean</code></td>
    <td>Allow access to authorized descendant organizations in the same data center. When false, an identifier belonging to any other organization returns 403. Defaults to true for ID-based operations to preserve existing descendant access.</td>
</tr>
<tr id="parameter-page[cursor]">
    <td><CopyableCode code="page[cursor]" /></td>
    <td><code>string</code></td>
    <td>An opaque cursor from a previous response's `meta.page.next_cursor` used to retrieve the next page.</td>
</tr>
<tr id="parameter-page[limit]">
    <td><CopyableCode code="page[limit]" /></td>
    <td><code>integer (int64)</code></td>
    <td>The number of usage quotas to return per page.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_quota"
    values={[
        { label: 'get_quota', value: 'get_quota' },
        { label: 'list_quotas', value: 'list_quotas' }
    ]}
>
<TabItem value="get_quota">

Returns a usage quota's current configuration by its opaque identifier. Scheduled limits are returned separately until they take effect, after which they are returned as the current limit.&lt;br /&gt;&lt;br /&gt;By default, you can retrieve quotas from your organization and authorized descendant organizations in the same data center. Set `include_descendants=false` to restrict access to your organization.&lt;br /&gt;&lt;br /&gt;A quota remains readable after its associated user, role, or team is deleted. Requires `billing_read` or `billing_edit`.

```sql
SELECT
id,
attributes,
type
FROM datadog.organization.usage_quotas
WHERE quota_namespace = '{{ quota_namespace }}' -- required
AND id = '{{ id }}' -- required
AND include_descendants = '{{ include_descendants }}'
;
```
</TabItem>
<TabItem value="list_quotas">

Lists usage quotas for the caller's organization in a quota namespace. You can optionally include&lt;br /&gt;descendant organizations in the same data center as the caller. Requires the `billing_read` or&lt;br /&gt;`billing_edit` permission.

```sql
SELECT
id,
attributes,
type
FROM datadog.organization.usage_quotas
WHERE quota_namespace = '{{ quota_namespace }}' -- required
AND include_descendants = '{{ include_descendants }}'
AND page[cursor] = '{{ page[cursor] }}'
AND page[limit] = '{{ page[limit] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_quotas"
    values={[
        { label: 'create_quotas', value: 'create_quotas' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_quotas">

Creates or updates one or more usage quotas by scope. If a quota already exists for a supplied scope, it is updated.&lt;br /&gt;Otherwise, a quota is created only when `usage_limit` and `enforced` are provided.&lt;br /&gt;Set `create_only=true` to atomically create exactly one quota in the caller's organization and reject an&lt;br /&gt;existing quota with `409` instead of updating it. This mode does not support pending limits or descendant writes.&lt;br /&gt;Repeated create-only requests do not replay the original response. If a response is lost, a retry can return `409`&lt;br /&gt;even if the first request succeeded; reconcile the outcome before retrying or importing the quota.&lt;br /&gt;For the organization-wide quota, `pending_usage_limit` schedules a limit for the next usage period and can&lt;br /&gt;accompany an immediate limit or update an existing quota by itself.&lt;br /&gt;Scheduled changes follow `include_descendants` like the other fields. Requires the `billing_edit` permission.&lt;br /&gt;&lt;br /&gt;### Quota namespaces and scope keys&lt;br /&gt;&lt;br /&gt;The `quota_namespace` path parameter selects the product whose usage quotas are managed. Each namespace&lt;br /&gt;supports its own scope keys, described below. Omit `scope` for the organization-wide quota.&lt;br /&gt;&lt;br /&gt;#### `ai_credits` scope keys&lt;br /&gt;&lt;br /&gt;Each item's `scope` contains exactly one of the following keys.&lt;br /&gt;&lt;br /&gt;**`user_handle`**&lt;br /&gt;&lt;br /&gt;- **Value:** One of the following:&lt;br /&gt;  - A user's handle, such as `jane@example.com`. User handles are returned in the&lt;br /&gt;    `data&#91;&#93;.attributes.handle` field by the&lt;br /&gt;    &#91;Users API&#93;(https:​//docs.datadoghq.com/api/latest/users/#list-all-users).&lt;br /&gt;  - `"*"`, the default quota applied to users without a specific quota.&lt;br /&gt;  - `"*agents*"`, the quota shared by all autonomous agents.&lt;br /&gt;- **Validation:** A specific handle must identify an existing user in the caller's organization when&lt;br /&gt;  `include_descendants` is false. When `include_descendants` is true, the handle must exist in the caller's&lt;br /&gt;  organization or in at least one targeted descendant organization. The quota is then applied only to the&lt;br /&gt;  organizations where the handle exists, and the item fails only if the handle exists in none of them.&lt;br /&gt;&lt;br /&gt;**`role_uuid`**&lt;br /&gt;&lt;br /&gt;- **Value:** The UUID of a role, for example `12345678-1234-1234-1234-123456789012`. `"*"` is not accepted&lt;br /&gt;  because there is no default role quota. Role UUIDs are returned in the `data&#91;&#93;.id` field by the&lt;br /&gt;  &#91;Roles API&#93;(https:​//docs.datadoghq.com/api/latest/roles/#list-roles).&lt;br /&gt;- **Validation:** The role must exist in the caller's organization. Role UUIDs are unique, so&lt;br /&gt;  `include_descendants` has no effect on a `role_uuid` scope: the role is validated against the caller's&lt;br /&gt;  organization only.&lt;br /&gt;&lt;br /&gt;**`team_id`** (private preview)&lt;br /&gt;&lt;br /&gt;- **Value:** The ID of a team. Team IDs are returned in the `data&#91;&#93;.id` field by the&lt;br /&gt;  &#91;Teams API&#93;(https:​//docs.datadoghq.com/api/latest/teams/get-all-teams/).&lt;br /&gt;- **Availability:** Quotas on `team_id` are in private preview. Contact your Datadog account team to request access.

```sql
INSERT INTO datadog.organization.usage_quotas (
data,
quota_namespace,
include_descendants,
create_only
)
SELECT 
'{{ data }}' /* required */,
'{{ quota_namespace }}',
'{{ include_descendants }}',
'{{ create_only }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: usage_quotas
  props:
    - name: quota_namespace
      value: "{{ quota_namespace }}"
      description: Required parameter for the usage_quotas resource.
    - name: data
      description: |
        A bulk list of usage quota resources to create or update by scope.
      value:
        - attributes:
            enforced: {{ enforced }}
            pending_usage_limit: {{ pending_usage_limit }}
            scope: "{{ scope }}"
            usage_limit: {{ usage_limit }}
          type: "{{ type }}"
    - name: include_descendants
      value: {{ include_descendants }}
      description: Whether to write every item in the request to the caller's organization and all of its descendant organizations, instead of only the caller's organization. Only descendants in the same data center are supported. For a user-handle scope, the quota is applied only to the caller's organization and to descendant organizations where that user handle exists; the item fails only if the handle exists in none of them.
      description: Whether to write every item in the request to the caller's organization and all of its descendant organizations, instead of only the caller's organization. Only descendants in the same data center are supported. For a user-handle scope, the quota is applied only to the caller's organization and to descendant organizations where that user handle exists; the item fails only if the handle exists in none of them.
    - name: create_only
      value: {{ create_only }}
      description: Create one quota without updating an existing quota. Requires exactly one item that specifies \`usage_limit\` and \`enforced\`, omits \`pending_usage_limit\`, and sets \`include_descendants=false\`. The quota belongs to the caller's organization. An existing quota returns \`409\` without being modified.
      description: Create one quota without updating an existing quota. Requires exactly one item that specifies \`usage_limit\` and \`enforced\`, omits \`pending_usage_limit\`, and sets \`include_descendants=false\`. The quota belongs to the caller's organization. An existing quota returns \`409\` without being modified.
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_quota"
    values={[
        { label: 'update_quota', value: 'update_quota' }
    ]}
>
<TabItem value="update_quota">

Updates the supplied fields on a usage quota. Setting `enforced=false` clears any pending change atomically, including when enforcement is already disabled. Other immediate updates preserve future pending changes when `pending_usage_limit` is omitted. For an organization-wide quota, `pending_usage_limit` schedules a limit for the next usage period. The quota must belong to the caller's organization or one of its descendants, and its opaque identifier must belong to the requested quota namespace. Requires the `billing_edit` permission.

```sql
UPDATE datadog.organization.usage_quotas
SET 
data = '{{ data }}'
WHERE 
quota_namespace = '{{ quota_namespace }}' --required
AND id = '{{ id }}' --required
AND data = '{{ data }}' --required
AND include_descendants = {{ include_descendants}}
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_quota"
    values={[
        { label: 'delete_quota', value: 'delete_quota' }
    ]}
>
<TabItem value="delete_quota">

Deletes a usage quota by its opaque identifier. The quota must belong to the caller's organization or one of its descendants, and its opaque identifier must belong to the requested quota namespace. Requires the `billing_edit` permission.

```sql
DELETE FROM datadog.organization.usage_quotas
WHERE quota_namespace = '{{ quota_namespace }}' --required
AND id = '{{ id }}' --required
AND include_descendants = '{{ include_descendants }}'
;
```
</TabItem>
</Tabs>
