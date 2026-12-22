--- 
title: ci_logs
hide_title: false
hide_table_of_contents: false
keywords:
  - ci_logs
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ci_logs resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>ci_logs</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ci_logs" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.ci_logs" /></td></tr>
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
    <td><a href="#submit_cilog"><CopyableCode code="submit_cilog" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td></td>
    <td><a href="#parameter-content-_encoding"><code>content-_encoding</code></a></td>
    <td>Send log lines for a CI job over HTTP. See the &#91;CI Visibility Pipelines&lt;br /&gt;API&#93;(https:​//docs.datadoghq.com/api/latest/ci-visibility-pipelines/send-pipeline-event/) for submitting the&lt;br /&gt;associated pipeline and job events.&lt;br /&gt;&lt;br /&gt;A request can contain one log object or an array of up to 1,000 log objects. The maximum uncompressed request&lt;br /&gt;body size is 5.1 MiB.&lt;br /&gt;&lt;br /&gt;You can stream log lines while a CI job runs or send them after it finishes. After you submit the completed job&lt;br /&gt;event, 20 seconds without a new log line marks the job's logs as complete. Lines sent after that may not appear.&lt;br /&gt;&lt;br /&gt;A job can have up to 128 additional attributes and 256 tags. Additional attributes are top-level fields with&lt;br /&gt;string, number, Boolean, or null values. Nested objects and arrays are rejected. Additional attributes and&lt;br /&gt;`ddtags` apply to all log lines in the job. If an additional attribute has different values on different lines,&lt;br /&gt;the first value received is used. Tags supplied on different lines are combined. A job can contain up to&lt;br /&gt;2,000,000 log records or 1 GiB of message bytes in total.&lt;br /&gt;&lt;br /&gt;To reduce request size, send gzip-compressed JSON with the `Content-Encoding: gzip` header. Retry requests after&lt;br /&gt;a 408, 429, 500, or 503 response.</td>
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
<tr id="parameter-content-_encoding">
    <td><CopyableCode code="content-_encoding" /></td>
    <td><code>string</code></td>
    <td>HTTP header used to compress the JSON request body. (wire: Content-Encoding)</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="submit_cilog"
    values={[
        { label: 'submit_cilog', value: 'submit_cilog' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="submit_cilog">

Send log lines for a CI job over HTTP. See the &#91;CI Visibility Pipelines&lt;br /&gt;API&#93;(https:​//docs.datadoghq.com/api/latest/ci-visibility-pipelines/send-pipeline-event/) for submitting the&lt;br /&gt;associated pipeline and job events.&lt;br /&gt;&lt;br /&gt;A request can contain one log object or an array of up to 1,000 log objects. The maximum uncompressed request&lt;br /&gt;body size is 5.1 MiB.&lt;br /&gt;&lt;br /&gt;You can stream log lines while a CI job runs or send them after it finishes. After you submit the completed job&lt;br /&gt;event, 20 seconds without a new log line marks the job's logs as complete. Lines sent after that may not appear.&lt;br /&gt;&lt;br /&gt;A job can have up to 128 additional attributes and 256 tags. Additional attributes are top-level fields with&lt;br /&gt;string, number, Boolean, or null values. Nested objects and arrays are rejected. Additional attributes and&lt;br /&gt;`ddtags` apply to all log lines in the job. If an additional attribute has different values on different lines,&lt;br /&gt;the first value received is used. Tags supplied on different lines are combined. A job can contain up to&lt;br /&gt;2,000,000 log records or 1 GiB of message bytes in total.&lt;br /&gt;&lt;br /&gt;To reduce request size, send gzip-compressed JSON with the `Content-Encoding: gzip` header. Retry requests after&lt;br /&gt;a 408, 429, 500, or 503 response.

```sql
INSERT INTO datadog.software_delivery.ci_logs (
content-_encoding
)
SELECT 
'{{ content-_encoding }}'
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: ci_logs
  props:
    - name: content-_encoding
      value: "{{ content-_encoding }}"
      description: HTTP header used to compress the JSON request body.
      description: HTTP header used to compress the JSON request body.
`}</CodeBlock>

</TabItem>
</Tabs>
