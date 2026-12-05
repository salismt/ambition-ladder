---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

honestly our team has been using agents for 6 months and the consensus is they're good for small stuff - renaming, tests, little fixes - but anything bigger turns into slop we have to rewrite. we merge maybe 5-6 agent PRs a week and revert about a third of them. no CI on agent branches yet, just people reviewing diffs. how do we actually get more out of this?
