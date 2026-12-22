--- 
title: monitoring_batch_migrations
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_batch_migrations
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_batch_migrations resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_batch_migrations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_batch_migrations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_batch_migrations" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_security_monitoring_batch_migrations"
    values={[
        { label: 'list_security_monitoring_batch_migrations', value: 'list_security_monitoring_batch_migrations' }
    ]}
>
<TabItem value="list_security_monitoring_batch_migrations">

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
    <td>The UUID of the batch migration. (example: 7cdb3a75-64fb-46ce-9445-41969e78fe8e)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a batch migration.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of resource for a batch migration. (batchMigration) (example: batchMigration)</td>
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
    <td><a href="#list_security_monitoring_batch_migrations"><CopyableCode code="list_security_monitoring_batch_migrations" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a>, <a href="#parameter-filter[query]"><code>filter[query]</code></a></td>
    <td>List the batch migrations of your organization. A batch migration groups detection&lt;br /&gt;rules from another SIEM that the Datadog Detection Agent translates into Cloud SIEM&lt;br /&gt;detection rules. To retrieve a single batch migration, filter by its ID with&lt;br /&gt;`filter&#91;query&#93;=id:&lt;batch_id&gt;`. Poll this endpoint to follow the progress of a batch&lt;br /&gt;migration through its `status` and `resourceStatusCounts`.</td>
</tr>
<tr>
    <td><a href="#create_security_monitoring_batch_migration"><CopyableCode code="create_security_monitoring_batch_migration" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a batch migration in the `draft` status, together with 1 to 100 initial&lt;br /&gt;resources. Each resource holds one source rule to translate into a Cloud SIEM detection&lt;br /&gt;rule. To load more rules, add them with the add resources endpoint before starting the&lt;br /&gt;batch migration. A batch migration can hold up to 1000 resources. The response does not&lt;br /&gt;include the created resources: list the resources of the batch migration to retrieve them.&lt;br /&gt;Alternatively, use the start-a-rule-proposal endpoint to get a single proposed rule.</td>
</tr>
<tr>
    <td><a href="#update_security_monitoring_batch_migration"><CopyableCode code="update_security_monitoring_batch_migration" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-batch_id"><code>batch_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update the name, description, or tags of a batch migration, in any status. At least&lt;br /&gt;one of these attributes must be provided. Omitted attributes are left unchanged, and&lt;br /&gt;`tags` replaces the full list of tags.</td>
</tr>
<tr>
    <td><a href="#delete_security_monitoring_batch_migration"><CopyableCode code="delete_security_monitoring_batch_migration" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-batch_id"><code>batch_id</code></a></td>
    <td></td>
    <td>Delete a batch migration and its resources. Detection rules that were already&lt;br /&gt;published are not deleted. Returns `409 Conflict` while any resource is `in_progress`&lt;br /&gt;or `publishing`: cancel the batch migration, or wait for publishing to finish, and&lt;br /&gt;then try again.</td>
</tr>
<tr>
    <td><a href="#cancel_security_monitoring_batch_migration"><CopyableCode code="cancel_security_monitoring_batch_migration" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-batch_id"><code>batch_id</code></a></td>
    <td></td>
    <td>Cancel an `in_progress` batch migration. Resources that are `pending` or `in_progress`&lt;br /&gt;become `canceled`. Resources that are already `completed` or `failed` keep their status&lt;br /&gt;and output, so completed resources can still be published. Canceling a `canceled` batch&lt;br /&gt;migration succeeds, so the request can be safely retried. Returns `409 Conflict` if the&lt;br /&gt;batch migration is `draft` or `completed`.</td>
</tr>
<tr>
    <td><a href="#publish_security_monitoring_batch_migration"><CopyableCode code="publish_security_monitoring_batch_migration" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-batch_id"><code>batch_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a Cloud SIEM detection rule from the `output` of each selected `completed`&lt;br /&gt;resource of a batch migration. Completed resources can be published while the rest of&lt;br /&gt;the batch migration is still being translated. When `resourceIds` is omitted or empty,&lt;br /&gt;every `completed` resource is published. Published rules are created disabled.&lt;br /&gt;&lt;br /&gt;Every requested resource must be publishable: `completed`, or left in `publishing` for&lt;br /&gt;more than one minute after an uncertain result. Otherwise, the request returns&lt;br /&gt;`409 Conflict` and nothing is published. Already published resources are not publishable.&lt;br /&gt;&lt;br /&gt;The response reports the outcome of each resource, and some resources can be published&lt;br /&gt;while others fail. A `failed` result that contains a `ruleId` means the rule was created:&lt;br /&gt;do not retry that resource. Publishing a rule with a `block_ip` or `block_user` action&lt;br /&gt;requires the `appsec_protect_write` permission.</td>
</tr>
<tr>
    <td><a href="#start_security_monitoring_batch_migration"><CopyableCode code="start_security_monitoring_batch_migration" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-batch_id"><code>batch_id</code></a></td>
    <td></td>
    <td>Start translating the `pending` resources of a `draft` batch migration into Cloud SIEM&lt;br /&gt;detection rules. The batch migration moves to `in_progress`, and its resources are&lt;br /&gt;translated asynchronously. Once no resource is `pending` or `in_progress`, the batch&lt;br /&gt;migration moves to `completed`. Starting an `in_progress` batch migration again does not&lt;br /&gt;queue duplicate work, so the request can be safely retried, including after a timeout or&lt;br /&gt;a `5xx` error. Returns `409 Conflict` if the batch migration is `completed` or `canceled`.&lt;br /&gt;&lt;br /&gt;An organization can translate up to 2000 resources in total across all of its batch&lt;br /&gt;migrations. Resources that were already processed count toward this limit even after&lt;br /&gt;they are deleted, and `pending` resources of `in_progress` batch migrations reserve&lt;br /&gt;capacity. Returns `409 Conflict` if starting the batch migration would exceed this limit.&lt;br /&gt;To request a higher limit for your organization, contact&lt;br /&gt;&#91;Datadog support&#93;(https:​//docs.datadoghq.com/help/).</td>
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
<tr id="parameter-batch_id">
    <td><CopyableCode code="batch_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the batch migration.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[query]">
    <td><CopyableCode code="filter[query]" /></td>
    <td><code>string</code></td>
    <td>A search query in Datadog search syntax to filter batch migrations, such as `status:completed`. Filterable attributes are `id`, `name`, `description`, `status`, `createdBy`, and `lastUpdatedBy`. Free text matches the batch migration name.</td>
</tr>
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Specific page number to return, starting at 1.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>Size for a given page. The maximum allowed value is 500.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_security_monitoring_batch_migrations"
    values={[
        { label: 'list_security_monitoring_batch_migrations', value: 'list_security_monitoring_batch_migrations' }
    ]}
>
<TabItem value="list_security_monitoring_batch_migrations">

List the batch migrations of your organization. A batch migration groups detection&lt;br /&gt;rules from another SIEM that the Datadog Detection Agent translates into Cloud SIEM&lt;br /&gt;detection rules. To retrieve a single batch migration, filter by its ID with&lt;br /&gt;`filter&#91;query&#93;=id:&lt;batch_id&gt;`. Poll this endpoint to follow the progress of a batch&lt;br /&gt;migration through its `status` and `resourceStatusCounts`.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_batch_migrations
WHERE page[size] = '{{ page[size] }}'
AND page[number] = '{{ page[number] }}'
AND filter[query] = '{{ filter[query] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_security_monitoring_batch_migration"
    values={[
        { label: 'create_security_monitoring_batch_migration', value: 'create_security_monitoring_batch_migration' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_security_monitoring_batch_migration">

Create a batch migration in the `draft` status, together with 1 to 100 initial&lt;br /&gt;resources. Each resource holds one source rule to translate into a Cloud SIEM detection&lt;br /&gt;rule. To load more rules, add them with the add resources endpoint before starting the&lt;br /&gt;batch migration. A batch migration can hold up to 1000 resources. The response does not&lt;br /&gt;include the created resources: list the resources of the batch migration to retrieve them.&lt;br /&gt;Alternatively, use the start-a-rule-proposal endpoint to get a single proposed rule.

```sql
INSERT INTO datadog.security.monitoring_batch_migrations (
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
- name: monitoring_batch_migrations
  props:
    - name: data
      description: |
        Data of the batch migration to create.
      value:
        attributes:
          description: "{{ description }}"
          name: "{{ name }}"
          resources:
            - description: "{{ description }}"
              input: "{{ input }}"
              inputType: "{{ inputType }}"
              name: "{{ name }}"
          tags:
            - "{{ tags }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_security_monitoring_batch_migration"
    values={[
        { label: 'update_security_monitoring_batch_migration', value: 'update_security_monitoring_batch_migration' }
    ]}
>
<TabItem value="update_security_monitoring_batch_migration">

Update the name, description, or tags of a batch migration, in any status. At least&lt;br /&gt;one of these attributes must be provided. Omitted attributes are left unchanged, and&lt;br /&gt;`tags` replaces the full list of tags.

```sql
UPDATE datadog.security.monitoring_batch_migrations
SET 
data = '{{ data }}'
WHERE 
batch_id = '{{ batch_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_security_monitoring_batch_migration"
    values={[
        { label: 'delete_security_monitoring_batch_migration', value: 'delete_security_monitoring_batch_migration' }
    ]}
>
<TabItem value="delete_security_monitoring_batch_migration">

Delete a batch migration and its resources. Detection rules that were already&lt;br /&gt;published are not deleted. Returns `409 Conflict` while any resource is `in_progress`&lt;br /&gt;or `publishing`: cancel the batch migration, or wait for publishing to finish, and&lt;br /&gt;then try again.

```sql
DELETE FROM datadog.security.monitoring_batch_migrations
WHERE batch_id = '{{ batch_id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="cancel_security_monitoring_batch_migration"
    values={[
        { label: 'cancel_security_monitoring_batch_migration', value: 'cancel_security_monitoring_batch_migration' },
        { label: 'publish_security_monitoring_batch_migration', value: 'publish_security_monitoring_batch_migration' },
        { label: 'start_security_monitoring_batch_migration', value: 'start_security_monitoring_batch_migration' }
    ]}
>
<TabItem value="cancel_security_monitoring_batch_migration">

Cancel an `in_progress` batch migration. Resources that are `pending` or `in_progress`&lt;br /&gt;become `canceled`. Resources that are already `completed` or `failed` keep their status&lt;br /&gt;and output, so completed resources can still be published. Canceling a `canceled` batch&lt;br /&gt;migration succeeds, so the request can be safely retried. Returns `409 Conflict` if the&lt;br /&gt;batch migration is `draft` or `completed`.

```sql
EXEC datadog.security.monitoring_batch_migrations.cancel_security_monitoring_batch_migration 
@batch_id='{{ batch_id }}' --required 
;
```
</TabItem>
<TabItem value="publish_security_monitoring_batch_migration">

Create a Cloud SIEM detection rule from the `output` of each selected `completed`&lt;br /&gt;resource of a batch migration. Completed resources can be published while the rest of&lt;br /&gt;the batch migration is still being translated. When `resourceIds` is omitted or empty,&lt;br /&gt;every `completed` resource is published. Published rules are created disabled.&lt;br /&gt;&lt;br /&gt;Every requested resource must be publishable: `completed`, or left in `publishing` for&lt;br /&gt;more than one minute after an uncertain result. Otherwise, the request returns&lt;br /&gt;`409 Conflict` and nothing is published. Already published resources are not publishable.&lt;br /&gt;&lt;br /&gt;The response reports the outcome of each resource, and some resources can be published&lt;br /&gt;while others fail. A `failed` result that contains a `ruleId` means the rule was created:&lt;br /&gt;do not retry that resource. Publishing a rule with a `block_ip` or `block_user` action&lt;br /&gt;requires the `appsec_protect_write` permission.

```sql
EXEC datadog.security.monitoring_batch_migrations.publish_security_monitoring_batch_migration 
@batch_id='{{ batch_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="start_security_monitoring_batch_migration">

Start translating the `pending` resources of a `draft` batch migration into Cloud SIEM&lt;br /&gt;detection rules. The batch migration moves to `in_progress`, and its resources are&lt;br /&gt;translated asynchronously. Once no resource is `pending` or `in_progress`, the batch&lt;br /&gt;migration moves to `completed`. Starting an `in_progress` batch migration again does not&lt;br /&gt;queue duplicate work, so the request can be safely retried, including after a timeout or&lt;br /&gt;a `5xx` error. Returns `409 Conflict` if the batch migration is `completed` or `canceled`.&lt;br /&gt;&lt;br /&gt;An organization can translate up to 2000 resources in total across all of its batch&lt;br /&gt;migrations. Resources that were already processed count toward this limit even after&lt;br /&gt;they are deleted, and `pending` resources of `in_progress` batch migrations reserve&lt;br /&gt;capacity. Returns `409 Conflict` if starting the batch migration would exceed this limit.&lt;br /&gt;To request a higher limit for your organization, contact&lt;br /&gt;&#91;Datadog support&#93;(https:​//docs.datadoghq.com/help/).

```sql
EXEC datadog.security.monitoring_batch_migrations.start_security_monitoring_batch_migration 
@batch_id='{{ batch_id }}' --required 
;
```
</TabItem>
</Tabs>
