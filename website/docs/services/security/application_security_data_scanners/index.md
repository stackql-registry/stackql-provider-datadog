--- 
title: application_security_data_scanners
hide_title: false
hide_table_of_contents: false
keywords:
  - application_security_data_scanners
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the application_security_data_scanners resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>application_security_data_scanners</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="application_security_data_scanners" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.application_security_data_scanners" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_application_security_data_scanner"
    values={[
        { label: 'get_application_security_data_scanner', value: 'get_application_security_data_scanner' },
        { label: 'list_application_security_data_scanners', value: 'list_application_security_data_scanners' }
    ]}
>
<TabItem value="get_application_security_data_scanner">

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
    <td>The identifier of the API data scanner. (example: 2f2d5b2e-3f6a-4c8e-9a51-0b7d4c1e8f20)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The attributes of an API data scanner.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the resource. The value should always be `application_security_data_scanner`. (application_security_data_scanner) (default: application_security_data_scanner, example: application_security_data_scanner)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_application_security_data_scanners">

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
    <td>The identifier of the API data scanner. (example: 2f2d5b2e-3f6a-4c8e-9a51-0b7d4c1e8f20)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The attributes of an API data scanner.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the resource. The value should always be `application_security_data_scanner`. (application_security_data_scanner) (default: application_security_data_scanner, example: application_security_data_scanner)</td>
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
    <td><a href="#get_application_security_data_scanner"><CopyableCode code="get_application_security_data_scanner" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-scanner_id"><code>scanner_id</code></a></td>
    <td></td>
    <td>Get one API data scanner, default or custom, by its identifier.&lt;br /&gt;An unknown identifier returns `404`.</td>
</tr>
<tr>
    <td><a href="#list_application_security_data_scanners"><CopyableCode code="list_application_security_data_scanners" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List every sensitive data scanner applied to the API endpoints of the organization: the Datadog default&lt;br /&gt;scanners, with the organization's changes, then the organization's custom scanners.&lt;br /&gt;&lt;br /&gt;The list is complete. It is not paginated and accepts no pagination parameters: one response always holds&lt;br /&gt;every scanner of the organization.</td>
</tr>
<tr>
    <td><a href="#create_application_security_data_scanner"><CopyableCode code="create_application_security_data_scanner" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a custom sensitive data scanner for the API endpoints of the organization.&lt;br /&gt;The server generates the scanner ID. New scanners start enabled.&lt;br /&gt;The scanner needs a `name`, `tags` with `category` and `type`, and at least one of `key` or `value`.</td>
</tr>
<tr>
    <td><a href="#update_application_security_data_scanner"><CopyableCode code="update_application_security_data_scanner" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-scanner_id"><code>scanner_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Replace an API data scanner by its identifier.&lt;br /&gt;&lt;br /&gt;For a custom scanner, every attribute is replaced, so send the full scanner: `name`, `tags` with `category`&lt;br /&gt;and `type`, at least one of `key` or `value`, and `is_enabled`.&lt;br /&gt;For a Datadog default scanner, only `is_enabled` is applied: use it to turn the scanner on or off.&lt;br /&gt;The other attributes are ignored.&lt;br /&gt;&lt;br /&gt;`is_enabled` is always required, so a missing field never turns a scanner off.&lt;br /&gt;An unknown identifier returns `404`.</td>
</tr>
<tr>
    <td><a href="#delete_application_security_data_scanner"><CopyableCode code="delete_application_security_data_scanner" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-scanner_id"><code>scanner_id</code></a></td>
    <td></td>
    <td>Delete a custom API data scanner by its identifier.&lt;br /&gt;Datadog default scanners can't be deleted: the request returns `400`. Turn a default scanner off with&lt;br /&gt;`UpdateApplicationSecurityDataScanner` and `is_enabled` set to `false` instead.&lt;br /&gt;An unknown identifier returns `404`.</td>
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
<tr id="parameter-scanner_id">
    <td><CopyableCode code="scanner_id" /></td>
    <td><code>string</code></td>
    <td>The identifier of the API data scanner. (example: 2f2d5b2e-3f6a-4c8e-9a51-0b7d4c1e8f20)</td>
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
    defaultValue="get_application_security_data_scanner"
    values={[
        { label: 'get_application_security_data_scanner', value: 'get_application_security_data_scanner' },
        { label: 'list_application_security_data_scanners', value: 'list_application_security_data_scanners' }
    ]}
>
<TabItem value="get_application_security_data_scanner">

Get one API data scanner, default or custom, by its identifier.&lt;br /&gt;An unknown identifier returns `404`.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.application_security_data_scanners
WHERE scanner_id = '{{ scanner_id }}' -- required
;
```
</TabItem>
<TabItem value="list_application_security_data_scanners">

List every sensitive data scanner applied to the API endpoints of the organization: the Datadog default&lt;br /&gt;scanners, with the organization's changes, then the organization's custom scanners.&lt;br /&gt;&lt;br /&gt;The list is complete. It is not paginated and accepts no pagination parameters: one response always holds&lt;br /&gt;every scanner of the organization.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.application_security_data_scanners
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_application_security_data_scanner"
    values={[
        { label: 'create_application_security_data_scanner', value: 'create_application_security_data_scanner' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_application_security_data_scanner">

Create a custom sensitive data scanner for the API endpoints of the organization.&lt;br /&gt;The server generates the scanner ID. New scanners start enabled.&lt;br /&gt;The scanner needs a `name`, `tags` with `category` and `type`, and at least one of `key` or `value`.

```sql
INSERT INTO datadog.security.application_security_data_scanners (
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
- name: application_security_data_scanners
  props:
    - name: data
      description: |
        Object for creating a custom API data scanner.
      value:
        attributes:
          description: "{{ description }}"
          key:
            operator: "{{ operator }}"
            parameters:
              list:
                - "{{ list }}"
              options:
                case_sensitive: {{ case_sensitive }}
                min_length: {{ min_length }}
              regex: "{{ regex }}"
          name: "{{ name }}"
          tags:
            category: "{{ category }}"
            type: "{{ type }}"
          value:
            operator: "{{ operator }}"
            parameters:
              list:
                - "{{ list }}"
              options:
                case_sensitive: {{ case_sensitive }}
                min_length: {{ min_length }}
              regex: "{{ regex }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_application_security_data_scanner"
    values={[
        { label: 'update_application_security_data_scanner', value: 'update_application_security_data_scanner' }
    ]}
>
<TabItem value="update_application_security_data_scanner">

Replace an API data scanner by its identifier.&lt;br /&gt;&lt;br /&gt;For a custom scanner, every attribute is replaced, so send the full scanner: `name`, `tags` with `category`&lt;br /&gt;and `type`, at least one of `key` or `value`, and `is_enabled`.&lt;br /&gt;For a Datadog default scanner, only `is_enabled` is applied: use it to turn the scanner on or off.&lt;br /&gt;The other attributes are ignored.&lt;br /&gt;&lt;br /&gt;`is_enabled` is always required, so a missing field never turns a scanner off.&lt;br /&gt;An unknown identifier returns `404`.

```sql
REPLACE datadog.security.application_security_data_scanners
SET 
data = '{{ data }}'
WHERE 
scanner_id = '{{ scanner_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_application_security_data_scanner"
    values={[
        { label: 'delete_application_security_data_scanner', value: 'delete_application_security_data_scanner' }
    ]}
>
<TabItem value="delete_application_security_data_scanner">

Delete a custom API data scanner by its identifier.&lt;br /&gt;Datadog default scanners can't be deleted: the request returns `400`. Turn a default scanner off with&lt;br /&gt;`UpdateApplicationSecurityDataScanner` and `is_enabled` set to `false` instead.&lt;br /&gt;An unknown identifier returns `404`.

```sql
DELETE FROM datadog.security.application_security_data_scanners
WHERE scanner_id = '{{ scanner_id }}' --required
;
```
</TabItem>
</Tabs>
