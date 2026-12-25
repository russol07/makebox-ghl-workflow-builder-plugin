---
name: trace-contact
description: Find out why one person did not get a message from a GoHighLevel workflow, did not enter it, got stuck in it or left it. Use when someone asks why a contact or customer did not receive the text or email from an automation, where someone is in a workflow, or what happened to one lead.
---

# Trace one person through an automation

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading contacts and logs is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

1. Find the workflow and check the access as in [reading workflows](../../references/reading-workflows.md). Open its definition.
2. Find the person: `ghl_contacts_get_lookupcontactbyemailorphone_d618b44d` for an exact email or phone, else `ghl_contacts_post_searchcontacts_421bca85` by name. Two with one name: ask.
3. `ghl_workflows_get_getworkflowlogs_8d0a971b` with `workflowId`, `contactId` and `limit: 100`. Newest comes first; read it from the end. One run shares one `workflowStatusId`.
4. `ghl_contacts_get_getcontact_4470314e` for do-not-disturb, phone, email and tags.

## They entered

Walk through the records in order and stop where it went differently:

- `skipped`: the step did not run. The reason is in `meta.skippedFor.msg`, for example do-not-disturb, sending hours or missing data.
- `error`, `failed`, `failed_retry_limit_reached`: it was tried and did not work. The reason is in `meta.msg` or `meta.data.msg`.
- `waiting`: still waiting. Say for what, from the definition.
- `paused_due_to_draft_mode`: the workflow was taken offline while they were inside. Whether they go on once it is live again is not known.
- `finished`: they left. `meta.removedFrom.type` says why, for example they replied.
- A condition is logged with the name of the branch they took. If the message is in the other branch, that is the answer.
- `success`: the step ran. If they still got nothing, the problem is in delivery; look at the conversation in GoHighLevel.

## No records

They did not enter in the last 30 days. Logs reach back 60; look at the earlier 30 too if it could be then. Go through the causes and say which are proven and which are only possible:

- The workflow is a draft, so its triggers are off.
- The trigger or its conditions do not fit this person. Compare with their tags and data.
- What starts it happened before the workflow was live.
- It was a test run; those are not in the logs.

## Answer

The reason in one sentence, with the step and the date in the location's time zone. Then the short timeline. Then what to do: for this person, and in the workflow if others will meet the same thing. If they said stop, respect that and do not look for a way around it.

To send the message by hand or put the person into the workflow go on with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md); both need their own yes. Field names: [tools](../../references/tools.md).

Extended access off or not signed in: give the same list of causes as a checklist, starting with the most likely one from what the person told you, and say where to look in the execution logs of the workflow.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
