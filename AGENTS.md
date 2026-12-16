# Repository Guidelines

## Repository language

Use Hong Kong Traditional Chinese for conversation unless the user requests another language.

Always write all repository content in English. This includes file and branch names, code identifiers, comments, documentation, changelogs, templates, test descriptions, user-facing text, issues, commit messages, pull requests and reviews.

Preserve exact quotations, source data and externally defined identifiers when accuracy depends on the original wording. Write any accompanying explanation in English.

## GitHub issue tracking

Follow the user's authorization for each action. These instructions do not authorize commits, remote changes, merges or deployments.

1. Read the README, relevant code, tests and local instructions. Check `git status --short --branch` and verify the remote, account and default branch.
2. Before branching, confirm the issue and its acceptance criteria. Reuse the matching open issue or create one with [the task template](.github/ISSUE_TEMPLATE/task.md). Record the expected behavior, acceptance criteria and verification steps.
3. Verify the personal repository owner is assigned to each related issue. The [assignment workflow](.github/workflows/assign-owner.yml) covers new issues and same-repository PRs. Add the owner if missing, preserving other assignees. If a required write lacks authorization, prepare the draft and identify the remaining action.

### Work on a feature branch

1. Start from the latest remote default branch. Use `feature/<issue-number>-<short-description>`, for example `feature/42-export-csv`. Never work directly on the default branch.
2. For work that will resolve the issue on merge, use **Development → Create a branch** on the issue and check out that branch locally. Verify the link. For partial work, use an unlinked feature branch so the issue can stay open.
3. Keep the diff focused. Preserve unrelated edits and exclude credentials, local settings and private data. Add a focused check for changed behavior, run the applicable project checks and review both staged and unstaged diffs.

### Open and verify the pull request

1. Target the default branch unless the project specifies an integration branch. Use the [PR template](.github/pull_request_template.md), include test evidence and remaining risks, and verify the owner is assigned to the PR.
2. Put one `Closes #42` line per completed issue in the PR body when merging into the default branch meets all acceptance criteria. Replace the example number and remove any unused placeholder.
3. Use `Refs #42` for partial work, integration PRs or pending release, deployment or acceptance checks. Verify the PR's Development section lists only issues intended to close. Check for automatic links from branches and closing keywords in commits.
4. After merge, verify the merge SHA, issue states and closure reasons, and the [cleanup run](.github/workflows/delete-merged-branch.yml). Confirm the remote branch was removed or explain why it was retained. Leave local branches and worktrees alone unless cleanup was requested.
5. Report what was verified locally, on GitHub and in any deployed environment separately. Record the PR and required acceptance evidence on the issue. Close it as `completed` only after every criterion passes. Otherwise leave it open with the next step.
