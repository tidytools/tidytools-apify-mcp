# TidyTools for AI agents (remote MCP)

[![mcptry](https://mcptry.com/badge/io.github.tidytools/tidytools-free)](https://mcptry.com/servers/io.github.tidytools/tidytools-free)

Forty-four pay-per-use tools that any MCP client (Claude, Cursor, VS Code, n8n AI Agent, ...) can call through Apify's hosted MCP server. Nothing to install: add one URL.

```
https://mcp.apify.com/?tools=tidytools/company-website-enrichment,tidytools/website-contact-extractor,tidytools/website-markdown-crawler,tidytools/document-to-markdown,tidytools/audio-transcriber,tidytools/ai-crawler-access-checker,tidytools/smart-fetch,tidytools/regional-price-check,tidytools/places-database,tidytools/ats-job-search,tidytools/ads-transparency,tidytools/domain-authority,tidytools/youtube-transcript,tidytools/google-trends-scraper,tidytools/amazon-product-scraper,tidytools/product-price-tracker,tidytools/pagespeed-insights-bulk,tidytools/website-traffic-rank,tidytools/domain-overview,tidytools/backlink-gap,tidytools/sec-form-d-scraper,tidytools/polymarket-kalshi-scraper,tidytools/y-combinator-scraper,tidytools/eventbrite-luma-events,tidytools/ai-web-data-extractor,tidytools/image-to-text-ocr,tidytools/ai-page-classifier,tidytools/seo-audit-crawler,tidytools/bulk-url-status-checker,tidytools/youtube-video-transcript,tidytools/google-maps-email-extractor,tidytools/website-contact-extractor-bulk,tidytools/tiktok-transcript,tidytools/website-email-finder-crm,tidytools/facebook-ads-library-scraper,tidytools/podcast-rss-transcriber,tidytools/audio-to-text-files,tidytools/video-transcript-files,tidytools/website-email-scraper-roles,tidytools/text-to-speech,tidytools/time-series-forecast,tidytools/company-team-leadership,tidytools/ai-answer-visibility,tidytools/b2b-lead-lists
```

## Tools

| Tool | Ask your agent something like | Price (Apify, Oct 2026) |
|---|---|---|
| [Lead Enrichment (Google Maps emails & company data)](https://apify.com/tidytools/company-website-enrichment) | "What do these 20 companies do, and how do I contact them?" | $6 per 1,000 websites; unreachable sites free |
| [Website Contact Extractor](https://apify.com/tidytools/website-contact-extractor) | "Find the email and Instagram of these 50 cafés." | $2 per 1,000 websites; nothing found = free |
| [Website to Markdown Crawler](https://apify.com/tidytools/website-markdown-crawler) | "Load the FastAPI docs into context as Markdown." | $1 per 1,000 pages ($2.50 when a page needs a browser) |
| [PDF, Word & Excel to Markdown](https://apify.com/tidytools/document-to-markdown) | "Turn this PDF into Markdown chunks." | $2 per 1,000 documents |
| [AI Web Scraper (URL to JSON)](https://apify.com/tidytools/ai-web-data-extractor) | "Pull name, price and address from these 30 property pages as JSON." | $10 per 1,000 extracted pages; blocked or empty pages free |
| [Image to Text OCR](https://apify.com/tidytools/image-to-text-ocr) | "Read the text on these 100 receipt images." | $3 per 1,000 images; images with no text free |
| [Audio & Video Transcriber](https://apify.com/tidytools/audio-transcriber) | "Transcribe the latest episode of this podcast and summarize it." | $0.006 per audio minute |
| [AI Crawler Access Checker](https://apify.com/tidytools/ai-crawler-access-checker) | "Does nytimes.com block GPTBot or ClaudeBot?" | $2 per 1,000 sites |
| [Smart Fetch](https://apify.com/tidytools/smart-fetch) | "Fetch these 30 URLs as clean Markdown, including the ones that block simple requests." | from $1 per 1,000 pages; regions and browser cost more |
| [Regional Price Checker](https://apify.com/tidytools/regional-price-check) | "What does spotify.com/premium cost in the US, Singapore, the UK and Taiwan?" | per region checked, failed regions free (see the Store page) |
| [Places Database](https://apify.com/tidytools/places-database) | "List dentists in Berlin with websites and emails." | $1 per 1,000 places; contact enrichment $3 per 1,000 websites with a contact found |
| [Job Search (ATS Jobs Index)](https://apify.com/tidytools/ats-job-search) | "Which companies are hiring data engineers in the US this week?" | $1.50 per 1,000 jobs |
| [Google Ads Transparency Scraper](https://apify.com/tidytools/ads-transparency) | "What Google ads is Zapier running in Germany this month?" | $1.50 per 1,000 ads; ad text and details optional |
| [Domain Authority Checker](https://apify.com/tidytools/domain-authority) | "Which of these 50 sites has the most referring domains?" | $3 per 1,000 domains; unknown domains free |
| [YouTube Transcript Scraper](https://apify.com/tidytools/youtube-transcript) | "Get the transcript of this YouTube video and summarize it." | $2 per 1,000 transcripts; videos without one free |
| [Google Trends Scraper](https://apify.com/tidytools/google-trends-scraper) | "Compare search interest for 'ai agents' vs 'chatbots' in the US over 5 years." | $2 per 1,000 term reports; trending searches $0.50 per 1,000 |
| [Amazon Scraper](https://apify.com/tidytools/amazon-product-scraper) | "What are the top 10 Best Sellers in Electronics and their prices?" | $3 per 1,000 products; search and list rows $1 per 1,000; failed pages free |
| [E-commerce Price Tracker](https://apify.com/tidytools/product-price-tracker) | "Has the price of these 20 products changed since yesterday?" | $2 per 1,000 products; unchanged re-checks $1 per 1,000 |
| [Bulk PageSpeed Insights](https://apify.com/tidytools/pagespeed-insights-bulk) | "Check Core Web Vitals for these 30 URLs on mobile." | $2 per 1,000 measurements; failed ones free |
| [Website Traffic Rank Checker](https://apify.com/tidytools/website-traffic-rank) | "Rank these 100 domains by traffic." | $2 per 1,000 domains; unlisted free |
| [Domain Overview](https://apify.com/tidytools/domain-overview) | "Give me tech stack and hiring signals for these 50 company sites." | $10 per 1,000 domains |
| [Backlink Checker & Link Gap](https://apify.com/tidytools/backlink-gap) | "Which sites link to my competitors but not to me?" | $1-2 per 1,000 rows |
| [SEC Form D Scraper](https://apify.com/tidytools/sec-form-d-scraper) | "Which startups filed a Form D in the last 3 days?" | $5 per 1,000 filings |
| [Polymarket & Kalshi Scraper](https://apify.com/tidytools/polymarket-kalshi-scraper) | "Top 20 prediction markets by 24h volume with current odds." | $1 per 1,000 markets |
| [Y Combinator Scraper](https://apify.com/tidytools/y-combinator-scraper) | "List YC Fall 2026 companies hiring engineers." | $2 per 1,000 companies; jobs $1 per 1,000 |
| [Eventbrite & Luma Events](https://apify.com/tidytools/eventbrite-luma-events) | "Find AI meetups in San Francisco in the next 30 days." | $2 per 1,000 events |
| [AI Page Classifier](https://apify.com/tidytools/ai-page-classifier) | "Classify these product pages by industry, page type and topic." | Pay per event; see Store page |
| [SEO Audit Crawler](https://apify.com/tidytools/seo-audit-crawler) | "Audit these pages for technical SEO issues and fix hints." | Pay per event; see Store page |
| [Bulk URL Status Checker](https://apify.com/tidytools/bulk-url-status-checker) | "Check these URLs for HTTP status codes and redirect chains." | Pay per event; see Store page |
| [YouTube Video Transcript](https://apify.com/tidytools/youtube-video-transcript) | "Get timestamped captions for these public YouTube videos." | Pay per event; see Store page |
| [Google Maps Email Extractor](https://apify.com/tidytools/google-maps-email-extractor) | "Add public website contacts to these Google Maps place rows." | Pay per event; see Store page |
| [Bulk Website Contact Extractor](https://apify.com/tidytools/website-contact-extractor-bulk) | "Find public emails, phones and social links for these domains." | Pay per event; see Store page |
| [TikTok Transcript](https://apify.com/tidytools/tiktok-transcript) | "Transcribe speech from these public TikTok videos." | Pay per event; see Store page |
| [Website Email Finder for CRM](https://apify.com/tidytools/website-email-finder-crm) | "Fill missing email cells from the company websites in this list." | Pay per event; see Store page |
| [Facebook Ads Library Scraper](https://apify.com/tidytools/facebook-ads-library-scraper) | "Find Facebook and Instagram ads for this keyword or Page." | Pay per event; see Store page |
| [Podcast RSS Transcriber](https://apify.com/tidytools/podcast-rss-transcriber) | "Transcribe these public podcast RSS episodes." | Pay per event; see Store page |
| [Audio to Text Files](https://apify.com/tidytools/audio-to-text-files) | "Transcribe these uploaded or direct audio files." | Pay per event; see Store page |
| [Video Transcript Files](https://apify.com/tidytools/video-transcript-files) | "Turn this direct video file into a transcript and subtitles." | Pay per event; see Store page |
| [Website Role Email Scraper](https://apify.com/tidytools/website-email-scraper-roles) | "Find public info, sales and support mailboxes on these sites." | Pay per event; see Store page |
| [Text to Speech](https://apify.com/tidytools/text-to-speech) | "Turn these texts into audio files." | Pay per event; see Store page |
| [Time Series Forecast](https://apify.com/tidytools/time-series-forecast) | "Forecast this sales time series from CSV or JSON." | Pay per event; see Store page |
| [Company Team and Leadership](https://apify.com/tidytools/company-team-leadership) | "Find names and titles published on these company team pages." | Pay per event; see Store page |
| [AI Answer Visibility](https://apify.com/tidytools/ai-answer-visibility) | "Check Gemini brand mentions and cited URLs for these prompts." | Pay per event; see Store page |
| [B2B Lead Lists by City](https://apify.com/tidytools/b2b-lead-lists) | "Find public business contacts for this supported US or Canadian city." | Pay per event; see Store page |

The three paid engines above remain listed alongside their focused variants. Use the main engine when its broader input fits your task; use a variant for its specific input format or workflow. Prices and available options are defined on each Store page.

## Connect

**OAuth (recommended):** add the URL above as a remote MCP server; your client opens an Apify sign-in the first time.

**API token:**

```json
{
  "mcpServers": {
    "tidytools": {
      "url": "https://mcp.apify.com/?tools=tidytools/company-website-enrichment,tidytools/website-contact-extractor,tidytools/website-markdown-crawler,tidytools/document-to-markdown,tidytools/audio-transcriber,tidytools/ai-crawler-access-checker,tidytools/smart-fetch,tidytools/regional-price-check,tidytools/places-database,tidytools/ats-job-search,tidytools/ads-transparency,tidytools/domain-authority,tidytools/youtube-transcript,tidytools/google-trends-scraper,tidytools/amazon-product-scraper,tidytools/product-price-tracker,tidytools/pagespeed-insights-bulk,tidytools/website-traffic-rank,tidytools/domain-overview,tidytools/backlink-gap,tidytools/sec-form-d-scraper,tidytools/polymarket-kalshi-scraper,tidytools/y-combinator-scraper,tidytools/eventbrite-luma-events,tidytools/ai-web-data-extractor,tidytools/image-to-text-ocr,tidytools/ai-page-classifier,tidytools/seo-audit-crawler,tidytools/bulk-url-status-checker,tidytools/youtube-video-transcript,tidytools/google-maps-email-extractor,tidytools/website-contact-extractor-bulk,tidytools/tiktok-transcript,tidytools/website-email-finder-crm,tidytools/facebook-ads-library-scraper,tidytools/podcast-rss-transcriber,tidytools/audio-to-text-files,tidytools/video-transcript-files,tidytools/website-email-scraper-roles,tidytools/text-to-speech,tidytools/time-series-forecast,tidytools/company-team-leadership,tidytools/ai-answer-visibility,tidytools/b2b-lead-lists",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

You need a free Apify account; runs are billed by each Actor's event pricing. Only want a few tools? Keep just those in `?tools=`.

Besides the forty-four tools, the server adds Apify's standard helpers (`get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, `abort-actor-run`) so the agent can fetch results of longer runs.

## How it works

The server is Apify's official MCP server (`com.apify/apify-mcp-server`). The `tools` parameter limits it to these forty-four Actors, so the agent sees forty-four focused tools instead of thousands. Each Actor's behaviour, limits and output fields are documented on its Apify page.

## Listing

The existing listing is `io.github.tidytools/tidytools-apify-tools`; this 1.0.4 update is prepared for publication (see [`server.json`](server.json)). Search: https://registry.modelcontextprotocol.io/v0/servers?search=tidytools

Source of this repo: https://github.com/tidytools/tidytools-apify-mcp

## License

MIT (this README and `server.json`, see [LICENSE](LICENSE)). The Actors themselves are paid services on Apify.
