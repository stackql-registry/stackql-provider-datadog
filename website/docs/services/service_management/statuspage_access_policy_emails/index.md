--- 
title: statuspage_access_policy_emails
hide_title: false
hide_table_of_contents: false
keywords:
  - statuspage_access_policy_emails
  - service_management
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the statuspage_access_policy_emails resource in the datadog service_management service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>statuspage_access_policy_emails</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="statuspage_access_policy_emails" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.service_management.statuspage_access_policy_emails" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_email_access_policies"
    values={[
        { label: 'list_email_access_policies', value: 'list_email_access_policies' }
    ]}
>
<TabItem value="list_email_access_policies">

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
    <td>The ID of the email access policy. (example: 1234abcd-12ab-34cd-56ef-123456abcdef)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a status page email access policy.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Relationships of a status page email access policy.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Status page email access policy resource type. (email_access_policies) (default: email_access_policies, example: email_access_policies)</td>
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
    <td><a href="#list_email_access_policies"><CopyableCode code="list_email_access_policies" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-page_id"><code>page_id</code></a></td>
    <td><a href="#parameter-include"><code>include</code></a></td>
    <td>Lists the email access policies for a private status page.</td>
</tr>
<tr>
    <td><a href="#create_email_access_policy"><CopyableCode code="create_email_access_policy" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-page_id"><code>page_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td><a href="#parameter-include"><code>include</code></a></td>
    <td>Creates an email access policy for a private status page.</td>
</tr>
<tr>
    <td><a href="#delete_email_access_policy"><CopyableCode code="delete_email_access_policy" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-page_id"><code>page_id</code></a>, <a href="#parameter-policy_id"><code>policy_id</code></a></td>
    <td></td>
    <td>Deletes an email access policy from a private status page.</td>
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
<tr id="parameter-page_id">
    <td><CopyableCode code="page_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The ID of the private status page.</td>
</tr>
<tr id="parameter-policy_id">
    <td><CopyableCode code="policy_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The ID of the email access policy.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-include">
    <td><CopyableCode code="include" /></td>
    <td><code>string</code></td>
    <td>Comma-separated list of resources to include. Supported values: created_by_user, status_page.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_email_access_policies"
    values={[
        { label: 'list_email_access_policies', value: 'list_email_access_policies' }
    ]}
>
<TabItem value="list_email_access_policies">

Lists the email access policies for a private status page.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.service_management.statuspage_access_policy_emails
WHERE page_id = '{{ page_id }}' -- required
AND include = '{{ include }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_email_access_policy"
    values={[
        { label: 'create_email_access_policy', value: 'create_email_access_policy' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_email_access_policy">

Creates an email access policy for a private status page.

```sql
INSERT INTO datadog.service_management.statuspage_access_policy_emails (
data,
page_id,
include
)
SELECT 
'{{ data }}' /* required */,
'{{ page_id }}',
'{{ include }}'
RETURNING
data,
included
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: statuspage_access_policy_emails
  props:
    - name: page_id
      value: "{{ page_id }}"
      description: Required parameter for the statuspage_access_policy_emails resource.
    - name: data
      description: |
        The data object for creating a status page email access policy.
      value:
        attributes:
          effect: "{{ effect }}"
          pattern: "{{ pattern }}"
        type: "{{ type }}"
    - name: include
      value: "{{ include }}"
      description: Comma-separated list of resources to include. Supported values: created_by_user, status_page.
      description: Comma-separated list of resources to include. Supported values: created_by_user, status_page.
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_email_access_policy"
    values={[
        { label: 'delete_email_access_policy', value: 'delete_email_access_policy' }
    ]}
>
<TabItem value="delete_email_access_policy">

Deletes an email access policy from a private status page.

```sql
DELETE FROM datadog.service_management.statuspage_access_policy_emails
WHERE page_id = '{{ page_id }}' --required
AND policy_id = '{{ policy_id }}' --required
;
```
</TabItem>
</Tabs>
