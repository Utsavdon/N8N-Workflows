# Daily Multi-Source KPI Report

## Overview

Founders and team leads often start the day by manually checking Stripe, Google Analytics, and a support dashboard just to get a pulse on the business. This workflow pulls revenue, website traffic, and open support ticket count from three different APIs every morning, combines them into one summary with day-over-day deltas, posts it to Slack, and logs a row to a spreadsheet for trend tracking over time.

## How it works

1. **Trigger** — `Schedule Trigger` runs daily at 8am.
2. **Parallel fetch** — three `HTTP Request` nodes run at once:
   - **Get Stripe Revenue** — pulls recent balance transactions from the Stripe API.
   - **Get GA Sessions** — queries the Google Analytics Data API for yesterday's session count.
   - **Get Open Ticket Count** — queries a helpdesk API for currently open tickets.
3. **Combine Sources** — a `Merge` node (combine by position) joins the three responses into a single item.
4. **Compute KPI Summary** — a `Code` node totals revenue, reads session count and ticket count, and computes each metric's change versus the previous day using n8n's workflow static data to remember yesterday's numbers.
5. **Format Report Message** — a `Set` node builds a readable Slack-formatted summary.
6. **Output** — the message is posted to **Slack** and a row is appended to a **Google Sheet** in parallel, so the report is both visible immediately and archived for trend analysis.

## Requirements

- Stripe API key (read-only, `balance_transactions` access)
- Google Analytics 4 property with API access (OAuth2 credentials with Analytics Data API scope)
- API access to your helpdesk (this example uses a Freshdesk-style REST endpoint — swap for Zendesk, Intercom, etc.)
- Slack app/bot token with `chat:write` scope
- A Google Sheet for historical KPI tracking

## Setup

1. Import `workflow.json`.
2. Connect Stripe, Google Analytics, helpdesk, Slack, and Google Sheets credentials in their respective nodes.
3. Replace `YOUR_GA4_PROPERTY_ID` in **Get GA Sessions** and `YOUR_HELPDESK.freshdesk.com` in **Get Open Ticket Count** with your actual values.
4. Replace `YOUR_GOOGLE_SHEET_ID` in **Append Historical Row**, and create a sheet named `KPI History` with columns `date`, `revenue`, `sessions`, `openTickets`.
5. Update the Slack channel name in **Post KPI Report** if you don't use `#daily-kpis`.
6. Run once manually to seed the static-data baseline, then activate the schedule.

## Customization ideas

- Add a fourth source (e.g. ad spend from a marketing platform) and bump `numberInputs` on the Merge node to 4.
- Post a weekly rollup every Monday summarizing the past 7 days' deltas instead of just day-over-day.
- Add threshold-based alerting — ping a separate channel if open tickets spike or revenue drops beyond a set percentage.
- Render the summary as a simple chart image (via a charting API) and attach it to the Slack message for a quicker visual read.
