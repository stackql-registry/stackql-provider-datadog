--- 
title: code_security_iac_custom_rules
hide_title: false
hide_table_of_contents: false
keywords:
  - code_security_iac_custom_rules
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the code_security_iac_custom_rules resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>code_security_iac_custom_rules</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="code_security_iac_custom_rules" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.code_security_iac_custom_rules" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_security_ia_ccustom_rule"
    values={[
        { label: 'get_security_ia_ccustom_rule', value: 'get_security_ia_ccustom_rule' },
        { label: 'list_security_ia_ccustom_rules', value: 'list_security_ia_ccustom_rules' }
    ]}
>
<TabItem value="get_security_ia_ccustom_rule">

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
    <td>The ID of the rule, for example `custom-terraform-aws-s3-bucket-without-encryption`. (example: custom-terraform-aws-s3-bucket-without-encryption)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The attributes of an IaC custom rule, from its current revision.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the resource. The value is always `iac_custom_rules`. (iac_custom_rules) (default: iac_custom_rules, example: iac_custom_rules)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_security_ia_ccustom_rules">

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
    <td>The ID of the rule, for example `custom-terraform-aws-s3-bucket-without-encryption`. (example: custom-terraform-aws-s3-bucket-without-encryption)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The attributes of an IaC custom rule, from its current revision.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the resource. The value is always `iac_custom_rules`. (iac_custom_rules) (default: iac_custom_rules, example: iac_custom_rules)</td>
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
    <td><a href="#get_security_ia_ccustom_rule"><CopyableCode code="get_security_ia_ccustom_rule" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-rule_id"><code>rule_id</code></a></td>
    <td></td>
    <td>Get a custom IaC (Infrastructure as Code) rule and its current revision.&lt;br /&gt;Use `GET /api/v2/security/code_security/iac_custom_rules` to search rules.&lt;br /&gt;Use `GET /api/v2/security/code_security/iac_custom_rules/&#123;rule_id&#125;/revisions` to get the previous revisions.</td>
</tr>
<tr>
    <td><a href="#list_security_ia_ccustom_rules"><CopyableCode code="list_security_ia_ccustom_rules" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a>, <a href="#parameter-filter[platform]"><code>filter[platform]</code></a>, <a href="#parameter-filter[provider]"><code>filter[provider]</code></a>, <a href="#parameter-filter[is_published]"><code>filter[is_published]</code></a>, <a href="#parameter-filter[query]"><code>filter[query]</code></a></td>
    <td>List the custom IaC (Infrastructure as Code) rules of your organization, with the current revision of each rule.&lt;br /&gt;The list doesn't include the Datadog default rules.&lt;br /&gt;Use this operation to search rules, and `GET /api/v2/security/code_security/iac_custom_rules/&#123;rule_id&#125;` to get a rule by ID.&lt;br /&gt;Results are sorted by rule ID and paginated with `page&#91;size&#93;` and `page&#91;number&#93;`.&lt;br /&gt;`meta.page.total_filtered_count` is the number of rules that match the filters, across all pages.</td>
</tr>
<tr>
    <td><a href="#create_security_ia_ccustom_rule"><CopyableCode code="create_security_ia_ccustom_rule" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a custom IaC (Infrastructure as Code) rule written in Rego, and store its first revision.&lt;br /&gt;The rule is created as a draft, which scans skip.&lt;br /&gt;Publish it with `PATCH /api/v2/security/code_security/iac_custom_rules/&#123;rule_id&#125;/publish`.&lt;br /&gt;A request that sets `is_published` returns `400`.&lt;br /&gt;Check the Rego with `POST /api/v2/security/code_security/iac_custom_rules/validate` before you create the rule.&lt;br /&gt;The request returns `409` when a rule with the same ID exists.</td>
</tr>
<tr>
    <td><a href="#update_security_ia_ccustom_rule"><CopyableCode code="update_security_ia_ccustom_rule" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-rule_id"><code>rule_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a custom IaC (Infrastructure as Code) rule by storing a new revision.&lt;br /&gt;The request sets only the fields that the API exposes.&lt;br /&gt;Attributes that the request omits keep their current values, and so do the fields that the API doesn't&lt;br /&gt;expose: overrides, framework associations, aggregation, and test files.&lt;br /&gt;A `sample_file` replaces all the test files of the rule with that one sample.&lt;br /&gt;Set `provider`, `cwe_id`, or `sample_file` to an empty string to remove it.&lt;br /&gt;The new revision runs in scans when the rule is published.&lt;br /&gt;When the new revision is published, the API compiles its Rego first.&lt;br /&gt;If compilation fails, the request returns `400` with the errors in `detail` and stores nothing.&lt;br /&gt;A published rule whose `platform` doesn't support custom rules can't be updated or published.&lt;br /&gt;Unpublish it first, or set a supported `platform` in the same request.&lt;br /&gt;To change only the publication state, use `PATCH /api/v2/security/code_security/iac_custom_rules/&#123;rule_id&#125;/publish`.&lt;br /&gt;The request returns `409` when the body `id` doesn't match the `rule_id` path parameter,&lt;br /&gt;or when another request changes the rule at the same time. In that case, get the rule again and retry.</td>
</tr>
<tr>
    <td><a href="#delete_security_ia_ccustom_rule"><CopyableCode code="delete_security_ia_ccustom_rule" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-rule_id"><code>rule_id</code></a></td>
    <td></td>
    <td>Delete a custom IaC (Infrastructure as Code) rule and all its revisions.&lt;br /&gt;Scans stop running the rule.&lt;br /&gt;The deletion is permanent.&lt;br /&gt;To stop a rule and keep it, unpublish it with `PATCH /api/v2/security/code_security/iac_custom_rules/&#123;rule_id&#125;/publish`.</td>
</tr>
<tr>
    <td><a href="#validate_security_ia_ccustom_rule"><CopyableCode code="validate_security_ia_ccustom_rule" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Compile a Rego rule for an IaC (Infrastructure as Code) platform.&lt;br /&gt;When the request has a `sample_file`, the operation also runs the rule on that file and returns what it detects.&lt;br /&gt;This operation doesn't store anything, so use it to check a rule before you create or update it.&lt;br /&gt;`is_valid` is `true` when the rule compiles and runs without errors.&lt;br /&gt;An empty `findings` list with a `sample_file` means that the rule matches nothing in that file.&lt;br /&gt;When the scanner doesn't finish within 30 seconds, the operation returns `200` with `is_valid` set to `false`&lt;br /&gt;and an entry in `errors` whose `code` is `scanner_timeout`.</td>
</tr>
<tr>
    <td><a href="#publish_security_ia_ccustom_rule"><CopyableCode code="publish_security_ia_ccustom_rule" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-rule_id"><code>rule_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Publish a custom IaC (Infrastructure as Code) rule so that scans run it, or unpublish it so that scans skip it.&lt;br /&gt;Set `is_published` to `true` to publish, and to `false` to unpublish.&lt;br /&gt;Before it publishes the rule, the API compiles its Rego.&lt;br /&gt;If compilation fails, the request returns `400` with the errors in `detail` and stores nothing.&lt;br /&gt;A rule whose `platform` doesn't support custom rules can't be published.&lt;br /&gt;First, set a supported `platform` with `PATCH /api/v2/security/code_security/iac_custom_rules/&#123;rule_id&#125;`.&lt;br /&gt;The operation stores a new revision only when the publication state changes.&lt;br /&gt;A request that doesn't change the state returns the rule unchanged.&lt;br /&gt;The request returns `409` when the body `id` doesn't match the `rule_id` path parameter,&lt;br /&gt;or when another request changes the rule at the same time. In that case, get the rule again and retry.</td>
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
    <td><code>string</code></td>
    <td>The ID of the IaC custom rule, for example `custom-terraform-aws-s3-bucket-without-encryption`. (example: custom-terraform-aws-s3-bucket-without-encryption)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[is_published]">
    <td><CopyableCode code="filter[is_published]" /></td>
    <td><code>boolean</code></td>
    <td>Set to `true` to return only published rules, or `false` to return only drafts.</td>
</tr>
<tr id="parameter-filter[platform]">
    <td><CopyableCode code="filter[platform]" /></td>
    <td><code>string</code></td>
    <td>Return only the rules of this platform.</td>
</tr>
<tr id="parameter-filter[provider]">
    <td><CopyableCode code="filter[provider]" /></td>
    <td><code>string</code></td>
    <td>Return only the rules of this provider, for example `aws`. The match ignores case.</td>
</tr>
<tr id="parameter-filter[query]">
    <td><CopyableCode code="filter[query]" /></td>
    <td><code>string</code></td>
    <td>Return only the rules whose ID, name, description, or provider contains this text. The match ignores case.</td>
</tr>
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int64)</code></td>
    <td>The page to return, starting at `0`.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>The number of rules per page, between 1 and 1000.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_security_ia_ccustom_rule"
    values={[
        { label: 'get_security_ia_ccustom_rule', value: 'get_security_ia_ccustom_rule' },
        { label: 'list_security_ia_ccustom_rules', value: 'list_security_ia_ccustom_rules' }
    ]}
>
<TabItem value="get_security_ia_ccustom_rule">

Get a custom IaC (Infrastructure as Code) rule and its current revision.&lt;br /&gt;Use `GET /api/v2/security/code_security/iac_custom_rules` to search rules.&lt;br /&gt;Use `GET /api/v2/security/code_security/iac_custom_rules/&#123;rule_id&#125;/revisions` to get the previous revisions.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.code_security_iac_custom_rules
WHERE rule_id = '{{ rule_id }}' -- required
;
```
</TabItem>
<TabItem value="list_security_ia_ccustom_rules">

List the custom IaC (Infrastructure as Code) rules of your organization, with the current revision of each rule.&lt;br /&gt;The list doesn't include the Datadog default rules.&lt;br /&gt;Use this operation to search rules, and `GET /api/v2/security/code_security/iac_custom_rules/&#123;rule_id&#125;` to get a rule by ID.&lt;br /&gt;Results are sorted by rule ID and paginated with `page&#91;size&#93;` and `page&#91;number&#93;`.&lt;br /&gt;`meta.page.total_filtered_count` is the number of rules that match the filters, across all pages.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.code_security_iac_custom_rules
WHERE page[size] = '{{ page[size] }}'
AND page[number] = '{{ page[number] }}'
AND filter[platform] = '{{ filter[platform] }}'
AND filter[provider] = '{{ filter[provider] }}'
AND filter[is_published] = '{{ filter[is_published] }}'
AND filter[query] = '{{ filter[query] }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_security_ia_ccustom_rule"
    values={[
        { label: 'create_security_ia_ccustom_rule', value: 'create_security_ia_ccustom_rule' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_security_ia_ccustom_rule">

Create a custom IaC (Infrastructure as Code) rule written in Rego, and store its first revision.&lt;br /&gt;The rule is created as a draft, which scans skip.&lt;br /&gt;Publish it with `PATCH /api/v2/security/code_security/iac_custom_rules/&#123;rule_id&#125;/publish`.&lt;br /&gt;A request that sets `is_published` returns `400`.&lt;br /&gt;Check the Rego with `POST /api/v2/security/code_security/iac_custom_rules/validate` before you create the rule.&lt;br /&gt;The request returns `409` when a rule with the same ID exists.

```sql
INSERT INTO datadog.security.code_security_iac_custom_rules (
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
- name: code_security_iac_custom_rules
  props:
    - name: data
      description: |
        The IaC custom rule to create.
      value:
        attributes:
          category: "{{ category }}"
          cwe_id: "{{ cwe_id }}"
          description: "{{ description }}"
          name: "{{ name }}"
          platform: "{{ platform }}"
          provider: "{{ provider }}"
          rego_query: "{{ rego_query }}"
          sample_file: "{{ sample_file }}"
          severity: "{{ severity }}"
        id: "{{ id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_security_ia_ccustom_rule"
    values={[
        { label: 'update_security_ia_ccustom_rule', value: 'update_security_ia_ccustom_rule' }
    ]}
>
<TabItem value="update_security_ia_ccustom_rule">

Update a custom IaC (Infrastructure as Code) rule by storing a new revision.&lt;br /&gt;The request sets only the fields that the API exposes.&lt;br /&gt;Attributes that the request omits keep their current values, and so do the fields that the API doesn't&lt;br /&gt;expose: overrides, framework associations, aggregation, and test files.&lt;br /&gt;A `sample_file` replaces all the test files of the rule with that one sample.&lt;br /&gt;Set `provider`, `cwe_id`, or `sample_file` to an empty string to remove it.&lt;br /&gt;The new revision runs in scans when the rule is published.&lt;br /&gt;When the new revision is published, the API compiles its Rego first.&lt;br /&gt;If compilation fails, the request returns `400` with the errors in `detail` and stores nothing.&lt;br /&gt;A published rule whose `platform` doesn't support custom rules can't be updated or published.&lt;br /&gt;Unpublish it first, or set a supported `platform` in the same request.&lt;br /&gt;To change only the publication state, use `PATCH /api/v2/security/code_security/iac_custom_rules/&#123;rule_id&#125;/publish`.&lt;br /&gt;The request returns `409` when the body `id` doesn't match the `rule_id` path parameter,&lt;br /&gt;or when another request changes the rule at the same time. In that case, get the rule again and retry.

```sql
UPDATE datadog.security.code_security_iac_custom_rules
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
    defaultValue="delete_security_ia_ccustom_rule"
    values={[
        { label: 'delete_security_ia_ccustom_rule', value: 'delete_security_ia_ccustom_rule' }
    ]}
>
<TabItem value="delete_security_ia_ccustom_rule">

Delete a custom IaC (Infrastructure as Code) rule and all its revisions.&lt;br /&gt;Scans stop running the rule.&lt;br /&gt;The deletion is permanent.&lt;br /&gt;To stop a rule and keep it, unpublish it with `PATCH /api/v2/security/code_security/iac_custom_rules/&#123;rule_id&#125;/publish`.

```sql
DELETE FROM datadog.security.code_security_iac_custom_rules
WHERE rule_id = '{{ rule_id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="validate_security_ia_ccustom_rule"
    values={[
        { label: 'validate_security_ia_ccustom_rule', value: 'validate_security_ia_ccustom_rule' },
        { label: 'publish_security_ia_ccustom_rule', value: 'publish_security_ia_ccustom_rule' }
    ]}
>
<TabItem value="validate_security_ia_ccustom_rule">

Compile a Rego rule for an IaC (Infrastructure as Code) platform.&lt;br /&gt;When the request has a `sample_file`, the operation also runs the rule on that file and returns what it detects.&lt;br /&gt;This operation doesn't store anything, so use it to check a rule before you create or update it.&lt;br /&gt;`is_valid` is `true` when the rule compiles and runs without errors.&lt;br /&gt;An empty `findings` list with a `sample_file` means that the rule matches nothing in that file.&lt;br /&gt;When the scanner doesn't finish within 30 seconds, the operation returns `200` with `is_valid` set to `false`&lt;br /&gt;and an entry in `errors` whose `code` is `scanner_timeout`.

```sql
EXEC datadog.security.code_security_iac_custom_rules.validate_security_ia_ccustom_rule 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
<TabItem value="publish_security_ia_ccustom_rule">

Publish a custom IaC (Infrastructure as Code) rule so that scans run it, or unpublish it so that scans skip it.&lt;br /&gt;Set `is_published` to `true` to publish, and to `false` to unpublish.&lt;br /&gt;Before it publishes the rule, the API compiles its Rego.&lt;br /&gt;If compilation fails, the request returns `400` with the errors in `detail` and stores nothing.&lt;br /&gt;A rule whose `platform` doesn't support custom rules can't be published.&lt;br /&gt;First, set a supported `platform` with `PATCH /api/v2/security/code_security/iac_custom_rules/&#123;rule_id&#125;`.&lt;br /&gt;The operation stores a new revision only when the publication state changes.&lt;br /&gt;A request that doesn't change the state returns the rule unchanged.&lt;br /&gt;The request returns `409` when the body `id` doesn't match the `rule_id` path parameter,&lt;br /&gt;or when another request changes the rule at the same time. In that case, get the rule again and retry.

```sql
EXEC datadog.security.code_security_iac_custom_rules.publish_security_ia_ccustom_rule 
@rule_id='{{ rule_id }}' --required, 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
