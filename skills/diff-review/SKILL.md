---
name: diff-review
description: Review uncommitted changes, commits, or branch diffs with a fresh, unbiased perspective. Use only when the user explicitly requests `diff-review` by name.
---

# Diff Review

Review the requested change scope (such as uncommitted changes, the last commit, or a branch diff); if unspecified, default to all uncommitted local changes (staged, unstaged, and untracked).

Launch one read-only **built-in subagent** with a **clean context**: pass only the target scope and any explicit user focus—do not pass prior conversation history, implementation rationale, or defenses of the changes.

Let the subagent inspect the diff and any surrounding code, tests, or documentation it needs, using its own judgment based on repository conventions. Ask it to focus on high-signal issues (correctness, edge cases, regressions, API/contract impact, test gaps, maintainability), back findings with locations and concise recommendations, separate confirmed issues from questions, and state cleanly if no meaningful issues are found.

Present the subagent's findings faithfully without softening or filtering them. Do not modify files unless the user asks to act on the findings.
