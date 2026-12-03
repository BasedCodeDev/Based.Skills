---
name: scope
description: Define a feature’s scope, design, and acceptance criteria through dependency-ordered interview rounds. Save the agreed design in .aiproj/work/SCOPE.md. Use for /scope or to refine an existing feature scope.
---
# Scope the feature

Identify the worktree root, feature branch, and local merge target. Start a new feature in a clean, dedicated worktree. Resolve the scope document using the [working file convention](references/working-files.md). On resume, read that document and the numbered tasks first.

Keep one `SCOPE.md` in `.aiproj/work/`. Record the feature, branch, target, user problem, scope, design decisions and reasons, and observable acceptance criteria with stable IDs. Keep unresolved questions distinct from agreed behavior. Update the scope document as decisions are made.

Use [termbase](../termbase/SKILL.md) to reuse existing vocabulary and capture terms settled in the interview. Commit settled termbase changes on the feature branch before handoff so task worktrees inherit them. Keep pending terminology questions in the interview round alongside other open design decisions.

## Choose the questions

Map the decisions that could change what gets built or how the user will know it works. For each open choice, identify the earlier answer or missing fact it depends on. When a requirement sounds settled, try a concrete case where two reasonable interpretations produce different outcomes. Ask about that case if the distinction matters.

Inspect the code, tests, and existing decisions to resolve factual questions. For an independent investigation that takes time, delegate a focused lookup to a fresh-context sub-agent when available. Ask the user about other ready decisions while that lookup runs. Only questions that depend on its result need to wait.

In each round, ask **every open decision that can be answered now**. Group two questions only when every plausible answer to either question leaves the other meaningful and substantially unchanged. If the answer could eliminate or substantially change another question, hold the dependent question for a later round.

## Format each round

Send the round directly as Markdown without a code fence or emojis. Start with a bold line in the form **Round N — Topic**, followed by a blank line and a two-column table headed **Decision** and **Recommendation**. Use the table even for a single question.

Give each ready decision one row. Begin the decision cell with its bold, stable question ID and ask a question for which “yes” accepts your recommendation. Begin the recommendation cell with **Yes.** and give a brief practical reason. After the table, leave a blank line and give the reply instruction once. Number rounds from 1. Before presenting a round, save its bold round title and complete Markdown table under **Pending round** in `.aiproj/work/SCOPE.md`. Send that saved text verbatim, including every question ID, decision, and recommendation.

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

Wait for a reply. On resume, read the pending round from the resolved scope document and use its exact rows to interpret the reply. If the user needs to see the round again, show the saved text. For an older scope document containing only IDs, recover the exact table from the conversation or present a newly saved round and wait for a fresh reply. Apply explicit choices, questions, and deferrals first. Accept the recommendation for each omitted row that still applies within the agreed scope. Keep questioned, deferred, or ambiguous decisions open under their original IDs. Present proposed scope expansions separately for explicit agreement.

Record explicit decisions, accepted defaults, and still-open IDs in `SCOPE.md` with the affected acceptance criteria. In that same update, retire the answered round before saving the next pending table. Recompute dependencies, drop obsolete questions, and assign fresh IDs to newly relevant choices. Include the accepted defaults in the final design summary.

When every material choice is settled and the criteria can be checked, save the agreed scope, design, and acceptance criteria in `SCOPE.md`, mark it as awaiting design approval, and present that summary to the user for confirmation. Accepting the last interview round moves the scope document to this review. On resume, interpret the user's confirmation against the saved design. Incorporate corrections and reopen any affected choices.

After the user explicitly approves the complete design, record the approval in `SCOPE.md` and mark it ready for task breakdown. A complete design that the user has already explicitly approved can go straight to this handoff. If scope or acceptance criteria materially change, return the scope document to review while retaining criterion IDs and flagging affected tasks and verification evidence.
