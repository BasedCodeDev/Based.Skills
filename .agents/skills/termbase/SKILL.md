---
name: termbase
description: Capture, clarify, or revise project-specific terminology in .aiproj/TERMBASE.md when a user defines a term, asks what it means, or uses competing names for a concept.
---

# Maintain the project termbase

Use the current worktree’s `.aiproj/TERMBASE.md` as shared, version-controlled vocabulary. For a terminology question, read the relevant entries and explain the distinction using the preferred names.

When a word could refer to two concepts, or a proposed definition conflicts with an existing entry, check the surrounding spec and code. If the intended meaning is still unclear, ask one question using a case where the interpretations produce different answers. During a spec interview, include it in the next applicable interview round. Leave the entry untouched while its meaning is open.

Record a settled term immediately. An explicit user definition is sufficient. On the first entry, create the directory if needed and start the file with `# TERMBASE`. Give each preferred term a Markdown heading and one or two sentences defining it in project language. Add an alias or a distinction when it helps someone choose the right word. For example:

## Feature worktree

The checkout where a feature’s spec, task breakdown, and integrated changes come together. A task worktree holds one assigned implementation task.

When the user revises a definition or preferred name, edit its existing entry and reconcile any directly affected term references. Preserve unrelated entries. Apply the vocabulary in conversation and project documents within the task’s scope. Renaming existing code or public APIs requires its own scope.
