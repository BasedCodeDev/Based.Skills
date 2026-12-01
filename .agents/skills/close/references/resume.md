# Resume a closeout

From the surviving checkout, read the feature’s recovery record and inspect the current refs, registrations, and any active Git operation. Use the recorded checkout identities, owned paths, and original and prepared tips to identify this attempt.

- **Merge recorded.** Confirm the recorded commit is on the target’s first-parent history. Apply the parent and tree checks in [Verify and merge](../SKILL.md#verify-and-merge) against the saved tips.
- **Merge ID missing.** Search `git log --first-parent --merges --format='%H %P' <target>` for the exact recorded pair of parents in order. Verify its tree with the same check and save the recovered merge ID. This also works after the target advances.
- **Historical fast-forward.** For an older closeout with a confirmed fast-forward, verify the recorded feature tip is in the target’s ancestry. Report the historical fast-forward in place of a merge ID and preserve its history. For an integrated feature whose method or ownership is unclear, retain the recovery evidence and report the ambiguity.
- **Merge pending.** Reconcile any interrupted rebase, saved stashes, and the local spec and tasks with Git state before resuming the unfinished preparation or verification step. Keep the original records available through verification. If they are missing, recover them only from a verified local copy for this feature or stop and report the missing evidence.

After confirming integration, finish outstanding restoration and [worktree and branch removal](../SKILL.md#remove-the-worktree-and-branch) against that integration. Verify any recorded working file copies and retain them until cleanup is verified. If the feature checkout still exists and its removal is pending, make or refresh the verified copies before removing it. Check the path, registration, and branch independently so a retry can finish even if the directory or ref was already removed. Preserve any path or ref reused by different work.
