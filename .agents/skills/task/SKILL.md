---
name: task
description: Turn a worktree's feature SCOPE.md into numbered, independently verifiable task files in dependency order. Use for /task or to reconcile existing tasks with a revised scope document.
---

# Break down the feature

Resolve the scope document using the [working file convention](../design/references/working-files.md), then read it and the numbered tasks. Confirm the scope document describes this branch and resolves decisions needed for implementation. Complete missing design decisions through the design stage before breaking down the affected work.

Use the preferred terms in the worktree’s `.aiproj/TERMBASE.md` when present. Return material terminology conflicts to the design interview.

Cut the feature into small changes that each deliver an observable result through the relevant layers.

## Name task files

For each new task, create a file in `.aiproj/work/` named `TASK-<number>-<description>.md`, such as `TASK-3-export-csv.md`. Use a stable positive integer and a short description of the outcome, usually two or three lowercase words joined by hyphens.

Read both descriptive filenames and existing `TASK-<number>.md` files. Use the number as the task ID for dependencies and progress tracking. Allocate new IDs above the highest ID across both formats, including superseded tasks. If two files claim the same ID, resolve the collision before using either one. Preserve existing filenames, IDs, and progress history on revision.

Include the following in each task file.

- A title, the feature identity, and the scope document criterion IDs it covers.
- The outcome to implement, boundaries of the change, and task-specific acceptance checks.
- Blocking task IDs, or an explicit empty dependency list. Add a blocker when this task needs another task's integrated result. Record shared edit areas separately so the coordinator can verify their interaction at landing.
- Current status (`ready`, `in progress`, `blocked`, or `done`), progress notes, and space for each attempt's branch, worktree, checks, and landed commit.

Verify that all scope document criteria are covered, each dependency names an existing task, and the graph has no cycles. A task becomes ready when all its prerequisites have landed on the feature branch. When refining a breakdown, keep valid completion evidence. Reopen tasks whose outcomes changed and record why. Identify obsolete tasks as superseded with a pointer to the replacement or scope document change, preserving their history and removing stale dependency edges. Hand the runnable tasks and their dependencies to the code stage.
