# Invoice Generator from Form

## Overview

Freelancers and small agencies often invoice clients by hand — copying details into a template, exporting a PDF, attaching it to an email, and separately tracking what's been billed. This workflow turns a simple form into a complete invoicing pipeline: fill in the client and line-item details, and it generates a numbered invoice, converts it to PDF, emails it to the client, and logs it to a spreadsheet for bookkeeping.

## How it works

1. **Trigger** — `Form Trigger` presents a form with fields for client name, client email, line item description, amount, and due date.
2. **Compute Invoice Fields** — a `Set` node generates a unique invoice number (date + random reference), computes the total due, and builds a simple HTML invoice template from the submitted fields.
3. **Generate Invoice PDF** — `HTTP Request` posts the HTML to an HTML-to-PDF conversion API (this example uses PDFShift's endpoint as a placeholder) and receives the PDF back as binary data.
4. **Email Invoice to Client** — `Gmail` sends the client an email with the generated PDF attached.
5. **Log Invoice to Sheet** — `Google Sheets` appends a row with invoice number, client, amount, date, and status for recordkeeping.

## Requirements

- An HTML-to-PDF API account (e.g. [PDFShift](https://pdfshift.io), or swap for DocRaptor, HTML/CSS to PDF API, etc.)
- Gmail account (or swap for SMTP/SendGrid)
- A Google Sheet for invoice tracking

## Setup

1. Import `workflow.json`.
2. Connect your PDF API credentials (`PDFShift account`) — adjust the `Generate Invoice PDF` node's URL and auth if using a different provider.
3. Connect your Gmail OAuth2 credentials.
4. Replace `YOUR_GOOGLE_SHEET_ID` in **Log Invoice to Sheet** with your sheet ID, and create a sheet named `Invoices` with columns `invoiceNumber`, `client`, `amount`, `date`, `status`.
5. Test by submitting the form and confirming the PDF attaches correctly and the sheet row appears.
6. Publish the form (or embed its URL) wherever you want clients or your team to submit invoice requests.

## Customization ideas

- Replace the random-reference invoice number with a running counter read from and written back to the same Google Sheet, for strictly sequential numbering.
- Support multiple line items by changing the form field to a repeating group and looping over items in the HTML template.
- Add a "Mark as Paid" follow-up workflow triggered from a button/webhook that updates the sheet status and sends a receipt.
- Branch on amount — auto-apply late fees or require manager approval above a threshold before sending.
