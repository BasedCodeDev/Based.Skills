---
name: spec
description: Define a single feature in its worktree through structured design rounds. Use for /spec or to create or refine the feature's root SPEC.md.
---

# Specify the feature

Identify the Git worktree root, feature branch, and intended local merge target. For a new feature, start in a clean, dedicated feature worktree. Inspect existing files, conventions, relevant tests, and architectural decisions before asking design questions. For ongoing work, read the root `SPEC.md` and numbered tasks first. Preserve another feature's spec or a same-named project document and resolve the ownership conflict before writing.

Create or update exactly one `SPEC.md` at the worktree root. Identify the feature, branch, and target there. Record what is already agreed, including the user problem, scope, intended behavior, design choices with reasons, and observable acceptance criteria. Give criteria stable identifiers so tasks can cite them. Distinguish settled decisions from open questions.

Use numbered Markdown rounds without emojis. Ask only questions whose prerequisites are settled. For each, give the decision, your recommended answer, and the consequence of choosing it. Group independent decisions. Wait when the next design choice depends on the user's answer. After each answer round, immediately update the spec before asking more. A fully specified request can skip the interview.

Finish when the criteria can be verified and no open decision blocks implementation. Mark the spec ready for task breakdown. On revision, keep identifiers stable and flag affected tasks and verification evidence for reconsideration. Keep all planning and handoffs in the local worktree.
