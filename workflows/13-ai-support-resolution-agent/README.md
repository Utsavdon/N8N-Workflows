# AI Support Resolution Agent

## Overview

Most support tickets are repetitive — order status, policy questions, how-to's — but customers still wait in queue behind them for a human. This workflow is a chat-based agent that resolves tier-1 tickets autonomously using your help docs and internal order/account API, and knows its own limits: it escalates to a human immediately for angry customers, high-value refund requests, bug reports, or an explicit request for a person, instead of trying to muscle through.

## How it works

1. **Support Chat Trigger** exposes a public chat widget for your support page.
2. The **Support Agent** carries the conversation with three tools available:
   - **Help Docs Tool** — RAG search over your help center content (via a Pinecone vector store + embeddings, same pattern as the [RAG Slack Docs Chatbot](../08-rag-slack-docs-chatbot))
   - **Lookup Order Status Tool** — hits your internal order/account API directly for account-specific answers
   - **Escalate to Human Tool** — calls a sub-workflow that creates a flagged ticket in your helpdesk for a human to pick up
3. **Session Memory** keeps the conversation coherent turn to turn.
4. The system prompt explicitly defines the escalation triggers (anger, refund >$100, bug reports, explicit human request) — this is the key design decision: the agent is scoped to resolve what it can reliably resolve and hand off everything else, rather than trying to be universally capable.

## Requirements

- OpenAI API key
- Pinecone (or other vector store) with your help center content indexed — reuse the ingestion pattern from workflow 08 if you're already running that one
- Internal API access for order/account lookups (adjust auth type to match your API)
- A sub-workflow **Create Escalation Ticket** that takes `summary`, `reason`, `sessionId` and creates a ticket in your helpdesk (Zendesk/Freshdesk/Intercom) tagged `needs_human`

## Setup

1. Index your help center content into the vector store (see workflow 08's ingestion pattern, or adapt it here).
2. Build the **Create Escalation Ticket** sub-workflow and note its ID.
3. Import `workflow.json`, update `workflowId` in **Escalate to Human Tool**, and the Pinecone index name in **Help Docs Vector Store**.
4. Connect OpenAI, Pinecone, and internal API credentials.
5. Activate, then test both a resolvable question ("what's your return policy?") and an escalation trigger ("this is unacceptable, I want a refund") to confirm both paths work.

## Customization ideas

- Track resolution rate — log every conversation with a resolved/escalated flag to measure how much load the agent is actually taking off your team
- Add a CSAT prompt at the end of resolved conversations
- Give the escalation tool urgency levels so genuinely urgent issues page someone instead of sitting in a queue
- Add a tool to actually process simple refunds (under a threshold) rather than just answering refund policy questions
