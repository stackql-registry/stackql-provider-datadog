--- 
title: sca_dependencies
hide_title: false
hide_table_of_contents: false
keywords:
  - sca_dependencies
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the sca_dependencies resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>sca_dependencies</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="sca_dependencies" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.sca_dependencies" /></td></tr>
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
    <td><a href="#create_scaresult"><CopyableCode code="create_scaresult" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td></td>
    <td></td>
    <td></td>
</tr>
<tr>
    <td><a href="#create_scascan"><CopyableCode code="create_scascan" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td></td>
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
    defaultValue="create_scaresult"
    values={[
        { label: 'create_scaresult', value: 'create_scaresult' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_scaresult">

No description available.

```sql
INSERT INTO datadog.security.sca_dependencies (
data
)
SELECT 
'{{ data }}'
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: sca_dependencies
  props:
    - name: data
      description: |
        The data object in an SCA request, containing the dependency graph attributes and request type.
      value:
        attributes:
          commit:
            author_date: "{{ author_date }}"
            author_email: "{{ author_email }}"
            author_name: "{{ author_name }}"
            branch: "{{ branch }}"
            committer_email: "{{ committer_email }}"
            committer_name: "{{ committer_name }}"
            sha: "{{ sha }}"
          dependencies:
            - exclusions: "{{ exclusions }}"
              group: "{{ group }}"
              is_dev: {{ is_dev }}
              is_direct: {{ is_direct }}
              language: "{{ language }}"
              locations: "{{ locations }}"
              name: "{{ name }}"
              opaque: {{ opaque }}
              package_manager: "{{ package_manager }}"
              purl: "{{ purl }}"
              reachable_symbol_properties: "{{ reachable_symbol_properties }}"
              requires_transitive_enrichment: {{ requires_transitive_enrichment }}
              target_frameworks: "{{ target_frameworks }}"
              version: "{{ version }}"
              version_constraint: {{ version_constraint }}
              version_range: "{{ version_range }}"
          env: "{{ env }}"
          files:
            - name: "{{ name }}"
              purl: "{{ purl }}"
          relations:
            - depends_on: "{{ depends_on }}"
              ref: "{{ ref }}"
          repository:
            url: "{{ url }}"
          scan_start_timestamp:
            nanos: {{ nanos }}
            seconds: {{ seconds }}
          service: "{{ service }}"
          tags:
            tool:
              generator:
                name: "{{ name }}"
                version: "{{ version }}"
          vulnerabilities:
            - affects: "{{ affects }}"
              bom_ref: "{{ bom_ref }}"
              id: "{{ id }}"
        id: "{{ id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="create_scascan"
    values={[
        { label: 'create_scascan', value: 'create_scascan' }
    ]}
>
<TabItem value="create_scascan">

Accepted

```sql
EXEC datadog.security.sca_dependencies.create_scascan 
@@json=
'{
"data": "{{ data }}"
}'
;
```
</TabItem>
</Tabs>
