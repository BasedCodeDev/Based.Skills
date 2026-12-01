# Feature working files

Each feature worktree keeps its authoritative spec and numbered tasks in `.aiproj/work/`, relative to its own Git worktree root. Use that directory for discovery. Leave root-level specs and tasks alone, including when no working spec exists. A task worktree holds copies of the feature spec and only its assigned task.

## Prepare the directory

Before using the directory in a feature or task checkout:

1. From the verified worktree root, check that `.aiproj` and `.aiproj/work` are directories or absent. Reject symlinks in the path, unexpected ownership, and tracked paths at or under `.aiproj/work` reported by `git ls-files -- .aiproj/work`. Verify existing working files are regular files belonging to this feature or task attempt before writing.
2. Check effective exclusion with `git check-ignore -q -- .aiproj/work/` and check each working path before writing or copying it. If needed, use `git rev-parse --path-format=absolute --git-path info/exclude` to locate the shared repository-local exclude file and append the anchored rule `/.aiproj/work/` once, preserving existing entries. Recheck exclusion from each checkout. If a tracked collision or a conflicting rule prevents safe use, report it and preserve the files and existing rules.

## Keep commits and recovery separate

Stage explicit implementation or lasting project changes. Before committing, inspect the proposed diff and require `git diff --cached --name-only -- .aiproj/work` to be empty. Before rebasing or integrating, check the revisions involved for changes that could introduce tracked working paths. Stop on a collision and keep the local records available. Preserve unrelated staging throughout.

Record planning, handoff, verification, and recovery updates on disk. A task landing and a feature merge use the verified implementation revisions. Keep operation recovery records in the checkout and location specified by the owning stage.
