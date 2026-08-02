# Support Ticket Triage & Routing

## Overview

Support teams often lose time manually reading every incoming ticket just to figure out who should handle it. This workflow receives new tickets from a helpdesk (Zendesk, Freshdesk, or similar) via webhook, uses a single lightweight LLM call to classify the ticket's category and urgency, routes a notification to the right team channel, and writes the classification back onto the ticket — so the right person sees it immediately and the helpdesk stays tagged for reporting.

## How it works

1. **Trigger** — `Webhook` receives the new-ticket payload pushed by the helpdesk (subject, description, requester email, ticket ID).
2. **Classify Ticket** — an `OpenAI` node makes a single, simple classification call: the system prompt instructs the model to read the subject/description and return strict JSON with `category` (`billing` / `technical` / `general`) and `urgency` (`low` / `medium` / `high`). This is a one-shot classification call, not an agent — no tools, no multi-step reasoning.
3. **Parse Classification** — a `Code` node safely parses the model's JSON response, falling back to `general` / `medium` if the response is malformed so a bad model output never breaks the routing.
4. **Route by Category** — a `Switch` node sends the ticket down one of three branches based on `category`.
5. **Notify** — the matching branch posts a message to `#support-billing`, `#support-technical`, or `#support-general` with the subject, urgency, requester, and ticket ID.
6. **Update Ticket in Helpdesk** — all three branches converge on one `HTTP Request` node that calls the helpdesk API to tag the ticket with its category and set its priority based on urgency.

## Requirements

- A helpdesk that can send a webhook on ticket creation (Zendesk, Freshdesk, Intercom, etc.) — you'll need its API credentials for the update step, and to configure the outbound webhook on their side
- OpenAI API key (or swap for another provider's chat completion node)
- Slack app/bot token with `chat:write` scope, and three channels: `#support-billing`, `#support-technical`, `#support-general`

## Setup

1. Import `workflow.json`.
2. Activate the workflow to get the webhook's production URL, then configure your helpdesk to POST new-ticket events to that URL.
3. Connect your OpenAI credentials in **Classify Ticket**.
4. Connect your Slack credentials and confirm the three channel names match your workspace.
5. Connect your helpdesk credentials in **Update Ticket in Helpdesk** and replace `YOUR_HELPDESK.freshdesk.com` with your subdomain/base URL — adjust the request body shape to match your helpdesk's actual API (this example uses a Freshdesk-style tags/priority payload as a placeholder).
6. Send a test ticket payload to the webhook and confirm it lands in the right Slack channel and the ticket gets tagged.

## Customization ideas

- Add a fourth `urgent-escalation` path that pages on-call (e.g. via PagerDuty or SMS) when urgency is classified as `high`, regardless of category.
- Feed a short list of past tickets and resolutions into the prompt as few-shot examples to improve classification accuracy for your specific product.
- Log every classification decision to a sheet/database so you can periodically audit the model's accuracy against human-corrected labels.
- Add a confidence check — if the model's raw response doesn't parse as valid JSON at all, route to a "needs human triage" channel instead of silently defaulting to `general`.
