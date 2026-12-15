# Google Maps Lead Enrichment & Website Tech Stack Audit (n8n + Apify)

A 5-node n8n workflow that scrapes business listings from Google Maps, deduplicates website URLs, and enriches every domain with verified contact emails, phone numbers, social profiles, detected web technologies, and clean LLM-ready Markdown.

## How it works

1. **Manual Workflow Trigger:** Starts the pipeline on demand.
2. **Post Google Maps Data:** Scrapes business listings via Apify (`compass/crawler-google-places`) for any niche and location.
3. **Clean and Deduplicate URLs:** Filters out listings without websites and removes duplicate domains.
4. **Enrich Web Data Via Apify:** Runs [`f0sk1/web-to-markdown-business-intel`](https://apify.com/f0sk1/web-to-markdown-business-intel) over fast HTTP requests to extract emails, phones, social links, tech stack, HTTPS/mobile signals, and clean Markdown.
5. **Format Lead Table Data:** Outputs flat, spreadsheet-ready rows for Google Sheets, Airtable, or any CRM.

## Setup

1. Download `workflow.json` from this repository and import it into your n8n instance (**Workflow menu → Import from file**).
2. Create a free [Apify](https://apify.com) account and copy your Personal API Token (**Settings → API & Integrations**).
3. Open **Post Google Maps Data** and **Enrich Web Data Via Apify**, and replace `YOUR_APIFY_TOKEN` in the `Authorization` header (`Bearer YOUR_APIFY_TOKEN`).
4. Edit `searchStringsArray` in **Post Google Maps Data** (e.g., `["dental clinic in Austin"]`) and click **Execute**.
