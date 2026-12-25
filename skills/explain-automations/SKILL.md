---
name: explain-automations
description: List the workflows and automations in a GoHighLevel location and explain in plain words what one of them does, step by step. Use when someone asks what automations or workflows they have, which are live or in draft, what a workflow does, what a customer gets and when, or to draw it.
---

# Explain automations

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading your automations is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## List

`list_workflows` gives all of them. Show published first, then drafts: name, status, last changed. Say the two numbers. Names that look like tests, copies or "old" and are still published deserve one line.

The list has no steps. Do not say what a workflow does from its name alone; say that you can open it.

## Explain one

Read it as in [reading workflows](../../references/reading-workflows.md). Follow the edges from the start to every end.

Tell it from the customer's side:

- **Starts when:** the trigger in one sentence, with its conditions.
- **Then:** the steps in order, with the waits, for example "at once an SMS, a day later an email if there is no answer". Give the text of each message.
- **Splits:** what decides, and what happens in each branch.
- **Ends when:** a reply, the last step, or something else.
- **Rules:** sending hours, whose time zone, whether someone can enter twice.

At most eight sentences besides the message texts. No field names and no step IDs in what the person reads.

Asked about several: one or two sentences for each, and at most five opened at a time. Then ask which to go on with.

Draw it in [the window](../../references/window.md) if this app can. Put a branch's steps inside `branches`. Leave `problems` empty unless you checked for them.

If you saw something wrong on the way, such as no stop after a reply, say it in one line and offer a full check. Explaining changes nothing.

Extended access off: show the list, say what is missing and how to turn it on, and offer to explain the workflow from a screenshot or from its steps typed in.

Field names: [tools](../../references/tools.md). Not signed in: explain the workflow the person pastes or describes.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
