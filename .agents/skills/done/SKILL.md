---
name: done
description: Close a verified feature through architectural decision capture, topology-preserving rebase, local merge, and verified branch and worktree cleanup. Use for /done or the closeout stage of /based-code.
---

# Close the verified feature

An invocation of this stage, directly or through the full workflow, requests the local merge and closeout. Identify the feature, target, their checkouts, and the user's retention choices. Use native Git and the host's available session controls. Keep operations local. A remote update requires a separate request.

## Resume or prepare

Inspect `git worktree list --porcelain`, branch tips, status, and in-progress operations. Keep a small recovery record in the surviving target checkout's locally ignored scratch directory, keyed by this feature and worktree. Record the checkout identities, original and prepared tips, verification results, owned working-file paths, operation progress, and merge ID as they become known. Put the path in the current session. Read the record on retry. Confirm identities and ancestry from Git before acting on it.

If the prepared tip is already integrated, locate and verify its merge into the target, then resume restoration and cleanup. If preparation was interrupted, use the record, Git state, and checkpointed feature documents to finish that step. Never infer successful integration from missing files or an empty diff.

1. Confirm test passed for the current feature. Compare its recorded revision and evidence with the current tree, including uncommitted changes. Route behavioral changes and new findings through test. Checkpoint the spec and task evidence on the feature branch before removing it, so an interrupted closeout can retrieve it by commit ID. Record that ID.
2. Use the spec, task evidence, and implementation to identify lasting architectural decisions. Follow the repository's ADR convention, defaulting to `docs/adr/`. For each decision record its context, choice, reasons, and consequences. Update an existing record if appropriate. If there is no such decision, proceed.
3. Remove the root spec and the exact root task files identified as belonging to this feature, including superseded ones. Inspect ownership and preserve existing project documents and unrelated staging. Stage explicit changes, inspect the staged diff, and commit the finished feature and closeout changes. Record the resulting tip. Keep recovery evidence in the surviving checkout.

## Synchronize the hierarchy

Inventory affected local refs and registered worktrees. Identify ancestors shared by the feature stack, merge parents, and connected descendants whose parent commits will be rewritten. Keep the local target, unrelated refs, tags, and remote refs fixed. If the local target already is an ancestor and the graph needs no rewrite, proceed to validation.

- Establish that affected worktrees are idle. Record branch-to-worktree associations, original tips, and staged, unstaged, and untracked state before changing refs. Preserve obstructing ignored files separately. Stop for ambiguous ownership or an unrelated operation in progress.
- Create a self-contained `git bundle` of the affected named refs and local target in operation-owned scratch space. Check its heads against the recorded tips and verify/import it in an empty disposable repo before rewriting. For dirty affected checkouts, stash separately with untracked files included. Record each stash object ID and its originating checkout. Recheck live refs before the rewrite.
- Use `git rebase --rebase-merges --no-update-refs` with explicit boundaries and move the inventoried refs deliberately. For a stack, rewrite the parent first, then transplant each child's exclusive history with `--onto <new-parent> <old-parent>`. For a merge graph, map each shared ancestor once and preserve the merge parents. Record the old-to-new mapping. Coordinate occupied branches through their own idle worktrees or detach and reattach them deliberately. Preserve branch aliases and intentional empty commits. Inspect unexpected drops and conflicts before continuing.
- Verify the mapped parent relationships, shared ancestry, checkout associations, and feature changes. Restore each saved stash to its originating checkout with `git stash apply --index <object-id>`. Verify staged, unstaged, and untracked contents before dropping only that stash, checking its current selector against the saved object ID. Retain recovery material on partial failure.

## Verify, merge, and close

Rerun the relevant integrated checks against the rebased feature and checkpointed spec. If verification fails, recover the feature-owned spec and task files from the checkpoint, record the failing criteria, and resume make and test. Refresh the checkpoint and evidence on the next closeout.

1. After verification passes, record the prepared feature and target tips. Confirm recovery and ongoing sessions can survive removal of the feature checkout. Relocate associated sessions with the available host controls and verify the destination when needed. Perform removal operations from a surviving checkout.
2. Immediately before merging, recheck both refs, checkout identities, and active operations. If either tip moved, repeat preparation and validation for the current tips. Preserve unrelated target-checkout edits and their staging. From the target checkout, merge the verified feature with `git merge --no-ff <feature>`. Verify the merge parents against the recorded target and feature tips and confirm feature ancestry with `git merge-base --is-ancestor`. Record the merge ID in the surviving session and recovery record. Restore and verify any local edits preserved for the merge.
3. Check for uncommitted, untracked, ignored, or recovery material and remaining sessions or writers in the feature worktree. Preserve unrelated material and honor explicit retention requests. When safe, remove only that worktree using `git worktree remove <path>` and verify its absence from the registered worktrees. If it must remain for recovery, retain the branch too.
4. Recheck that the local feature ref matches the prepared tip, is integrated into the target, and has no checkout. Delete it with `git branch -d -- <feature>` and verify its absence. Respect a refusal. Keep operation-owned recovery artifacts until restoration and cleanup are verified, then remove them. Report target, merge ID, checks, and disposition of worktree and branch. If cleanup stopped after a successful merge, report the specific remaining step and retain the evidence needed to resume.
