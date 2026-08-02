# AI Lead Qualification Agent

## Overview

Most inbound website chat widgets either route straight to a human (expensive, slow outside business hours) or use rigid decision-tree bots (frustrating, easy to break). This workflow is a conversational AI Agent that qualifies leads using BANT (Budget, Authority, Need, Timeline) through natural conversation, enriches them with firmographic data, and only books a sales call once the lead actually clears the bar — otherwise it points them to self-serve resources instead of wasting a rep's time.

## How it works

1. **Website Chat Trigger** exposes a public embeddable chat widget (n8n's built-in chat UI, or point your own frontend at the webhook).
2. The **Qualification Agent** carries the conversation. Its system prompt instructs it to ask one BANT question at a time rather than interrogating the visitor with a form.
3. Once the visitor shares their work email, the agent calls **Enrich Company Tool** (Clearbit lookup by domain) to pull company size/industry — informing its own judgment of fit without asking the visitor extra questions.
4. **Session Memory** keeps the full conversation in context, keyed by the chat widget's session ID, so the conversation feels continuous across messages.
5. If the agent determines the lead is qualified, it calls **Save Lead Tool** to persist the lead + BANT summary to your CRM.
6. Only after that does it call **Book Meeting Tool**, which checks real calendar availability and books a slot — the agent is explicitly instructed never to invent availability.
7. Unqualified visitors get a helpful redirect instead of a forced meeting booking — this is a deliberate design choice to protect sales team time.

## Requirements

- OpenAI API key
- Clearbit (or similar) enrichment API key
- Two sub-workflows for the Tool Workflow nodes:
  - **CRM - Create Lead**: takes name/email/company/BANT summary, writes to HubSpot/Pipedrive/Airtable
  - **Book Meeting**: takes lead email + timeframe, checks calendar availability and creates the booking (Cal.com, Google Calendar, or Calendly API)
- A place to embed the chat widget (n8n's hosted chat page works out of the box for testing)

## Setup

1. Build the two sub-workflows referenced above and note their workflow IDs.
2. Import `workflow.json`, update `workflowId` in **Save Lead Tool** and **Book Meeting Tool**.
3. Connect OpenAI and Clearbit credentials.
4. Activate the workflow — n8n will give you a public chat URL from the Chat Trigger node, or grab the webhook URL to embed a custom widget.
5. Test with a few conversations covering both a clearly qualified and clearly unqualified persona to confirm the agent branches correctly.

## Customization ideas

- Add a "cold lead" tool that enrolls unqualified visitors into a nurture email sequence instead of just dismissing them
- Log every conversation transcript (qualified or not) to a database for later analysis of where visitors drop off
- Add a hand-off tool that pages a live rep in Slack if the visitor explicitly asks for a human
- Tune the BANT bar per your business — e.g. add company size as a hard qualifier for enterprise-only products
