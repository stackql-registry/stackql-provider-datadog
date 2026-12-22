--- 
title: code_security_iac_custom_rule_publications
hide_title: false
hide_table_of_contents: false
keywords:
  - code_security_iac_custom_rule_publications
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the code_security_iac_custom_rule_publications resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>code_security_iac_custom_rule_publications</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="code_security_iac_custom_rule_publications" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.code_security_iac_custom_rule_publications" /></td></tr>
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
    <td><a href="#publish_security_ia_ccustom_rule"><CopyableCode code="publish_security_ia_ccustom_rule" /></a></td>
    <td><CopyableCode code="update" /></td>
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
</tbody>
</table>

## `UPDATE` examples

<Tabs
    defaultValue="publish_security_ia_ccustom_rule"
    values={[
        { label: 'publish_security_ia_ccustom_rule', value: 'publish_security_ia_ccustom_rule' }
    ]}
>
<TabItem value="publish_security_ia_ccustom_rule">

Publish a custom IaC (Infrastructure as Code) rule so that scans run it, or unpublish it so that scans skip it.&lt;br /&gt;Set `is_published` to `true` to publish, and to `false` to unpublish.&lt;br /&gt;Before it publishes the rule, the API compiles its Rego.&lt;br /&gt;If compilation fails, the request returns `400` with the errors in `detail` and stores nothing.&lt;br /&gt;A rule whose `platform` doesn't support custom rules can't be published.&lt;br /&gt;First, set a supported `platform` with `PATCH /api/v2/security/code_security/iac_custom_rules/&#123;rule_id&#125;`.&lt;br /&gt;The operation stores a new revision only when the publication state changes.&lt;br /&gt;A request that doesn't change the state returns the rule unchanged.&lt;br /&gt;The request returns `409` when the body `id` doesn't match the `rule_id` path parameter,&lt;br /&gt;or when another request changes the rule at the same time. In that case, get the rule again and retry.

```sql
UPDATE datadog.security.code_security_iac_custom_rule_publications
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
