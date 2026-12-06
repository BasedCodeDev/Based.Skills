---
name: based-code
description: Interview and confirm a feature design, then run implementation through verified local merge and worktree closeout as one persistent goal. Use when the user invokes /based-code or requests this complete workflow.
---

# Deliver one feature

An invocation requests the full workflow, including the local merge and cleanup. The persistent goal begins after design approval, before task breakdown.

## Reuse or confirm the design

On resume, check for closeout evidence in the surviving checkout first. If the feature has already merged and cleanup is pending, resume its existing goal at close. Otherwise follow [Select the feature worktree](../design/SKILL.md#select-the-feature-worktree) before resolving the scope.

Resolve the feature worktree’s scope document using the [working file convention](../design/references/working-files.md). Read it if present. If it contains a complete design and the user's prior approval covers the current scope and acceptance criteria, use it as the approved design and go directly to goal setup. Approval from a previous standalone Design session counts.

If the scope document is missing, incomplete, awaiting approval, or materially changed since approval, use [design](../design/SKILL.md) to start or resume the interview or final review. Accepting an interview round resolves the decisions in that round. At the design handoff, the user's instruction to use code approves the complete design. Record that approval in the scope document, mark it ready for task breakdown, and continue with goal setup.

## Start or resume the goal

Once the scope document records approval and is ready for task breakdown, read the host's current goal. Reuse an existing goal for this feature, including one started under the earlier workflow. If goal support is unavailable or another active goal occupies the slot, report the blocker and preserve the approved scope document for resumption. Otherwise create one goal before running task. Write the objective from the approved behavior, verified integration into the named local target, and closure of the feature worktree. Preserve any user-specified budget.

Keep the same goal through implementation, repairs, later design review, and resumed sessions. Observe the host's rules for goal status, pauses, and blockers. Reconcile task-attempt records with registered worktrees, branch ancestry, and check evidence before redispatch. Inspect the scope document, tasks, and Git changes to find the earliest unfinished stage. For example, a completed task whose implementation is missing needs repair.

## Run the remaining stages

Use each sibling skill's instructions directly, in this order.

1. [Task](../task/SKILL.md) maps the scope document to numbered task files in `.aiproj/work/`. Check for missing coverage and dependency cycles before dispatch.
2. [Code](../code/SKILL.md) dispatches ready tasks to separate worktrees from the existing feature branch. The coordinator rebases, verifies, and fast-forwards each task onto that branch, then cleans up its worktree and branch. Advance when all current tasks have landed.
3. [Test](../test/SKILL.md) reviews and checks the integrated feature in coordinated mode. On a failed verdict, send its reopened tasks to code, then repeat test on the integrated repairs. Keep advancing independent work while a specific task is blocked.
4. [Close](../close/SKILL.md) records architectural decisions, verifies the rebased feature, and creates one merge commit on the local target, then removes the merged feature worktree and branch. Invoke it as part of this goal once verification passes.

Mark the goal complete after close verifies the merge, absence of the feature directory and its Git worktree registration, and deletion of the merged local branch, subject to explicit user retention choices. A “merged, cleanup incomplete” report keeps the goal open for cleanup against the existing merge. Report the target, the verified feature merge commit (or the prior fast-forward when resuming a legacy closeout), checks, and worktree and branch disposition. If anything remains, identify the outstanding step and keep the goal resumable.
