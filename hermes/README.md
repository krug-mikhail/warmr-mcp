# Warmr for Hermes Agent

Plan, schedule and publish posts on Instagram, TikTok, LinkedIn and YouTube Shorts from Hermes. [Warmr](https://warmr.pt-pro.ch/en/) is a social media scheduler made in Lausanne, Switzerland. It publishes through the official APIs of each network, at the planned time.

This package connects Hermes to Warmr's hosted MCP server and adds two short skills, `plan-posts` and `review-results`. It is configuration and Markdown only.

You need a Warmr account. The [free plan](https://warmr.pt-pro.ch/en/pricing) covers 12 posts a month per network and includes the assistant connection.

## Install

```bash
hermes plugins install warmr
hermes plugins enable warmr
```

## Sign in once

Add this to your profile's `config.yaml`:

```yaml
mcp_servers:
  warmr:
    url: "https://warmr.pt-pro.ch/app/mcp"
    auth: oauth
    trust: untrusted
```

Then run:

```bash
hermes mcp login warmr
```

Your browser opens Warmr. Sign in, choose your workspace and allow the connection. You can revoke it at any time in Warmr, under MCP.

This entry replaces the package's own server entry, so keep `trust: untrusted`. Hermes then asks you before each tool that can change something.

## What you can ask

Name Warmr in your first request. The two skills stay out of general questions about social media.

- "What is planned in Warmr for the next 7 days?"
- "With Warmr, prepare a Reel from my latest video, with a caption about our Christmas opening hours."
- "Schedule it for Thursday at 18:00 on Instagram." (continues the task above)
- "Which Instagram comments still need a reply in Warmr?"

## Disclosure

- **Hosted only.** The package has no code that runs on your machine and reads no files outside its folder.
- **Network.** Every tool call goes to `https://warmr.pt-pro.ch`, run by Pro Digital Services Sàrl in Lausanne. Post texts, times and the files you upload are sent there so they can be published.
- **Sign-in.** Hermes stores the token. You connect each social network inside Warmr, on that network's own sign-in screen. The agent never sees those sign-ins.
- **What it can publish.** Posts on the accounts you connected, and public replies to Instagram comments. The server refuses to schedule a post, change its time or send a reply until the call carries your confirmation.
- **After you schedule.** A scheduled post goes out from Warmr's servers even if Hermes is closed. Cancel it in Warmr or ask the agent to cancel it.
- **Uploads.** `create_upload_link` returns a link that works once, for 15 minutes. The agent can send a file there with `curl`.
- **Not pinned.** The tools are served by the remote server and are not covered by the commit pinned in the Hermes catalog. Their names are in French.
- **Source.** The server is a proprietary service. This repository holds its connection settings and the skills.

[Privacy](https://warmr.pt-pro.ch/en/privacy) · [Terms](https://warmr.pt-pro.ch/en/terms) · [Support](https://warmr.pt-pro.ch/en/support) or info@pt-pro.ch
