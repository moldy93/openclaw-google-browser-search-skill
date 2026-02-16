---
name: google-browser-search
version: 0.1.0
description: Google web search via OpenClaw browser, as a fallback when web_search providers are unstable.
homepage: https://github.com/moldy93/openclaw-google-browser-search-skill
metadata:
  { "openclaw": { "emoji": "🦞", "category": "search", "visibility": "local" } }
---

# google-browser-search

Use this skill for Google web search via OpenClaw browser when `web_search` (Brave/Perplexity/Grok) is rate-limited or unstable.

## What it does

- Launches OpenClaw browser profile.
- Executes a Google search.
- Extracts top result links from the rendered search page.
- Returns a compact list of result links.

## Usage

Run:

```bash
./bin/google-search "your search query"
```

Example:

```bash
./bin/google-search "openclaw github proposals"
```

The script prints a Markdown list of result links and leaves browser stopped on exit.

## Notes

- Requires `openclaw browser` CLI access and a working Chrome/Chromium profile.
- This is intended as a **fallback** path, not replacement for `web_search`.
- For normal structured web search, keep `tools.web.search.provider` configured (Brave/Perplexity/Grok).

## Security / Safety

- Runs browser automation through the local machine profile.
- Keep this skill scoped to trusted, explicit user-triggered tasks only.
- If Google changes layout, result parsing may need updating.
