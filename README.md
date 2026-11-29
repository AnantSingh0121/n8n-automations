# 15 Money-Saving n8n Automations: Setup and Selling Guide

## Setup (every workflow)
1. In n8n: Workflows > Import from File.
2. Open each node with a red warning and select your credential.
3. Fill in the **Config** node. Replace every placeholder. For webhooks, set a long random `token`.
4. Google Sheets: make one spreadsheet, add the tabs listed below, paste the header row from `sheet-templates/` (drop the number prefix from the tab name), and put the spreadsheet ID in Config. Workflows 13 and 14 each have their own `Clients` tab, so use separate spreadsheets.
5. In Workflow settings, set the **Timezone** (n8n often defaults to New York).
6. Import `00-bonus-error-alert`, activate it, and select it as each workflow's Error Workflow.
7. Test with your own email and phone, then activate. Duplicate-prevention memory only saves in active runs.

Webhook workflows and approval buttons need an n8n address reachable from the internet. Built and checked on n8n 2.50; update older installs first.

## What was and was not tested
Tested: all files import into n8n 2.50, node settings pass n8n's own checks, the logic was run with sample data, and pagination and PDF byte reading were run live.
**Not tested:** real Stripe, Gmail, Twilio, Google Sheets or Anthropic accounts. Run each once end to end before you sell it.

## The workflows
"Price idea" is my suggestion for a template sale to test, not market research.

### 01. Chargeback Evidence Builder
- **Sell to:** Online stores, SaaS, course sellers
- **Pitch:** Dispute evidence is written and staged before you even open Stripe.
- **Connect:** Stripe, Gmail. **Sheet tabs:** none
- **Test:** Pay in Stripe test mode with card 4000000000000259.
- **Know before selling:** File proof (delivery, chat logs) must still be uploaded by hand. autoSubmit=true is final, one shot.
- **Price idea:** $49–99

### 02. Overdue Invoice Auto-Chaser
- **Sell to:** Freelancers, agencies, B2B services
- **Pitch:** Three-step reminders that stop when the invoice is paid.
- **Connect:** Stripe, Gmail. **Sheet tabs:** none
- **Test:** Use a test-mode invoice with a past due date and your own email.
- **Know before selling:** Stripe invoices only. Turn off Stripe’s own reminders.
- **Price idea:** $29–59

### 03. Failed Payment Rescue
- **Sell to:** Subscription businesses
- **Pitch:** Dunning emails that match why the card failed.
- **Connect:** Stripe, Gmail. **Sheet tabs:** none
- **Test:** Fail a test-mode subscription payment.
- **Know before selling:** Turn off Stripe’s own failed-payment emails.
- **Price idea:** $39–79

### 04. Duplicate & Overcharge Guard
- **Sell to:** Restaurants, contractors, bookkeepers
- **Pitch:** Catches double bills and quiet price rises before you pay.
- **Connect:** Gmail, Anthropic, Google Sheets. **Sheet tabs:** Ledger
- **Test:** Email yourself the same PDF invoice twice (two separate emails).
- **Know before selling:** AI can misread. It warns; it never pays or blocks anything.
- **Price idea:** $69–149

### 05. Auto-Renewal Trap Radar
- **Sell to:** Any business with software or vendor contracts
- **Pitch:** Never miss a cancel-by date again.
- **Connect:** Gmail, Google Sheets. **Sheet tabs:** Contracts (auto_renew = yes/no, dates YYYY-MM-DD)
- **Test:** Add a contract whose cancel-by date is 5 days away.
- **Know before selling:** Contracts are typed into the sheet once. Buyer should verify notice terms.
- **Price idea:** $29–49

### 06. Speed-to-Lead + SLA Escalation
- **Sell to:** Real estate, solar, home services, agencies
- **Pitch:** No lead sits unanswered.
- **Connect:** Gmail. **Sheet tabs:** none
- **Test:** POST name, email, phone, message to the webhook with ?token=.
- **Know before selling:** Email security scanners can sometimes open approval links. Test with the buyer’s mailbox.
- **Price idea:** $49–99

### 07. Missed-Call Text-Back
- **Sell to:** Plumbers, clinics, salons, garages
- **Pitch:** A missed call becomes a text conversation.
- **Connect:** Twilio, Gmail. **Sheet tabs:** none
- **Test:** Call the Twilio number and do not answer.
- **Know before selling:** US numbers need A2P 10DLC registration. Keep the ring timeout shorter than voicemail.
- **Price idea:** $49–99

### 08. Quote Follow-Up Closer
- **Sell to:** Contractors, photographers, consultants
- **Pitch:** Follows up quotes and stops when the client replies.
- **Connect:** Gmail, Google Sheets. **Sheet tabs:** Quotes (status = open, followups_sent = 0)
- **Test:** Add yourself as a client with a sent_date 3 days ago.
- **Know before selling:** A reply from a different email address is not detected.
- **Price idea:** $39–79

### 09. Cancellation Slot Filler
- **Sell to:** Salons, dentists, physios, studios
- **Pitch:** Refills cancelled appointments from a waitlist by SMS.
- **Connect:** Twilio, Gmail, Google Sheets. **Sheet tabs:** Waitlist (status = waiting, sms_consent = yes, phone with country code)
- **Test:** POST a future slot to the cancel webhook, then reply YES.
- **Know before selling:** The booking tool must send the JSON shown in the note (add a mapping node if its format differs). Offers go out 8:00–20:00.
- **Price idea:** $79–149

### 10. Stockout Predictor + Auto PO
- **Sell to:** Shopify and WooCommerce stores
- **Pitch:** Purchase orders written before stock runs out.
- **Connect:** Gmail, Google Sheets, store webhook. **Sheet tabs:** Stock and Sales
- **Test:** Send test order webhooks, then run the daily branch.
- **Know before selling:** Refunds and cancellations are not subtracted. Recount when deliveries arrive.
- **Price idea:** $59–119

### 11. Competitor Price Watch
- **Sell to:** Ecommerce sellers
- **Pitch:** Alerts only when a competitor price moves.
- **Connect:** Gmail, Google Sheets. **Sheet tabs:** Competitors (unique id per row)
- **Test:** Add a product page and an old last_price.
- **Know before selling:** Not for prices loaded only by JavaScript or sites that block bots. Check site terms.
- **Price idea:** $29–59

### 12. Lead Leak Detector
- **Sell to:** Web and marketing agencies
- **Pitch:** Finds broken contact forms before the client does.
- **Connect:** Gmail, Google Sheets. **Sheet tabs:** Forms (extra_fields is JSON for hidden fields)
- **Test:** Point it at a form you own.
- **Know before selling:** No CAPTCHA forms. A form plugin may need extra hidden fields. Permission required.
- **Price idea:** $69–149

### 13. Scope Creep Catcher
- **Sell to:** Agencies, developers, designers
- **Pitch:** Turns "can you also..." into billable requests.
- **Connect:** Gmail, Anthropic, Google Sheets. **Sheet tabs:** Clients and Requests
- **Test:** Email yourself an out-of-scope ask from a listed address.
- **Know before selling:** Saves drafts only; you approve what is sent. Tell clients if their email is processed by AI.
- **Price idea:** $69–129

### 14. Unbilled Hours to Draft Invoices
- **Sell to:** Agencies, consultants
- **Pitch:** Bills the hours everyone forgot.
- **Connect:** Stripe, Gmail, Google Sheets. **Sheet tabs:** TimeLog and Clients
- **Test:** Use a Stripe test key and entries older than 7 days.
- **Know before selling:** TimeLog must be fed from the time tracker. Invoices stay drafts.
- **Price idea:** $59–119

### 15. Churn Early-Warning Radar
- **Sell to:** SaaS founders and success teams
- **Pitch:** Shows who is about to leave, ordered by revenue.
- **Connect:** Gmail, Google Sheets, your app’s webhook. **Sheet tabs:** Usage
- **Test:** Paste 6 weeks of sample rows, older than this week.
- **Know before selling:** Needs 5+ weeks of history. A usage drop is a signal, not proof.
- **Price idea:** $59–129

## Bundles that are easier to sell
- **Get Paid:** 01, 02, 03, 14
- **Never Lose a Lead:** 06, 07, 08, 12
- **Stop the Leaks:** 04, 05, 10, 11
- **Keep Customers:** 09, 13, 15

## How to sell them
- Pick ONE niche first (for example salons: 07 + 09). Record a 2-minute demo of it working.
- Offer done-for-you setup plus monthly upkeep. Buyers usually value a working result over a JSON file.
- Do not promise income or savings figures you have not measured.
- You can sell your workflow files and setup services. Do not resell n8n itself or charge people for access to your n8n instance without checking n8n's Sustainable Use License.
- Buyers are responsible for SMS consent, privacy notices and local rules on automated messages.
