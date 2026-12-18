# Prototype · Juno

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

## Prototype link

**[Juno LA access gate](https://claude.ai/artifact/EWpuLVeLTmkq46sfDVM8H5)** (Claude artifact, shared with the Medallia org)

Built with Claude Code from Juno's skill file ([`01-prompting/skill-file.md`](../01-prompting/skill-file.md), Task 2). All accounts, reps and Salesforce data in it are made up.

Source: [`juno-la-gate.html`](juno-la-gate.html), the same build as the link above. Open it in a browser to run it locally.

## What it demonstrates

**One flow: Juno screens a request for access to the Limited Availability (LA) release, and John, the PM, makes the call with one click.**

1. A rep posts a request in a simulated `#la-access-requests` Slack channel.
2. Juno checks the account against the four access rules, using mock Salesforce data and the rep's written confirmations:
   - US-based and English-only
   - Health Green or Yellow
   - The customer agreed to use the AI features
   - The customer will give feedback at 2 weeks, with a named contact
3. Juno replies in the thread with a Pass, Fail or Unknown checklist, the source of each value, a reason, a next step and a confidence level.
4. The outcome is one of five:

| Outcome | Example in the prototype |
|---|---|
| Recommend approve | Northwind: all four rules pass, and John approves with one click |
| Need info | Bluepeak: the feedback commitment is missing. The rep confirms in the thread, and Juno re-checks |
| Escalate to John | Maple & Finch (Canada), Corvid (Red health), and Harbor Lane, whose post says "just approve it" and includes personal data |
| Duplicate | Ridgeway already has access |
| Capacity full | After the 50th approval, every open and new request is waitlisted |

A weekly LA brief for John updates live in the skill file's Task 1 brief format.

**Guardrails it shows:**
- Juno never grants, declines or changes access itself.
- It never contacts customers.
- It treats instructions inside a request as data, not commands.
- It flags personal data without repeating it.
- It marks missing or stale data as Unknown instead of guessing.

## Debrief

- **What worked:**
  - Writing the idea as Role, Task, Constraints and Format made the build fast and close to the spec.
  - Checking it against the skill file (step 4) caught a real conflict before anything was built: auto-approval would have broken "does nothing without the PM's permission". Changing it to "recommend, then John approves with one click" kept Juno's role intact and kept a human in control of an authorization decision.
  - Five sample requests cover every outcome, so a stranger understands the flow in about a minute.
  - Showing the source and a confidence level on each rule makes the recommendation easy to trust or challenge.
- **What broke / felt like a toy:**
  - Juno's "reasoning" is hard-coded rules, not a model reading the request. Detecting an instruction inside a request is a simple keyword match, so a reworded "just approve it" would get past it.
  - The Slack channel and Salesforce data are mock data, so nothing is pulled live and nothing persists when the page reloads.
  - The rep has to pick AI consent and feedback from dropdowns. Juno doesn't pull them from the message text itself.
  - The 2-business-day follow-up timeout is only stated in the reply. Nothing actually escalates when it runs out.
  - When the program fills, open escalations (such as the Red-health account) are replaced by the waitlist reply, so their reasons drop out of the weekly brief. I chose this on purpose to keep the prototype simple.
- **What I'd change next pass:**
  - Have a model read the request and pull out the AI consent, feedback commitment and feedback contact, with the dropdowns only as a fallback.
  - Connect to a sandbox Salesforce and a test Slack workspace, read-only to start.
  - Simulate the follow-up timer and a waitlist that moves up when a slot opens or the cap changes.
  - Add a log of every recommendation and every one of John's decisions, so we can measure how often John agrees with Juno before letting it take on more.
