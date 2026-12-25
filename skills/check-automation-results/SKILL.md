---
name: check-automation-results
description: Show how a GoHighLevel workflow performs, with how many people entered, finished, replied or left, which steps fail and why. Use when someone asks how many people a workflow reached, whether it brings replies, for workflow statistics, logs, errors or failed steps, or to compare two periods of one workflow.
---

# Check automation results

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading the logs is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

Find the workflow and check the access as in [reading workflows](../../references/reading-workflows.md). Open its definition once, so you can name the steps.

Count with `ghl_workflows_get_getworkflowlogstatistics_64daefe6`:

- **What happened:** `groupBy: ["status", "type"]`.
- **Failures by step:** `statuses: ["error", "failed", "failed_retry_limit_reached"]`, `groupBy: ["stepId"]`.
- **Why people left:** `types: ["remove_from_workflow"]`, `groupBy: ["removedReason"]`.

Leave the dates out for the last 30 days. One call covers at most 30 days, and logs reach back 60. To compare, use two periods of the same length next to each other. Not more than ten of these calls in a minute.

For failed steps read a few records with `ghl_workflows_get_getworkflowlogs_8d0a971b`, the same `statuses` and `limit: 50`. The reason is in `meta.msg`, `meta.data.msg` or `meta.skippedFor.msg`.

## Work out

- **Entered:** `added_to_workflow`.
- **Finished:** left with `end_of_workflow`.
- **Replied and stopped:** `contact_reply_stop_response`. For a message that asks for an answer this is a success, not a loss.
- **Still inside or waiting:** do not work this out by subtraction. People who finished may have entered before the period.

"The step ran" means GoHighLevel handed the message over. It does not prove that it was delivered, read or answered, so never write that people "got" a message.

Fewer than 30 people entered: give counts, no percentages, and draw no conclusion. A value you do not know: "other".

## Answer

First a sentence: works, works with failures, or nobody enters. Then the numbers with the period and the time zone. Say in words that the people who replied and were stopped are a good result. Then each failing step: how often, the reason in plain words, how to fix it. Two or three example names at most, no email addresses.

Nobody entered: look whether it is a draft, and whether the start fits. Test runs from the builder are not in these logs.

The numbers per step can go in [the window](../../references/window.md) as `stat`. Offer the fix; it goes through the approval for changes.

No permission for logs: pass on how to add it, and tell what the definition alone shows. Extended access off: explain where to look, in the execution logs of the workflow. Field names: [tools](../../references/tools.md). Not signed in: read the numbers the person pastes.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
