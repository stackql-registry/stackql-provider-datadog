--- 
title: product_analytics_users
hide_title: false
hide_table_of_contents: false
keywords:
  - product_analytics_users
  - digital_experience
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the product_analytics_users resource in the datadog digital_experience service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>product_analytics_users</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="product_analytics_users" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.digital_experience.product_analytics_users" /></td></tr>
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
    <td><a href="#delete_user_profile"><CopyableCode code="delete_user_profile" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-user_id"><code>user_id</code></a></td>
    <td></td>
    <td>Delete a Product Analytics user profile.&lt;br /&gt;Deletion is asynchronous: Datadog accepts the request and removes the profile shortly after, usually within a&lt;br /&gt;few minutes.&lt;br /&gt;This only deletes the user profile. To delete the RUM events of the user, use the RUM data deletion API.</td>
</tr>
<tr>
    <td><a href="#get_user_facet_info"><CopyableCode code="get_user_facet_info" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td></td>
    <td></td>
    <td>Get facet information for user attributes including possible values and counts</td>
</tr>
<tr>
    <td><a href="#query_users"><CopyableCode code="query_users" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td></td>
    <td></td>
    <td>Query users with flexible filtering by user properties, with optional wildcard search</td>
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
<tr id="parameter-user_id">
    <td><CopyableCode code="user_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the user to delete, as sent in the `usr.id` attribute.</td>
</tr>
</tbody>
</table>

## `DELETE` examples

<Tabs
    defaultValue="delete_user_profile"
    values={[
        { label: 'delete_user_profile', value: 'delete_user_profile' }
    ]}
>
<TabItem value="delete_user_profile">

Delete a Product Analytics user profile.&lt;br /&gt;Deletion is asynchronous: Datadog accepts the request and removes the profile shortly after, usually within a&lt;br /&gt;few minutes.&lt;br /&gt;This only deletes the user profile. To delete the RUM events of the user, use the RUM data deletion API.

```sql
DELETE FROM datadog.digital_experience.product_analytics_users
WHERE user_id = '{{ user_id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="get_user_facet_info"
    values={[
        { label: 'get_user_facet_info', value: 'get_user_facet_info' },
        { label: 'query_users', value: 'query_users' }
    ]}
>
<TabItem value="get_user_facet_info">

Get facet information for user attributes including possible values and counts

```sql
EXEC datadog.digital_experience.product_analytics_users.get_user_facet_info 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="query_users">

Query users with flexible filtering by user properties, with optional wildcard search

```sql
EXEC datadog.digital_experience.product_analytics_users.query_users 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
