--- 
title: ai_impact_user_activities
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_impact_user_activities
  - software_delivery
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_impact_user_activities resource in the datadog software_delivery service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_impact_user_activities</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_impact_user_activities" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.software_delivery.ai_impact_user_activities" /></td></tr>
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
    <td><a href="#create_aiimpact_user_activity"><CopyableCode code="create_aiimpact_user_activity" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Send daily AI coding tool activity for one or more users. Each entry records whether a&lt;br /&gt;user was active on a given day, along with the AI tools and models they used. An entry&lt;br /&gt;is stored once per tool, and sending the same user, day, and tool again overwrites the&lt;br /&gt;previous value.</td>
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
    defaultValue="create_aiimpact_user_activity"
    values={[
        { label: 'create_aiimpact_user_activity', value: 'create_aiimpact_user_activity' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_aiimpact_user_activity">

Send daily AI coding tool activity for one or more users. Each entry records whether a&lt;br /&gt;user was active on a given day, along with the AI tools and models they used. An entry&lt;br /&gt;is stored once per tool, and sending the same user, day, and tool again overwrites the&lt;br /&gt;previous value.

```sql
INSERT INTO datadog.software_delivery.ai_impact_user_activities (
data
)
SELECT 
'{{ data }}' /* required */
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: ai_impact_user_activities
  props:
    - name: data
      description: |
        A batch of daily AI tool activity entries. A batch must contain between 1 and 1,000 entries.
      value:
        - attributes:
            day: "{{ day }}"
            is_active: {{ is_active }}
            models:
              - "{{ models }}"
            tools:
              - "{{ tools }}"
            user_email: "{{ user_email }}"
          type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>
