# Website Uptime Monitor

## Overview

Downtime that nobody notices for an hour is worse than downtime itself. This workflow pings a target URL every 5 minutes and alerts the team the moment its status changes — down or back up — via Slack and (for critical services) SMS. It's built for small teams and solo developers who want basic uptime monitoring without paying for a dedicated SaaS tool.

## How it works

1. **Trigger** — `Schedule Trigger` runs every 5 minutes.
2. **Start Timer** sets the check start time, target URL, service name, and a critical-service flag as workflow data.
3. **Ping Target URL** — `HTTP Request` calls the URL with `neverError` enabled (so a 4xx/5xx response doesn't fail the workflow) and `fullResponse` enabled to read the status code.
4. **Detect State Change** — a `Code` node reads the previous status from n8n's workflow static data (`$getWorkflowStaticData('global')`), compares it to the current check, computes response time, and flags whether the state just changed to `down` or back to `up`. It then persists the new status for the next run.
5. **Went Down?** (`IF`) — if the state just flipped to down, post a `#incidents` Slack alert **and** send a Twilio SMS for critical services.
6. **Back Up?** (`IF`) — if the state just flipped back to up, post a Slack recovery message.
7. If nothing changed since the last check, both `IF` branches evaluate false and the run ends with no notification.

## Requirements

- n8n with workflow static data support (built-in, no extra setup)
- Slack app/bot token with `chat:write` scope
- Twilio account with a purchased phone number (only needed if you want SMS alerts for critical services)
- A publicly reachable URL to monitor

## Setup

1. Import `workflow.json`.
2. In **Start Timer**, replace `https://YOUR_MONITORED_SITE.com` with the URL you want to monitor, and set `serviceName` / `isCritical` as appropriate.
3. Connect your Slack credentials (`Slack account`) and update the channel name in both Slack nodes if you don't use `#incidents`.
4. Connect your Twilio credentials (`Twilio account`) and replace the placeholder `from`/`to` numbers in **Twilio SMS - Critical**.
5. Activate the workflow.

## Customization ideas

- **Why state-change-only alerting matters**: polling every 5 minutes but alerting on every poll would send 288 Slack messages a day for a single down service — this workflow only speaks up when something actually changes, which is the difference between a useful alert and something your team mutes within a week.
- Duplicate the trigger→check chain per service and fan them into a shared alerting sub-workflow to monitor multiple sites from one place.
- Add a threshold IF on `responseTimeMs` to alert on "degraded" (slow but technically up) states, not just hard failures.
- Log every check (not just state changes) to a database or Google Sheet for uptime-percentage and response-time trend reporting.
