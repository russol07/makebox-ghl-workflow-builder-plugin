# Tools this plugin uses

Exact names on the MakeBox server. `*` marks a required field. For reading, send only the fields you need. For a tool that updates a record, read the record first; what to send and what to leave out stands at each tool and in the skill. Where neither says what to leave out, send back every value you read.

If a name is missing on the server, look for the same function with `search_api_catalog`. Do not guess a name. The connection has many more tools: for work in another area use the skill `more-gohighlevel-tools`. Never delete a location and never buy a phone number.

## Read

**`list_workflows`**: list every workflow with name, ID, status and dates; works in every location

- No fields.

**`get_workflow_api_status`**: see whether the extended Workflow API is on for this location

- No fields.

**`get_workflow_definition`**: read one workflow in full: triggers, steps, connections, settings, status

- `workflow_id*`

**`get_workflow_step_types`**: look up trigger and step types with their real fields; `query` matches names and descriptions

- `query`
- `kind` action|trigger
- `limit` integer
- `skip` integer

**`ghl_workflows_get_getworkflowlogs_8d0a971b`**: read what happened step by step, for one contact or for failed steps

- `workflowId*`
- `limit` number
- `action` first|next
- `referenceId`
- `referenceCreatedAt`
- `types` [string]
- `statuses` [string]
- `startDate`
- `endDate`
- `contactId`
- `executionId`

**`ghl_workflows_get_getworkflowlogstatistics_64daefe6`**: count entries, finishes, failures and reasons for leaving

- `workflowId*`
- `startDate`
- `endDate`
- `groupBy` [status|type|stepId|removedReason|week|day|hour]
- `statuses` [string]
- `types` [string]
- `removedReasons` [string]
- `timezone`

**`ghl_workflows_post_validateworkflowdefinition_18284bc2`**: check a workflow without saving it; for an existing one add its `workflowId`

- In `body`: `name*`, `source*` {system*, workflowId}, `triggers*` [{type*, name, conditions:[object], scheduleConfig:{stopAt:number, skipWeekends:boolean}, id, position:{x*:number, y*:number}, testResponse:object, metadata:object, workflowsTriggerType, integrationAccountId, masterType, targetActionId}], `actions*` [{id*, type*, name, attributes:object, position:{x*:number, y*:number}, metadata:object, workflowsActionType, isMarketplaceAction:boolean, container}], `edges*` [{from*, to*, branch, goto:boolean}], `settings` {allowReEntry:boolean, allowMultipleOpportunities:boolean, stopOnResponse:boolean, isConversationsMarkAsRead:boolean, timezone:account|contact, window:{condition*, start*, end, days:[string]}, senderAddress:object}, `version` number, `workflowId`

**`ghl_contacts_get_lookupcontactbyemailorphone_d618b44d`**: find a contact by exact email or phone

- `email`
- `phone`
- `limit` integer

**`ghl_contacts_post_searchcontacts_421bca85`**: find a contact by name; in `body` send `query` and `pageLimit`

- `body*` object

**`ghl_contacts_get_getcontact_4470314e`**: see tags, do-not-disturb, phone and email of one contact

- `contactId*`

**`ghl_opportunities_get_getpipelines_5e945698`**: get pipeline and stage IDs that a step needs

- No fields.

**`ghl_calendars_get_getcalendars_8039c35a`**: get calendar IDs that a trigger or step needs

- `groupId`
- `showDrafted` boolean

**`ghl_locations_get_gettags_296aa530`**: see which tags already exist

- No fields.

**`ghl_locations_get_getcustomfields_60f91da9`**: get custom field IDs that a condition or step needs

- `model` contact|opportunity|all

## Change, only after a yes

Each also needs `confirmation` with its own exact name. See [before any change](approval.md).

**`ghl_workflows_post_createworkflow_b602f56d`**: save a new workflow; it is always saved as a draft

- In `body`: `name*`, `source*` {system*, workflowId}, `triggers*` [{type*, name, conditions:[object], scheduleConfig:{stopAt:number, skipWeekends:boolean}, id, position:{x*:number, y*:number}, testResponse:object, metadata:object, workflowsTriggerType, integrationAccountId, masterType, targetActionId}], `actions*` [{id*, type*, name, attributes:object, position:{x*:number, y*:number}, metadata:object, workflowsActionType, isMarketplaceAction:boolean, container}], `edges*` [{from*, to*, branch, goto:boolean}], `settings` {allowReEntry:boolean, allowMultipleOpportunities:boolean, stopOnResponse:boolean, isConversationsMarkAsRead:boolean, timezone:account|contact, window:{condition*, start*, end, days:[string]}, senderAddress:object}

**`ghl_workflows_put_updateworkflowdefinition_f9c63b77`**: replace a draft workflow with the changed version; everything left out is deleted

- `workflowId*`
- In `body`: `name*`, `source*` {system*, workflowId}, `triggers*` [{type*, name, conditions:[object], scheduleConfig:{stopAt:number, skipWeekends:boolean}, id, position:{x*:number, y*:number}, testResponse:object, metadata:object, workflowsTriggerType, integrationAccountId, masterType, targetActionId}], `actions*` [{id*, type*, name, attributes:object, position:{x*:number, y*:number}, metadata:object, workflowsActionType, isMarketplaceAction:boolean, container}], `edges*` [{from*, to*, branch, goto:boolean}], `settings` {allowReEntry:boolean, allowMultipleOpportunities:boolean, stopOnResponse:boolean, isConversationsMarkAsRead:boolean, timezone:account|contact, window:{condition*, start*, end, days:[string]}, senderAddress:object}, `version*` number
- Leave out `triggerRelation`: saving from here always stores `or`. Never send `createFolderIfMissing`.

**`ghl_workflows_put_updateworkflowstatus_580119cd`**: publish one workflow, or set it back to draft

- `workflowId*`
- In `body`: `status*` published|draft
