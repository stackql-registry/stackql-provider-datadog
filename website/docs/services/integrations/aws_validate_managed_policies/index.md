--- 
title: aws_validate_managed_policies
hide_title: false
hide_table_of_contents: false
keywords:
  - aws_validate_managed_policies
  - integrations
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the aws_validate_managed_policies resource in the datadog integrations service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>aws_validate_managed_policies</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="aws_validate_managed_policies" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.integrations.aws_validate_managed_policies" /></td></tr>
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
    <td><a href="#validate_awsmanaged_policy"><CopyableCode code="validate_awsmanaged_policy" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Check whether an AWS managed IAM policy, such as `SecurityAudit`, is attached to the IAM role&lt;br /&gt;or IAM user that Datadog uses for an AWS account integration. The check runs live against AWS&lt;br /&gt;and does not change the integration.&lt;br /&gt;&lt;br /&gt;A `status` of `VALIDATION_STATUS_CREDENTIAL_ERROR` or `VALIDATION_STATUS_PERMISSION_ERROR` means&lt;br /&gt;Datadog could not complete the check, not that the policy is missing.</td>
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
    defaultValue="validate_awsmanaged_policy"
    values={[
        { label: 'validate_awsmanaged_policy', value: 'validate_awsmanaged_policy' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="validate_awsmanaged_policy">

Check whether an AWS managed IAM policy, such as `SecurityAudit`, is attached to the IAM role&lt;br /&gt;or IAM user that Datadog uses for an AWS account integration. The check runs live against AWS&lt;br /&gt;and does not change the integration.&lt;br /&gt;&lt;br /&gt;A `status` of `VALIDATION_STATUS_CREDENTIAL_ERROR` or `VALIDATION_STATUS_PERMISSION_ERROR` means&lt;br /&gt;Datadog could not complete the check, not that the policy is missing.

```sql
INSERT INTO datadog.integrations.aws_validate_managed_policies (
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
- name: aws_validate_managed_policies
  props:
    - name: data
      description: |
        AWS managed policy validation request data.
      value:
        attributes:
          account_id: "{{ account_id }}"
          managed_policy_name: "{{ managed_policy_name }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>
