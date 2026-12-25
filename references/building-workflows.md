# Building a definition

First read [reading workflows](reading-workflows.md): it has to be possible in this location.

## Look up, do not remember

For every trigger and every step call `get_workflow_step_types` with `query` and `kind`. Use the `type`, the field names and the allowed `options` from the answer. A `required` field has to be filled. Nothing fits: say so and offer the nearest real step. A type that GoHighLevel does not know is saved as a note that does nothing.

A field with an `assetType` needs the ID of something that exists: a pipeline or stage from `ghl_opportunities_get_getpipelines_5e945698`, a calendar from `ghl_calendars_get_getcalendars_8039c35a`, a custom field from `ghl_locations_get_getcustomfields_60f91da9`. Tags go by name; `ghl_locations_get_gettags_296aa530` shows which exist. A new tag is created when the step first runs. No ID found: ask, do not invent one.

## Put it together

- `name`, `source: {"system": "makebox"}`, `triggers`, `actions`, `edges`. All five have to be there. Leave out `version` for a new workflow.
- With two or more triggers any one of them is enough; "all of them" cannot be saved. If both have to be true, use one trigger and check the other in its `conditions` or in a first `if_else` step.
- Give each step a short `id` of your own, such as `welcome-sms`. Join the steps with `edges`; without them they are loose pieces.
- Condition: `if_else` with `attributes.version: 2`, `conditionName`, `operator`, `if`, `noneBranchName` and `branches`. Each branch has a UUID as `id`. Draw one edge for each branch that goes on, and one with `branch: "no"` for the rest. A branch without an edge ends there: do that only on purpose and tell the person.
- Wait: `type: "wait"` with `attributes: {"type": "time", "startAfter": {"when": "after", "type": "days", "value": 1}}`.
- `settings`: `stopOnResponse: true` for messages that ask for an answer, `allowReEntry` only when a second round is wanted, `timezone` (`account` or `contact`), and `window` with the sending hours. The documented form is `{"condition": "when", "start": "09:00", "end": "17:00", "days": [1, 2, 3, 4, 5]}`; `condition` and `start` are required. If the check refuses the numbers, send the same days as text, `["1", "2", "3", "4", "5"]`. If it still refuses, copy the form from a workflow here that has sending hours; do not try out values.

## Check before saving

Call `ghl_workflows_post_validateworkflowdefinition_18284bc2`. It saves nothing. `valid: false`: fix what `errors` say and check again, because later checks run only after the earlier ones pass. Read the `warnings` too and tell the person the ones that matter. After three failed rounds stop and show what is wrong.

Then go through [common mistakes](workflow-mistakes.md) yourself. The check finds broken steps, not a bad idea.
