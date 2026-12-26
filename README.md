# AI Sales Agent with Human in the Loop

An n8n workflow that drafts replies to bulk order enquiries for a glassware business. A person reviews every email before it is sent.

<img width="1920" height="1080" alt="Screenshot 2026-12-26 at 7 24 55 PM" src="https://github.com/user-attachments/assets/a83ac66d-603e-4f97-8389-bce90f83c84d" />

## Demo
https://github.com/user-attachments/assets/308c49c0-9900-48d1-bed9-b67d7bc09def




## How it works
1. A customer submits the enquiry form.
2. The enquiry is saved to Google Sheets.
3. The Sales Agent (Google Gemini) drafts a reply using the product catalogue.
4. A reviewer receives the draft by Gmail and replies with approval or changes.
5. A text classifier reads the reply. Approved drafts are sent. Otherwise the revision agent rewrites the draft and sends it back for review.

## Node by node

### 1. On form submission (Form Trigger)
Starts the workflow when a customer submits the enquiry form. It collects contact name, business name, email, phone, buyer type, products, quantity, delivery city, required date, customisation and notes.

### 2. Add Enquiry to Sheet (Google Sheets)
Appends each enquiry as a new row in the `Enquiries` tab, with the submission time. This gives the team a record of every lead.

### 3. Sales Agent (AI Agent)
Drafts the reply. It reads the form answers, checks the catalogue and follows these rules: use only catalogue prices, stock and lead times; never promise discounts or delivery dates; keep the email under 180 words. It also writes internal notes, such as an order below the minimum quantity.

It uses three connected nodes:
- **Google Gemini Chat Model:** the AI model that writes the text.
- **Product Catalogue (Google Sheets tool):** reads products, MOQ, price slabs, stock and lead times from the `Catalogue` tab.
- **Structured Output Parser:** returns the answer as `subject`, `body` and `internal_notes`.

### 4. Edit Fields (Set)
Saves `subject`, `body` and `internal_notes` in one consistent format. Both the first draft and later revisions pass through it.

### 5. Human in the Loop (Gmail, Send and Wait)
Emails the enquiry, draft and internal notes to the reviewer, then pauses the workflow. The reviewer clicks the button in the email and types `approved` or the changes wanted.

### 6. Text Classifier
Reads the reviewer's response and chooses a path, using a second **Google Gemini Chat Model** node:
- **approved:** clear approval with no changes.
- **denied:** rejection, a question, a change request or anything unclear.

### 7a. Send a message (Gmail)
On approval, sends the subject and body to the customer. Internal notes are not included.

### 7b. Email Revision Agent (AI Agent)
On the denied path, rewrites the current draft using the reviewer's feedback. It shares the model, catalogue and output parser with the Sales Agent.

### 8. The review loop
The revised draft goes back to **Edit Fields** and then to the reviewer. This repeats until the draft is approved.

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
