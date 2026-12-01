---
name: "quality-grilling-with-docs"
description: Quality grilling that writes a living document as it goes. Use when the user wants to be grilled on quality and have the answers recorded in a file, or to resume a quality grilling from its document.
---

# Quality Grilling with Docs

Call the Skill tool for `quality-grilling` and run that interview in full: its tree, rounds, question bank and finishing summary. If that skill can't be loaded, tell the user it's required and stop.

Alongside the interview, keep a **living document** that grows after every round. Writing it is part of the interview, so it's exempt from `quality-grilling`'s rule to hold artefacts until the summary is confirmed. That rule still covers everything else, such as a test strategy or test plan.

## Opening the document

1. Settle the path before the first round. Use the one the user gave, otherwise `docs/quality/<subject-slug>.md` in the working directory. Ask only if the subject itself is unclear.
2. Look for an existing file at that path, and for one on the same subject in that folder.
   - **A document from this skill:** resume it. Read it all, treat its decisions as settled, and start from its open questions and the remaining frontier. Continue its question numbering.
   - **Any other file:** leave it untouched, use a new name beside it and tell the user.
   - **Nothing:** create it from the template, filling in only what the user has already said and facts you looked up.
3. Tell the user the path, then ask the first round.

## After every round

Write to the file **before** asking the next round:

1. Append every question from the round to the **Decision log**, with the user's answer and their reason if they gave one. "Yes" is logged as the recommendation it accepted, written out in full.
2. Fold each decision into the section it affects, so each section reads as the current position.
3. Add skipped, deferred and "don't know" answers to **Open questions**. Remove a question once it's settled.
4. Edit only what the round changed. Preserve edits the user has made by hand, and if one contradicts a logged decision, raise it in the next round.

The round is recorded when every question in it appears in either the log or Open questions. Say in one line what changed in the document, beside the running tally.

## Rules for what goes in

- Record **decisions** as decisions only once the user has made them. An unanswered recommendation stays an open question.
- Mark looked-up **facts** with their source, and unconfirmed beliefs as assumptions.
- The log is append-only. When an answer changes, add a new entry ("supersedes Q4") and update the affected section.
- Leave credentials and personal data out. Describe them instead.

## Finishing

When the frontier is empty, reconcile the document: every log entry reflected in a section, every category rated or excluded, no empty sections. Use it as the shared-understanding summary: give the user the path and a short recap, and ask them to confirm. Apply corrections through the log. Set Status to **Agreed** only once they confirm. If the session ends early, leave it **In progress**.

## Template

Add a section when it gets its first content, keeping this order.

```markdown
# Quality grilling: <subject>

**Status:** In progress
**Last updated:** <YYYY-MM-DD>

## Context
Product, users, what's changing, mission, stakeholders, constraints, history.

## Category relevance
| Category | Rating (high / medium / low / out) | Why |
|---|---|---|

## Quality criteria
### <Characteristic> (<category>, <priority>)
- **Good looks like:**
- **Risk:**
- **Oracle:**

## Out of scope
- <characteristic>: <why>

## Key risks
1. <risk> (<characteristic>)

## Tensions
- <A> vs <B>: <resolution>

## Test ideas and charters
- Explore <target> with <resources> to discover <information>

## Open questions and assumptions
- **Q<n>** <question>
- **Assumption:** <belief>

## Decision log
### Round <n> (<YYYY-MM-DD>)
- **Q<n> <title>** (<characteristic or layer>)
  - **Asked:** <question>
  - **Answer:** <decision>
  - **Why:** <reason, if given>
```
