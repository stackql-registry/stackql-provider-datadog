--- 
title: restriction_policies
hide_title: false
hide_table_of_contents: false
keywords:
  - restriction_policies
  - organization
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the restriction_policies resource in the datadog organization service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>restriction_policies</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="restriction_policies" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.organization.restriction_policies" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_restriction_policy"
    values={[
        { label: 'get_restriction_policy', value: 'get_restriction_policy' }
    ]}
>
<TabItem value="get_restriction_policy">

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
    <td>The identifier, always equivalent to the value specified in the `resource_id` path parameter. (example: dashboard:abc-def-ghi)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Restriction policy attributes.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Restriction policy type. (restriction_policy) (default: restriction_policy, example: restriction_policy)</td>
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
    <td><a href="#get_restriction_policy"><CopyableCode code="get_restriction_policy" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-resource_id"><code>resource_id</code></a></td>
    <td></td>
    <td>Retrieves the restriction policy associated with a specified resource.<br />For AI Gateway provider, route, capture override, budget, and rate limit policies, requires `ai_gateway_config_read`.</td>
</tr>
<tr>
    <td><a href="#update_restriction_policy"><CopyableCode code="update_restriction_policy" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-resource_id"><code>resource_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td><a href="#parameter-allow_self_lockout"><code>allow_self_lockout</code></a></td>
    <td>Updates the restriction policy associated with a resource.<br /><br />#### Supported resources<br />Restriction policies can be applied to the following resources:<br />- AI Gateway Providers: `ai-gateway-provider`<br />- AI Gateway Routes: `ai-gateway-route`<br />- AI Gateway Capture Overrides: `ai-gateway-capture-override`<br />- AI Gateway Budgets: `ai-gateway-budget`<br />- AI Gateway Rate Limits: `ai-gateway-rate-limit`<br />- Dashboards: `dashboard`<br />- Integration Services: `integration-service`<br />- Integration Webhooks: `integration-webhook`<br />- Notebooks: `notebook`<br />- Powerpacks: `powerpack`<br />- Reference Tables: `reference-table`<br />- Security Rules: `security-rule`<br />- Service Level Objectives: `slo`<br />- Synthetic Global Variables: `synthetics-global-variable`<br />- Synthetic Tests: `synthetics-test`<br />- Synthetic Private Locations: `synthetics-private-location`<br />- Monitors: `monitor`<br />- Workflows: `workflow`<br />- App Builder Apps: `app-builder-app`<br />- Connections: `connection`<br />- Connection Groups: `connection-group`<br />- RUM Applications: `rum-application`<br />- Cross Org Connections: `cross-org-connection`<br />- Spreadsheets: `spreadsheet`<br />- On-Call Schedules: `on-call-schedule`<br />- On-Call Escalation Policies: `on-call-escalation-policy`<br />- On-Call Team Routing Rules: `on-call-team-routing-rules`<br />- Logs Pipelines: `logs-pipeline`<br />- Case Management Projects: `case-management-project`<br />- Monitor Notification Rules: `monitor-notification-rule`<br />- Status Pages: `status-page`<br />- Feature Flags: `feature-flag`<br />- Feature Flag Environments: `feature-flag-environment`<br />- Network Path Configs: `network-path-config`<br /><br />AI Gateway provider policies control configuration and inherited model/catalog/pricing visibility. Route policies control route configuration and identifying nested references.<br />Rate limit policies use the rate limit UUID as the resource ID. Viewers can read the rate limit and its counters.<br />Editors can also update or archive it. Rate limits apply to matching inference traffic regardless of management access.<br />Capture override policies control who can view and edit override configuration. Hidden overrides remain effective for traffic.<br />Budget policies control management visibility and mutations, including inherited current-period and instance actions.<br />Hidden budgets still limit requests and contribute to complete organization spend. Archiving retains their restriction policies.<br />The editor relation includes View. Providers, routes, capture overrides, budgets, and rate limits have no Run relation; restriction policies don't affect inference.<br />Reading provider, route, capture override, budget, or rate limit policies requires `ai_gateway_config_read`. Updating or deleting them requires<br />`ai_gateway_config_write` and follows standard restriction-policy authorization, including<br />administrator recovery and self-lockout checks.<br />Providers, routes, capture overrides, budgets, and rate limits without a restriction policy retain the normal unrestricted defaults.<br /><br />#### Supported relations for resources<br />Resource Type               | Supported Relations<br />----------------------------|--------------------------<br />AI Gateway Providers        | `viewer`, `editor`<br />AI Gateway Routes           | `viewer`, `editor`<br />AI Gateway Capture Overrides | `viewer`, `editor`<br />AI Gateway Budgets          | `viewer`, `editor`<br />AI Gateway Rate Limits      | `viewer`, `editor`<br />Dashboards                  | `viewer`, `editor`<br />Integration Services        | `viewer`, `editor`<br />Integration Webhooks        | `viewer`, `editor`<br />Notebooks                   | `viewer`, `editor`<br />Powerpacks                  | `viewer`, `editor`<br />Security Rules              | `viewer`, `editor`<br />Service Level Objectives    | `viewer`, `editor`<br />Synthetic Global Variables  | `viewer`, `editor`<br />Synthetic Tests             | `viewer`, `editor`<br />Synthetic Private Locations | `viewer`, `editor`<br />Monitors                    | `viewer`, `editor`<br />Reference Tables            | `viewer`, `editor`<br />Workflows                   | `viewer`, `runner`, `editor`<br />App Builder Apps            | `viewer`, `editor`<br />Connections                 | `viewer`, `resolver`, `editor`<br />Connection Groups           | `viewer`, `editor`<br />RUM Application             | `viewer`, `editor`<br />Cross Org Connections       | `viewer`, `editor`<br />Spreadsheets                | `viewer`, `editor`<br />On-Call Schedules           | `viewer`, `overrider`, `editor`<br />On-Call Escalation Policies | `viewer`, `editor`<br />On-Call Team Routing Rules  | `viewer`, `editor`<br />Logs Pipelines              | `viewer`, `processors_editor`, `editor`<br />Case Management Projects    | `viewer`, `contributor`, `manager`<br />Monitor Notification Rules  | `viewer`, `editor`<br />Status Pages                | `viewer`, `responder`, `manager`<br />Feature Flags               | `viewer`, `contributor`, `editor`<br />Feature Flag Environments   | `viewer`, `contributor`, `editor`<br />Network Path Configs        | `viewer`, `editor`</td>
</tr>
<tr>
    <td><a href="#delete_restriction_policy"><CopyableCode code="delete_restriction_policy" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-resource_id"><code>resource_id</code></a></td>
    <td></td>
    <td>Deletes the restriction policy associated with a specified resource.<br />For AI Gateway provider, route, capture override, budget, and rate limit policies, requires `ai_gateway_config_write` and standard restriction-policy authorization.<br />Deleting a provider, route, capture override, budget, or rate limit policy restores normal unrestricted defaults.</td>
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
<tr id="parameter-resource_id">
    <td><CopyableCode code="resource_id" /></td>
    <td><code>string</code></td>
    <td>Identifier, formatted as `type:id`. Supported types: `ai-gateway-provider`, `ai-gateway-route`, `ai-gateway-capture-override`, `ai-gateway-budget`, `ai-gateway-rate-limit`, `dashboard`, `integration-service`, `integration-webhook`, `notebook`, `powerpack`, `reference-table`, `security-rule`, `slo`, `synthetics-global-variable`, `synthetics-test`, `synthetics-private-location`, `monitor`, `workflow`, `app-builder-app`, `connection`, `connection-group`, `rum-application`, `cross-org-connection`, `spreadsheet`, `on-call-schedule`, `on-call-escalation-policy`, `on-call-team-routing-rules`, `logs-pipeline`, `case-management-project`, `monitor-notification-rule`, `status-page`, `feature-flag`, `feature-flag-environment`, `network-path-config`. (example: dashboard:abc-def-ghi)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-allow_self_lockout">
    <td><CopyableCode code="allow_self_lockout" /></td>
    <td><code>boolean</code></td>
    <td>Allows admins (users with the `user_access_manage` permission) to remove their own access from the resource if set to `true`. By default, this is set to `false`, preventing admins from locking themselves out.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_restriction_policy"
    values={[
        { label: 'get_restriction_policy', value: 'get_restriction_policy' }
    ]}
>
<TabItem value="get_restriction_policy">

Retrieves the restriction policy associated with a specified resource.<br />For AI Gateway provider, route, capture override, budget, and rate limit policies, requires `ai_gateway_config_read`.

```sql
SELECT
id,
attributes,
type
FROM datadog.organization.restriction_policies
WHERE resource_id = '{{ resource_id }}' -- required
;
```
</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="update_restriction_policy"
    values={[
        { label: 'update_restriction_policy', value: 'update_restriction_policy' }
    ]}
>
<TabItem value="update_restriction_policy">

Updates the restriction policy associated with a resource.<br /><br />#### Supported resources<br />Restriction policies can be applied to the following resources:<br />- AI Gateway Providers: `ai-gateway-provider`<br />- AI Gateway Routes: `ai-gateway-route`<br />- AI Gateway Capture Overrides: `ai-gateway-capture-override`<br />- AI Gateway Budgets: `ai-gateway-budget`<br />- AI Gateway Rate Limits: `ai-gateway-rate-limit`<br />- Dashboards: `dashboard`<br />- Integration Services: `integration-service`<br />- Integration Webhooks: `integration-webhook`<br />- Notebooks: `notebook`<br />- Powerpacks: `powerpack`<br />- Reference Tables: `reference-table`<br />- Security Rules: `security-rule`<br />- Service Level Objectives: `slo`<br />- Synthetic Global Variables: `synthetics-global-variable`<br />- Synthetic Tests: `synthetics-test`<br />- Synthetic Private Locations: `synthetics-private-location`<br />- Monitors: `monitor`<br />- Workflows: `workflow`<br />- App Builder Apps: `app-builder-app`<br />- Connections: `connection`<br />- Connection Groups: `connection-group`<br />- RUM Applications: `rum-application`<br />- Cross Org Connections: `cross-org-connection`<br />- Spreadsheets: `spreadsheet`<br />- On-Call Schedules: `on-call-schedule`<br />- On-Call Escalation Policies: `on-call-escalation-policy`<br />- On-Call Team Routing Rules: `on-call-team-routing-rules`<br />- Logs Pipelines: `logs-pipeline`<br />- Case Management Projects: `case-management-project`<br />- Monitor Notification Rules: `monitor-notification-rule`<br />- Status Pages: `status-page`<br />- Feature Flags: `feature-flag`<br />- Feature Flag Environments: `feature-flag-environment`<br />- Network Path Configs: `network-path-config`<br /><br />AI Gateway provider policies control configuration and inherited model/catalog/pricing visibility. Route policies control route configuration and identifying nested references.<br />Rate limit policies use the rate limit UUID as the resource ID. Viewers can read the rate limit and its counters.<br />Editors can also update or archive it. Rate limits apply to matching inference traffic regardless of management access.<br />Capture override policies control who can view and edit override configuration. Hidden overrides remain effective for traffic.<br />Budget policies control management visibility and mutations, including inherited current-period and instance actions.<br />Hidden budgets still limit requests and contribute to complete organization spend. Archiving retains their restriction policies.<br />The editor relation includes View. Providers, routes, capture overrides, budgets, and rate limits have no Run relation; restriction policies don't affect inference.<br />Reading provider, route, capture override, budget, or rate limit policies requires `ai_gateway_config_read`. Updating or deleting them requires<br />`ai_gateway_config_write` and follows standard restriction-policy authorization, including<br />administrator recovery and self-lockout checks.<br />Providers, routes, capture overrides, budgets, and rate limits without a restriction policy retain the normal unrestricted defaults.<br /><br />#### Supported relations for resources<br />Resource Type               | Supported Relations<br />----------------------------|--------------------------<br />AI Gateway Providers        | `viewer`, `editor`<br />AI Gateway Routes           | `viewer`, `editor`<br />AI Gateway Capture Overrides | `viewer`, `editor`<br />AI Gateway Budgets          | `viewer`, `editor`<br />AI Gateway Rate Limits      | `viewer`, `editor`<br />Dashboards                  | `viewer`, `editor`<br />Integration Services        | `viewer`, `editor`<br />Integration Webhooks        | `viewer`, `editor`<br />Notebooks                   | `viewer`, `editor`<br />Powerpacks                  | `viewer`, `editor`<br />Security Rules              | `viewer`, `editor`<br />Service Level Objectives    | `viewer`, `editor`<br />Synthetic Global Variables  | `viewer`, `editor`<br />Synthetic Tests             | `viewer`, `editor`<br />Synthetic Private Locations | `viewer`, `editor`<br />Monitors                    | `viewer`, `editor`<br />Reference Tables            | `viewer`, `editor`<br />Workflows                   | `viewer`, `runner`, `editor`<br />App Builder Apps            | `viewer`, `editor`<br />Connections                 | `viewer`, `resolver`, `editor`<br />Connection Groups           | `viewer`, `editor`<br />RUM Application             | `viewer`, `editor`<br />Cross Org Connections       | `viewer`, `editor`<br />Spreadsheets                | `viewer`, `editor`<br />On-Call Schedules           | `viewer`, `overrider`, `editor`<br />On-Call Escalation Policies | `viewer`, `editor`<br />On-Call Team Routing Rules  | `viewer`, `editor`<br />Logs Pipelines              | `viewer`, `processors_editor`, `editor`<br />Case Management Projects    | `viewer`, `contributor`, `manager`<br />Monitor Notification Rules  | `viewer`, `editor`<br />Status Pages                | `viewer`, `responder`, `manager`<br />Feature Flags               | `viewer`, `contributor`, `editor`<br />Feature Flag Environments   | `viewer`, `contributor`, `editor`<br />Network Path Configs        | `viewer`, `editor`

```sql
REPLACE datadog.organization.restriction_policies
SET 
data = '{{ data }}'
WHERE 
resource_id = '{{ resource_id }}' --required
AND data = '{{ data }}' --required
AND allow_self_lockout = {{ allow_self_lockout}}
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_restriction_policy"
    values={[
        { label: 'delete_restriction_policy', value: 'delete_restriction_policy' }
    ]}
>
<TabItem value="delete_restriction_policy">

Deletes the restriction policy associated with a specified resource.<br />For AI Gateway provider, route, capture override, budget, and rate limit policies, requires `ai_gateway_config_write` and standard restriction-policy authorization.<br />Deleting a provider, route, capture override, budget, or rate limit policy restores normal unrestricted defaults.

```sql
DELETE FROM datadog.organization.restriction_policies
WHERE resource_id = '{{ resource_id }}' --required
;
```
</TabItem>
</Tabs>
