# Abandoned Cart Recovery — Shopify

## Overview

E-commerce stores lose 60–80% of carts to abandonment. This workflow detects an abandoned Shopify checkout, waits to see if the customer converts on their own, and if not, sends a two-step recovery email sequence — a plain reminder, then a discount-code nudge — while logging every attempt for tracking recovery rate.

## How it works

1. **Trigger** — `Shopify Trigger` fires on the `checkouts/create` webhook the moment a customer starts checkout.
2. **Wait 1 hour**, then call the Shopify Admin API filtered by `checkout_token` to see if an order was actually placed.
3. **If no order** → build personalized fields (name, email, recovery link) and send a reminder email via Gmail.
4. **Wait 23 more hours** (24h total since checkout), re-check order status.
5. **If still no order** → send a second email with a discount code, then log the attempt to a Google Sheet for tracking.
6. If the customer converts at either checkpoint, the branch ends with a `No Action` node — no email is sent.

## Requirements

- A Shopify store with Admin API access (custom app or Shopify Partner app) with `read_checkouts` and `read_orders` scopes
- Gmail account (or swap for any Send Email node — SMTP, SendGrid, etc.)
- A Google Sheet for logging (optional — remove the last node if you don't need it)

## Setup

1. Import `workflow.json`.
2. Create/connect Shopify API credentials in n8n (`Shopify account`).
3. Connect your Gmail OAuth2 credentials.
4. Replace `YOUR_GOOGLE_SHEET_ID` in the **Log Recovery Attempt** node with your sheet ID, and create a sheet named `Recovery Log` with columns `email`, `recovered`, `timestamp`.
5. Activate the workflow — the Shopify Trigger auto-registers the webhook on activation.

## Customization ideas

- Add a third follow-up at 72h with a bigger incentive
- Branch by cart value — only send discount emails above a minimum order threshold
- Swap email for SMS (Twilio) or WhatsApp for higher open rates
- Add UTM parameters to the recovery link to track email-driven conversions in analytics
