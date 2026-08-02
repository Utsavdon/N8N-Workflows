# AI Meeting Notes Agent

## Overview

Nobody writes good meeting notes in real time, and "I'll send a summary later" rarely happens. This workflow turns a finished call recording (Zoom, Google Meet, etc.) into a transcript, a structured summary with decisions and action items, a Notion page, a Slack digest, and actual tracked tasks — fully automatically, within minutes of the call ending.

## How it works

1. **Recording Ready Webhook** receives a payload from your meeting platform's "recording complete" webhook (Zoom, Meet, or a recall.ai-style bot), containing a download URL.
2. **Download Recording** fetches the audio/video file.
3. **Transcribe Audio** sends it to OpenAI's transcription (Whisper) endpoint and gets back plain text.
4. **Summarize Meeting** is an LLM chain with a **Structured Output Parser** attached, forcing the model to return a strict JSON shape: `summary`, `decisions[]`, and `actionItems[]` (each with `owner`, `task`, `dueDate`). This structure is what lets the rest of the workflow reliably fan out into separate systems.
5. From that single structured result, three branches run in parallel:
   - **Create Notion Page** — a permanent, searchable record of the meeting
   - **Post Summary to Slack** — a quick digest for anyone who wasn't in the call
   - **Split Action Items → Create Task** — each action item becomes its own issue in your task tracker (Linear in this example), with the owner and task text carried over

## Requirements

- A meeting platform that can POST a webhook with a recording URL when a call ends (Zoom's `recording.completed` event, or a bot like Recall.ai/Fireflies if your platform doesn't support this natively)
- OpenAI API key (transcription + chat)
- Notion integration + a database for meeting notes
- Slack app credentials
- Linear API key (swap for Asana/Jira/ClickUp — just change the **Create Task** node)

## Setup

1. Import `workflow.json`.
2. Point your meeting platform's recording-complete webhook at this workflow's **Recording Ready Webhook** URL.
3. Connect OpenAI, Notion, Slack, and Linear credentials.
4. Set `databaseId` in **Create Notion Page** to your actual Notion database ID, and `channelId` in **Post Summary to Slack** to your target channel.
5. Test with a short sample recording end-to-end before relying on it for real meetings.

## Customization ideas

- Add speaker diarization (if your transcription provider supports it) so action items can be attributed more accurately
- Add a review gate — post the draft summary to Slack with an approve/edit button before creating tasks, in case the model misattributes an owner
- Feed the transcript into a second LLM call for meeting-type-specific templates (sales call → CRM update; standup → status report)
- Store transcripts in a vector store so past meetings become searchable via the [RAG Slack Docs Chatbot](../08-rag-slack-docs-chatbot) pattern
