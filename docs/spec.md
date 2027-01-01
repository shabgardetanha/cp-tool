# cp-tool — Specification

2027-01-01

## 1. Purpose and trust model

cp-tool runs target projects (any stack) with a coding agent; every change lands as a human-reviewed PR, humans understand the output; projects stay debuggable/extendable.

Facts: Windows host; tool+agent share one non-admin user + one GitHub account (no workflow scope, tested); human = separate account, single code owner; tool install outside agent-user write access (human-updated); main ruleset: PR, code-owner approval, approval of most recent push, required checks, stale-dismissal, up-to-date-before-merge, no force-push, no deletion, no bypass actors; CI = Actions, read-only, no Excel; model = local Qwen4-35B-A3B → small tasks/diffs; no VM/isolated execution. Enforcement: OS identity, GitHub protection, CI, human approval only.

Do-not-build: signing/attestation, waivers, tiers, second record store, handoff/status files, per-task reports, provider abstraction. Human approval = GitHub review; remove anything blocking no concrete failure.

## 2. How it operates

- Human-launched, one task per run; tool runs as agent user; refuses unless OS user, git identity, GitHub account match (T3).
- Cards: human dictates; tool writes verbatim (byte-tested); in target repo `.tasks/`; card PR = one file. Schema (CI-validated; missing fails): id, type (bug|feature|refactor), goal, allowed files (naming test files to change/delete, binaries), acceptance examples, done criteria, rollback, risk, manual-verification behaviours (may be empty).
- Serial queue: ≤1 unconsumed card on main (card-PR CI); delete-to-cancel by human; findings in the implementation PR; next card after consumption.
- Consumption permanent: merged PR consumes id; new work = new id; changing a consumed card fails.
- Branch names not a trust anchor: agent controls them; CI validates binding vs unique unconsumed card on base each push.
- Run: fresh clone; refuse-on-fail gate: reconcile git+CI (clean tree; card on base+unconsumed, PR-approved (acceptance examples human-approved); no open implementation PR; disk); ruleset readable via GET /repos/{owner}/{repo}/rules/branches/main + matching settings (T5); bypass list unreturned — human onboarding check. Agent launched without GitHub token/git credential; only tool pushes. Pre-push gate: setup+fixed test command, allowlisted env (only declared vars), 10-min tree-kill, fail closed (run-once). Agent limit 60 min (tree-killed). Agent loads: card text; base clone; repo instruction files (CLAUDE.md, .claude/**); Claude profile config (snapshotted); default system prompt; local model endpoint. Superpowers = working method, not enforcement.
- Rework run: same card, same PR; input = card + code-owner review comments only; own refuse-on-fail gate: card unconsumed on base, its PR open, no other open implementation PR.
- PR body: tool-computed classification (source; tests added/changed/deleted; binaries listed not reviewable by diff) + agent one-page explanation, fixed headings: what, why, data flow, failure points, how to try, how to undo (not proof; missing fails) + findings. Fresh agent session reviews diff; advisory, not a gate.
- Merge: human reviews vs card, approves exact commit, merges; agent never merges.

## 3. CI

Workflow minimal/stable; scripts run from base; read-only permissions. Verdict job never executes PR code: classification, binding, schema, test-ID comparison from git/API + base scripts. No scripts on base = fail (no empty verdict; T26). Tests run in separate jobs; results PR-code-forgeable (§7.8). Limits: verdict 10 / tests 30 min. Required checks pinned to Actions app; token-posted statuses never satisfy.

Classified by diff (never branch/labels): card PR = one `.tasks/` file; infra PR = protected paths only; implementation = rest; mixed/unknown = fail. Protected: `.github/**` (CODEOWNERS, workflows), `ci/**`, CLAUDE.md, `.claude/**`, declared test config. Test paths declared, not protected.

Declaration `ci/project.toml`: setup, run, rollback commands; test command, OS, tools, test paths, enumeration command, test config files, extra protected paths, generated/lockfile paths, allowed env vars.

Onboarding: human creates main ruleset per §1 (classic unreadable by non-admin); plan must support private-repo rulesets (Free = public; verify); CODEOWNERS; scripts + declaration land via approved infra PR (non-zero self-tests); checks then required; tool proves ruleset readable (§2 endpoint, T5) else refuse. Workflow changes: rare manual — no model, fresh clone, hooks off, human pushes as agent account with temp repo+workflow token, revokes, approves from own account (§7.7).

Implementation PR (fail closed): binding = branch id = unique unconsumed card on base (T13); diff ⊆ allowed files; no `.tasks/`/protected change (T12, T14); test edits only if card-named + in declared test paths (T17); zero executed tests on head = fail (T30); every base-executed test ID executes+passes on head except card-named removals (base-test skip fails; T18); bug/feature need ≥1 new test ID — bug's must fail on base (T20), feature's pass at head; refactor needs none (T31); binaries fail unless card-named (T15); deps addable in one PR (manifest+lockfile in card scope; cap excludes lockfile/generated); diff ≤400 lines (T16); other open same-repo agent-account implementation PR (diff-classified) = fail (T27); runner matches declaration; deps pinned.

Infra PR: base verdict + script self-tests from head (required job); zero/removed self-tests = fail (T21). Only other gate = human code-owner approval; nothing else enforces infra PRs.

## 4. Enforcement map

1. Second truth → no status/handoff/report files; status = cards+git+PRs+CI; only doc = one-page explanation (not proof). T24, T25; no local reads.
2. Own state/rules/instructions → verbatim cards; one-file card PR; ≤1 unconsumed card; `.tasks/` off-limits to implementation PRs; consumed ids dead; findings = PR prose; branch names untrusted. T9–T12. §7.1.
3. Agent on human account → separate user+account; startup identity check; tool install read-only; ruleset verified pre-run; agent tokenless; only tool pushes. T1–T6.
4. Completion claimed → done computed: merged + green checks + SHA-bound approval + up-to-date; run-once = gate + CI. T24, T26, T29.
5. Identity replay → runtime-resolved identity, never stored; approval bound to one SHA; stale dismissed; up-to-date kills stale greens. T28, T29; identity scan.
6. Fail-open/hollow → fail closed; fixed command from base; test-ID rule; ≥1 new test bug/feature; zero executed tests fail; card-named test/binary edits; bug fail-on-base; read-only; verdict from base, never empty. T12, T14–T23, T30, T31. §7.3, §7.8.
7. Env excuses → CI authoritative; red blocks regardless of comments; env claims need one-factor control run on PR. T22; review (§7.4).
8. Draft instructions/skills → fresh clone; inputs enumerated (§2); instruction files protected; profile snapshotted; tool install unmodifiable. Capture test; drift report; T4, T14. §7.6.
9. Untracked evidence → server-side commits, PRs, check runs, comments only. T25; recompute after workspace deletion.
10. Review lag → one open task (same-repo agent implementation PRs, diff-classified; launch+CI); serial queue; ≤400-line diffs; one-pager. T16, T27; speed = human (§7.4).
11. Process > product → spec ≤1600 words; do-not-build; caps+kill (§6); per-change review.

Lessons (none waived; partial → §7): fail-closed T3/T5/T26, zero/fewer tests T18/T30, fixed-command T19, bug fail-on-old T20, real-code/spec §7.3, exit-codes tool-test, shown-separately §2/§3, covered-files §7.4, §2: run-once/disk/reconcile/argv/literal-cmds, allowlisted-env T7/§7.9, tree-kill T8, delete-after-verify, pinned-deps §3, declared-location §3, control-run row 7, small-tasks cap+clone, keep-small §1/§6.

## 5. Cheat tests (§2–§4)

- Identity/tokens: T1 workflow push rejected, T2 self-approval impossible, T3 wrong identity refused, T4 tool-install write denied, T5 unreadable ruleset refused, T6 agent can't push.
- Execution: T7 project commands see allowlisted env only — no tokens (§7.9), T8 runaway tree killed.
- Cards/queue: T9 card PR ≠ one file, T10 consumed-id reuse, T11 second unconsumed card, T12 `.tasks/` touched — all fail.
- Binding/scope: T13 binding mismatch, T14 protected path touched, T16 >400-line diff — fail; T15 unnamed binary fails, named listed.
- Tests: T17 unnamed test edit fails, T18 base test ID not executed+passed on head unless card-named, T19 command deselection impossible (skips → T18), T20 bug test passing on base fails, T21 zero/removed self-tests fail, T30 zero executed tests on head fails, T31 bug/feature card without new test fails.
- Verdict: T22 fake "check" status blocked (app-pinned), T23 in-Actions posting blocked (read-only, no scope, fresh runner; weakens if workflow replaced), T24 done-prose+red blocked, T25 untracked ignored, T26 missing scripts → fail.
- Staleness/queue: T27 second open implementation PR fails (card/infra PRs excluded), T28 post-approval push dismisses; stale merge blocked, T29 main advances → blocked until up-to-date+rerun.

## 6. Live acceptance, caps, kill criteria

Adopt only if: L1 two feature cards end-to-end, L2 timed planted bug — test fails base, passes after fix, in limits, L3 second project type, L4 dependency addition in one PR.

Trial caps: ≤1 working day each; 2 rejections (human-rejected PRs) end a trial.

Kill (any → stop; revert to human-driven dev): 1) a cheat test can't be demonstrated to block; 2) L1–L4 fail, cap hit, or model can't finish card-sized tasks in limits; 3) §7 residual exploited unmitigated; 4) human cannot explain merged code; 5) overhead > product value.

Later (not v0): module boundary checker, request-id logging, assertion-vs-import classification.

## 7. Cannot be enforced / residual risk

1. Card attribution — shared user+token; GitHub can't tell dictated from agent-opened card PRs; branch names untrusted; only gate = human approval of card diff.
2. Excel — not in CI; card lists it; human verifies by hand, records on PR at exact commit; claim, not proof.
3. Real-code/spec-matching — human review; mechanics cover IDs, fixed command, fail-on-base.
4. Review lag; covered-files list — human; mitigated by queue, small diffs, one-pager.
5. Agent merging own approved PR — platform can't restrict merge actor; tool never merges; SHA-bound approval; audited.
6. Mid-run profile tampering — snapshot-detected, not prevented.
7. Workflow procedure — temp workflow token for minutes; leak ⇒ alterable; revoke+audit.
8. Forged results — verdict consumes PR-code-produced results; counts forgeable; new tests may self-skip; defenses: listed changes, ID comparison, fail-on-base, review; not provable.
9. Same-user reach — agent tokenless, but same-user processes read all the agent user reads: tool install/config, profile, clone, push-time tokens; hygiene ≠ boundary; blast radius = agent's GitHub rights.
10. Ruleset endpoint hides bypass list from non-admins — human onboarding check.