--- 
title: usage_admin_temporary_grant_request_decisions
hide_title: false
hide_table_of_contents: false
keywords:
  - usage_admin_temporary_grant_request_decisions
  - organization
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the usage_admin_temporary_grant_request_decisions resource in the datadog organization service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>usage_admin_temporary_grant_request_decisions</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="usage_admin_temporary_grant_request_decisions" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.organization.usage_admin_temporary_grant_request_decisions" /></td></tr>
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
    <td><a href="#update_temporary_grant_request"><CopyableCode code="update_temporary_grant_request" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-request_id"><code>request_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Approve or deny the submitted terms, which are immutable. Approval atomically writes the grant, audit record, and request decision. An expired request can't be approved. Requires the Billing Edit permission. Requires an authenticated human user. Service-account credentials aren't supported. Request status remains approved after the grant's expiry, revocation, or replacement.</td>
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
<tr id="parameter-request_id">
    <td><CopyableCode code="request_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The temporary grant request UUID.</td>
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
    defaultValue="update_temporary_grant_request"
    values={[
        { label: 'update_temporary_grant_request', value: 'update_temporary_grant_request' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="update_temporary_grant_request">

Approve or deny the submitted terms, which are immutable. Approval atomically writes the grant, audit record, and request decision. An expired request can't be approved. Requires the Billing Edit permission. Requires an authenticated human user. Service-account credentials aren't supported. Request status remains approved after the grant's expiry, revocation, or replacement.

```sql
INSERT INTO datadog.organization.usage_admin_temporary_grant_request_decisions (
data,
request_id
)
SELECT 
'{{ data }}' /* required */,
'{{ request_id }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: usage_admin_temporary_grant_request_decisions
  props:
    - name: request_id
      value: "{{ request_id }}"
      description: Required parameter for the usage_admin_temporary_grant_request_decisions resource.
    - name: data
      description: |
        A decision on a pending request.
      value:
        attributes:
          decision: "{{ decision }}"
        id: "{{ id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>
