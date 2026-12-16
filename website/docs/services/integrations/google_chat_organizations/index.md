--- 
title: google_chat_organizations
hide_title: false
hide_table_of_contents: false
keywords:
  - google_chat_organizations
  - integrations
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the google_chat_organizations resource in the datadog integrations service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>google_chat_organizations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="google_chat_organizations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.integrations.google_chat_organizations" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_google_chat_organization"
    values={[
        { label: 'get_google_chat_organization', value: 'get_google_chat_organization' },
        { label: 'list_google_chat_organizations', value: 'list_google_chat_organizations' }
    ]}
>
<TabItem value="get_google_chat_organization">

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
    <td>The ID of the Google Chat organization binding. (example: 5ce87709-a12f-4086-fcc8-147045b73a19)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Google Chat organization attributes.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Google Chat organization relationships.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Google Chat organization resource type. (google-chat-organization) (default: google-chat-organization, example: google-chat-organization)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_google_chat_organizations">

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
    <td>The ID of the Google Chat organization binding. (example: 5ce87709-a12f-4086-fcc8-147045b73a19)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Google Chat organization attributes.</td>
</tr>
<tr>
    <td><CopyableCode code="relationships" /></td>
    <td><code>object</code></td>
    <td>Google Chat organization relationships.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Google Chat organization resource type. (google-chat-organization) (default: google-chat-organization, example: google-chat-organization)</td>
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
    <td><a href="#get_google_chat_organization"><CopyableCode code="get_google_chat_organization" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-organization_binding_id"><code>organization_binding_id</code></a></td>
    <td></td>
    <td>Get a Google Chat organization binding from the Datadog Google Chat integration.</td>
</tr>
<tr>
    <td><a href="#list_google_chat_organizations"><CopyableCode code="list_google_chat_organizations" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Get a list of all Google Chat organization bindings in the Datadog Google Chat integration.</td>
</tr>
<tr>
    <td><a href="#delete_google_chat_organization"><CopyableCode code="delete_google_chat_organization" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-organization_binding_id"><code>organization_binding_id</code></a></td>
    <td></td>
    <td>Delete a Google Chat organization binding from the Datadog Google Chat integration.</td>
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
<tr id="parameter-organization_binding_id">
    <td><CopyableCode code="organization_binding_id" /></td>
    <td><code>string</code></td>
    <td>Your organization binding ID.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_google_chat_organization"
    values={[
        { label: 'get_google_chat_organization', value: 'get_google_chat_organization' },
        { label: 'list_google_chat_organizations', value: 'list_google_chat_organizations' }
    ]}
>
<TabItem value="get_google_chat_organization">

Get a Google Chat organization binding from the Datadog Google Chat integration.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.integrations.google_chat_organizations
WHERE organization_binding_id = '{{ organization_binding_id }}' -- required
;
```
</TabItem>
<TabItem value="list_google_chat_organizations">

Get a list of all Google Chat organization bindings in the Datadog Google Chat integration.

```sql
SELECT
id,
attributes,
relationships,
type
FROM datadog.integrations.google_chat_organizations
;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_google_chat_organization"
    values={[
        { label: 'delete_google_chat_organization', value: 'delete_google_chat_organization' }
    ]}
>
<TabItem value="delete_google_chat_organization">

Delete a Google Chat organization binding from the Datadog Google Chat integration.

```sql
DELETE FROM datadog.integrations.google_chat_organizations
WHERE organization_binding_id = '{{ organization_binding_id }}' --required
;
```
</TabItem>
</Tabs>
