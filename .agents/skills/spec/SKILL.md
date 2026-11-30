---
name: spec
description: Define one worktree feature through dependency-ordered interview rounds and save the agreed design in the root SPEC.md. Use for /spec or to refine an existing feature spec.
---
# Specify the feature

Identify the worktree root, feature branch, and local merge target. Start a new feature in a clean, dedicated worktree. On resume, read its root `SPEC.md` and numbered tasks first. Resolve any collision with an existing project document before writing.

Keep one `SPEC.md` at the root. Record the feature, branch, target, user problem, scope, design decisions and reasons, and observable acceptance criteria with stable IDs. Keep unresolved questions distinct from agreed behavior. Update the spec as decisions are made.

## Choose the questions

Map the decisions that could change what gets built or how the user will know it works. For each open choice, identify the earlier answer or missing fact it depends on. When a requirement sounds settled, try a concrete case where two reasonable interpretations produce different outcomes. Ask about that case if the distinction matters.

Inspect the code, tests, and existing decisions to resolve factual questions. For an independent investigation that takes time, delegate a focused lookup to a fresh-context sub-agent when available. Ask the user about other ready decisions while that lookup runs. Only questions that depend on its result need to wait.

In each round, ask **every open decision that can be answered now**. Group two questions only when every plausible answer to either question leaves the other meaningful and substantially unchanged. If the answer could eliminate or substantially change another question, hold the dependent question for a later round.

## Format each round

Send the round directly as Markdown without a code fence or emojis. Start with a bold line in the form **Round N — Topic**, followed by a blank line and a two-column table headed **Decision** and **Recommendation**. Use the table even for a single question.

Give each ready decision one row. Begin the decision cell with its bold, stable question ID and ask a question for which “yes” accepts your recommendation. Begin the recommendation cell with **Yes.** and give a brief practical reason. After the table, leave a blank line and give the reply instruction once. Number rounds from 1 and record the round number and open question IDs in the spec so the interview can resume.

**Round 1 — CSV exports**

| Decision | Recommendation |
|---|---|
| **Q1.** Should the CSV respect active filters? | **Yes.** Someone viewing overdue invoices can export exactly that set. |
| **Q2.** Should exports run only on demand in this release? | **Yes.** The billing team can export when needed while we defer scheduling. |

Reply with any changes or questions. I’ll accept the other in-scope recommendations. Say “continue” to accept the whole round.

For the CSV round above:

- “Q2 — include scheduling” accepts filtered exports by default and explicitly adds scheduling. Ask the newly relevant scheduling questions next.
- “Hold Q2” accepts filtered exports by default and leaves Q2 open under its original ID.
- “Continue” accepts filtered, on-demand exports. Drop the scheduling questions.

## Process answers and close

Wait for a reply to the round. If the interview is interrupted first, resume with that round pending. When the user replies, apply their explicit choices, questions, and deferrals first. Accept the recommendation for each omitted row that still applies within the agreed scope. Keep questioned, deferred, or ambiguous decisions open under their original IDs. Present proposed scope expansions separately for explicit agreement.

Save explicit decisions and accepted defaults in `SPEC.md` and update the affected acceptance criteria **before presenting another round**. Recompute dependencies, drop obsolete questions, and assign fresh IDs to newly relevant choices. Include the accepted defaults in the final design summary.

When every material choice is settled and the criteria can be checked, summarize the agreed behavior and ask the user to confirm that it captures their intent. Incorporate corrections and reopen any affected choices. Mark the spec ready for task breakdown once confirmed. An explicitly approved, fully specified design can go straight to handoff. On later revision, retain criterion IDs and flag tasks or verification evidence affected by the change.
