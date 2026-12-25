---
name: design-automation
description: Turn a plain description into a complete GoHighLevel workflow with trigger, waits, conditions and ready message texts, check it and save it as a draft after approval. Use when someone wants to create, build, set up or plan an automation, workflow, sequence, automatic reminder, drip or auto reply, also when they only describe the idea in one sentence, in any language.
---

# Design an automation

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so saving a draft in GoHighLevel is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Understand

Four things matter: what starts it, who may get it, what it should lead to, and when it stops. Ask only for what you cannot sensibly assume, at most three questions in one go. Otherwise go on and list your assumptions, so the person can correct them.

## Plan

Write the whole flow: start, every step in order, waits, conditions with both branches, the end. Write each message in full, in the language of the customers. Use only facts from the person; a missing price, address or link stays a visible gap in square brackets.

Build these in from the beginning: stop on a reply, sending hours, no second round by accident, and a team task when a person has to act. Keep it short. Three good messages beat eight.

Then check your own plan against [common mistakes](../../references/workflow-mistakes.md). Show it in [the window](../../references/window.md) if this app can, else as numbered steps with the texts.

## Save as a draft

Only if the person wants it in GoHighLevel and the extended access is on, as in [reading workflows](../../references/reading-workflows.md).

1. Build and check it as in [building a definition](../../references/building-workflows.md).
2. `list_workflows`: the same name already exists? Say so and ask.
3. Follow [before any change](../../references/approval.md). Show the name, the start, the steps and every text. Say that it is saved as a draft and nothing is sent. Then ask.
4. After the yes: `ghl_workflows_post_createworkflow_b602f56d` once.
5. Read it back with `get_workflow_definition` and compare the steps and texts with the plan. Report the name, that it is a draft, and any warnings.

A draft with a gap may be saved if the person wants that; say it cannot go live like this. Publishing is another question, with its own yes. Do not offer both in one question. If they want it live, go through [publishing](../publish-automation/SKILL.md) from the start, with every message shown in full.

## Extended access off

Give the plan as instructions to build by hand in the workflow builder: which start to choose, each step in order with what to enter, the texts to copy, the settings, and how to test it with their own contact. Say how to turn the access on. Do not say that anything was created.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: the same plan by hand. Start with the plan itself: the sign-in note at the end already says that nothing was saved, so do not say it at the beginning too.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
