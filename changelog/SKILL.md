---
name: changelog
description: Generate a concise, user-facing changelog from meaningful changes in the current repository and branch. Use when the user asks for a changelog, release notes, recent changes, or a summary of work over a date range or contributor scope.
metadata:
  opencode/autoinvoke: false
---

# Changelog

## Quick start

Generate changelog text only. Do not create or edit a changelog file.

Do not prompt the user for the date range or contributor scope when they are not
provided. Default to the past 7 days and the current Git user. Use the user's
explicit date range and contributor scope when provided. Keep the default
repository and branch as the current repository and current branch.

## Workflow

1. Read the configured email with `git config --get user.email`. Use the
   repository configuration and history to identify the current Git user and
   any author aliases. If GitHub identity is needed for API resolution,
   identify the current GitHub user with `gh api user --jq .login`.
2. Identify the current repository and branch with `git rev-parse --show-toplevel`
   and `git branch --show-current`.
3. For the default 7-day range, run
   `git log --since="7 days ago" --until=now --fixed-strings --author="AUTHOR" "BRANCH" --`.
   Replace `AUTHOR` with the selected author's name or email and `BRANCH` with
   the selected branch. Repeat `--author` for known aliases or multiple authors.
   For an explicit date range, use its start and end in `--since` and `--until`.
   Omit `--author` if the user requests all contributors. Include both regular
   commits and merge commits. Inspect matching commits with `git show "SHA"`.
4. When the default GitHub-user filter cannot be reliably matched to local
   author names or emails, run
   `gh api --method GET --paginate "repos/{owner}/{repo}/commits" -f "sha=BRANCH" -f "author=LOGIN" -f "since=START" -f "until=END" --jq '.[].sha'`.
   Replace `BRANCH` and `LOGIN` with the selected branch and GitHub login. Use
   ISO 8601 timestamps for `START` and `END`. Inspect the returned commits with
   local Git.
5. Read relevant diffs and group duplicate or related commits into one change.
6. Translate implementation details into meaningful outcomes a layman can
   understand. Include internal work only when it has a clear user, maintainer,
   documentation, reliability, or future-feature impact.

## Output rules

- Return only a simple bullet list, with no preamble, table, or commit log.
- Start each bullet with one of: `- Added`, `- Improved`, or `- Fixed`.
- Write one meaningful change per bullet in plain language.
- Explain the result or benefit rather than copying commit messages.
- Combine commits that implement the same outcome.
- Omit routine formatting, mechanical refactors, tests, and dependency changes
  unless their impact is relevant enough to explain to others.
- Do not invent benefits or details that are not supported by the history.
- If no meaningful changes match, return `- No meaningful changes found.`

Example output:

```text
- Added clearer error messages when a saved report cannot be loaded.
- Improved the setup documentation for configuring GitHub authentication.
- Fixed an issue that could hide newly created projects from the project list.
```
