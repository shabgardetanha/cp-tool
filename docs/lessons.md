# Lessons from the previous project
Source: agent-written survey, not re-verified. These are requirements for the spec.

## Checks
- Fail closed: a missing file, result or tool is a failure.
- Zero tests, or fewer tests than expected, is a failure.
- The test command is fixed; no test selection or deselection in CI.
- A bug fix has a test that fails on the old code.
- A test runs the real code, or states what it does not verify. Test doubles match real types.
- Exit codes are never swallowed, including in pipelines.
- Changes to tests or checks are shown separately to the reviewer.
- A review lists the files it covered; compare with the changed files.
- Nothing is done until it has been run for real once.

## Execution
- Call programs with argument lists, not shell strings. Resolve interpreters once.
- Project commands get a minimal environment: no GitHub or model tokens.
- Every run has a time limit that kills the whole process tree.
- Check free disk space before long runs.
- Never delete before the replacement is verified.
- Pin dependency versions.
- Each project declares where its tests run (OS and tools).
- Commands given to humans are literal, with one form only.

## Diagnosis
- Do not blame the environment without a control run that changes one factor.
- Reconcile with git and CI before any write.

## Model limits
- Small tasks and small diffs. Never load large documents whole.

## Do not build
Signing or attestation, waivers, tiers, a second record store, handoff or status
files, per-task reports, a provider abstraction. Human approval is the GitHub review.

## Keep it small
A feature or document that blocks no concrete failure is removed.
