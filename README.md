# Enrich Google Maps Leads with Apify & Website Tech Stack Analysis (n8n)

![n8n](https://img.shields.io/badge/n8n-Workflow-EA4B71?logo=n8n&logoColor=white)
![Apify](https://img.shields.io/badge/Apify-Actor-00C2B2?logo=apify&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A 5-node n8n workflow that scrapes business listings from Google Maps, deduplicates website URLs, and enriches every domain over fast HTTP requests—extracting verified contact emails, phone numbers, social links, detected web technologies, and clean LLM-ready Markdown without spinning up heavy headless browsers for each site.

> **Note:** Submitted to the official n8n Template Gallery (pending review). You can import `workflow.json` directly into any self-hosted or cloud n8n instance today.

---

## Output Schema

The final node (**Format Lead Table Data**) outputs flat, spreadsheet-ready rows with the following columns:

| Field | Type | Description |
| :--- | :--- | :--- |
| `domain` | `string` | Normalized root domain (e.g. `example.com`) |
| `url` | `string` | Full crawled website URL |
| `title` | `string` | Page `<title>` metadata |
| `emails` | `string` | Comma-separated contact emails found on the site |
| `phones` | `string` | Comma-separated phone numbers extracted from the page |
| `techStack` | `string` | Detected CMS, frameworks, and analytics (e.g. `WordPress, Shopify, Google Analytics`) |
| `isHttps` | `boolean` | Whether the website uses HTTPS |
| `hasMobileViewport` | `boolean` | Whether a mobile-friendly viewport meta tag is present |
| `wordCount` | `number` | Total extracted word count |
| `markdown` | `string` | Clean, noise-free Markdown content ready for AI/LLM prompts |

---

## How It Works

1. **Manual Workflow Trigger:** Starts the pipeline on demand (can be swapped for a Schedule or Webhook trigger).
2. **Post Google Maps Data:** Scrapes business listings via Apify (`compass/crawler-google-places`) for any niche and location.
3. **Clean and Deduplicate URLs:** Filters out listings without websites and removes duplicate domains before enrichment.
4. **Enrich Web Data Via Apify:** Sends the deduplicated URLs to [`f0sk1/web-to-markdown-business-intel`](https://apify.com/f0sk1/web-to-markdown-business-intel) to extract contacts, tech stack, site health signals, and clean Markdown.
5. **Format Lead Table Data:** Flattens nested arrays into clean columns ready to append to Google Sheets, Airtable, Notion, or a CRM.

*(Includes built-in Sticky Notes annotating every stage of the canvas).*

---

## Quick Setup

1. Download [`workflow.json`](./workflow.json) from this repository.
2. Open your n8n editor and select **Workflow menu (`...`) → Import from file**.
3. Create a free [Apify](https://apify.com) account and copy your Personal API Token from **Settings → API & Integrations**.
4. Open **Post Google Maps Data** and **Enrich Web Data Via Apify**, and replace `YOUR_APIFY_TOKEN` in the `Authorization` header (`Bearer YOUR_APIFY_TOKEN`).
5. Update `searchStringsArray` in **Post Google Maps Data** (e.g., `["dental clinic in Austin"]`) and click **Execute**.

---

## Customization

* **Target niche & volume:** Edit `searchStringsArray`, `maxCrawledPlacesPerSearch` (default: `15`), and `language` inside **Post Google Maps Data**.
* **Crawl speed & fields:** Adjust `maxConcurrency` (default: `10`) or toggle `includeMarkdown`, `extractContacts`, and `detectTechStack` in **Enrich Web Data Via Apify**.
* **Export destination:** Connect a **Google Sheets**, **Airtable**, or **HTTP Request** (CRM webhook) node right after **Format Lead Table Data** to store leads automatically.

## Related

* **Apify Actor:** [`f0sk1/web-to-markdown-business-intel`](https://apify.com/f0sk1/web-to-markdown-business-intel) (also compatible with MCP clients like Claude Desktop and Cursor).
