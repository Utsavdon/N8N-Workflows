# Autonomous Email Triage Agent

## Overview

Inbox overload is a universal problem — most incoming email needs one of a handful of actions (label it, draft a reply, check availability for a meeting) but manually triaging each one burns hours. This workflow gives an AI Agent autonomy over that first pass: it reads each new email, decides what action it needs, and calls the right tool itself — no drafted reply is ever sent without human review, but the classification and drafting work happens without you touching the inbox.

## How it works

1. **Gmail Trigger** polls for new unread inbox mail every minute (promotions category excluded).
2. The **Triage Agent** receives the sender, subject, and body. Its system prompt instructs it to always be decisive and pick a primary action itself rather than asking for clarification — this is what makes it "agentic" rather than a simple classifier.
3. The agent has three tools available and decides which to call, and in what order:
   - **Apply Label Tool** — calls a sub-workflow that applies a Gmail label (`Urgent`, `Waiting-On-Me`, `FYI`, `Meeting-Request`). Called on every email.
   - **Draft Reply Tool** — calls a sub-workflow that creates a Gmail draft (never auto-sent) for simple, answerable requests.
   - **Check Calendar Tool** — an HTTP Request tool hitting the Google Calendar `freeBusy` API, used before drafting a reply to a meeting request so proposed times are actually free.
4. **Thread Memory** keys conversation context by Gmail `threadId`, so if the agent processes multiple messages in the same thread it retains prior context.
5. **Log Triage Decision** appends a row to a Google Sheet summarizing what the agent did, for auditability.

## Requirements

- Gmail account with OAuth2 credentials (labels created in advance: `Urgent`, `Waiting-On-Me`, `FYI`, `Meeting-Request`)
- OpenAI API key
- Google Calendar OAuth2 credentials
- Two small n8n sub-workflows for the Tool Workflow nodes to call:
  - **Gmail - Apply Label**: takes `messageId` + `label`, calls the Gmail API to apply it
  - **Gmail - Create Draft**: takes `threadId` + `replyBody`, calls the Gmail API to create a draft reply
  (These are intentionally left as separate workflows so you can reuse them as tools in other agents too — see [CONTRIBUTING.md](../../CONTRIBUTING.md) if you want to add them as their own repo entries.)

## Setup

1. Build the two Gmail sub-workflows described above first, and note their workflow IDs.
2. Import `workflow.json`, then update `workflowId` in **Apply Label Tool** and **Draft Reply Tool** to point to those sub-workflow IDs.
3. Connect Gmail, OpenAI, Google Calendar, and Google Sheets credentials.
4. Create the four Gmail labels in your account if they don't exist.
5. Create a Google Sheet named `Triage Log` with columns `from`, `subject`, `agentSummary`, `timestamp`.
6. Activate and monitor the log sheet for the first day to sanity-check the agent's decisions before trusting it fully.

## Customization ideas

- Add a fourth tool that escalates to Slack/SMS immediately for anything the agent labels `Urgent`
- Tighten the system prompt with real examples of your past emails and how you'd have responded (few-shot)
- Add an approval step — instead of auto-creating drafts, have the agent propose the reply text into a Slack DM for one-tap approval before drafting
- Extend the calendar tool to also create the event once a time is agreed, rather than just checking availability
