# Common mistakes in a workflow

Go through all of them. For each one you find, name the step, say what a customer would notice, and give the fix. Say which ones you could not check and why.

## Fix before it goes live

1. **It does not stop.** The person replied, booked or paid, and still gets the next message. Look for `stopOnResponse`, a condition before the next message, or a goal step. A `goto` back to an earlier step needs a way out.
2. **Double messages.** Two messages in a row with no wait between them, the same text twice, or `allowReEntry` on with a trigger that can happen often. Another live workflow with the same trigger can also write to the same person: compare the other published ones, at most ten.
3. **Night sending.** No sending hours in `settings.window`, and a trigger that can happen at any hour. Check the `timezone` too when customers live in several zones.
4. **No permission to write.** The start does not show that the person agreed to get messages: an import, a tag set by the team, any new contact. Ask how they agreed. Suggest a condition on a tag or field that records it. Do-not-disturb protects those who said stop; it is not the same as an agreement. You are not a lawyer: say what is missing and leave the legal question to them.
5. **Gaps.** `[price]`, "xxx", an example link or a test address in a text that customers will get.
6. **Dead ends.** A step that nothing leads to, a step that `warnings` call unknown, or a branch that stops although something should follow. A branch that ends on purpose, such as "yes, they replied", is fine. Not sure: ask.
7. **Messages nobody read.** A text that is only a template ID, or that comes from another workflow this one leads to.

## Worth a look

- The first message does not say who is writing.
- A name field is used and the contact may have no name, so the text reads "Hi ,".
- An SMS or email goes out although the contact may have no phone or email.
- Many messages in a few days. Count them and say the number.
- Nobody on the team hears about it when a customer replies.
- The workflow name says something else than it does.

No problem found in a point: say so in a few words. Do not make up problems to fill the list.
