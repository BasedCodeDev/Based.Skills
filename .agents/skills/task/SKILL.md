---
name: task
description: Turn a worktree's feature SPEC.md into dependency-ordered, independently verifiable TASK-#.md files. Use for /task or to reconcile existing tasks with a revised spec.
---

# Break down the feature

Read the root `SPEC.md` and existing root task files. Confirm the spec describes this branch and resolves decisions needed for implementation. Complete missing design decisions through the spec stage before breaking down the affected work.

Cut the feature into small changes that each deliver an observable result through the relevant layers. Assign each task a stable positive integer and create `TASK-1.md`, `TASK-2.md`, and so on at the worktree root. On revision, allocate new IDs above the existing maximum. Preserve unrelated files, established IDs, and progress history.

Include the following in each task file.

- A title, the feature identity, and the spec criterion IDs it covers.
- The outcome to implement, boundaries of the change, and task-specific acceptance checks.
- Blocking task IDs, or an explicit empty dependency list. Add a blocker when this task needs another task's integrated result. Record shared edit areas separately so the coordinator can verify their interaction at landing.
- Current status (`ready`, `in progress`, `blocked`, or `done`), progress notes, and space for each attempt's branch, worktree, checks, and landed commit.

Verify that all spec criteria are covered, each dependency names an existing task, and the graph has no cycles. A task becomes ready when all its prerequisites have landed on the feature branch. When refining a breakdown, keep valid completion evidence. Reopen tasks whose outcomes changed and record why. Identify obsolete tasks as superseded with a pointer to the replacement or spec change, preserving their history and removing stale dependency edges. Hand the runnable tasks and their dependencies to the code stage.
