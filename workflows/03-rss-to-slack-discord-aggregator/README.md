# RSS to Slack/Discord Aggregator

## Overview

Teams that follow industry news, competitor blogs, or a company's own publishing feed usually end up manually checking a handful of sites. This workflow polls an RSS feed hourly and automatically posts new items to both Slack and Discord, so content shows up where the team already talks — no manual checking, no duplicate posts.

## How it works

1. **Trigger** — `Schedule Trigger` runs every hour.
2. **Read RSS Feed** — `RSS Feed Read` fetches the current items from the configured feed URL.
3. **Filter Items Since Last Run** — a `Code` node compares each item's publish date against a `lastCheckedAt` timestamp stored in n8n's workflow static data, keeping only items published since the previous run. This is what prevents the same story from being posted every hour.
4. **Format Message** — a `Set` node builds a clean message with the title, link, and source/author.
5. **Output** — the formatted message is posted in parallel to a **Discord** channel and a **Slack** channel.

## Requirements

- A Discord webhook (or bot credentials) for the target channel
- A Slack app/bot token with `chat:write` scope
- One or more RSS/Atom feed URLs

## Setup

1. Import `workflow.json`.
2. In **Read RSS Feed**, replace `https://YOUR_BLOG_OR_NEWS_SOURCE.com/feed.xml` with your feed URL. To aggregate multiple feeds, duplicate the `RSS Feed Read` node per source and feed them all into a `Merge` node before **Filter Items Since Last Run**.
3. Connect your Discord credentials and set the target channel/webhook in **Post to Discord**.
4. Connect your Slack credentials and update the channel name in **Post to Slack** if you don't use `#content-feed`.
5. Activate the workflow — the first run will post every item currently in the feed (since there's no prior `lastCheckedAt`), so consider running it once manually and reviewing before activating on a live channel.

## Customization ideas

- Add a keyword filter (`Code` or `Filter` node) so only posts matching certain topics get forwarded.
- Route different feeds to different channels based on source instead of broadcasting everything everywhere.
- Attach the feed item's image (if present) as a Discord embed for richer previews.
- Swap the schedule for a shorter interval on high-volume feeds, or daily digest mode by batching items into one summary message instead of one-per-item.
