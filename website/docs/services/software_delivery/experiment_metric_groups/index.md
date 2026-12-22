--- 
title: experiment_metric_groups
hide_title: false
hide_table_of_contents: false
keywords:
  - experiment_metric_groups
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the experiment_metric_groups resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>experiment_metric_groups</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="experiment_metric_groups" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.experiment_metric_groups" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_experiment_metric_groups"
    values={[
        { label: 'list_experiment_metric_groups', value: 'list_experiment_metric_groups' }
    ]}
>
<TabItem value="list_experiment_metric_groups">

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
    <td><code>string (uuid)</code></td>
    <td>Identifier of the experiment metric group. (example: 550e8400-e29b-41d4-a716-446655440022)</td>
</tr>
<tr>
    <td><CopyableCode code="attributes" /></td>
    <td><code>object</code></td>
    <td>Name, purpose, and selected metrics of an experiment metric group.</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>Experiment metric groups resource type. (experiment-metric-groups) (default: experiment-metric-groups, example: experiment-metric-groups)</td>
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
    <td><a href="#list_experiment_metric_groups"><CopyableCode code="list_experiment_metric_groups" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-experiment_id"><code>experiment_id</code></a></td>
    <td></td>
    <td>List every decision and non-decision metric group attached to an experiment. Metric references are returned in their stored order. An incomplete draft can have no decision group and returns only the groups that exist.</td>
</tr>
<tr>
    <td><a href="#create_experiment_metric_group"><CopyableCode code="create_experiment_metric_group" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-experiment_id"><code>experiment_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a non-decision metric group. The optional metrics array is ordered. Decision groups remain managed through decision_metrics on the experiment resource. This operation does not synchronously recompute results.</td>
</tr>
<tr>
    <td><a href="#update_experiment_metric_group"><CopyableCode code="update_experiment_metric_group" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-experiment_id"><code>experiment_id</code></a>, <a href="#parameter-metric_group_id"><code>metric_group_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Update a non-decision metric group. Omitted attributes are unchanged; a supplied metrics array is the complete ordered replacement. Decision groups remain managed through the experiment resource. This operation does not synchronously recompute results.</td>
</tr>
<tr>
    <td><a href="#delete_experiment_metric_group"><CopyableCode code="delete_experiment_metric_group" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-experiment_id"><code>experiment_id</code></a>, <a href="#parameter-metric_group_id"><code>metric_group_id</code></a></td>
    <td></td>
    <td>Delete a non-decision metric group and its memberships. Decision groups remain managed through the experiment resource. This operation does not start a pipeline. Read experiment results after deletion to check stale metadata, then explicitly refresh results when required.</td>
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
<tr id="parameter-experiment_id">
    <td><CopyableCode code="experiment_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the experiment.</td>
</tr>
<tr id="parameter-metric_group_id">
    <td><CopyableCode code="metric_group_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>The UUID of the metric group.</td>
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
    defaultValue="list_experiment_metric_groups"
    values={[
        { label: 'list_experiment_metric_groups', value: 'list_experiment_metric_groups' }
    ]}
>
<TabItem value="list_experiment_metric_groups">

List every decision and non-decision metric group attached to an experiment. Metric references are returned in their stored order. An incomplete draft can have no decision group and returns only the groups that exist.

```sql
SELECT
id,
attributes,
type
FROM datadog.software_delivery.experiment_metric_groups
WHERE experiment_id = '{{ experiment_id }}' -- required
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_experiment_metric_group"
    values={[
        { label: 'create_experiment_metric_group', value: 'create_experiment_metric_group' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_experiment_metric_group">

Create a non-decision metric group. The optional metrics array is ordered. Decision groups remain managed through decision_metrics on the experiment resource. This operation does not synchronously recompute results.

```sql
INSERT INTO datadog.software_delivery.experiment_metric_groups (
data,
experiment_id
)
SELECT 
'{{ data }}' /* required */,
'{{ experiment_id }}'
RETURNING
data,
meta
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: experiment_metric_groups
  props:
    - name: experiment_id
      value: "{{ experiment_id }}"
      description: Required parameter for the experiment_metric_groups resource.
    - name: data
      description: |
        Metric group resource to create on the experiment.
      value:
        attributes:
          metrics:
            - metric_id: "{{ metric_id }}"
          migration_metadata: "{{ migration_metadata }}"
          name: "{{ name }}"
        id: "{{ id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_experiment_metric_group"
    values={[
        { label: 'update_experiment_metric_group', value: 'update_experiment_metric_group' }
    ]}
>
<TabItem value="update_experiment_metric_group">

Update a non-decision metric group. Omitted attributes are unchanged; a supplied metrics array is the complete ordered replacement. Decision groups remain managed through the experiment resource. This operation does not synchronously recompute results.

```sql
UPDATE datadog.software_delivery.experiment_metric_groups
SET 
data = '{{ data }}'
WHERE 
experiment_id = '{{ experiment_id }}' --required
AND metric_group_id = '{{ metric_group_id }}' --required
AND data = '{{ data }}' --required
RETURNING
data,
meta;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_experiment_metric_group"
    values={[
        { label: 'delete_experiment_metric_group', value: 'delete_experiment_metric_group' }
    ]}
>
<TabItem value="delete_experiment_metric_group">

Delete a non-decision metric group and its memberships. Decision groups remain managed through the experiment resource. This operation does not start a pipeline. Read experiment results after deletion to check stale metadata, then explicitly refresh results when required.

```sql
DELETE FROM datadog.software_delivery.experiment_metric_groups
WHERE experiment_id = '{{ experiment_id }}' --required
AND metric_group_id = '{{ metric_group_id }}' --required
;
```
</TabItem>
</Tabs>
