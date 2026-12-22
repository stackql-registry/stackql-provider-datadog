--- 
title: oauth2_openid_configurations
hide_title: false
hide_table_of_contents: false
keywords:
  - oauth2_openid_configurations
  - organization
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the oauth2_openid_configurations resource in the datadog organization service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>oauth2_openid_configurations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="oauth2_openid_configurations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.organization.oauth2_openid_configurations" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_oidcdiscovery_document"
    values={[
        { label: 'get_oidcdiscovery_document', value: 'get_oidcdiscovery_document' }
    ]}
>
<TabItem value="get_oidcdiscovery_document">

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
    <td><CopyableCode code="authorization_endpoint" /></td>
    <td><code>string</code></td>
    <td>URL of the OAuth2 authorization endpoint. (example: https:​//app.datadoghq.com/oauth2/v1/authorize)</td>
</tr>
<tr>
    <td><CopyableCode code="id_token_signing_alg_values_supported" /></td>
    <td><code>array</code></td>
    <td>Signing algorithms supported for ID tokens.</td>
</tr>
<tr>
    <td><CopyableCode code="issuer" /></td>
    <td><code>string</code></td>
    <td>URL identifying the OpenID Connect issuer. (example: https:​//app.datadoghq.com/api/v2/oauth2)</td>
</tr>
<tr>
    <td><CopyableCode code="jwks_uri" /></td>
    <td><code>string</code></td>
    <td>URL of the JSON Web Key Set used to verify ID token signatures. (example: https:​//app.datadoghq.com/oauth2/v1/keys)</td>
</tr>
<tr>
    <td><CopyableCode code="response_types_supported" /></td>
    <td><code>array</code></td>
    <td>OAuth2 response types supported by the provider.</td>
</tr>
<tr>
    <td><CopyableCode code="subject_types_supported" /></td>
    <td><code>array</code></td>
    <td>Subject identifier types supported by the provider.</td>
</tr>
<tr>
    <td><CopyableCode code="token_endpoint" /></td>
    <td><code>string</code></td>
    <td>URL of the OAuth2 token endpoint. (example: https:​//app.datadoghq.com/api/v2/oauth2/token)</td>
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
    <td><a href="#get_oidcdiscovery_document"><CopyableCode code="get_oidcdiscovery_document" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Retrieve OpenID Connect provider metadata for the OAuth2 v2 token endpoint.</td>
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
    defaultValue="get_oidcdiscovery_document"
    values={[
        { label: 'get_oidcdiscovery_document', value: 'get_oidcdiscovery_document' }
    ]}
>
<TabItem value="get_oidcdiscovery_document">

Retrieve OpenID Connect provider metadata for the OAuth2 v2 token endpoint.

```sql
SELECT
authorization_endpoint,
id_token_signing_alg_values_supported,
issuer,
jwks_uri,
response_types_supported,
subject_types_supported,
token_endpoint
FROM datadog.organization.oauth2_openid_configurations
;
```
</TabItem>
</Tabs>
