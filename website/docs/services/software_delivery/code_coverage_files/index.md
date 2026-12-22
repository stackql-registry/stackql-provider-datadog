--- 
title: code_coverage_files
hide_title: false
hide_table_of_contents: false
keywords:
  - code_coverage_files
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the code_coverage_files resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>code_coverage_files</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="code_coverage_files" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.code_coverage_files" /></td></tr>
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
    <td><a href="#get_code_coverage_files"><CopyableCode code="get_code_coverage_files" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Retrieve per-file code coverage data for a specific commit, branch, or pull request.&lt;br /&gt;Exactly one of `commit_sha`, `branch`, or `pr_number` must be provided.&lt;br /&gt;Optionally filter by `service`, `codeowner`, or `flag` (at most one).</td>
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
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="get_code_coverage_files"
    values={[
        { label: 'get_code_coverage_files', value: 'get_code_coverage_files' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="get_code_coverage_files">

Retrieve per-file code coverage data for a specific commit, branch, or pull request.&lt;br /&gt;Exactly one of `commit_sha`, `branch`, or `pr_number` must be provided.&lt;br /&gt;Optionally filter by `service`, `codeowner`, or `flag` (at most one).

```sql
INSERT INTO datadog.software_delivery.code_coverage_files (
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
- name: code_coverage_files
  props:
    - name: data
      description: |
        Data object for files coverage request.
      value:
        attributes:
          branch: "{{ branch }}"
          changed_only: {{ changed_only }}
          codeowner: "{{ codeowner }}"
          commit_sha: "{{ commit_sha }}"
          flag: "{{ flag }}"
          pr_number: {{ pr_number }}
          repository_id: "{{ repository_id }}"
          repository_url: "{{ repository_url }}"
          service: "{{ service }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>
