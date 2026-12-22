--- 
title: threat_intel_stix
hide_title: false
hide_table_of_contents: false
keywords:
  - threat_intel_stix
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the threat_intel_stix resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>threat_intel_stix</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="threat_intel_stix" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.threat_intel_stix" /></td></tr>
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
    <td><a href="#add_stixthreat_intel"><CopyableCode code="add_stixthreat_intel" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-ti_vendor"><code>ti_vendor</code></a>, <a href="#parameter-type"><code>type</code></a>, <a href="#parameter-id"><code>id</code></a>, <a href="#parameter-objects"><code>objects</code></a></td>
    <td><a href="#parameter-content-_encoding"><code>content-_encoding</code></a></td>
    <td>Ingest a STIX 2.1 bundle containing threat intelligence indicators. Only indicator objects are processed. Supported indicator patterns contain IPv4 addresses, IPv6 addresses, domain names, or SHA-256 file hashes.&lt;br /&gt;&lt;br /&gt;Non-indicator objects are ignored and are not included in the response counters. Indicator objects with unsupported STIX versions or patterns that produce no supported observable values increment the `unsupported` counter. Patterns that cannot be parsed increment the `invalid` counter. Processing is best effort, so valid supported indicators in the same bundle are still added.&lt;br /&gt;&lt;br /&gt;A successful response means ingestion has completed. Reference-table materialization and enrichment happen asynchronously. Requests are limited to 50 MB as received, 100 MB after decompression, and 10 requests per second per API key. Gzip-compressed request bodies are supported.</td>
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
<tr id="parameter-ti_vendor">
    <td><CopyableCode code="ti_vendor" /></td>
    <td><code>string</code></td>
    <td>Vendor identifier for the feed. The value must not exceed 10 characters. Datadog normalizes the accepted value to lowercase, converts non-alphanumeric characters to underscores, and trims leading and trailing underscores. (example: acme)</td>
</tr>
<tr id="parameter-content-_encoding">
    <td><CopyableCode code="content-_encoding" /></td>
    <td><code>string</code></td>
    <td>Content encoding for the request body. Use gzip for a compressed STIX bundle. (wire: Content-Encoding)</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="add_stixthreat_intel"
    values={[
        { label: 'add_stixthreat_intel', value: 'add_stixthreat_intel' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="add_stixthreat_intel">

Ingest a STIX 2.1 bundle containing threat intelligence indicators. Only indicator objects are processed. Supported indicator patterns contain IPv4 addresses, IPv6 addresses, domain names, or SHA-256 file hashes.&lt;br /&gt;&lt;br /&gt;Non-indicator objects are ignored and are not included in the response counters. Indicator objects with unsupported STIX versions or patterns that produce no supported observable values increment the `unsupported` counter. Patterns that cannot be parsed increment the `invalid` counter. Processing is best effort, so valid supported indicators in the same bundle are still added.&lt;br /&gt;&lt;br /&gt;A successful response means ingestion has completed. Reference-table materialization and enrichment happen asynchronously. Requests are limited to 50 MB as received, 100 MB after decompression, and 10 requests per second per API key. Gzip-compressed request bodies are supported.

```sql
INSERT INTO datadog.security.threat_intel_stix (
id,
objects,
spec_version,
type,
ti_vendor,
content-_encoding
)
SELECT 
'{{ id }}' /* required */,
'{{ objects }}' /* required */,
'{{ spec_version }}',
'{{ type }}' /* required */,
'{{ ti_vendor }}',
'{{ content-_encoding }}'
RETURNING
data
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: threat_intel_stix
  props:
    - name: ti_vendor
      value: "{{ ti_vendor }}"
      description: Required parameter for the threat_intel_stix resource.
    - name: id
      value: "{{ id }}"
      description: |
        The STIX bundle identifier.
    - name: objects
      description: |
        The STIX objects included in the bundle. Indicator objects are processed and ingested; all other STIX object types are ignored and are not included in the response counters.
      value:
        - confidence: {{ confidence }}
          created: "{{ created }}"
          external_references: "{{ external_references }}"
          id: "{{ id }}"
          indicator_types: "{{ indicator_types }}"
          kill_chain_phases: "{{ kill_chain_phases }}"
          labels: "{{ labels }}"
          modified: "{{ modified }}"
          object_marking_refs: "{{ object_marking_refs }}"
          pattern: "{{ pattern }}"
          pattern_type: "{{ pattern_type }}"
          revoked: {{ revoked }}
          spec_version: "{{ spec_version }}"
          type: "{{ type }}"
          valid_from: "{{ valid_from }}"
          valid_until: "{{ valid_until }}"
    - name: spec_version
      value: "{{ spec_version }}"
      description: |
        The supported STIX specification version.
      valid_values: ['2.1']
    - name: type
      value: "{{ type }}"
      description: |
        The STIX object type for a bundle.
      valid_values: ['bundle']
    - name: content-_encoding
      value: "{{ content-_encoding }}"
      description: Content encoding for the request body. Use gzip for a compressed STIX bundle.
      description: Content encoding for the request body. Use gzip for a compressed STIX bundle.
`}</CodeBlock>

</TabItem>
</Tabs>
