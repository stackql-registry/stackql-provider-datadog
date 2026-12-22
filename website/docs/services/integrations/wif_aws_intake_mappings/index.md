--- 
title: wif_aws_intake_mappings
hide_title: false
hide_table_of_contents: false
keywords:
  - wif_aws_intake_mappings
  - integrations
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the wif_aws_intake_mappings resource in the datadog integrations service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>wif_aws_intake_mappings</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="wif_aws_intake_mappings" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.integrations.wif_aws_intake_mappings" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_awscloud_auth_intake_mapping"
    values={[
        { label: 'get_awscloud_auth_intake_mapping', value: 'get_awscloud_auth_intake_mapping' },
        { label: 'list_awscloud_auth_intake_mappings', value: 'list_awscloud_auth_intake_mappings' }
    ]}
>
<TabItem value="get_awscloud_auth_intake_mapping">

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
    <td>Unique identifier for the intake mapping. (example: c5c758c6-18c2-4484-ae3f-46b84128404a)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes for AWS cloud authentication intake mapping response.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type identifier for AWS cloud authentication intake mapping. (aws_cloud_auth_intake_mapping) (example: aws_cloud_auth_intake_mapping)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_awscloud_auth_intake_mappings">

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
    <td>Unique identifier for the intake mapping. (example: c5c758c6-18c2-4484-ae3f-46b84128404a)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Attributes for AWS cloud authentication intake mapping response.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Type identifier for AWS cloud authentication intake mapping. (aws_cloud_auth_intake_mapping) (example: aws_cloud_auth_intake_mapping)</td>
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
    <td><a href="#get_awscloud_auth_intake_mapping"><CopyableCode code="get_awscloud_auth_intake_mapping" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-intake_mapping_id"><code>intake_mapping_id</code></a></td>
    <td></td>
    <td>Get an AWS cloud authentication intake mapping by ID.</td>
</tr>
<tr>
    <td><a href="#list_awscloud_auth_intake_mappings"><CopyableCode code="list_awscloud_auth_intake_mappings" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>List AWS cloud authentication intake mappings configured for the organization.</td>
</tr>
<tr>
    <td><a href="#create_awscloud_auth_intake_mapping"><CopyableCode code="create_awscloud_auth_intake_mapping" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create an AWS cloud authentication intake mapping to authorize an AWS ARN pattern for Agent authentication. The AWS account must already be integrated with Datadog. Patterns that conflict with existing intake or persona mappings are rejected.</td>
</tr>
<tr>
    <td><a href="#update_awscloud_auth_intake_mapping"><CopyableCode code="update_awscloud_auth_intake_mapping" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-intake_mapping_id"><code>intake_mapping_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update an existing AWS cloud authentication intake mapping. Supports updating `arn_pattern` and replacing the `capabilities` array; an empty list disables all workload capabilities. Supported capabilities are `par_enrollment` (Private Action Runner enrollment; adding or removing it, or changing `arn_pattern` while `par_enrollment` is enabled, additionally requires the `on_prem_runner_write` permission) and `remote_config` (ordinary Agent Remote Configuration, distinct from Remote Configuration Secrets; requires mapping write permission only). Private Action Runner requires Remote Configuration, so include `remote_config` when enabling `par_enrollment`. If `data.id` is provided, it must match the `intake_mapping_id` path parameter (a mismatch returns `400 Bad Request`). Removing a capability stops new workload token issuance for that capability once observed; already-issued workload tokens for that capability remain valid until expiry (up to 5 minutes), and this operation does not revoke previously enrolled runners.</td>
</tr>
<tr>
    <td><a href="#delete_awscloud_auth_intake_mapping"><CopyableCode code="delete_awscloud_auth_intake_mapping" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-intake_mapping_id"><code>intake_mapping_id</code></a></td>
    <td></td>
    <td>Delete an AWS cloud authentication intake mapping by ID.</td>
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
<tr id="parameter-intake_mapping_id">
    <td><CopyableCode code="intake_mapping_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the intake mapping (example: d6d869d7-29d3-5595-bf40-57c95235cf5b)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_awscloud_auth_intake_mapping"
    values={[
        { label: 'get_awscloud_auth_intake_mapping', value: 'get_awscloud_auth_intake_mapping' },
        { label: 'list_awscloud_auth_intake_mappings', value: 'list_awscloud_auth_intake_mappings' }
    ]}
>
<TabItem value="get_awscloud_auth_intake_mapping">

Get an AWS cloud authentication intake mapping by ID.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.wif_aws_intake_mappings
WHERE intake_mapping_id = '{{ intake_mapping_id }}' -- required
;
```
</TabItem>
<TabItem value="list_awscloud_auth_intake_mappings">

List AWS cloud authentication intake mappings configured for the organization.

```sql
SELECT
id,
attributes,
type
FROM datadog.integrations.wif_aws_intake_mappings
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_awscloud_auth_intake_mapping"
    values={[
        { label: 'create_awscloud_auth_intake_mapping', value: 'create_awscloud_auth_intake_mapping' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_awscloud_auth_intake_mapping">

Create an AWS cloud authentication intake mapping to authorize an AWS ARN pattern for Agent authentication. The AWS account must already be integrated with Datadog. Patterns that conflict with existing intake or persona mappings are rejected.

```sql
INSERT INTO datadog.integrations.wif_aws_intake_mappings (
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
- name: wif_aws_intake_mappings
  props:
    - name: data
      description: |
        Data for creating an AWS cloud authentication intake mapping.
      value:
        attributes:
          arn_pattern: "{{ arn_pattern }}"
          capabilities:
            - "{{ capabilities }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_awscloud_auth_intake_mapping"
    values={[
        { label: 'update_awscloud_auth_intake_mapping', value: 'update_awscloud_auth_intake_mapping' }
    ]}
>
<TabItem value="update_awscloud_auth_intake_mapping">

Update an existing AWS cloud authentication intake mapping. Supports updating `arn_pattern` and replacing the `capabilities` array; an empty list disables all workload capabilities. Supported capabilities are `par_enrollment` (Private Action Runner enrollment; adding or removing it, or changing `arn_pattern` while `par_enrollment` is enabled, additionally requires the `on_prem_runner_write` permission) and `remote_config` (ordinary Agent Remote Configuration, distinct from Remote Configuration Secrets; requires mapping write permission only). Private Action Runner requires Remote Configuration, so include `remote_config` when enabling `par_enrollment`. If `data.id` is provided, it must match the `intake_mapping_id` path parameter (a mismatch returns `400 Bad Request`). Removing a capability stops new workload token issuance for that capability once observed; already-issued workload tokens for that capability remain valid until expiry (up to 5 minutes), and this operation does not revoke previously enrolled runners.

```sql
UPDATE datadog.integrations.wif_aws_intake_mappings
SET 
data = '{{ data }}'
WHERE 
intake_mapping_id = '{{ intake_mapping_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_awscloud_auth_intake_mapping"
    values={[
        { label: 'delete_awscloud_auth_intake_mapping', value: 'delete_awscloud_auth_intake_mapping' }
    ]}
>
<TabItem value="delete_awscloud_auth_intake_mapping">

Delete an AWS cloud authentication intake mapping by ID.

```sql
DELETE FROM datadog.integrations.wif_aws_intake_mappings
WHERE intake_mapping_id = '{{ intake_mapping_id }}' --required
;
```
</TabItem>
</Tabs>
