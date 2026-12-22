--- 
title: experiment_subject_type_defaults
hide_title: false
hide_table_of_contents: false
keywords:
  - experiment_subject_type_defaults
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiment_subject_type_defaults resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiment_subject_type_defaults</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiment_subject_type_defaults" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiment_subject_type_defaults" /></td></tr>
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
    <td><a href="#set_default_subject_type"><CopyableCode code="set_default_subject_type" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-subject_type_id"><code>subject_type_id</code></a></td>
    <td></td>
    <td>Make this subject type the organization's default. Experiment creation uses the default when the request names no subject type. Promoting one subject type demotes the previous default in the same transaction, so the organization always has exactly one. The call is idempotent: promoting the current default succeeds and changes nothing. There is no matching demote, because an organization cannot have no default; promote a different subject type instead.</td>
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
<tr id="parameter-subject_type_id">
    <td><CopyableCode code="subject_type_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the subject type.</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="set_default_subject_type"
    values={[
        { label: 'set_default_subject_type', value: 'set_default_subject_type' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="set_default_subject_type">

Make this subject type the organization's default. Experiment creation uses the default when the request names no subject type. Promoting one subject type demotes the previous default in the same transaction, so the organization always has exactly one. The call is idempotent: promoting the current default succeeds and changes nothing. There is no matching demote, because an organization cannot have no default; promote a different subject type instead.

```sql
INSERT INTO datadog.software_delivery.experiment_subject_type_defaults (
subject_type_id
)
SELECT 
'{{ subject_type_id }}'
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: experiment_subject_type_defaults
  props:
    - name: subject_type_id
      value: "{{ subject_type_id }}"
      description: Required parameter for the experiment_subject_type_defaults resource.
`}</CodeBlock>

</TabItem>
</Tabs>
