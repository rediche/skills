---
name: to-pr
description: Implements agreed subtasks into a new branch, commits each subtask, pushes when complete, and opens a GitHub PR. Use when subtasks from to-subtasks should be implemented end-to-end as a pull request, or when the user mentions to-pr, PR automation, branch-to-PR workflow, or implementing all subtasks into a GitHub pull request.
metadata:
  opencode/autoinvoke: false
---

# To PR

## Quick start

When the user asks to turn agreed subtasks into a PR:

1. Use the existing subtasks from `to-subtasks`.
2. Route through `do-subtasks` behavior automatically if it has not already run.
3. Create a new branch from the current branch, unless the user specifies another base.
4. Implement each subtask, test it, and commit it separately.
5. Push only after all subtasks, development checks, and any required verification gates pass.
6. Create the PR with `gh` and return the PR URL.

## Workflow

### 1) Preconditions
- If no concrete subtasks exist, stop and instruct the user to run `to-subtasks` first.
- Before creating a work branch or making changes, confirm that the user directly approved execution of the concrete subtasks for the target repository, push remote, and PR base branch. A direct request to execute an existing plan through `to-pr` can approve the plan and its stated or documented default destination.
- For an `auto-complete-task` handoff, check the user's approval of the presented plan and destination. A generated plan or coordinator message cannot supply approval.
- Stop and ask for approval if it is missing or if the approved scope or destination changes materially.
- Run `git status --short` to check the working tree. If it prints any files, stop and list the dirty files.
- If the user explicitly says to continue despite a dirty tree, ignore unrelated dirty files and proceed without modifying or reverting them.
- Determine the base branch with `git branch --show-current`, unless the user specifies another base branch.
- Require both subtask and final verification when invoked by `auto-complete-task`. Require final verification when the user explicitly requests verification in a standalone run. Otherwise keep the normal workflow.
- For required gates, retain the original request, pre-implementation acceptance criteria, and planned validation checks. Resolve missing criteria before implementing. For already implemented work, use the original agreed criteria.

### 2) Do-subtasks routing
- If `do-subtasks` has not already run for these subtasks, automatically enter its subtask execution model without asking the user.
- After that routing step, ignore the `do-subtasks` requirement to stop after one task.
- Continue through all agreed subtasks, but keep each commit limited to the current subtask.

### 3) Branch setup
- Create the work branch with `git switch -c <work-branch> <start-point>` before implementation. Use the base branch by default, or the supplied starting commit. Record the exact starting SHA with `git rev-parse --verify "HEAD^{commit}"` and keep the PR base as a branch name.
- Use `origin` unless another remote was specified. Stay in the current checkout; do not create a worktree.
- Infer the branch prefix from the goal and work type, using conventional prefixes such as `feat/`, `fix/`, `chore/`, `ci/`, `docs/`, `refactor/`, or `test/`.
- Infer a short kebab-case branch name from the project goal.
- Do not push the branch until all required checks and verification gates pass.

### 4) Implementation loop
For each agreed subtask, in order:

1. Implement only the current subtask.
2. Run the relevant tests or checks for that subtask.
3. Treat the subtask as incomplete until tests pass.
4. Stage only the changes for that subtask. Use `git add -- "PATH"` for a file whose changes all belong to the subtask, or `git add -p -- "PATH"` to select changes within a file. Then run `git diff --cached --check` and `git diff --cached --name-only`. For partially staged files, inspect the staged changes with `git diff --cached -- "PATH"`.
5. Commit only the checked changes for that subtask with `git commit -m "MESSAGE"`.
6. Use a conventional commit message with no scope and no body: `<type>: <short description>`.
7. When subtask verification is required, run the gate below before starting the next subtask. Use the last accepted subtask SHA as the base, or the work branch's starting SHA for the first subtask.

### 5) Independent verification gate
- For the final gate, first finish all subtasks and run the full relevant development suite. Use the work branch's starting SHA as the base and verify the combined changes against the original task criteria.
- For each attempt, start a fresh subagent using `verify-task`. Pass the original request and task criteria, relevant subtasks and their criteria, planned checks, base SHA, and committed candidate SHA. Tell the verifier which criteria apply to the gate. Keep the base and criteria fixed across retries. Treat unavailable independent verification as `BLOCKED`.
- On `PASS`, accept only a report for the exact current candidate SHA. The accepted SHA becomes the baseline for the next subtask, or the sole candidate authorized for push at the final gate.
- On `FAIL`, return the confirmed findings to the builder. Repair only confirmed failures within the agreed scope. Rerun relevant development and regression checks, then stage and commit the focused repair using the same commit rules. At the final gate, rerun the full relevant development suite and ask the verifier to check for regressions in affected subtask behavior. Verify the new candidate with a fresh verifier.
- Allow two repair-and-reverification cycles after the initial attempt at each gate. If failures remain, stop and report them without pushing.
- On `BLOCKED`, resolve routine access, environment, or factual blockers when possible. Retry only when new evidence or a resolved blocker enables verification. If a blocker remains, stop and report it without pushing.
- If the candidate changes after `PASS`, rerun the applicable development checks and gate before proceeding. Do not reset the repair limit for that gate.

### 6) Push and PR
- Without a verification gate, push after all subtasks are committed and the full relevant test suite passes. Use `git push --set-upstream <remote> <work-branch>`.
- With a required gate, resolve the local work branch tip with `git rev-parse --verify "refs/heads/WORK_BRANCH^{commit}"` and compare it with the final `PASS` SHA. If it differs, reverify the new candidate. Push the exact verified object with `git push <remote> <verified-sha>:refs/heads/<work-branch>` and set tracking with `git branch --set-upstream-to=<remote>/<work-branch> <work-branch>`.
- Before creating the PR, get the authenticated GitHub CLI user's login with `gh api user --jq '.login'`. Assign the PR to that user by default; use another assignee if the user specifies one.
- Check available repository labels with `gh label list --limit 1000 --json name,description`. Choose the existing label or labels that best match the changes, using their descriptions when available. Do not create or guess labels. If no available label is appropriate, ask the user whether to proceed without a label or use another label before creating the PR.
- Before creating a PR with required verification, repeat the local tip check. List the push URLs with `git remote get-url --push --all "REMOTE"`. At each push URL, run `git ls-remote --exit-code "PUSH_URL" "refs/heads/WORK_BRANCH"` and compare the returned SHA with the final `PASS` SHA. Reverify any new local candidate before pushing it. Stop if a remote lookup fails or returns a different SHA.
- Create the PR with `gh pr create --base "BASE_BRANCH" --head "WORK_BRANCH" --assignee "LOGIN" --label "LABEL" --title "PR_TITLE" --body "PR_BODY"`. Use the authenticated user's login unless the user specified another assignee. Include one `--label` flag for each selected label, and use the project-specific title and body.
- After creation, run `gh pr view --json url,baseRefName,headRefName,assignees,labels` to verify the PR target, assignee, and labels, and retrieve its URL.
- Use a human-readable PR title based on the project goal, such as `Add comments to blog posts`.
- Do not use conventional commit style for the PR title.
- If the PR resolves an open GitHub issue, include a closing keyword in the PR body (for example, `Closes #123`) so the issue closes automatically when the PR is merged.

## PR description

Use this format for the PR body. Keep prose brief and use the project's domain language:

```md
## Summary

<diagram, diff sketch, or tree that makes the key change clear>

## Evidence

- **Before:** <screenshot, output, or failing test>
- **After:** <screenshot, output, or passing test>
- **Manual QA:** <practical step-by-step checks, when hands-on verification is useful>

## Merge Danger

**Door:** <one-way or two-way>

**Blast Radius:** <one-word label>
```

Classify Door by whether merging and deploying the PR is reversible:
- **Two-way:** reverting the code or deployment restores previous behavior.
- **One-way:** merging or deploying causes effects a revert cannot undo, such as irreversible data changes.

An explicitly invoked destructive operation does not by itself make the PR one-way.

Choose exactly one blast-radius label for the PR, with no accompanying description in the PR field. Classify the credible failure boundary of the actual changes relative to the PR base:

- **Local** — failure stays within one component, action, endpoint, or isolated workflow.
- **Narrow** — failure affects one feature or a bounded set of related workflows.
- **Broad** — changed shared behavior propagates failure across multiple distinct features or workflows.
- **Systemic** — failure compromises application-wide operation, cross-cutting security boundaries, or the integrity of shared persistent data.

Identify the changed behavior, its consumers, and where a regression stops. Inspect direct consumers when necessary. Require concrete propagation paths, not speculative chains of unrelated failures. Before selecting Broad or Systemic, identify the affected distinct workflows or cross-cutting boundary and explain the causal link. Missing evidence means uncertainty, not automatic escalation.

File count, directory, shared-code status, and user count do not independently determine the label. Keep impact extent separate from severity, likelihood, and reversibility. Passing tests do not shrink blast radius.

Calibration examples: isolated button styling used by everyone = Local; feature-specific calculation = Narrow; shared URL generation breaking editor, checkout, and exports = Broad; tenant isolation bypass = Systemic.

Choose the smallest representation that explains the change:

- Pseudocode for logic or algorithms.
- A call tree for runtime control flow.
- A component tree for UI structure.
- A shallow file tree for file responsibility or broad refactors.
- Mermaid for interactions or data flow.
- A focused diff sketch when the key point is what changed.

Use visuals only when they help explain the change. Include concrete before-and-after evidence; prefer screenshots for visual changes and test or command output for behavior changes. Write manual QA steps in the style of `qa` when hands-on verification is useful.

When verification is required, include the final verdict, verified SHA, and concise supporting checks under Evidence.

## Output rules

- Return the GitHub PR URL when finished.
- Include a concise recap of implemented subtasks.
- Include a brief blast-radius classification rationale in the completion recap, not in the label-only PR field. State any uncertainty.
- If blocked, explain the blocker and the exact next action needed.

## Guardrails

- Stick exactly to the agreed subtasks.
- Do not add opportunistic refactors or unrelated fixes.
- Do not modify, revert, or stage unrelated dirty files.
- Do not push partial work.
- Do not push an unverified candidate when verification is required.
- Do not create a PR until all subtasks and required checks pass.
- Never merge the PR automatically.
