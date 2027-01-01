# Root causes from the previous project (Delta-CP)

Source: summaries and agent-written reports. Not independently verified in code.

## Core failure
Whenever state became uncertain, a hand-written document was added instead of
an automatic check. State that should be computed or enforced was only described.

## Observed problems
1. Handoff and report files became a second source of truth, were rewritten many
   times, grew large and drifted from the repository.
2. The party being constrained wrote its own state, rules and next instruction.
3. The agent ran on the human's account, so human approval could not be proven.
4. Completion was claimed and later refuted.
5. Identity values were hardcoded; approvals could be repeated or overwritten.
6. Checks failed open, used denylists, or tests were hollow or did not match the spec.
7. Failing tests were dismissed as environmental.
8. Draft instructions were executed; disabled skills were used without a decision.
9. Evidence lived in untracked or temporary files and was lost.
10. Review lagged far behind the work.
11. Process grew faster than the product.

## Rules for the new tool
- Status is computed from task cards, git and CI. No stored status or handoff files.
- Untracked files are never evidence.
- One open task. New findings go to a backlog.
- A task card states goal, allowed files, acceptance examples, done criteria,
  rollback and risk.
- The agent cannot merge its own work or change CI, checks or approved tests.
- Missing or failed checks mean reject. Approval is bound to one commit.
- Every PR has a one-page explanation for humans. It is not proof.
- A bug starts with a failing test.
- Remove any feature that does not block a concrete failure.
