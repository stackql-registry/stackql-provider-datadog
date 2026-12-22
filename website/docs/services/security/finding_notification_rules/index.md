--- 
title: finding_notification_rules
hide_title: false
hide_table_of_contents: false
keywords:
  - finding_notification_rules
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the finding_notification_rules resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>finding_notification_rules</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="finding_notification_rules" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.finding_notification_rules" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_security_findings_notification_rule"
    values={[
        { label: 'get_security_findings_notification_rule', value: 'get_security_findings_notification_rule' },
        { label: 'list_security_findings_notification_rules', value: 'list_security_findings_notification_rules' }
    ]}
>
<TabItem value="get_security_findings_notification_rule">

Successfully retrieved the notification rule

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
    <td>The ID of the notification rule. (example: aaa-bbb-ccc)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The attributes of the notification rule.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API type for notification rules. It is shared with the notification rules endpoints at `/api/v2/security/vulnerabilities/notification_rules`, which read and write the same notification rules as this API. (notification_rules) (example: notification_rules)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_security_findings_notification_rules">

Successfully retrieved the list of notification rules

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
    <td>The ID of the notification rule. (example: aaa-bbb-ccc)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The attributes of the notification rule.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API type for notification rules. It is shared with the notification rules endpoints at `/api/v2/security/vulnerabilities/notification_rules`, which read and write the same notification rules as this API. (notification_rules) (example: notification_rules)</td>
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
    <td><a href="#get_security_findings_notification_rule"><CopyableCode code="get_security_findings_notification_rule" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-notification_rule_id"><code>notification_rule_id</code></a></td>
    <td></td>
    <td>Get the details of a notification rule for security findings.</td>
</tr>
<tr>
    <td><a href="#list_security_findings_notification_rules"><CopyableCode code="list_security_findings_notification_rules" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a></td>
    <td>Returns the list of notification rules for security findings. Invalid `page&#91;number&#93;` or `page&#91;size&#93;` values return a 400.</td>
</tr>
<tr>
    <td><a href="#create_security_findings_notification_rule"><CopyableCode code="create_security_findings_notification_rule" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a notification rule for security findings and return the created rule. An organization can have at most 1,000 findings notification rules; past that, the request returns 429. Rule names must be unique in the organization (case-insensitive); a duplicate name returns 409. Trial organizations can't use email address targets: the request returns 400.</td>
</tr>
<tr>
    <td><a href="#update_security_findings_notification_rule"><CopyableCode code="update_security_findings_notification_rule" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-notification_rule_id"><code>notification_rule_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a notification rule for security findings by replacing all of its attributes. Rule names must be unique in the organization (case-insensitive); a duplicate name returns 409. Trial organizations can't use email address targets: the request returns 400.</td>
</tr>
<tr>
    <td><a href="#delete_security_findings_notification_rule"><CopyableCode code="delete_security_findings_notification_rule" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-notification_rule_id"><code>notification_rule_id</code></a></td>
    <td></td>
    <td>Delete a notification rule for security findings.</td>
</tr>
<tr>
    <td><a href="#send_security_findings_notification_preview"><CopyableCode code="send_security_findings_notification_preview" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Send a test notification for an unsaved notification rule, to check that its targets are configured correctly. No rule is saved. Trial organizations can't use email address targets: the request returns 400. For dynamic routing, the test notification is sent to the fallback target. The response has one preview result per finding type in the rule. `success` means a matching finding was found and the test notification was queued. `default` means no matching finding was found and a placeholder test notification was queued instead. `error` means the test notification couldn't be built or queued. A queued notification can still fail to reach its target later, for example when the target's integration isn't configured, and the response doesn't report it.</td>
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
<tr id="parameter-notification_rule_id">
    <td><CopyableCode code="notification_rule_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the notification rule, as returned in `data&#91;&#93;.id` by `ListSecurityFindingsNotificationRules` or `CreateSecurityFindingsNotificationRule`.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int64)</code></td>
    <td>The page number to return, starting at 0.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>The number of notification rules per page. Maximum is 1000.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_security_findings_notification_rule"
    values={[
        { label: 'get_security_findings_notification_rule', value: 'get_security_findings_notification_rule' },
        { label: 'list_security_findings_notification_rules', value: 'list_security_findings_notification_rules' }
    ]}
>
<TabItem value="get_security_findings_notification_rule">

Get the details of a notification rule for security findings.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.finding_notification_rules
WHERE notification_rule_id = '{{ notification_rule_id }}' -- required
;
```
</TabItem>
<TabItem value="list_security_findings_notification_rules">

Returns the list of notification rules for security findings. Invalid `page[number]` or `page[size]` values return a 400.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.finding_notification_rules
WHERE page[size] = '{{ page[size] }}'
AND page[number] = '{{ page[number] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_security_findings_notification_rule"
    values={[
        { label: 'create_security_findings_notification_rule', value: 'create_security_findings_notification_rule' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_security_findings_notification_rule">

Create a notification rule for security findings and return the created rule. An organization can have at most 1,000 findings notification rules; past that, the request returns 429. Rule names must be unique in the organization (case-insensitive); a duplicate name returns 409. Trial organizations can't use email address targets: the request returns 400.

```sql
INSERT INTO datadog.security.finding_notification_rules (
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
- name: finding_notification_rules
  props:
    - name: data
      description: |
        The data of the notification rule create request.
      value:
        attributes:
          aggregation:
            window: {{ window }}
          enabled: {{ enabled }}
          name: "{{ name }}"
          routing:
            mode: "{{ mode }}"
            targets:
              - "{{ targets }}"
            fallback: "{{ fallback }}"
          rule:
            finding_types:
              - "{{ finding_types }}"
            query: "{{ query }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_security_findings_notification_rule"
    values={[
        { label: 'update_security_findings_notification_rule', value: 'update_security_findings_notification_rule' }
    ]}
>
<TabItem value="update_security_findings_notification_rule">

Update a notification rule for security findings by replacing all of its attributes. Rule names must be unique in the organization (case-insensitive); a duplicate name returns 409. Trial organizations can't use email address targets: the request returns 400.

```sql
REPLACE datadog.security.finding_notification_rules
SET 
data = '{{ data }}'
WHERE 
notification_rule_id = '{{ notification_rule_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_security_findings_notification_rule"
    values={[
        { label: 'delete_security_findings_notification_rule', value: 'delete_security_findings_notification_rule' }
    ]}
>
<TabItem value="delete_security_findings_notification_rule">

Delete a notification rule for security findings.

```sql
DELETE FROM datadog.security.finding_notification_rules
WHERE notification_rule_id = '{{ notification_rule_id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="send_security_findings_notification_preview"
    values={[
        { label: 'send_security_findings_notification_preview', value: 'send_security_findings_notification_preview' }
    ]}
>
<TabItem value="send_security_findings_notification_preview">

Send a test notification for an unsaved notification rule, to check that its targets are configured correctly. No rule is saved. Trial organizations can't use email address targets: the request returns 400. For dynamic routing, the test notification is sent to the fallback target. The response has one preview result per finding type in the rule. `success` means a matching finding was found and the test notification was queued. `default` means no matching finding was found and a placeholder test notification was queued instead. `error` means the test notification couldn't be built or queued. A queued notification can still fail to reach its target later, for example when the target's integration isn't configured, and the response doesn't report it.

```sql
EXEC datadog.security.finding_notification_rules.send_security_findings_notification_preview 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
