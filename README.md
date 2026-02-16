# openclaw-google-browser-search

Custom OpenClaw skill to run Google web searches through OpenClaw's built-in `browser` tool.

This is a fallback for environments where Brave/Perplexity search is rate-limited.

## What it does

- Starts the OpenClaw browser profile.
- Opens `https://www.google.com/search?q=<query>`.
- Takes a text snapshot and extracts top result links.
- Returns a compact Markdown list.

## Install

```bash
# from repo root
cd /Users/m/.openclaw/workspace/google-browser-search-skill
cp -R . ~/.openclaw/workspace/skills/google-browser-search
chmod +x ~/.openclaw/workspace/skills/google-browser-search/bin/google-search
openclaw skills refresh  # if needed by your setup
```

## Files

- `SKILL.md`: OpenClaw skill manifest.
- `bin/google-search`: executable helper script.
