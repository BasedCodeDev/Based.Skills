---
name: based-code
description: Run a feature from specification through verified local merge and worktree closeout as one persistent goal. Use when the user invokes /based-code or requests this complete workflow.
---

# Deliver one feature

An invocation requests one end-to-end goal, including the local merge and cleanup in the close stage. Use the host goal tools. Read the current goal first. Reuse it if it covers this feature, otherwise create the feature goal when the host permits. If a different active goal occupies the slot, ask the user to resolve the conflict. If goal support is unavailable, surface that dependency before starting. Preserve any user-specified budget.

Write the objective in terms of the requested behavior, verified integration into the named local target, and closure of the feature worktree. Keep this goal across stages, questions, repairs, and resumed sessions. Observe the host's rules for goal status, pauses, and blockers.

## Run the stages

Identify the feature branch, its worktree, and its local target. Start new work in a clean feature worktree. On resume, identify existing feature work before changing anything. Use each sibling skill's instructions directly, in this order.

1. [Spec](../spec/SKILL.md) writes the agreed behavior to the root `SPEC.md`. Wait for answers to open product decisions and continue the same goal when they arrive.
2. [Task](../task/SKILL.md) maps the spec to numbered root task files. Check for missing coverage and dependency cycles before dispatch.
3. [Code](../code/SKILL.md) dispatches ready tasks to separate worktrees from the existing feature branch. The coordinator rebases, verifies, and fast-forwards each task onto that branch, then cleans up its worktree and branch. Advance when all current tasks have landed.
4. [Test](../test/SKILL.md) reviews and checks the integrated feature. Send actionable findings back to the code stage, then repeat test on the repaired implementation. Keep advancing independent work while a specific task is blocked.
5. [Close](../close/SKILL.md) records architectural decisions, verifies the rebased feature, and creates one merge commit on the local target before cleanup. Invoke it as part of this goal once verification passes.

On resume, check closeout evidence in the surviving checkout first. An integrated feature with pending cleanup resumes at the close stage. Otherwise reconcile task-attempt records with registered worktrees, branch ancestry, and check evidence before redispatch. Inspect the spec, tasks, and Git changes to find the earliest unfinished stage. For example, a completed task whose implementation is missing needs repair. The absence of a spec during closeout is expected. Do not restart the feature in the base checkout.

Mark the goal complete only after the close stage reports the verified merge and cleanup, including any explicit user retention choices. Report the target, the verified feature merge commit (or the prior fast-forward when resuming a legacy closeout), checks, and worktree and branch disposition. If anything remains, identify the outstanding step and keep the goal resumable.
