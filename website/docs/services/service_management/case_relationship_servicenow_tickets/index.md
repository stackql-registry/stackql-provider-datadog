--- 
title: case_relationship_servicenow_tickets
hide_title: false
hide_table_of_contents: false
keywords:
  - case_relationship_servicenow_tickets
  - service_management
  - datadog
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the case_relationship_servicenow_tickets resource in the datadog service_management service using SQL"
custom_edit_url: null
image: /img/stackql-datadog-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>case_relationship_servicenow_tickets</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="case_relationship_servicenow_tickets" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="datadog.service_management.case_relationship_servicenow_tickets" /></td></tr>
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
    <td><a href="#create_case_service_now_ticket"><CopyableCode code="create_case_service_now_ticket" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-case_id"><code>case_id</code></a>, <a href="#parameter-data"><code>data</code></a></td>
    <td></td>
    <td>Create a new ServiceNow incident ticket and link it to a work item. Set `template_id` to create the ticket from a ServiceNow integration template instead of passing the instance. A creation from a template returns `409` when the work item already syncs with another ticket, or when a ticket is still being created for it.</td>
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
<tr id="parameter-case_id">
    <td><CopyableCode code="case_id" /></td>
    <td><code>string</code></td>
    <td>Work item's UUID or key (example: f98a5a5b-e0ff-45d4-b2f5-afe6e74de504)</td>
</tr>
<tr id="parameter-site">
    <td><CopyableCode code="site" /></td>
    <td><code>string</code></td>
    <td>The Datadog site (region) for your organization, for example datadoghq.com, us3.datadoghq.com, us5.datadoghq.com, ap1.datadoghq.com, ap2.datadoghq.com, datadoghq.eu, ddog-gov.com. Resolved from the DD_SITE environment variable when set. Optional: defaults to datadoghq.com, or the value of the DD_SITE environment variable when set; a WHERE value overrides both.</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="create_case_service_now_ticket"
    values={[
        { label: 'create_case_service_now_ticket', value: 'create_case_service_now_ticket' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_case_service_now_ticket">

Create a new ServiceNow incident ticket and link it to a work item. Set `template_id` to create the ticket from a ServiceNow integration template instead of passing the instance. A creation from a template returns `409` when the work item already syncs with another ticket, or when a ticket is still being created for it.

```sql
INSERT INTO datadog.service_management.case_relationship_servicenow_tickets (
data,
case_id
)
SELECT 
'{{ data }}' /* required */,
'{{ case_id }}'
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: case_relationship_servicenow_tickets
  props:
    - name: case_id
      value: "{{ case_id }}"
      description: Required parameter for the case_relationship_servicenow_tickets resource.
    - name: data
      description: |
        ServiceNow ticket creation data
      value:
        attributes:
          assignment_group: "{{ assignment_group }}"
          instance_name: "{{ instance_name }}"
          template_id: "{{ template_id }}"
        type: "{{ type }}"
`}</CodeBlock>

</TabItem>
</Tabs>
