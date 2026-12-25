---
name: publish-automation
description: Put a GoHighLevel workflow live or take it off, after a last check and a separate yes. Use when someone says publish, activate, turn on, launch or go live with an automation or workflow, or to pause, stop, turn off, unpublish or set one back to draft.
---

# Publish or stop an automation

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so publishing is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

A published workflow writes to real people without asking anyone again. That is why publishing has its own yes. A yes to a plan, to a draft or to a change is not a yes to publish.

## Before publishing

Open the workflow as in [reading workflows](../../references/reading-workflows.md). Read it now, even if you built it a moment ago: someone may have edited it. Note its `version`. Already published: say so and stop.

Go through "Fix before it goes live" in [common mistakes](../../references/workflow-mistakes.md). A gap in square brackets, a dead end or a message with no text: do not publish; show it and offer the fix. The other points: name them and let the person decide.

## Ask

Follow [before any change](../../references/approval.md) and show:

- the name, and what will start it,
- who can get messages from now on; if you cannot say how many, say that,
- each message in full, with its channel and when it goes out; also those of another workflow that a step puts people into,
- when it stops, and the sending hours,
- if it was live before: that it is not known whether people who were inside go on, and from which step,
- that messages use their own phone and email settings and may cost money at their provider, and that sent messages cannot be taken back.

**A message you cannot read,** such as a template: name the step, say that you have not seen its text, and ask the person to open it in GoHighLevel. Do not ask for the yes before they say that they read it.

Then one question: publish "name" now? Suggest a test with their own contact in the workflow builder first if it never ran.

## Publish

After the yes read the definition once more. If the `version`, a step or a text is not what you showed, someone edited it: show the difference and ask again. Else `ghl_workflows_put_updateworkflowstatus_580119cd` with `workflowId` and `status: "published"`. Read `status` back with `get_workflow_definition`. It says `published`: say that it is live and offer to look at the first results tomorrow. It still says `draft`: read it once more, then say that the request was accepted but the workflow still shows as a draft, and ask the person to look in GoHighLevel. Never send the request a second time without a new yes.

Refused: the workflow stays as it was. Give the reason in plain words. A locked workflow, or one paused by a schedule, can be changed only in GoHighLevel.

## Stop one

Say what happens: it starts for nobody new until it is published again, and it is not known what happens to people who are inside now, as in [reading workflows](../../references/reading-workflows.md). Ask, then use the same tool with `status: "draft"` and read it back. Something is going wrong right now: put this question first and keep it short.

Extended access off: explain that the switch is in the workflow builder and give the same check from what they show you. Field names: [tools](../../references/tools.md). Not signed in: the same.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
