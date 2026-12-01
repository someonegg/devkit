---
name: decision-record
description: Assess whether a technical decision deserves a standalone Architecture Decision Record and create or update ADR files following project conventions or MADR.
---

# Decision Record

Assess and record concrete technical decisions after their relevant trade-offs are known. This skill does not replace architecture exploration.

## Workflow

1. Read [ADR.md](references/ADR.md) for assessment criteria and fallback conventions. Inspect existing project instructions and ADRs first; prefer the project's directory, numbering, template, criteria, and status conventions.
2. Determine the requested mode from the task:
   - `assess`: evaluate ADR-worthiness without writing files.
   - `create` or `update`: gather the decision, context, actual alternatives, accepted costs, and source material, then write the requested record.
3. Recommend an ADR only when the applicable assessment threshold is met (by default, at least two criteria in `ADR.md`). Do not create one below that threshold unless explicitly requested.
4. Preserve evidence: do not invent alternatives, trade-offs, acceptance, or historical context, and state unrecoverable gaps explicitly. For historical records, distinguish the decision date from the reconstruction date when known; do not invent dates.
5. Create the ADR directory only when writing a record, and assign new records the next unused sequence number. Set `accepted` only when evidence or explicit user instruction establishes that the decision is final; otherwise use the project's proposal status (fallback: `proposed`).
6. Handle replacements carefully:
   - Apply an explicitly authorized replacement only when the new ADR is `accepted`—mark the older record as superseded and link the replacement, and never supersede an accepted ADR with an unaccepted proposal.
   - If replacement is only inferred, write the new record and list candidate ADRs; ask before changing an older record's status. Similarity or refinement alone does not establish replacement.

## Writing Rules

- Keep each ADR focused on one decision, listing only alternatives actually considered.
- Include negative consequences, stating missing knowledge rather than inventing costs.
- Use concise factual language and preserve unrelated content when updating existing records.

## Output

- For assessment: return the verdict, the applicable criteria, and a short reason.
- For writing: return the path, title, status, any superseded ADR, and material evidence gaps or pending replacement confirmation.
