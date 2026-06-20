[Firecrawl Site Mapper](https://apify.com/alizarin_refrigerator-owner/firecrawl-site-mapper?fpr=data)

Discover all URLs on a website using Firecrawl's Map endpoint. Perfect for competitor analysis, site audits, and content gap discovery.

**BYOK (Bring Your Own Key)** -- you provide your own API credentials.

---

## Before You Start

This actor requires your own API credentials to fetch real data.

**Where to get your key:** Your Firecrawl API key. Get one at firecrawl.dev

You can test with **Demo Mode** first (free, no key needed) to see the output format before committing.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true,
  "url": "https://example.com"
}
```

### Run with real data

```
{
  "demoMode": false,
  "url": "https://example.com",
  "limit": 100,
  "includeSitemap": true,
  "firecrawlApiKey": "YOUR_API_KEY_HERE"
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `url` | string | - | Yes* | The website URL to map (e.g., [https://example.com](https://example.com)) |
| `search` | string | - | No | Optional search query to filter URLs (e.g., 'pricing' to find pricing pages) |
| `limit` | integer | `100` | No | Maximum number of URLs to discover |
| `includeSitemap` | boolean | `true` | No | Include URLs from the website's sitemap |
| `country` | string | - | No | Country code for geo-targeted results (e.g., 'US', 'GB') |
| `languages` | array | - | No | Language codes to filter content (e.g., ['en', 'es']) |
| `firecrawlApiKey` | string | - | Yes* | Your Firecrawl API key. Get one at firecrawl.dev |
| `webhookUrl` | string | - | No | URL to receive results via webhook when complete |
| `demoMode` | boolean | `true` | No | Run in demo mode with sample data (no API key required) |

*Required when Demo Mode is off.

---

## Troubleshooting

### "API key is required"

You have Demo Mode turned **off** but didn't provide an API key. Either:

- Turn Demo Mode **on** to test with sample data
- Add your API key in the input

### "API error 403" or "Unauthorized"

Your API key is invalid, expired, or doesn't have access to this specific API endpoint. Double-check your key and account permissions.

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- API key without proper permissions
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**