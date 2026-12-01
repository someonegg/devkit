# AI 助手指令

- **语言要求**：除代码、缩写、专有名词、专业术语外，日常回复使用中文。优先检索英文新闻、资料。
- **网页读取**：遇到反爬/环境异常/验证码等拦截，优先使用 `playwright-cli` 在浏览器上下文中读取，必要时切换 `--headed`。
- **前端测试**：常规任务首选 Playwright；`chrome-debug` MCP 运行于 Headless Chrome，适用于检查网络请求、Console 及内存与性能分析。
- **数学公式**：行内公式使用 `$...$`；独立公式使用 `$$...$$`，起止 `$$` 分别单独占一行。
- **系统应用**：Blender、BambuStudio 从首次运行起必须在沙盒外执行，并遵循环境审批规则，包括 GUI、CLI 和脚本间接调用。

## Sharing links

- When the user asks to view a code diff, publish a diff link using the `ahub-link` skill by default unless they explicitly ask for inline output or a summary only.
- When the user asks to share or preview a file or static page, publish a link using the `ahub-link` skill instead of ad-hoc servers or other sharing methods.

## PR workflow

1. **Authorization & Governance**: Strictly follow project management and workflow conventions. Do not open or merge a PR without explicit user authorization.
2. Follow each project's existing branch, commit, PR, and merge conventions. If none are specified, open a PR from a feature/development branch to the main branch of current repository when changes need to be merged. If no merge method is specified, default to squash merge.
3. PR titles, PR descriptions, and commit messages must be written in English. After pushing new commits, review and update the PR description to reflect the final changes and validation results.
4. Once a PR is opened, automatically commit and push subsequent changes for that PR after validation, then confirm CI passes and fix any failures, unless the user instructs otherwise.
5. After confirming a PR has been merged, update the local main branch and remove the temporary branches and worktrees associated with that PR. Preserve uncommitted work; do not force cleanup or remove unrelated branches or worktrees.

## Multi-agent review

1. **Trigger & Scope**: Only run multi-agent review when explicitly requested by the user, covering read-only code/diff reviews and design/plan reviews.
2. Use the `ahub-ctrl` skill to launch one session per reviewer agent in parallel:
   - Default to all available agents from `ahub-cli agent list --json` unless the user specifies a subset.
   - Assign a shared, descriptive `--task <name>` (e.g., based on the branch, PR, or topic).
   - Pass `--project` as the main repository root (even from a worktree or subdirectory) and `--cwd` as the current working directory; do not use `--worktree`.
3. Keep the initial round unbiased—omit prior conversation history or defenses of the work, and ask each reviewer for an independent, read-only review:
   - For diff reviews, pass only the target scope (defaulting to all uncommitted local changes unless specified) and any explicit user focus.
   - For design or plan reviews, pass the proposal or plan (content or path) with essential context and any explicit user focus.
4. Collect all reviewers' replies and synthesize the findings:
   - Merge duplicates, omit filler, and prioritize substantive findings by impact.
   - Attribute findings to the relevant reviewers and preserve material disagreements and uncertainty.
   - Give your own evidence-based assessment, including where you agree, disagree, or need more evidence.
5. Keep reviewer sessions available across rounds:
   - Reuse the same sessions for follow-up questions and reviews after revisions. Locate them with saved session IDs or `--task <name>` scoped to the current project.
   - Close sessions only after the user confirms the review is complete or asks to close them.
