--- 
title: monitoring_integration_config_aws_identity_center_aws_accounts
hide_title: false
hide_table_of_contents: false
keywords:
  - monitoring_integration_config_aws_identity_center_aws_accounts
  - security
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the monitoring_integration_config_aws_identity_center_aws_accounts resource in the datadog security service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>monitoring_integration_config_aws_identity_center_aws_accounts</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="monitoring_integration_config_aws_identity_center_aws_accounts" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.security.monitoring_integration_config_aws_identity_center_aws_accounts" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_awsidentity_center_awsaccounts"
    values={[
        { label: 'get_awsidentity_center_awsaccounts', value: 'get_awsidentity_center_awsaccounts' }
    ]}
>
<TabItem value="get_awsidentity_center_awsaccounts">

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
    <td>The ID of the organization the AWS accounts belong to. (example: 123456)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The attributes of the AWS IAM Identity Center AWS account prerequisites.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The type of the resource. The value should always be `aws_identity_center_aws_accounts`. (aws_identity_center_aws_accounts) (default: aws_identity_center_aws_accounts, example: aws_identity_center_aws_accounts)</td>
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
    <td><a href="#get_awsidentity_center_awsaccounts"><CopyableCode code="get_awsidentity_center_awsaccounts" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Get the integrated AWS accounts that the AWS IAM Identity Center entity context sync reads users from, and&lt;br /&gt;whether users have been collected from them. Collected users are a prerequisite for creating or enabling the&lt;br /&gt;AWS IAM Identity Center entity context sync configuration. The accounts include AWS Organization management&lt;br /&gt;accounts and any accounts that users were collected from.&lt;br /&gt;&lt;br /&gt;This endpoint requires the `aws_configuration_read` permission and either the `siem_entities_read` or&lt;br /&gt;`siem_entities_admin` permission.</td>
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

## `SELECT` examples

<Tabs
    defaultValue="get_awsidentity_center_awsaccounts"
    values={[
        { label: 'get_awsidentity_center_awsaccounts', value: 'get_awsidentity_center_awsaccounts' }
    ]}
>
<TabItem value="get_awsidentity_center_awsaccounts">

Get the integrated AWS accounts that the AWS IAM Identity Center entity context sync reads users from, and&lt;br /&gt;whether users have been collected from them. Collected users are a prerequisite for creating or enabling the&lt;br /&gt;AWS IAM Identity Center entity context sync configuration. The accounts include AWS Organization management&lt;br /&gt;accounts and any accounts that users were collected from.&lt;br /&gt;&lt;br /&gt;This endpoint requires the `aws_configuration_read` permission and either the `siem_entities_read` or&lt;br /&gt;`siem_entities_admin` permission.

```sql
SELECT
id,
attributes,
type
FROM datadog.security.monitoring_integration_config_aws_identity_center_aws_accounts
;
```
</TabItem>
</Tabs>
