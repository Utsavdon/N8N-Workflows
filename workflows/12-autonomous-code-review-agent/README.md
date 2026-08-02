# Autonomous Code Review Agent

## Overview

First-pass code review — checking for hardcoded secrets, missing error handling, SQL injection risk, dead code — is repetitive and delays human reviewers from focusing on architecture and logic. This workflow gives an AI Agent its own GitHub tool access: it reads a PR's diff, pulls extra file context when the diff alone isn't enough, posts specific inline comments on exact lines, and submits an overall APPROVE or REQUEST_CHANGES verdict — autonomously, on every PR update.

## How it works

1. **PR Opened or Updated** — `GitHub Trigger` fires on `pull_request` events.
2. **Is Reviewable Event?** filters to `opened`, `synchronize`, and `ready_for_review` actions (skips things like PR closed).
3. **Fetch PR Diff** pulls the unified diff via GitHub's diff URL.
4. The **Code Review Agent** receives the diff plus a system prompt encoding the team's concrete standards (no hardcoded secrets, parameterized queries only, error handling on new public functions, no dead code, consistent naming). It has three tools:
   - **Get File Content Tool** — lets the agent pull a file's full current content when a diff hunk alone lacks context (e.g. checking if a variable used in the diff is defined elsewhere)
   - **Post Inline Comment Tool** — posts a comment on a specific file + line via the GitHub PR review comments API
   - **Submit Review Tool** — submits the final verdict (`APPROVE` or `REQUEST_CHANGES`) with a summary, called exactly once after all inline comments are posted
5. **Log Review** appends the outcome to a Google Sheet for a running record of what the agent has approved/blocked.

## Requirements

- GitHub App or PAT with `pull_requests: write` and `contents: read` scopes
- OpenAI API key
- Google Sheets (optional, for the audit log)

## Setup

1. Import `workflow.json`.
2. Connect GitHub and OpenAI credentials; set `owner`/`repository` in **PR Opened or Updated**.
3. Adjust the system prompt in **Code Review Agent** to match your team's actual standards — the ones included are a starting example, not universal rules.
4. Create the `Review Log` sheet with columns `pr`, `outcome`, `timestamp` (or remove that node if you don't want logging).
5. Activate and open a test PR with an intentional issue (e.g. a hardcoded API key) to confirm the agent catches it and comments correctly.

## Customization ideas

- Gate on file patterns — skip auto-review for generated files, lockfiles, or docs-only changes
- Require human override — even after `REQUEST_CHANGES`, allow a human maintainer label (`override-ai-review`) to unblock merge
- Add a security-specific tool that runs a dependency/secret scanner and feeds results into the agent's context before it reviews
- Chain this with the [GitHub PR Review Notifier](../05-github-pr-review-notifier) workflow so the agent's verdict also posts to Slack
