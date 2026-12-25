---
name: audit-automation
description: Check a GoHighLevel workflow for mistakes, such as no stop after a reply, double messages, texts at night, missing consent, gaps and dead ends, and give the fix for each. Use when someone asks to check, review or test the steps of an automation, before publishing one, when customers complain about too many messages, also when they only paste or describe the steps.
---

# Check an automation

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so opening your automations is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

Open the workflow as in [reading workflows](../../references/reading-workflows.md). No name given: show the published ones and ask which. If they want all checked, open them one by one, at most five, then report and go on.

## Check

Go through every point in [common mistakes](../../references/workflow-mistakes.md), with the steps in the order of the edges. Then read the `warnings` that came with the definition.

Follow three people through it in your head: one who replies at once, one who never replies, and one who starts at 11 in the evening. Write down what each of them gets.

A problem has to be visible in what you read. If it depends on something you cannot see, such as how people gave their phone number, make it a question.

## Answer

One line first: how many problems have to be fixed before it goes live, how many are worth a look, and whether the workflow is live right now. If it is live, real people meet these problems today; say so.

Then the list, worst first: the step, what the customer notices, the fix in one sentence. With a new text where the text is the problem. Then what you could not check.

Show it in [the window](../../references/window.md) if this app can: every problem in `problems`, with the ID of its step, or `null` when it concerns the whole workflow.

Then ask which ones to fix. The choice from the window is a wish, not the yes. Go on with [changing an automation](../change-automation/SKILL.md), which shows the old and the new version before anything is saved. This skill saves nothing itself.

Extended access off: ask for a screenshot of the workflow, or its steps, texts and settings typed in, and do the same check on that.

Field names: [tools](../../references/tools.md). Not signed in: check the steps the person pasted or described, and say which settings to look at in the workflow builder.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
