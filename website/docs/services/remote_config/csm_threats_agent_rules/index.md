--- 
title: csm_threats_agent_rules
hide_title: false
hide_table_of_contents: false
keywords:
  - csm_threats_agent_rules
  - remote_config
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the csm_threats_agent_rules resource in the datadog remote_config service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>csm_threats_agent_rules</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="csm_threats_agent_rules" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.remote_config.csm_threats_agent_rules" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_csmthreats_agent_rule"
    values={[
        { label: 'get_csmthreats_agent_rule', value: 'get_csmthreats_agent_rule' },
        { label: 'list_csmthreats_agent_rules', value: 'list_csmthreats_agent_rules' }
    ]}
>
<TabItem value="get_csmthreats_agent_rule">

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
    <td>The ID of the Agent rule (example: 3dd-0uc-h1s)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>A Cloud Workload Security Agent rule returned by the API</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the resource, must always be `agent_rule` (agent_rule) (default: agent_rule, example: agent_rule)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_csmthreats_agent_rules">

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
    <td>The ID of the Agent rule (example: 3dd-0uc-h1s)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>A Cloud Workload Security Agent rule returned by the API</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the resource, must always be `agent_rule` (agent_rule) (default: agent_rule, example: agent_rule)</td>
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
    <td><a href="#get_csmthreats_agent_rule"><CopyableCode code="get_csmthreats_agent_rule" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-agent_rule_id"><code>agent_rule_id</code></a></td>
    <td><a href="#parameter-policy_id"><code>policy_id</code></a></td>
    <td>Get the details of a specific Workload Protection agent rule.</td>
</tr>
<tr>
    <td><a href="#list_csmthreats_agent_rules"><CopyableCode code="list_csmthreats_agent_rules" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-policy_id"><code>policy_id</code></a></td>
    <td>Get the list of Workload Protection agent rules.&lt;br /&gt;&lt;br /&gt;Set `policy_id` to only return the rules of one policy. Without it, the rules of all policies are returned.</td>
</tr>
<tr>
    <td><a href="#create_csmthreats_agent_rule"><CopyableCode code="create_csmthreats_agent_rule" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a new Workload Protection agent rule with the given parameters.&lt;br /&gt;&lt;br /&gt;The `expression` attribute is written in the Security Agent Expression Language (SECL),&lt;br /&gt;for example `exec.file.name == "sh"`. See &#91;Agent expressions&#93;(https:​//docs.datadoghq.com/security/workload_protection/agent_expressions/)&lt;br /&gt;for the syntax and the list of available event types and fields.&lt;br /&gt;&lt;br /&gt;If `policy_id` is not set, the rule is added to the `CWS_CUSTOM-canary` policy. This policy is created if it does not exist yet.&lt;br /&gt;To add the rule to another policy, set `policy_id` to the ID of that policy, as returned by `ListCSMThreatsAgentPolicies`.&lt;br /&gt;&lt;br /&gt;To add `kill` or `network_filter` actions, you need the `security_monitoring_cws_agent_rules_actions` permission.&lt;br /&gt;Without it, a request that contains these actions returns a `403` error, even if the actions are disabled.</td>
</tr>
<tr>
    <td><a href="#update_csmthreats_agent_rule"><CopyableCode code="update_csmthreats_agent_rule" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-agent_rule_id"><code>agent_rule_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td><a href="#parameter-policy_id"><code>policy_id</code></a></td>
    <td>Update a specific Workload Protection Agent rule.&lt;br /&gt;Returns the agent rule object when the request is successful.&lt;br /&gt;&lt;br /&gt;The `expression` attribute is written in the Security Agent Expression Language (SECL).&lt;br /&gt;See &#91;Agent expressions&#93;(https:​//docs.datadoghq.com/security/workload_protection/agent_expressions/) for the syntax.&lt;br /&gt;&lt;br /&gt;To add `kill` or `network_filter` actions, you need the `security_monitoring_cws_agent_rules_actions` permission.&lt;br /&gt;Without it, a request that contains these actions returns a `403` error, even if the actions are disabled.</td>
</tr>
<tr>
    <td><a href="#delete_csmthreats_agent_rule"><CopyableCode code="delete_csmthreats_agent_rule" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-agent_rule_id"><code>agent_rule_id</code></a></td>
    <td><a href="#parameter-policy_id"><code>policy_id</code></a></td>
    <td>Delete a specific Workload Protection agent rule.&lt;br /&gt;&lt;br /&gt;The rule is removed from every policy that contains it. Datadog-managed rules cannot be deleted.&lt;br /&gt;This action cannot be undone.</td>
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
<tr id="parameter-agent_rule_id">
    <td><CopyableCode code="agent_rule_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the Agent rule (example: 3b5-v82-ns6)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-policy_id">
    <td><CopyableCode code="policy_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the Agent policy (example: 6517fcc1-cec7-4394-a655-8d6e9d085255)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_csmthreats_agent_rule"
    values={[
        { label: 'get_csmthreats_agent_rule', value: 'get_csmthreats_agent_rule' },
        { label: 'list_csmthreats_agent_rules', value: 'list_csmthreats_agent_rules' }
    ]}
>
<TabItem value="get_csmthreats_agent_rule">

Get the details of a specific Workload Protection agent rule.

```sql
SELECT
id,
attributes,
type
FROM datadog.remote_config.csm_threats_agent_rules
WHERE agent_rule_id = '{{ agent_rule_id }}' -- required
AND policy_id = '{{ policy_id }}'
;
```
</TabItem>
<TabItem value="list_csmthreats_agent_rules">

Get the list of Workload Protection agent rules.&lt;br /&gt;&lt;br /&gt;Set `policy_id` to only return the rules of one policy. Without it, the rules of all policies are returned.

```sql
SELECT
id,
attributes,
type
FROM datadog.remote_config.csm_threats_agent_rules
WHERE policy_id = '{{ policy_id }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_csmthreats_agent_rule"
    values={[
        { label: 'create_csmthreats_agent_rule', value: 'create_csmthreats_agent_rule' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_csmthreats_agent_rule">

Create a new Workload Protection agent rule with the given parameters.&lt;br /&gt;&lt;br /&gt;The `expression` attribute is written in the Security Agent Expression Language (SECL),&lt;br /&gt;for example `exec.file.name == "sh"`. See &#91;Agent expressions&#93;(https:​//docs.datadoghq.com/security/workload_protection/agent_expressions/)&lt;br /&gt;for the syntax and the list of available event types and fields.&lt;br /&gt;&lt;br /&gt;If `policy_id` is not set, the rule is added to the `CWS_CUSTOM-canary` policy. This policy is created if it does not exist yet.&lt;br /&gt;To add the rule to another policy, set `policy_id` to the ID of that policy, as returned by `ListCSMThreatsAgentPolicies`.&lt;br /&gt;&lt;br /&gt;To add `kill` or `network_filter` actions, you need the `security_monitoring_cws_agent_rules_actions` permission.&lt;br /&gt;Without it, a request that contains these actions returns a `403` error, even if the actions are disabled.

```sql
INSERT INTO datadog.remote_config.csm_threats_agent_rules (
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
- name: csm_threats_agent_rules
  props:
    - name: data
      description: |
        Object for a single Agent rule
      value:
        attributes:
          actions:
            - coredump:
                dentry: {{ dentry }}
                mount: {{ mount }}
                no_compression: {{ no_compression }}
                process: {{ process }}
              disabled: {{ disabled }}
              filter: "{{ filter }}"
              hash:
                field: "{{ field }}"
                max_file_size: {{ max_file_size }}
              kill:
                disable_container_disarmer: {{ disable_container_disarmer }}
                disable_executable_disarmer: {{ disable_executable_disarmer }}
                scope: "{{ scope }}"
                signal: "{{ signal }}"
              log:
                level: "{{ level }}"
                message: "{{ message }}"
              metadata:
                image_tag: "{{ image_tag }}"
                service: "{{ service }}"
                short_image: "{{ short_image }}"
              network_filter:
                filter: "{{ filter }}"
                policy: "{{ policy }}"
                scope: "{{ scope }}"
              set:
                append: {{ append }}
                default_value: "{{ default_value }}"
                expression: "{{ expression }}"
                field: "{{ field }}"
                inherited: {{ inherited }}
                name: "{{ name }}"
                private: {{ private }}
                scope: "{{ scope }}"
                scope_field: "{{ scope_field }}"
                size: {{ size }}
                ttl: {{ ttl }}
                value: "{{ value }}"
          agent_version: "{{ agent_version }}"
          description: "{{ description }}"
          disabled:
            - "{{ disabled }}"
          enabled: {{ enabled }}
          expression: "{{ expression }}"
          filters:
            - "{{ filters }}"
          monitoring:
            - "{{ monitoring }}"
          name: "{{ name }}"
          policy_id: "{{ policy_id }}"
          product_tags:
            - "{{ product_tags }}"
          silent: {{ silent }}
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_csmthreats_agent_rule"
    values={[
        { label: 'update_csmthreats_agent_rule', value: 'update_csmthreats_agent_rule' }
    ]}
>
<TabItem value="update_csmthreats_agent_rule">

Update a specific Workload Protection Agent rule.&lt;br /&gt;Returns the agent rule object when the request is successful.&lt;br /&gt;&lt;br /&gt;The `expression` attribute is written in the Security Agent Expression Language (SECL).&lt;br /&gt;See &#91;Agent expressions&#93;(https:​//docs.datadoghq.com/security/workload_protection/agent_expressions/) for the syntax.&lt;br /&gt;&lt;br /&gt;To add `kill` or `network_filter` actions, you need the `security_monitoring_cws_agent_rules_actions` permission.&lt;br /&gt;Without it, a request that contains these actions returns a `403` error, even if the actions are disabled.

```sql
UPDATE datadog.remote_config.csm_threats_agent_rules
SET 
data = '{{ data }}'
WHERE 
agent_rule_id = '{{ agent_rule_id }}' --required
AND data = '{{ data }}' --required
AND policy_id = '{{ policy_id}}'
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_csmthreats_agent_rule"
    values={[
        { label: 'delete_csmthreats_agent_rule', value: 'delete_csmthreats_agent_rule' }
    ]}
>
<TabItem value="delete_csmthreats_agent_rule">

Delete a specific Workload Protection agent rule.&lt;br /&gt;&lt;br /&gt;The rule is removed from every policy that contains it. Datadog-managed rules cannot be deleted.&lt;br /&gt;This action cannot be undone.

```sql
DELETE FROM datadog.remote_config.csm_threats_agent_rules
WHERE agent_rule_id = '{{ agent_rule_id }}' --required
AND policy_id = '{{ policy_id }}'
;
```
</TabItem>
</Tabs>
