# RAG Slack Docs Chatbot

## Overview

Teams waste enormous time answering the same "how do we handle X" questions in Slack. This workflow is an agentic RAG (retrieval-augmented generation) chatbot: mention it in Slack, and an AI Agent searches your indexed company documents (policies, wikis, product docs) through a vector-store tool, reasons over what it finds, and replies in-thread with a cited answer — instead of guessing. A companion ingestion pipeline keeps the vector store in sync whenever source documents change.

## How it works

**Query path (real-time):**
1. `Slack Trigger` fires on an `app_mention` event.
2. The **Docs Agent** (`AI Agent` node) receives the message text. It's given:
   - An **OpenAI Chat Model** (GPT-4o) as its reasoning engine
   - **Thread Memory** (buffer window, keyed by Slack thread) so follow-up questions retain context
   - A **Company Docs Tool** — a vector-store-backed tool the agent can call to search indexed documents
3. The agent decides whether/how many times to call the docs tool, synthesizes an answer, and cites the source document.
4. **Post Reply in Thread** sends the agent's output back to the same Slack thread.

**Ingestion path (keeps the knowledge base current):**
1. `Google Drive Trigger` polls a watched folder hourly for updated files.
2. **Download File** pulls the binary content.
3. **Recursive Splitter** chunks the document; **Docs Loader** prepares it for embedding.
4. **Embeddings OpenAI (Insert)** generates vectors, which are written into the **Docs Vector Store Insert** (Pinecone) — replacing/adding that document's chunks.

## Requirements

- Slack app with `app_mentions:read` and `chat:write` scopes, Event Subscriptions enabled
- OpenAI API key (chat + embeddings)
- Pinecone account with an index created (dimension must match the embedding model, e.g. 1536 for `text-embedding-3-small`)
- Google Drive folder containing your source docs (swap for Notion/Confluence/S3 if that's where your docs live)

## Setup

1. Import `workflow.json`.
2. Connect Slack, OpenAI, Pinecone, and Google Drive credentials in each respective node.
3. Create the Pinecone index named `company-docs` (or update the index name in both vector store nodes).
4. Set `folderToWatch` in **Doc Source Trigger** to your actual Drive folder ID.
5. Run the ingestion path once manually to backfill existing documents before relying on the hourly trigger.
6. Activate the workflow, then `@mention` the bot in Slack to test.

## Customization ideas

- Swap Google Drive for a Notion database trigger or a Confluence webhook
- Add a second tool (e.g. an internal ticket-status API) so the agent can answer operational questions, not just docs questions
- Add an `ai_outputParser` to force structured answers (answer + source links + confidence)
- Route to a human (Slack DM to a channel owner) when the agent's tool calls return no relevant matches, instead of just admitting it doesn't know
