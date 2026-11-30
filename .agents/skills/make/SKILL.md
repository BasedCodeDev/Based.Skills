---
name: make
description: Implement the feature's numbered worktree tasks, coordinating parallel workers and recording focused verification. Use for /make or to repair tasks reopened by feature review.
---

# Implement ready tasks

Read the root `SPEC.md`, its current `TASK-#.md` files, and the branch's actual changes. On resume, reconcile in-progress work with the files, commits, and any live workers. Reuse valid evidence for finished tasks. Skip superseded tasks.

1. Choose tasks with completed prerequisites. Prefer a separate sub-agent for each independent task when delegation is available. Give each worker its task file, relevant spec criteria, owned edit areas, and required checks. A shared worktree has a shared index. Keep staging, committing, and cross-task integration with the coordinator. Serialize overlapping changes and run tasks locally if delegation is unavailable.
2. Mark each assigned task in progress. Have the worker implement the behavior, run focused checks, and record changes, commands, outcomes, and any blocker in its own task file. Preserve other workers' edits. Surface newly discovered product decisions through spec.
3. Inspect the integrated diff and verify each task outcome in the shared checkout. Mark the task done only with evidence that applies to that code. Commit verified feature changes in coherent units on the feature branch, staging explicit paths and inspecting the staged diff. Preserve unrelated changes and staging.
4. Release tasks as their prerequisites finish. On a failure, record the remaining work, fix it, and rerun the relevant checks. If no task is runnable, distinguish a dependency error from a genuine blocker. Complete independent tasks before reporting a blocker.

Finish when every current task is integrated and has passing focused checks. Report any verification requiring a full-feature environment to the test stage.
