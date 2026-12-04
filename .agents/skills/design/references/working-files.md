# Feature working files

Each feature worktree keeps its authoritative `SCOPE.md` and numbered tasks in `.aiproj/work/`, relative to its own Git worktree root. Use only that directory for discovery. Leave root-level specs, scope documents, and tasks alone. A task worktree holds a copy of the scope document and only its assigned task.

## Find and migrate the scope document

1. Check for both `.aiproj/work/SCOPE.md` and `.aiproj/work/SPEC.md`. If both names exist, preserve both, report the conflict, and stop until the authoritative file is established. Treat symlinks, including dangling ones, and non-regular files at either path as collisions. If only `SCOPE.md` exists, use it. If neither exists, the feature has no working scope document. The design skill creates `SCOPE.md` for new work after preparing the directory.
2. If only the legacy `SPEC.md` exists, read it as the scope document. On the first writable feature-stage invocation, perform the directory, ownership, and exclusion checks below for both paths. Confirm that no writer is using the old path. Rename the file in place without overwriting the destination and verify that only `SCOPE.md` remains and its contents are identical. This preserves recorded approval, pending rounds, and criterion IDs. Apply the usual approval rules to the document's contents.
3. Name new worker copies `SCOPE.md`. Resume existing worker assignments and closeouts from their recorded, verified paths. Keep those copies and recovery records under their recorded names.

## Prepare the directory

Before using the directory in a feature or task checkout:

1. From the verified worktree root, check that `.aiproj` and `.aiproj/work` are directories or absent. Reject symlinks in the path, unexpected ownership, and tracked paths at or under `.aiproj/work` reported by `git ls-files -- .aiproj/work`. Verify existing working files are regular files belonging to this feature or task attempt before writing.
2. Check effective exclusion with `git check-ignore -q -- .aiproj/work/` and check each working path before writing or copying it. If needed, use `git rev-parse --path-format=absolute --git-path info/exclude` to locate the shared repository-local exclude file and append the anchored rule `/.aiproj/work/` once, preserving existing entries. Recheck exclusion from each checkout. If a tracked collision or a conflicting rule prevents safe use, report it and preserve the files and existing rules.

## Keep commits and recovery separate

Stage explicit implementation or lasting project changes. Before committing, inspect the proposed diff and require `git diff --cached --name-only -- .aiproj/work` to be empty. Before rebasing or integrating, check the revisions involved for changes that could introduce tracked working paths. Stop on a collision and keep the local records available. Preserve unrelated staging throughout.

Record planning, handoff, verification, and recovery updates on disk. A task landing and a feature merge use the verified implementation revisions. Keep operation recovery records in the checkout and location specified by the owning stage.
