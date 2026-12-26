# AI Sales Agent with Human in the Loop

An n8n workflow that drafts replies to bulk order enquiries for a glassware business. A person reviews every email before it is sent.

<img width="1920" height="1080" alt="Screenshot 2026-12-26 at 7 24 55 PM" src="https://github.com/user-attachments/assets/e3d65528-0c9d-4131-999d-ef0086623aef" />

## Demo


## How it works
1. A customer submits the enquiry form.
2. The enquiry is saved to Google Sheets.
3. The Sales Agent (Google Gemini) drafts a reply using the product catalogue.
4. A reviewer receives the draft by Gmail and replies with approval or changes.
5. A text classifier reads the reply. Approved drafts are sent. Otherwise the revision agent rewrites the draft and sends it back for review.

## Tools
n8n, Google Gemini, Google Sheets, Gmail

## Setup
1. Import `workflow.json` into n8n.
2. Create a Google Sheet with tabs `Enquiries` and `Catalogue`.
3. Set your Sheet ID and reviewer email.
4. Connect Google Sheets, Gmail and Gemini credentials.
5. Run a test with your own email address.

## Note
Built and tested with sample catalogue data, not real products or prices.
