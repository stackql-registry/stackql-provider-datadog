--- 
title: code_security_iac_custom_rule_revisions
hide_title: false
hide_table_of_contents: false
keywords:
  - code_security_iac_custom_rule_revisions
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the code_security_iac_custom_rule_revisions resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>code_security_iac_custom_rule_revisions</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="code_security_iac_custom_rule_revisions" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.code_security_iac_custom_rule_revisions" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_security_ia_ccustom_rule_revisions"
    values={[
        { label: 'list_security_ia_ccustom_rule_revisions', value: 'list_security_ia_ccustom_rule_revisions' }
    ]}
>
<TabItem value="list_security_ia_ccustom_rule_revisions">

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
    <td>The ID of the revision. (example: 1)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The attributes of one revision of an IaC custom rule.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the resource. The value is always `iac_custom_rule_revisions`. (iac_custom_rule_revisions) (default: iac_custom_rule_revisions, example: iac_custom_rule_revisions)</td>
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
    <td><a href="#list_security_ia_ccustom_rule_revisions"><CopyableCode code="list_security_ia_ccustom_rule_revisions" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-rule_id"><code>rule_id</code></a></td>
    <td><a href="#parameter-page[size]"><code>page[size]</code></a>, <a href="#parameter-page[number]"><code>page[number]</code></a></td>
    <td>List the stored revisions of a custom IaC (Infrastructure as Code) rule, newest first.&lt;br /&gt;Each create, update, and publication change stores one revision.&lt;br /&gt;Results are paginated with `page&#91;size&#93;` and `page&#91;number&#93;`.&lt;br /&gt;`meta.page.total_filtered_count` is the number of revisions of the rule, across all pages.&lt;br /&gt;Revisions show only the fields that the API exposes.&lt;br /&gt;To restore the exposed fields of a revision, send them to&lt;br /&gt;`PATCH /api/v2/security/code_security/iac_custom_rules/&#123;rule_id&#125;`:&lt;br /&gt;the fields that the API doesn't expose (overrides, framework associations, aggregation, and test files)&lt;br /&gt;keep their current values,&lt;br /&gt;and a `sample_file` replaces all the test files of the rule.&lt;br /&gt;There is no operation that restores a whole revision.</td>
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
<tr id="parameter-page[number]">
    <td><CopyableCode code="page[number]" /></td>
    <td><code>integer (int64)</code></td>
    <td>The page to return, starting at `0`.</td>
</tr>
<tr id="parameter-page[size]">
    <td><CopyableCode code="page[size]" /></td>
    <td><code>integer (int64)</code></td>
    <td>The number of revisions per page, between 1 and 100.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_security_ia_ccustom_rule_revisions"
    values={[
        { label: 'list_security_ia_ccustom_rule_revisions', value: 'list_security_ia_ccustom_rule_revisions' }
    ]}
>
<TabItem value="list_security_ia_ccustom_rule_revisions">

List the stored revisions of a custom IaC (Infrastructure as Code) rule, newest first.&lt;br /&gt;Each create, update, and publication change stores one revision.&lt;br /&gt;Results are paginated with `page&#91;size&#93;` and `page&#91;number&#93;`.&lt;br /&gt;`meta.page.total_filtered_count` is the number of revisions of the rule, across all pages.&lt;br /&gt;Revisions show only the fields that the API exposes.&lt;br /&gt;To restore the exposed fields of a revision, send them to&lt;br /&gt;`PATCH /api/v2/security/code_security/iac_custom_rules/&#123;rule_id&#125;`:&lt;br /&gt;the fields that the API doesn't expose (overrides, framework associations, aggregation, and test files)&lt;br /&gt;keep their current values,&lt;br /&gt;and a `sample_file` replaces all the test files of the rule.&lt;br /&gt;There is no operation that restores a whole revision.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.code_security_iac_custom_rule_revisions
WHERE rule_id = '{{ rule_id }}' -- required
AND page[size] = '{{ page[size] }}'
AND page[number] = '{{ page[number] }}'
;
```
</TabItem>
</Tabs>
