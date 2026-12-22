--- 
title: finding_automation_ticket_creation_rules
hide_title: false
hide_table_of_contents: false
keywords:
  - finding_automation_ticket_creation_rules
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the finding_automation_ticket_creation_rules resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>finding_automation_ticket_creation_rules</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="finding_automation_ticket_creation_rules" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.finding_automation_ticket_creation_rules" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_security_findings_automation_ticket_creation_rule"
    values={[
        { label: 'get_security_findings_automation_ticket_creation_rule', value: 'get_security_findings_automation_ticket_creation_rule' },
        { label: 'list_security_findings_automation_ticket_creation_rules', value: 'list_security_findings_automation_ticket_creation_rules' }
    ]}
>
<TabItem value="get_security_findings_automation_ticket_creation_rule">

Successfully retrieved the ticket creation rule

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
    <td>The ID of the ticket creation rule. (example: 00000000-0000-0000-0000-000000000000)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a ticket creation rule returned by the API.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API type for ticket creation rules. (ticket_creation_rules) (example: ticket_creation_rules)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_security_findings_automation_ticket_creation_rules">

Successfully retrieved the list of ticket creation rules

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
    <td>The ID of the ticket creation rule. (example: 00000000-0000-0000-0000-000000000000)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes of a ticket creation rule returned by the API.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API type for ticket creation rules. (ticket_creation_rules) (example: ticket_creation_rules)</td>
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
    <td><a href="#get_security_findings_automation_ticket_creation_rule"><CopyableCode code="get_security_findings_automation_ticket_creation_rule" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-rule_id"><code>rule_id</code></a></td>
    <td></td>
    <td>Get the details of a ticket creation rule by ID.</td>
</tr>
<tr>
    <td><a href="#list_security_findings_automation_ticket_creation_rules"><CopyableCode code="list_security_findings_automation_ticket_creation_rules" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a></td>
    <td>Get all ticket creation rules for the current organization.&lt;br /&gt;A ticket creation rule automatically creates tickets for new findings that match its `rule`,&lt;br /&gt;in Jira, Linear, or Datadog Work Management (`action.target`; formerly Case Management), up to&lt;br /&gt;`action.max_tickets_per_day`.&lt;br /&gt;Each returned rule includes its scope (`rule`), its target project, assignee, and ticket&lt;br /&gt;fields (`action`), and `action.auto_disabled_reason` when Datadog disabled the rule after a&lt;br /&gt;ticketing integration error.&lt;br /&gt;The response lists rules in evaluation order: Datadog checks each finding against the ticket creation&lt;br /&gt;rules in this order and applies the first one that matches. To change the order, use&lt;br /&gt;`ReorderSecurityFindingsAutomationTicketCreationRules`.</td>
</tr>
<tr>
    <td><a href="#create_security_findings_automation_ticket_creation_rule"><CopyableCode code="create_security_findings_automation_ticket_creation_rule" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a ticket creation rule for the current organization.&lt;br /&gt;The rule automatically creates tickets for new findings that match `rule.finding_types` and&lt;br /&gt;`rule.query`, in the project set by `action.target` and `action.project_id`. It doesn't&lt;br /&gt;create tickets for findings that existed before the rule. Use a rule to create tickets for findings&lt;br /&gt;continuously as Datadog detects them. To create tickets for specific existing findings, use&lt;br /&gt;`CreateJiraIssues` or `CreateCases` instead.&lt;br /&gt;Datadog adds the new rule to the end of the evaluation order. To move it, use&lt;br /&gt;`ReorderSecurityFindingsAutomationTicketCreationRules`. An organization can have at most 1,000 ticket creation rules;&lt;br /&gt;creating more fails with a `422` error.</td>
</tr>
<tr>
    <td><a href="#update_security_findings_automation_ticket_creation_rule"><CopyableCode code="update_security_findings_automation_ticket_creation_rule" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-rule_id"><code>rule_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a ticket creation rule by ID.&lt;br /&gt;This request replaces the whole rule. Send every attribute you want to keep, because the API clears&lt;br /&gt;optional fields you omit and saves an omitted `enabled` as `false`. The rule keeps its ID and&lt;br /&gt;its position in the evaluation order.&lt;br /&gt;To re-enable a rule that Datadog disabled after a ticketing integration error, update it.&lt;br /&gt;Updating a rule clears `action.auto_disabled_reason`.</td>
</tr>
<tr>
    <td><a href="#delete_security_findings_automation_ticket_creation_rule"><CopyableCode code="delete_security_findings_automation_ticket_creation_rule" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-rule_id"><code>rule_id</code></a></td>
    <td></td>
    <td>Delete a ticket creation rule by ID.&lt;br /&gt;Tickets that the rule already created stay attached to their findings and aren't deleted.&lt;br /&gt;You can't restore a deleted rule. To stop a rule temporarily, update it with&lt;br /&gt;`enabled: false` instead.</td>
</tr>
<tr>
    <td><a href="#reorder_security_findings_automation_ticket_creation_rules"><CopyableCode code="reorder_security_findings_automation_ticket_creation_rules" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Set the order in which ticket creation rules are evaluated for the current organization.&lt;br /&gt;Datadog checks each finding against the ticket creation rules in this order and applies only the first rule that matches.&lt;br /&gt;The first item in `data` is evaluated first.&lt;br /&gt;`data` must list every ticket creation rule exactly once, using the IDs that&lt;br /&gt;`ListSecurityFindingsAutomationTicketCreationRules` returns. If a rule is missing, unknown, or listed twice, the&lt;br /&gt;request fails with a `422` error and the order doesn't change. Datadog adds rules created later&lt;br /&gt;to the end of the order.</td>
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
<tr id="parameter-rule_id">
    <td><CopyableCode code="rule_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The ID of the ticket creation rule, as returned by `ListSecurityFindingsAutomationTicketCreationRules` or `CreateSecurityFindingsAutomationTicketCreationRule`.</td>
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
    <td>The number of rules per page. Maximum is 1,000.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_security_findings_automation_ticket_creation_rule"
    values={[
        { label: 'get_security_findings_automation_ticket_creation_rule', value: 'get_security_findings_automation_ticket_creation_rule' },
        { label: 'list_security_findings_automation_ticket_creation_rules', value: 'list_security_findings_automation_ticket_creation_rules' }
    ]}
>
<TabItem value="get_security_findings_automation_ticket_creation_rule">

Get the details of a ticket creation rule by ID.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.finding_automation_ticket_creation_rules
WHERE rule_id = '{{ rule_id }}' -- required
;
```
</TabItem>
<TabItem value="list_security_findings_automation_ticket_creation_rules">

Get all ticket creation rules for the current organization.&lt;br /&gt;A ticket creation rule automatically creates tickets for new findings that match its `rule`,&lt;br /&gt;in Jira, Linear, or Datadog Work Management (`action.target`; formerly Case Management), up to&lt;br /&gt;`action.max_tickets_per_day`.&lt;br /&gt;Each returned rule includes its scope (`rule`), its target project, assignee, and ticket&lt;br /&gt;fields (`action`), and `action.auto_disabled_reason` when Datadog disabled the rule after a&lt;br /&gt;ticketing integration error.&lt;br /&gt;The response lists rules in evaluation order: Datadog checks each finding against the ticket creation&lt;br /&gt;rules in this order and applies the first one that matches. To change the order, use&lt;br /&gt;`ReorderSecurityFindingsAutomationTicketCreationRules`.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.finding_automation_ticket_creation_rules
WHERE page[size] = '{{ page[size] }}'
AND page[number] = '{{ page[number] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_security_findings_automation_ticket_creation_rule"
    values={[
        { label: 'create_security_findings_automation_ticket_creation_rule', value: 'create_security_findings_automation_ticket_creation_rule' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_security_findings_automation_ticket_creation_rule">

Create a ticket creation rule for the current organization.&lt;br /&gt;The rule automatically creates tickets for new findings that match `rule.finding_types` and&lt;br /&gt;`rule.query`, in the project set by `action.target` and `action.project_id`. It doesn't&lt;br /&gt;create tickets for findings that existed before the rule. Use a rule to create tickets for findings&lt;br /&gt;continuously as Datadog detects them. To create tickets for specific existing findings, use&lt;br /&gt;`CreateJiraIssues` or `CreateCases` instead.&lt;br /&gt;Datadog adds the new rule to the end of the evaluation order. To move it, use&lt;br /&gt;`ReorderSecurityFindingsAutomationTicketCreationRules`. An organization can have at most 1,000 ticket creation rules;&lt;br /&gt;creating more fails with a `422` error.

```sql
INSERT INTO datadog.security.finding_automation_ticket_creation_rules (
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
- name: finding_automation_ticket_creation_rules
  props:
    - name: data
      description: |
        The data object for a ticket creation rule create request.
      value:
        attributes:
          action:
            assignee_id: "{{ assignee_id }}"
            fields: "{{ fields }}"
            max_tickets_per_day: {{ max_tickets_per_day }}
            project_id: "{{ project_id }}"
            target: "{{ target }}"
          enabled: {{ enabled }}
          name: "{{ name }}"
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
    defaultValue="update_security_findings_automation_ticket_creation_rule"
    values={[
        { label: 'update_security_findings_automation_ticket_creation_rule', value: 'update_security_findings_automation_ticket_creation_rule' }
    ]}
>
<TabItem value="update_security_findings_automation_ticket_creation_rule">

Update a ticket creation rule by ID.&lt;br /&gt;This request replaces the whole rule. Send every attribute you want to keep, because the API clears&lt;br /&gt;optional fields you omit and saves an omitted `enabled` as `false`. The rule keeps its ID and&lt;br /&gt;its position in the evaluation order.&lt;br /&gt;To re-enable a rule that Datadog disabled after a ticketing integration error, update it.&lt;br /&gt;Updating a rule clears `action.auto_disabled_reason`.

```sql
REPLACE datadog.security.finding_automation_ticket_creation_rules
SET 
data = '{{ data }}'
WHERE 
rule_id = '{{ rule_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_security_findings_automation_ticket_creation_rule"
    values={[
        { label: 'delete_security_findings_automation_ticket_creation_rule', value: 'delete_security_findings_automation_ticket_creation_rule' }
    ]}
>
<TabItem value="delete_security_findings_automation_ticket_creation_rule">

Delete a ticket creation rule by ID.&lt;br /&gt;Tickets that the rule already created stay attached to their findings and aren't deleted.&lt;br /&gt;You can't restore a deleted rule. To stop a rule temporarily, update it with&lt;br /&gt;`enabled: false` instead.

```sql
DELETE FROM datadog.security.finding_automation_ticket_creation_rules
WHERE rule_id = '{{ rule_id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="reorder_security_findings_automation_ticket_creation_rules"
    values={[
        { label: 'reorder_security_findings_automation_ticket_creation_rules', value: 'reorder_security_findings_automation_ticket_creation_rules' }
    ]}
>
<TabItem value="reorder_security_findings_automation_ticket_creation_rules">

Set the order in which ticket creation rules are evaluated for the current organization.&lt;br /&gt;Datadog checks each finding against the ticket creation rules in this order and applies only the first rule that matches.&lt;br /&gt;The first item in `data` is evaluated first.&lt;br /&gt;`data` must list every ticket creation rule exactly once, using the IDs that&lt;br /&gt;`ListSecurityFindingsAutomationTicketCreationRules` returns. If a rule is missing, unknown, or listed twice, the&lt;br /&gt;request fails with a `422` error and the order doesn't change. Datadog adds rules created later&lt;br /&gt;to the end of the order.

```sql
EXEC datadog.security.finding_automation_ticket_creation_rules.reorder_security_findings_automation_ticket_creation_rules 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
