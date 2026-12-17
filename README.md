# QuoteFlow

AI agents for industrial procurement. QuoteFlow reads a customer's RFQ email, finds suppliers, asks them for prices, normalizes and checks the quotes they send back, then prices everything and produces the bid package. A sales engineer approves each step from decision cards on a live dashboard.

*(The source code is private; this repo shows how it is built.)*

## Architecture

<img src="assets/architecture.svg" alt="QuoteFlow architecture: RFQ emails via Gmail/Outlook webhooks into a Next.js app (email-pipeline, rfq-analysis, rfq-queue, supplier-search, price requests, quote normalizer, pricing, autopilot, quotation) backed by Neon PostgreSQL, an AI router to Gemini, and a Codex skills package" width="100%"/>

1. **Read the RFQ**: Gmail / Outlook webhooks hand new mail to `email-pipeline`, which parses the PDF and Excel attachments. `rfq-analysis` uses the AI router to pull out items, specs and the deadline, and the job goes onto a Redis queue.
2. **Find and ask suppliers**: `supplier-search` crawls the web for suppliers (Firecrawl), `price requests` emails them, and replies are normalized and flagged for compliance, certificates and origin.
3. **Price and approve**: `pricing` applies exchange rates, VAT and margin rules. `autopilot` turns each next step into a decision card for the engineer. `quotation` writes the PDF and Excel bid forms.

Two ways to use it: the **web app** (`quoteflow`) and a **Codex skills package** (`AUTO_PROCUREMENT`) that runs the same workflow from an AI coding agent: RFQ analysis, supplier search, quote normalization, technical compliance, pricing, bid forms and final packaging.

## Notes: what broke and how I fixed it

* **Polling mail with IMAP was slow and fragile.** I replaced it with OAuth push webhooks (Gmail Pub/Sub, Microsoft Graph) plus a cron job that refreshes tokens every 45 minutes.
* **LLM output is not always valid JSON.** Every agent response goes through a JSON extractor and repair step, then a schema check, before it touches the database.
* **Customer data must never leak between companies.** Every database query is scoped by company, and the skills package's database skill is limited to one company's data.

## Stack

Next.js · React · TypeScript · Neon PostgreSQL + Drizzle ORM · Redis · Gemini (AI router) · Firecrawl · Gmail / Microsoft Graph APIs · react-pdf, ExcelJS · Codex skills · Vercel
