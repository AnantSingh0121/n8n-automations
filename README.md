# 15 Money-Saving n8n Automations

A collection of 15 self-hosted n8n workflows designed to automate billing, lead follow-ups, cost monitoring, and operations.

> **Compatibility:** Built and tested on **n8n 2.50**. Update older installations before importing. Webhook workflows and approval buttons require an n8n instance accessible from the internet.

## Setup

Apply these steps to every workflow you import:

1. In n8n, go to **Workflows > Import from File** and select the workflow JSON.
2. Open each node showing a red warning and attach your credential.
3. Open the **Config** node and replace every placeholder value. For webhook workflows, set a long, random `token`.
4. **Google Sheets** (for workflows that require it):
   - Create a spreadsheet and add the required tabs listed below.
   - Copy the header row from `sheet-templates/` (drop the number prefix from the tab name).
   - Paste the Spreadsheet ID into the **Config** node.
   - *Note:* Workflows `13` and `14` both use a `Clients` tab—use **separate spreadsheets** for each.
5. In **Workflow Settings**, set your **Timezone** (n8n often defaults to New York).
6. Import `00-bonus-error-alert`, activate it, and select it as the **Error Workflow** in each workflow's settings.
7. Test using your own email and phone number, then **activate** the workflow. Duplicate-prevention memory only persists during active runs.

## Workflows

### 01. Chargeback Evidence Builder
Writes and stages dispute evidence before you open Stripe.
- **Integrations:** Stripe, Gmail
- **Sheet Tabs:** None
- **Testing:** Pay in Stripe test mode using card `4000000000000259`.
- **Notes:** File proof (delivery confirmation, chat logs) must still be uploaded manually. Setting `autoSubmit=true` is final and one-shot.

### 02. Overdue Invoice Auto-Chaser
Sends three-step payment reminders that stop automatically once the invoice is paid.
- **Integrations:** Stripe, Gmail
- **Sheet Tabs:** None
- **Testing:** Create a test-mode invoice with a past due date and your own email.
- **Notes:** Works with Stripe invoices only. Disable Stripe’s built-in reminders to avoid duplicate emails.

### 03. Failed Payment Rescue
Sends dunning emails tailored to the specific reason a card failed.
- **Integrations:** Stripe, Gmail
- **Sheet Tabs:** None
- **Testing:** Trigger a failed test-mode subscription payment.
- **Notes:** Disable Stripe’s built-in failed-payment emails.

### 04. Duplicate & Overcharge Guard
Flags double-billed invoices and quiet price increases before payment.
- **Integrations:** Gmail, Anthropic, Google Sheets
- **Sheet Tabs:** `Ledger`
- **Testing:** Email yourself the same PDF invoice twice (as two separate emails).
- **Notes:** AI parsing can misread documents. This workflow only sends warnings—it never pays or blocks invoices.

### 05. Auto-Renewal Trap Radar
Monitors contract notice windows so you never miss a cancel-by date.
- **Integrations:** Gmail, Google Sheets
- **Sheet Tabs:** `Contracts` (`auto_renew` = `yes`/`no`, dates in `YYYY-MM-DD` format)
- **Testing:** Add a contract with a cancel-by date 5 days in the future.
- **Notes:** Contracts must be entered manually once. Always verify notice terms against the original contract.

### 06. Speed-to-Lead + SLA Escalation
Ensures incoming leads receive immediate attention and escalates unanswered ones.
- **Integrations:** Gmail
- **Sheet Tabs:** None
- **Testing:** Send a `POST` request with `name`, `email`, `phone`, and `message` to the webhook URL including `?token=`.
- **Notes:** Email security scanners may occasionally pre-click approval links. Test against your specific mailbox provider.

### 07. Missed-Call Text-Back
Converts missed calls into SMS conversations.
- **Integrations:** Twilio, Gmail
- **Sheet Tabs:** None
- **Testing:** Call your Twilio number and let it go unanswered.
- **Notes:** US numbers require A2P 10DLC registration. Configure the ring timeout to be shorter than your voicemail pickup.

### 08. Quote Follow-Up Closer
Automatically follows up on open quotes and stops when the client replies.
- **Integrations:** Gmail, Google Sheets
- **Sheet Tabs:** `Quotes` (`status` = `open`, `followups_sent` = `0`)
- **Testing:** Add a test row using your own email and a `sent_date` from 3 days ago.
- **Notes:** Replies sent from a different email address than the one listed in the sheet are not detected.

### 09. Cancellation Slot Filler
Refills cancelled appointments by texting contacts on a waitlist.
- **Integrations:** Twilio, Gmail, Google Sheets
- **Sheet Tabs:** `Waitlist` (`status` = `waiting`, `sms_consent` = `yes`, phone numbers with country code)
- **Testing:** Send a `POST` request with a future time slot to the cancel webhook, then reply `YES`.
- **Notes:** Your booking tool must send the expected JSON format (add a mapping node if it differs). Offers are only sent between `08:00` and `20:00`.

### 10. Stockout Predictor + Auto PO
Drafts purchase orders before inventory runs out.
- **Integrations:** Gmail, Google Sheets, Store Webhook (Shopify / WooCommerce)
- **Sheet Tabs:** `Stock`, `Sales`
- **Testing:** Send test order webhooks, then manually execute the daily branch.
- **Notes:** Refunds and cancellations are not subtracted from sales velocity. Recount stock physically when deliveries arrive.

### 11. Competitor Price Watch
Monitors product pages and alerts only when a competitor's price changes.
- **Integrations:** Gmail, Google Sheets
- **Sheet Tabs:** `Competitors` (requires a unique `id` per row)
- **Testing:** Add a product page URL along with an outdated `last_price`.
- **Notes:** Does not work on prices rendered exclusively via JavaScript or sites with bot protection. Respect target site terms of service.

### 12. Lead Leak Detector
Tests contact forms periodically to catch broken submissions early.
- **Integrations:** Gmail, Google Sheets
- **Sheet Tabs:** `Forms` (`extra_fields` expects JSON for hidden fields)
- **Testing:** Point the check at a form you own.
- **Notes:** Does not support CAPTCHA-protected forms. Some form plugins require extra hidden fields. Only test forms you have permission to probe.

### 13. Scope Creep Catcher
Identifies out-of-scope email requests and drafts billable change-order responses.
- **Integrations:** Gmail, Anthropic, Google Sheets
- **Sheet Tabs:** `Clients`, `Requests`
- **Testing:** Email yourself an out-of-scope request from an address listed in the `Clients` tab.
- **Notes:** Saves drafts only for human review. Ensure clients are informed if their emails are processed by AI.

### 14. Unbilled Hours to Draft Invoices
Collects unbilled time entries and creates draft Stripe invoices.
- **Integrations:** Stripe, Gmail, Google Sheets
- **Sheet Tabs:** `TimeLog`, `Clients`
- **Testing:** Use a Stripe test key with time entries older than 7 days.
- **Notes:** `TimeLog` must be populated from your time tracker. Generated invoices remain in draft status.

### 15. Churn Early-Warning Radar
Flags accounts with declining usage, sorted by revenue impact.
- **Integrations:** Gmail, Google Sheets, App Webhook
- **Sheet Tabs:** `Usage`
- **Testing:** Paste 6 weeks of sample data dated prior to the current week.
- **Notes:** Requires 5+ weeks of historical data. Usage drops are treated as a signal, not definitive proof of churn.

## Compliance & Licensing
- If using these workflows with third parties or external clients, users are responsible for SMS consent, privacy notices, and local regulations regarding automated messaging.
- Review n8n's **Sustainable Use License** before hosting or providing access to an n8n instance for others.