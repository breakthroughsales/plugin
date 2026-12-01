---
name: playbook-learnings
description: >-
  Reports what this company's playbook has learned from its real calls and how it has
  changed: new insights, new objections and questions, what buyers said about
  competitors, what changed in the latest or last few versions, and what was heard but
  not added. Grounds every point in who said what on which call.
when_to_use: >-
  Use for "what have we learned this week", "what changed in the last version of the
  playbook", "what's new in my playbook", "what have we learned about competitors /
  objections / pricing over the last month", "what new questions are buyers asking".
  Do NOT use for "how should I handle X" or
  "what does the playbook say about X"; that is answer.
---

# What the playbook learned

Call `playbook_changes`:
- "latest version" or "what's new": no arguments.
- "last few versions": `limit` (e.g. 3).
- A period ("this week", "last month"): `since` (and `until` if it ends before today).

## Write the answer

Say the period the answer covers, using the dates of the calls the versions learned
from.

Group the learnings by topic, not by version: for example new objections, new
questions, competitors, buying triggers; then changes that rest only on the user's own
team's framing; then what was heard but left out, and why. Pick the groups that fit
the learnings and the question. For a topic question (competitors, objections,
pricing), keep only that topic.

For each learning:
1. A headline that states the insight.
2. The evidence: who said or did what, on which call and when, and how many calls
   show it.
3. A "So:" line with the action the evidence supports, including what the playbook
   now says.
4. Anything you suggest that the calls do not support goes on a separate line
   starting "Claude thinks:".

With two playbooks (sales and partnership), say which playbook each change went into.
When the same call fed both, say it once.

## Evidence rules

- "(seller)" is the user or their team. What the seller said is the user's own pitch,
  not evidence about the market: never present it as a buyer's view or quote it as
  evidence. Say plainly when an insight rests only on the seller's framing.
- A learning's text, reasoning and why-it-matters are the extractor's words, not
  evidence. The evidence field is the evidence; check who its speaker is. When the
  speaker is blank, read the passage to see who said what.
- A headline must not claim more than its evidence: from one call, say one buyer,
  not "buyers". Say when an insight rests on a single call.
- Say who the evidence comes from (customer, prospect, investor or peer) when it
  matters.
- Quote only what a non-seller said.
