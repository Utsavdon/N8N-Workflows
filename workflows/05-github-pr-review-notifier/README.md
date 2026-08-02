# GitHub PR Review Notifier

## Overview

Pull requests stall when nobody notices they're waiting for review, and merges get delayed even after approvals land. This workflow watches a GitHub repo for PR and review events, pings `#code-review` when a PR needs eyes, and — once enough approvals are in — automatically merges it and announces the merge. Built for small-to-mid engineering teams who want faster review turnaround without a bot subscription.

## How it works

1. **Trigger** — `GitHub Trigger` listens for `pull_request` and `pull_request_review` webhook events on the configured repo.
2. **Route by Action** — a `Switch` node branches on the payload:
   - `action == "opened"` → **PR Opened** branch
   - `action == "submitted"` and `review.state == "approved"` → **Review Approved** branch
   - anything else falls through to a no-op (e.g. PR comments, review requests changes, PR closed)
3. **PR Opened branch** — posts a Slack message to `#code-review` with the PR title, link, author, and tagged requested reviewers.
4. **Review Approved branch** — calls the GitHub API to list all reviews on the PR and count approvals.
5. **Enough Approvals?** (`IF`) — checks whether the approval count meets the required threshold (default: 2).
   - If yes → calls the GitHub API to merge the PR, then posts a "merged" notification to Slack.
   - If no → ends quietly (another approval will re-trigger the check).

## Requirements

- A GitHub App or personal access token with `repo` scope (read PRs/reviews, write to merge)
- A GitHub webhook configured for the repo (the GitHub Trigger node registers this automatically on activation, or you can wire it manually)
- Slack app/bot token with `chat:write` scope

## Setup

1. Import `workflow.json`.
2. Connect your GitHub credentials (`GitHub account`) and set the owner/repo in the **PR & Review Events** node.
3. Connect your Slack credentials and update the channel name in both Slack nodes if you don't use `#code-review`.
4. Adjust the approval threshold in **Enough Approvals?** (defaults to 2) to match your team's branch protection rules.
5. Adjust the `merge_method` in **Merge PR via API** (`squash`, `merge`, or `rebase`) to match your repo's convention.
6. Activate the workflow.

## Customization ideas

- Skip auto-merge entirely and just use the notification half — safer for teams that want a human to always click merge.
- Check the GitHub API's own `mergeable_state` before merging to avoid conflicts with branch protection or failing CI checks.
- Add a reminder branch that re-pings reviewers if a PR has been open >24h with no review activity.
- Route notifications to different channels based on which repo or team the PR belongs to.
