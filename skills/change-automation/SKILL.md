---
name: change-automation
description: Change an existing GoHighLevel workflow, such as a message text, a wait, a condition, sending hours or a step to add or remove, with the old and new version shown before it is saved. Use when someone says edit, change, update, fix or add something in an automation or workflow that already exists.
---

# Change an automation

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so changing your automations is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

Open the workflow as in [reading workflows](../../references/reading-workflows.md) and look at its `status`.

## Prepare

Change only what was asked. Take the definition you read, edit it, and keep everything else word for word: every step, its `id`, the triggers, the edges, the settings, `version`. Saving replaces the whole workflow, so a step you leave out is deleted.

New steps and fields: as in [building a definition](../../references/building-workflows.md). Then check it with `ghl_workflows_post_validateworkflowdefinition_18284bc2` and the `workflowId`.

Look at what the change does to the rest. A longer wait moves every later message. Say it if it matters.

## Ask

Follow [before any change](../../references/approval.md): the workflow, each step with now and after, full texts, and what stays the same in one line.

**It is a draft:** ask whether to save.

**It is live:** say before asking that

- it has to go back to draft first, and it starts for nobody until it is published again;
- what happens to people who are inside at that moment is not known, also if you remove the step they are at; see [reading workflows](../../references/reading-workflows.md).

The question then covers two things: set it to draft and save the change. Publishing again is a separate question, after the check.

## Save

1. Live one: `ghl_workflows_put_updateworkflowstatus_580119cd` with `status: "draft"`. Then read the definition again, because its `version` changed, and make the same edit in the fresh copy.
2. `ghl_workflows_put_updateworkflowdefinition_f9c63b77` with the whole definition in `body` and `version` as it came.
3. Read it back with `get_workflow_definition`. Compare the changed step and count the steps.

Refused because the version is outdated: someone else edited it. Read it again, show the difference and ask again. Refused because it is published: step 1 is missing.

If the save fails after step 1, for any reason, say this first: the workflow is off now and still has the old version. Offer to prepare publishing the old version again.

## Answer

What is saved and checked, old next to new. If the workflow was live, end with the reminder that it is off now, and offer to prepare publishing. A yes to that is not the yes to publish, because so far the person saw only the changed step: go through [publishing](../publish-automation/SKILL.md), show every message in full and ask there.

Keep the old version of the changed step in the chat, so the person can go back.

Extended access off: say exactly which step to open in the workflow builder and what to enter. Field names: [tools](../../references/tools.md). Not signed in: the same, from what the person describes.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
