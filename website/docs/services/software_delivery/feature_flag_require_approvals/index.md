--- 
title: feature_flag_require_approvals
hide_title: false
hide_table_of_contents: false
keywords:
  - feature_flag_require_approvals
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the feature_flag_require_approvals resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>feature_flag_require_approvals</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="feature_flag_require_approvals" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.feature_flag_require_approvals" /></td></tr>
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
    <td><a href="#update_feature_flag_approvals"><CopyableCode code="update_feature_flag_approvals" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-feature_flag_id"><code>feature_flag_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Enables or disables the approval requirement for a feature flag. Requires the Feature&lt;br /&gt;Flag Write permission and contributor or editor access to the flag. Disabling approvals&lt;br /&gt;also requires the Feature Flag Approvals Override permission, even if approvals are already disabled.&lt;br /&gt;This operation updates the setting directly and does not create a suggestion. Changing the setting&lt;br /&gt;returns `409 Conflict` when a pending experiment request or a running approved experiment uses the flag.</td>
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
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="update_feature_flag_approvals"
    values={[
        { label: 'update_feature_flag_approvals', value: 'update_feature_flag_approvals' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="update_feature_flag_approvals">

Enables or disables the approval requirement for a feature flag. Requires the Feature&lt;br /&gt;Flag Write permission and contributor or editor access to the flag. Disabling approvals&lt;br /&gt;also requires the Feature Flag Approvals Override permission, even if approvals are already disabled.&lt;br /&gt;This operation updates the setting directly and does not create a suggestion. Changing the setting&lt;br /&gt;returns `409 Conflict` when a pending experiment request or a running approved experiment uses the flag.

```sql
INSERT INTO datadog.software_delivery.feature_flag_require_approvals (
data,
feature_flag_id
)
SELECT 
'{{ data }}' /* required */,
'{{ feature_flag_id }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: feature_flag_require_approvals
  props:
    - name: feature_flag_id
      value: "{{ feature_flag_id }}"
      description: Required parameter for the feature_flag_require_approvals resource.
    - name: data
      description: |
        The feature flag approval setting to update.
      value:
        attributes:
          enabled: {{ enabled }}
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>
