---
name: test
description: Verify a completed worktree feature against its scope document and repository standards, run integrated checks, and reopen defective tasks. Use for the /test feature review.
---

# Verify the integrated feature

Resolve the scope document using the [working file convention](../design/references/working-files.md), then read it and the numbered task files. Identify the local target and the feature branch. Pin the target and feature commit IDs. Review the complete committed feature diff from their merge base, then inspect staged, unstaged, and untracked feature changes. Account for the whole implementation under review. Treat unfinished implementation as an outstanding finding.

Use `.aiproj/TERMBASE.md` when present to interpret criteria and describe findings. Refer conflicting meanings that affect acceptance to the design interview.

1. Trace each scope document criterion to the implemented behavior and evidence. Check interactions across tasks, failure paths, and existing callers. Also review the change against repository conventions and existing architectural decisions.
2. Discover the project's documented checks and CI commands. Run the applicable integrated tests, build, lint, and type checks. For criteria that need observation outside an automated suite, exercise the behavior and record the actual result. A required check that could not run remains outstanding.
3. Record each blocking finding in its task file with the criterion, location, observed failure, and expected result. Reopen the task as `ready` if its prerequisites are satisfied, otherwise `blocked`. Mark dependent tasks whose outcomes the finding invalidates as blocked on that repair. Preserve previous landings in the task history. Use [task](../task/SKILL.md) to add a missing task for an existing criterion.
4. Pass when all current tasks are complete, all criteria have evidence, required checks pass, and blocking findings are resolved. Before recording a pass, ensure the reviewed implementation is committed and confirm its tree matches what passed. Review the staged implementation diff if a commit is needed. Write the verdict to the resolved scope document with the reviewed tips, any uncommitted changes reviewed, criterion outcomes, and check commands and results. Ground a short retrospective in observed friction. When warranted, record a concrete improvement to the environment and its rationale. Keep unrelated improvements as suggestions.

## Act on the verdict

- **Standalone invocation.** On failure, return the verdict, reopened task IDs, failing or outstanding checks, and expected repair to the user. End the review there.
- **Under `$based:based-code`.** On failure, hand the same evidence to the coordinator. It routes repairs through [code](../code/SKILL.md) from the current feature tip and invokes test again after they land. Rerun the affected checks and integrated verification on that tip.

On a pass, leave the scope document and task evidence available to [$based:close](../close/SKILL.md). On resume, compare subsequent edits with the reviewed state. Changed behavior, acceptance criteria, or target integration requires fresh verification.
