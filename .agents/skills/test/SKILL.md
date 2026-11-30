---
name: test
description: Verify a completed worktree feature against its spec and repository standards, run integrated checks, and reopen defective tasks. Use for the /test feature review.
---

# Verify the integrated feature

Read the root spec and task files. Identify the local target and the feature branch. Pin the target and feature commit IDs. Review the complete committed feature diff from their merge base, then inspect staged, unstaged, and untracked feature changes. Account for the whole implementation under review. Bring unfinished implementation through the code stage before recording a pass.

1. Trace each spec criterion to the implemented behavior and evidence. Check interactions across tasks, failure paths, and existing callers. Also review the change against repository conventions and existing architectural decisions.
2. Discover the project's documented checks and CI commands. Run the applicable integrated tests, build, lint, and type checks. For criteria that need observation outside an automated suite, exercise the behavior and record the actual result. A required check that could not run remains outstanding.
3. Record findings in the responsible task files with the criterion, location, observed failure, and expected result. Reopen those tasks and any dependent outcomes invalidated by the finding. If a missing requirement has no task, use task to add one. Send each reopened task to the code stage for a fresh branch and worktree from the current integrated feature tip. Keep the previous landing in its history. After the repair fast-forwards onto the feature, rerun the affected checks and integrated verification. In standalone use, leave a precise handoff for the next invocation.
4. Add a short verification section to `SPEC.md` with the reviewed tips, criterion outcomes, check commands and results, and overall verdict. Ground a short retrospective in observed friction. When warranted, record a concrete improvement to the environment and its rationale. Keep unrelated improvements as suggestions.

Pass when all current tasks are complete, all criteria have evidence, required checks pass, and blocking findings are resolved. Checkpoint the reviewed implementation before recording its commit ID. Subsequent edits solely to task or verification notes can be distinguished by inspecting the diff. Changed behavior, acceptance criteria, or target integration requires fresh verification. Leave the spec and task files available to [$based:close](../close/SKILL.md).
