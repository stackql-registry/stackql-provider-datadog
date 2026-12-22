--- 
title: kubernetes_autoscaling_periodic_recommendations
hide_title: false
hide_table_of_contents: false
keywords:
  - kubernetes_autoscaling_periodic_recommendations
  - infrastructure
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the kubernetes_autoscaling_periodic_recommendations resource in the datadog infrastructure service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>kubernetes_autoscaling_periodic_recommendations</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="kubernetes_autoscaling_periodic_recommendations" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.infrastructure.kubernetes_autoscaling_periodic_recommendations" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_cluster_autoscaling_periodic_recommendations"
    values={[
        { label: 'get_cluster_autoscaling_periodic_recommendations', value: 'get_cluster_autoscaling_periodic_recommendations' }
    ]}
>
<TabItem value="get_cluster_autoscaling_periodic_recommendations">

The latest recommendations, or an empty data array for a cluster that is not visible.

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
    <td>A composite identifier derived from the cluster ID and node pool name. (example: 6f1e3b63-10cc-4ca6-9d64-cf73f65ed54f:default)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>The recommended and current capacity for one node pool.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The JSON:API resource type for a node pool recommendation. (recommendation) (example: recommendation)</td>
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
    <td><a href="#get_cluster_autoscaling_periodic_recommendations"><CopyableCode code="get_cluster_autoscaling_periodic_recommendations" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-cluster_name"><code>cluster_name</code></a></td>
    <td><a href="#parameter-filter[cluster_id]"><code>filter[cluster_id]</code></a></td>
    <td>Returns the latest periodic instance type recommendations for a Kubernetes cluster. If more than one visible cluster has the requested name, the request returns a conflict response listing the candidate cluster IDs. Repeat the request with the desired cluster's ID in the `filter&#91;cluster_id&#93;` query parameter. A cluster that is not visible to the caller returns an empty data array.</td>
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
<tr id="parameter-cluster_name">
    <td><CopyableCode code="cluster_name" /></td>
    <td><code>string</code></td>
    <td>The Kubernetes cluster name.</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
<tr id="parameter-filter[cluster_id]">
    <td><CopyableCode code="filter[cluster_id]" /></td>
    <td><code>string</code></td>
    <td>Specify as `?filter&#91;cluster_id&#93;=&lt;cluster-id&gt;` to disambiguate clusters that share a name.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_cluster_autoscaling_periodic_recommendations"
    values={[
        { label: 'get_cluster_autoscaling_periodic_recommendations', value: 'get_cluster_autoscaling_periodic_recommendations' }
    ]}
>
<TabItem value="get_cluster_autoscaling_periodic_recommendations">

Returns the latest periodic instance type recommendations for a Kubernetes cluster. If more than one visible cluster has the requested name, the request returns a conflict response listing the candidate cluster IDs. Repeat the request with the desired cluster's ID in the `filter[cluster_id]` query parameter. A cluster that is not visible to the caller returns an empty data array.

```sql
SELECT
id,
attributes,
type
FROM datadog.infrastructure.kubernetes_autoscaling_periodic_recommendations
WHERE cluster_name = '{{ cluster_name }}' -- required
AND filter[cluster_id] = '{{ filter[cluster_id] }}'
;
```
</TabItem>
</Tabs>
