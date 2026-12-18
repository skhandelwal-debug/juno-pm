# Harness Sketch

Describe Juno's role and task: Juno screens Limited Availability access requests posted in #la-access-requests slack channel. It checks each one against four rules and recommends approve, need info, escalate or capacity full. John makes every decision.

_Rough first pass, Module 3 Lab 1. Not the AI PRD._

## 01 · Context
The request thread in slack.
From Salesforce, for that account: country, language, health, and whether it's a customer.
The LA tracker (count against the cap, waitlist).
The Engineering Capacity Note and Product Roadmap, for what the LA feature can safely include and when.
The Product Strategy One-Pager, for P0 priorities and tie-breaking.
From the Sales Pipeline Snapshot, only that account's flags (at-risk renewal, prospect status, open escalations), shown to John as context.
Juno reads the account's customer status from Salesforce, with the pipeline snapshot as a cross-check to ensure only existing customers are approved, not prospects.
Salesforce or the support history for export errors, plus product usage data for volume.
Not loaded: Raw Signals, or any other account's data.

## 02 · Tools
Can: read Slack, read Salesforce and pipeline fields for one account, read and update its LA tracker, and post in the thread.
Can't: grant access, change any permission model (the Security team has no capacity, per the engineering note), edit Salesforce, message customers, or post outside the channel.
Access should be granted through an existing feature-flag mechanism that John controls, so the LA doesn't need any new authentication or permission work.

## 03 · Loop
One evaluation per request, plus one re-check after each reply from the rep. It escalates once after 2 business days with no answer, then stops.

## 04 · Memory
Kept: the LA tracker (count, waitlist, outcomes and John's decisions).
Not kept: personal data, or any pipeline details beyond the current request.
Juno re-reads the roadmap and capacity note on every run, so engineering limits are never stale.

## 05 · Permissions
Granted: running the checks, recommending, asking reps questions, waitlisting at the cap, and flagging conflicts with pipeline data.
Needs John: every approval and decline, any override, and raising the cap.
Never: granting access, or approving anything the engineering note says the platform can't support yet.

## 06 · Verification
Each rule shows its value and source. 
Conflicts between Salesforce and the pipeline show as Unknown and get escalated.
LA customers counter does not exceed max capacity
