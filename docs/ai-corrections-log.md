# AI corrections log

A record of moments when AI-generated code, rules or documents were wrong, incomplete or poorly justified during development, and how the mistake was found. It is blameless: entries describe the work product and the process, not people. Its purpose is to show where AI assistance needs a human check, and to turn each mistake into a rule.

The AI coding assistant reads this file at the start of each step (the step brief names it on its "Read first" line). A lesson that proves general is promoted to a one-line rule in `AGENTS.md`.

## How to add an entry

The AI coding assistant lists the corrections of a step in its step summary; the developer decides which ones enter this log. Add one entry per distinct mistake, newest step last. Only mistakes made by the AI coding assistant during development and caught in review, tests or CI belong here; mistakes found while planning in conversation do not. Do not include secrets, personal data or archive text. Use this template:

```
### C-NNN: Short title
- **Step and area:** <plan step>, <part of the system>
- **What the AI did:** <the proposal or output, as it was>
- **What was wrong:** <why it was wrong, with evidence>
- **Caught by:** <who>, at <stage: design review, local review, tests, CI, pull request review, deployment>
- **Root cause:** <one line; category: unverified assumption, symptom fixed instead of cause, tolerance instead of failing, stale constant, missed edge case, lifecycle gap, other>
- **Fix:** <what changed, with a link to the ADR or commit>
- **Lesson:** <the rule to apply next time>
```

## Index

| ID | Step | Summary | Caught by | Stage |
|---|---|---|---|---|

## Entries

No entries yet.