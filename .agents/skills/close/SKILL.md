---
name: close
description: Close a verified feature with a local merge commit, then remove the merged feature worktree and branch. Use for $based:close or the closeout stage of /based-code.
---

# Close the verified feature

Invoking close requests a local rebase, one feature merge commit on the target, and removal of the merged feature worktree and local branch. Honor explicit retention requests. A remote update requires a separate request.

## Prepare the feature

1. Identify the feature and target refs, the absolute feature worktree path, and the surviving target checkout. Inspect status, active operations, and `git worktree list --porcelain`. For an interrupted closeout or an already integrated feature, follow [resume a closeout](references/resume.md) before changing anything.
2. Keep a recovery record keyed by feature and path in locally ignored scratch space in the surviving checkout. Record its location in the session. Record checkout identities, owned workflow files, checkpoints, checks, and restoration and cleanup progress as they become known.
3. Account for task checkout cleanup and confirm test passed for the current feature. Compare the reviewed revision with the current tree, including uncommitted changes. Send behavioral changes or new findings through verification. Checkpoint the spec and task evidence on the feature branch and save its commit ID.
4. For each lasting architectural decision, record its context, choice, reasons, and consequences using the repository’s ADR convention, defaulting to `docs/adr/`. Remove the feature-owned root spec and its numbered tasks, including superseded tasks. Preserve unrelated documents and staging. Inspect and commit the explicit closeout changes and record the resulting feature tip.

## Verify and merge

1. Check the feature hierarchy against the local target. If the target is already an ancestor and the graph needs no rewrite, proceed to verification. If history needs rewriting, follow [synchronize the hierarchy](references/rebase.md) before continuing.
2. Rerun integrated checks on the prepared feature against the checkpointed spec. On failure, recover the feature documents from the checkpoint, reopen failing tasks, and route them through code and test. Refresh the checkpoint and checks on the next closeout.
3. Save the verified feature tip, previous target tip, checks, and intended merge mode (`--no-ff`) in the recovery record. Relocate associated sessions to the surviving checkout as needed, verify the destination, and preserve unrelated target edits and staging. From the target checkout, recheck identities, both tips, a clean index, and operation state. If either tip moved, repeat preparation and validation. Require the saved target tip to be a strict ancestor of the verified feature tip.
4. Run `git merge --no-ff -m "Merge feature <feature-name>" <verified-feature-tip>`. Verify the new target HEAD with `git show -s --format=%P <merge>`. Its full parent list must equal the previous target tip followed by the verified feature tip. Compare `<merge>^{tree}` with `<verified-feature-tip>^{tree}` for equality. On verification failure, retain both checkouts, refs, and recovery evidence for diagnosis. On success, record the merge ID in the recovery record and session, restore and verify preserved edits, and continue directly to cleanup in this invocation.

## Remove the worktree and branch

1. Apply explicit retention requests first. Keeping the worktree also keeps its branch. Keeping only the branch still requires worktree removal. From the surviving target checkout, confirm the recorded path identifies the intended linked feature worktree and its branch is still at the verified tip. Check for active writers, associated sessions, staged, unstaged, untracked, and ignored files, and needed recovery material. Resolve recoverable blockers, preserve unrelated work, and verify any relocation before proceeding.
2. Run `git worktree remove <feature-worktree-path>`. Verify **both** that the exact path has disappeared from the filesystem and that it has no entry in `git worktree list --porcelain`. On retry, checked absence satisfies this step. If the path or registration remains unexpectedly, retain the branch and investigate.
3. Once removal is verified, recheck that the local feature branch still points to the verified tip, is an ancestor of the target, and has no remaining checkout. Run `git branch -d -- <feature>` and verify the ref is absent. Respect a Git refusal.
4. Report the target, verified merge ID, checks, and worktree and branch disposition. Closeout is complete when restoration is verified and the directory, registration, and branch are gone, except for resources the user explicitly requested to keep. Only then retire operation-owned recovery material. If a verified merge has outstanding cleanup, report **merged, cleanup incomplete** with the feature path, blocker, and remaining step. Keep the recovery record for retry.
