---
name: verify-task
description: Independently verifies completed work against pre-implementation acceptance criteria and reports observable evidence. Use when asked to verify a completed subtask or when an implementation workflow requires an independent verification gate.
---

# Verify Task

## Quick start

Example: `Verify subtask 2 against its agreed criteria, using <base-sha> and <candidate-sha>.`

- Accept the original request, original acceptance criteria, relevant implementation subtasks, base commit SHA, and candidate commit SHA. Use the agreed validation checks when supplied.
- For a subtask, apply its pre-implementation criteria. For a full task, apply the original task criteria to the combined changes.
- When orchestrating verification, delegate to a fresh subagent and instruct it to load `verify-task`. When already delegated as the verifier, run the checks yourself. Never use the implementation agent as verifier. Use runtime-enforced read-only repository access when available.
- For standalone verification of explicitly scoped uncommitted work, record `HEAD` and identify the snapshot with fingerprints of the scoped staged, unstaged, and untracked content. The snapshot cannot authorize a push.

## Workflow

1. Read the applicable repository instructions. Identify and confirm what you will verify:
   - Resolve and record the full base and candidate SHAs with `git rev-parse --verify "BASE_SHA^{commit}"` and `git rev-parse --verify "CANDIDATE_SHA^{commit}"`. For a committed candidate, inspect its changes with `git diff "BASE_SHA" "CANDIDATE_SHA" --`, using the resolved SHAs.
   - Check the checkout's commit with `git rev-parse --verify "HEAD^{commit}"`. Inspect staged, unstaged, and untracked changes with `git status --porcelain=v1 --untracked-files=all`. A matching `HEAD` alone does not establish that checks use the candidate.
   - Confirm executable checks use the specified candidate or standalone snapshot. If it changes during verification, discard the affected evidence. If unrelated working-tree changes can affect results, isolate the checks without changing the checkout or report a blocker.
2. Verify each criterion using the cheapest reliable check. Prefer deterministic, executable checks through normal entry points. Use relevant existing tests, local API requests, browser interactions, command-line tools, or temporary probes. Treat builder summaries and prior test results as claims. Run the checks needed to support your own verdict.
3. Exercise relevant negative cases and boundaries. Run required validation and relevant regression checks. Look for tests removed, weakened, skipped, or mocked in ways that hide incorrect behavior. Independently check the affected behavior if test coverage is unreliable.
4. Report observed failures separately from suspected risks. Keep the scope tied to the request, subtasks, and affected behavior.

## Result

For each applicable acceptance criterion, report:

- `PASS`: Sufficient evidence shows the criterion is met.
- `FAIL`: Observed behavior violates the criterion.
- `UNVERIFIED`: Evidence is insufficient to decide.

Return one overall verdict, in this order of precedence:

- `FAIL`: A required criterion or validation check failed, or a blocking regression was confirmed.
- `BLOCKED`: No blocking failure was confirmed, but a required criterion or check could not be verified.
- `PASS`: All required criteria and checks passed, and no blocking regression was found.

When a check cannot run because the environment is unavailable, report the missing evidence as a blocker unless the unavailable behavior itself violates a requirement.

Lead with the overall verdict and the exact candidate SHA or standalone snapshot checked. List each criterion with its status and evidence. Record the commands and other checks executed and their results. For confirmed failures, give expected behavior, actual behavior, and reproduction steps. List unverified behavior and blockers separately. Return the report to the coordinator when delegated.

## Guardrails

- Do not rewrite acceptance criteria or infer missing criteria from the implementation. Report missing or ambiguous requirements when they block verification.
- Do not fix findings, edit tracked files, change application code or repository tests, or create branches, worktrees, commits, or pull requests.
- Use only local or disposable test data and environments. Do not modify production or shared external systems. Clean up temporary probes, generated artifacts, and test data you create.
- Do not report unexecuted checks as passing or use insufficient evidence to justify `PASS`.
