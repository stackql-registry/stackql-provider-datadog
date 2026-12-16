--- 
title: signal_notification_rules
hide_title: false
hide_table_of_contents: false
keywords:
  - signal_notification_rules
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the signal_notification_rules resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>signal_notification_rules</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="signal_notification_rules" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.signal_notification_rules" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_signal_notification_rule"
    values={[
        { label: 'get_signal_notification_rule', value: 'get_signal_notification_rule' },
        { label: 'get_signal_notification_rules', value: 'get_signal_notification_rules' }
    ]}
>
<TabItem value="get_signal_notification_rule">

Notification rule details.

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
    <td>The ID of a notification rule. (example: aaa-bbb-ccc)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of the notification rule.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The rule type associated to notification rules. (notification_rules) (example: notification_rules)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="get_signal_notification_rules">

The list of notification rules.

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
    <td>The ID of a notification rule. (example: aaa-bbb-ccc)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of the notification rule.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The rule type associated to notification rules. (notification_rules) (example: notification_rules)</td>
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
    <td><a href="#get_signal_notification_rule"><CopyableCode code="get_signal_notification_rule" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Get the details of a notification rule for security signals.</td>
</tr>
<tr>
    <td><a href="#get_signal_notification_rules"><CopyableCode code="get_signal_notification_rules" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Returns the list of notification rules for security signals.</td>
</tr>
<tr>
    <td><a href="#create_signal_notification_rule"><CopyableCode code="create_signal_notification_rule" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td></td>
    <td></td>
    <td>Create a new notification rule for security signals and return the created rule.</td>
</tr>
<tr>
    <td><a href="#patch_signal_notification_rule"><CopyableCode code="patch_signal_notification_rule" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Partially update the notification rule. All fields are optional; if a field is not provided, it is not updated.</td>
</tr>
<tr>
    <td><a href="#delete_signal_notification_rule"><CopyableCode code="delete_signal_notification_rule" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Delete a notification rule for security signals.</td>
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
    <td>ID of the notification rule.</td>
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
    defaultValue="get_signal_notification_rule"
    values={[
        { label: 'get_signal_notification_rule', value: 'get_signal_notification_rule' },
        { label: 'get_signal_notification_rules', value: 'get_signal_notification_rules' }
    ]}
>
<TabItem value="get_signal_notification_rule">

Get the details of a notification rule for security signals.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.signal_notification_rules
WHERE id = '{{ id }}' -- required
;
```
</TabItem>
<TabItem value="get_signal_notification_rules">

Returns the list of notification rules for security signals.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.signal_notification_rules
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_signal_notification_rule"
    values={[
        { label: 'create_signal_notification_rule', value: 'create_signal_notification_rule' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_signal_notification_rule">

Create a new notification rule for security signals and return the created rule.

```sql
INSERT INTO datadog.security.signal_notification_rules (
data
)
SELECT 
'{{ data }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: signal_notification_rules
  props:
    - name: data
      description: |
        Data of the notification rule create request: the rule type, and the rule attributes. All fields are required.
      value:
        attributes:
          enabled: {{ enabled }}
          name: "{{ name }}"
          routing:
            mode: "{{ mode }}"
          selectors:
            query: "{{ query }}"
            rule_types:
              - "{{ rule_types }}"
            severities:
              - "{{ severities }}"
            trigger_source: "{{ trigger_source }}"
          targets:
            - "{{ targets }}"
          time_aggregation: {{ time_aggregation }}
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="patch_signal_notification_rule"
    values={[
        { label: 'patch_signal_notification_rule', value: 'patch_signal_notification_rule' }
    ]}
>
<TabItem value="patch_signal_notification_rule">

Partially update the notification rule. All fields are optional; if a field is not provided, it is not updated.

```sql
UPDATE datadog.security.signal_notification_rules
SET 
data = '{{ data }}'
WHERE 
id = '{{ id }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_signal_notification_rule"
    values={[
        { label: 'delete_signal_notification_rule', value: 'delete_signal_notification_rule' }
    ]}
>
<TabItem value="delete_signal_notification_rule">

Delete a notification rule for security signals.

```sql
DELETE FROM datadog.security.signal_notification_rules
WHERE id = '{{ id }}' --required
;
```
</TabItem>
</Tabs>
