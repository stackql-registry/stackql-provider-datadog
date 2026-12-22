--- 
title: finding_severities
hide_title: false
hide_table_of_contents: false
keywords:
  - finding_severities
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the finding_severities resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>finding_severities</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="finding_severities" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.finding_severities" /></td></tr>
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
    <td><a href="#update_findings_severity"><CopyableCode code="update_findings_severity" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Set or clear the manual severity override of security findings.&lt;br /&gt;&lt;br /&gt;You can update up to 100 security findings per request.&lt;br /&gt;Use the `set` action with a `value` to apply a manual severity override.&lt;br /&gt;The allowed values are `critical`, `high`, `medium`, `low`, and `info`.&lt;br /&gt;`value` is required for `set` and must be omitted for `clear`.&lt;br /&gt;The `info` value sets the lowest severity the finding type allows.&lt;br /&gt;Use the `clear` action to remove a manual severity override.&lt;br /&gt;`clear` does not remove a severity set by an automation rule.&lt;br /&gt;The optional `description` is accepted with both actions and has a limit of 280 characters.&lt;br /&gt;&lt;br /&gt;Auto-closed findings are excluded.&lt;br /&gt;Findings whose severity was set by an automation rule are skipped and listed in the response `meta.warnings`.&lt;br /&gt;If every finding is skipped this way, the request fails with a `400` error.&lt;br /&gt;Findings that cannot be found are skipped without a warning.&lt;br /&gt;The request fails with a `404` error only if none of the findings can be found.</td>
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

## `UPDATE` examples

<Tabs
    defaultValue="update_findings_severity"
    values={[
        { label: 'update_findings_severity', value: 'update_findings_severity' }
    ]}
>
<TabItem value="update_findings_severity">

Set or clear the manual severity override of security findings.&lt;br /&gt;&lt;br /&gt;You can update up to 100 security findings per request.&lt;br /&gt;Use the `set` action with a `value` to apply a manual severity override.&lt;br /&gt;The allowed values are `critical`, `high`, `medium`, `low`, and `info`.&lt;br /&gt;`value` is required for `set` and must be omitted for `clear`.&lt;br /&gt;The `info` value sets the lowest severity the finding type allows.&lt;br /&gt;Use the `clear` action to remove a manual severity override.&lt;br /&gt;`clear` does not remove a severity set by an automation rule.&lt;br /&gt;The optional `description` is accepted with both actions and has a limit of 280 characters.&lt;br /&gt;&lt;br /&gt;Auto-closed findings are excluded.&lt;br /&gt;Findings whose severity was set by an automation rule are skipped and listed in the response `meta.warnings`.&lt;br /&gt;If every finding is skipped this way, the request fails with a `400` error.&lt;br /&gt;Findings that cannot be found are skipped without a warning.&lt;br /&gt;The request fails with a `404` error only if none of the findings can be found.

```sql
UPDATE datadog.security.finding_severities
SET 
data = '{{ data }}'
WHERE 
data = '{{ data }}' --required
RETURNING
data,
meta;
```
</TabItem>
</Tabs>
