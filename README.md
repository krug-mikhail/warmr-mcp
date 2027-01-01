# Warmr for AI assistants

Plan, schedule and publish posts on Instagram, TikTok, LinkedIn and YouTube from Claude Code, Gemini CLI, Cursor or any assistant that supports remote MCP servers.

[Warmr](https://warmr.pt-pro.ch/en/) is a social media scheduler made in Lausanne, Switzerland. It publishes through the official APIs of each network, at the planned time, even when your computer is off. This repository holds the connection settings and two short skills. The server is hosted, so there is nothing to run.

## Install

You need a Warmr account. The [free plan](https://warmr.pt-pro.ch/en/pricing) covers 12 posts a month per network and includes the assistant connection. Paid plans start at CHF 19 a month, excluding VAT.

**Gemini CLI**

```bash
gemini extensions install https://github.com/krug-mikhail/warmr-mcp
```

**Claude Code**

```
/plugin marketplace add krug-mikhail/warmr-mcp
/plugin install warmr@warmr
```

**Cursor and other clients**

Add this server to your MCP settings:

```json
{
  "mcpServers": {
    "warmr": { "url": "https://warmr.pt-pro.ch/app/mcp" }
  }
}
```

On first use, your browser opens Warmr. Sign in and allow the connection. No API key is needed, and you can revoke access at any time in Warmr.

## What you can ask

- "What is planned on my accounts for the next 7 days?"
- "Prepare a Reel from my latest video, with a caption about our Christmas opening hours."
- "Schedule it for Thursday at 18:00 on Instagram."
- "How did my Instagram do this month? Which post worked best?"
- "Which comments still need a reply?"

## What it can and cannot do

- 18 tools: accounts, media library, drafts, calendar, scheduling, statistics and Instagram comments.
- Posts are created as drafts. Warmr schedules a post, changes its time or replies to a comment only after an explicit confirmation of the exact details.
- If your workspace requires approval, an owner approves the post in Warmr. An assistant cannot do that step.
- YouTube: Shorts only. Comments: Instagram only. Statistics: Instagram, TikTok and YouTube, not LinkedIn yet.

## Data

Every call is limited to the workspace you sign in to. Hosting runs on Cloudflare. The [privacy page](https://warmr.pt-pro.ch/en/privacy) lists every provider.

## When something does not work

Each page lists the exact messages, their causes and the fix. They apply to any scheduling tool, not only Warmr.

- [Instagram won't connect](https://warmr.pt-pro.ch/en/instagram-not-connecting)
- [A scheduled Instagram post was not published](https://warmr.pt-pro.ch/en/scheduled-instagram-post-not-published)
- [Instagram says "Try again later"](https://warmr.pt-pro.ch/en/instagram-try-again-later)
- [A scheduled LinkedIn post was not published](https://warmr.pt-pro.ch/en/scheduled-linkedin-post-not-published)
- [What Instagram allows you to automate](https://warmr.pt-pro.ch/en/instagram-automation-rules)

## Help

[Support](https://warmr.pt-pro.ch/en/support) or info@pt-pro.ch, in French or English.

Made by Pro Digital Services Sàrl, Lausanne.
