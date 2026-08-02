# Automated Database Backup to S3 with Rotation

## Overview

Manual "remember to back up the database" processes fail exactly when you need them most. This workflow runs a nightly Postgres dump, uploads it to S3, and automatically deletes backups older than 30 days — so storage costs don't grow forever and you always have a recent, verified backup without anyone having to remember to run it.

## How it works

1. **Nightly Backup Trigger** — `Schedule Trigger` fires daily at 2 AM.
2. **Dump Database** — `Execute Command` runs `pg_dump` against the database (via a `DATABASE_URL` environment variable available to the n8n process), writing a compressed dump to a temp file named with the current date.
3. **Read Backup File** reads that dump file into binary data n8n can work with.
4. **Upload to S3** uploads the binary to your backup bucket under `backups/YYYY-MM-DD.dump`.
5. **List Existing Backups** lists everything currently in the `backups/` prefix.
6. **Filter Backups Older Than 30 Days** keeps only the files whose `LastModified` date is more than 30 days ago.
7. **Delete Old Backup** removes each of those — this runs once per old file, so on a normal day (nothing old enough to delete) it simply does nothing.
8. **Notify Backup Complete** posts a confirmation to Slack, so backup failures are visible by absence (no message = something broke).

## Requirements

- A Postgres database reachable from wherever n8n runs, with `pg_dump` available on that host (or adjust the command for MySQL/`mysqldump`, MongoDB/`mongodump`, etc.)
- An S3 bucket (or S3-compatible storage — DigitalOcean Spaces, MinIO, Backblaze B2's S3-compatible endpoint all work with n8n's S3 node)
- Slack app credentials (optional — remove the last node if you don't want notifications)

## Setup

1. Import `workflow.json`.
2. Set a `DATABASE_URL` environment variable on your n8n instance (or hardcode connection details in the **Dump Database** command — env var is safer).
3. Connect your S3 credentials, and replace `YOUR_BACKUP_BUCKET` in all three S3 nodes with your actual bucket name.
4. Update the Slack `channelId` to your target channel.
5. Adjust the retention window in **Filter Backups Older Than 30 Days** if 30 days isn't what you want.
6. Activate the workflow.

## Customization ideas

- Add an **Error Trigger** sub-workflow so a failed backup pages you immediately instead of just silently not posting to Slack
- Encrypt the dump before upload (pipe `pg_dump` through `gpg` in the command) if the backup contains sensitive data
- Verify backup integrity — periodically restore the latest backup to a scratch database and run a row-count sanity check
- Multi-database support — loop over a list of database names instead of a single `DATABASE_URL`
