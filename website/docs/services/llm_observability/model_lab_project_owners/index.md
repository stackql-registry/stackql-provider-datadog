--- 
title: model_lab_project_owners
hide_title: false
hide_table_of_contents: false
keywords:
  - model_lab_project_owners
  - llm_observability
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the model_lab_project_owners resource in the datadog llm_observability service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>model_lab_project_owners</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="model_lab_project_owners" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.llm_observability.model_lab_project_owners" /></td></tr>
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
    <td><a href="#add_model_lab_project_owner"><CopyableCode code="add_model_lab_project_owner" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-user_id"><code>user_id</code></a></td>
    <td></td>
    <td>Add a user as an owner of a Model Lab project. The user must belong to the&lt;br /&gt;project's organization. The project's creator is always an owner, so adding&lt;br /&gt;the creator, or a user who is already an owner, has no effect.&lt;br /&gt;A project can have at most 50 owners besides its creator.</td>
</tr>
<tr>
    <td><a href="#remove_model_lab_project_owner"><CopyableCode code="remove_model_lab_project_owner" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-user_id"><code>user_id</code></a></td>
    <td></td>
    <td>Remove a user from the owners of a Model Lab project. Removing a user who&lt;br /&gt;isn't an owner has no effect. The project's creator is always an owner and&lt;br /&gt;can't be removed.</td>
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
<tr id="parameter-project_id">
    <td><CopyableCode code="project_id" /></td>
    <td><code>integer (int64)</code></td>
    <td>The ID of the Model Lab project.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-user_id">
    <td><CopyableCode code="user_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the user.</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="add_model_lab_project_owner"
    values={[
        { label: 'add_model_lab_project_owner', value: 'add_model_lab_project_owner' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="add_model_lab_project_owner">

Add a user as an owner of a Model Lab project. The user must belong to the&lt;br /&gt;project's organization. The project's creator is always an owner, so adding&lt;br /&gt;the creator, or a user who is already an owner, has no effect.&lt;br /&gt;A project can have at most 50 owners besides its creator.

```sql
INSERT INTO datadog.llm_observability.model_lab_project_owners (
project_id,
user_id
)
SELECT 
'{{ project_id }}',
'{{ user_id }}'
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: model_lab_project_owners
  props:
    - name: project_id
      value: "{{ project_id }}"
      description: Required parameter for the model_lab_project_owners resource.
    - name: user_id
      value: "{{ user_id }}"
      description: Required parameter for the model_lab_project_owners resource.
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="remove_model_lab_project_owner"
    values={[
        { label: 'remove_model_lab_project_owner', value: 'remove_model_lab_project_owner' }
    ]}
>
<TabItem value="remove_model_lab_project_owner">

Remove a user from the owners of a Model Lab project. Removing a user who&lt;br /&gt;isn't an owner has no effect. The project's creator is always an owner and&lt;br /&gt;can't be removed.

```sql
DELETE FROM datadog.llm_observability.model_lab_project_owners
WHERE project_id = '{{ project_id }}' --required
AND user_id = '{{ user_id }}' --required
;
```
</TabItem>
</Tabs>
