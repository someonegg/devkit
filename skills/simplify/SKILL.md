---
name: simplify
description: Simplify scoped code, tests, and documentation while preserving behavior, meaningful coverage, and essential information. Use only when the user explicitly requests `simplify` by name.
---

# Simplify

Use the user's scope; otherwise default to all local changes (staged, unstaged, and untracked). Launch one **built-in subagent** with edit permissions and a **clean context** to simplify and validate the changes within scope, focusing on clarity and maintainability:

- **Code:** Reduce unnecessary complexity, duplication, and low-value abstractions so intent is clear, while preserving public interfaces, behavior, and concurrency or timing guarantees.
- **Tests:** Trim redundant or fragile test code and favor clear behavior and contract assertions, while preserving meaningful coverage across test levels.
- **Documentation:** Lower comprehension cost by cutting repetition and placing information where it naturally belongs, while preserving essential context, rationale, historical records, and accurate links.

These focuses are guidance, not a rigid checklist. Let the subagent choose its own inspection depth, simplification approach, and verification methods based on the change type and repository conventions. If nothing warrants simplification, make no edits; report behavioral bugs or out-of-scope issues separately, and leave uncertain or risky changes as proposals.

After the subagent finishes, review its diff and summarize meaningful changes, verification performed, notable removals, and any remaining risks or proposals.
