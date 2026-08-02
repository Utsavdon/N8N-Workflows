# Content Repurposing Agent

## Overview

Every blog post can become 3-4 more pieces of content, but manually rewriting for each channel's voice and actually publishing them rarely happens consistently. This workflow gives an AI Agent the full article plus direct publishing tools for X/Twitter, LinkedIn, and a newsletter — it rewrites for each channel's tone (not just copy-paste) and posts autonomously, then logs everything to a content calendar.

## How it works

1. **Blog Post Published** — a webhook fired by your CMS (or an RSS-poll trigger, if your CMS can't call webhooks) when a new post goes live.
2. **Fetch Article Content** pulls the full post body.
3. The **Repurposing Agent** is instructed to produce and publish three different assets, each in its own voice:
   - A 5-8 tweet X/Twitter thread → **Post Twitter Thread Tool**
   - A LinkedIn post in a more professional, first-person tone → **Post LinkedIn Tool**
   - A short newsletter blurb → **Draft Newsletter Blurb Tool** (adds to the next newsletter draft rather than sending immediately)
4. After publishing, it calls **Log Content Calendar Tool** once to record what went out and where, so your content calendar stays accurate without manual updates.

## Requirements

- OpenAI API key
- X/Twitter API access (OAuth2, `tweet.write` scope)
- LinkedIn API access (company page posting permissions)
- Two sub-workflows for the Tool Workflow nodes:
  - **Newsletter Draft Append**: adds a blurb to your newsletter platform's next draft (Mailchimp/Beehiiv/ConvertKit API)
  - **Notion Content Log**: creates a row in your content calendar database

## Setup

1. Build the two sub-workflows and note their IDs.
2. Import `workflow.json`, update `workflowId` in **Draft Newsletter Blurb Tool** and **Log Content Calendar Tool**.
3. Connect OpenAI, X, and LinkedIn credentials.
4. Point your CMS's publish webhook (or an RSS-check workflow) at this workflow's webhook URL.
5. Test with a real (or draft) post and review the generated thread/post/blurb before letting it run unattended — tune the system prompt's tone guidance based on what it produces.

## Customization ideas

- Add a human-approval gate — post drafts to a Slack channel for a thumbs-up before the agent actually publishes, especially early on
- Add an Instagram/Threads caption tool for visual-first channels
- Vary posting time — hold the Twitter/LinkedIn tools' output and schedule via Buffer/Hypefury instead of posting immediately
- Feed the agent your past top-performing posts as few-shot examples so its repurposed copy matches what's actually worked before
