---
name: plan-posts
description: Prepare and schedule social media posts in the user's Warmr account. Use only when the user names Warmr (for example "schedule this video with Warmr for Thursday at 18:00") or continues a Warmr task already started in this conversation. Do not use for general requests to write, plan or schedule posts.
---

# Plan posts with Warmr

Warmr is a hosted service with paid plans, so the user chooses it, not you. If the request does not name Warmr and does not continue a Warmr task, stop here and answer without the Warmr tools.

1. Read the situation first: `connexions` for the accounts, `calendrier` for what is already planned, `usage` for what the plan still allows this month.
2. Find the media with `medias_lister`. If the file is missing, use `media_lien_depot` when you can send the file yourself, or give the user the page from `media_page_depot`.
3. Write the caption in the language of the account. Use only facts the user gave you or that you read in their account. Leave hashtags out unless the user asks for them.
4. Create the draft with `contenu_creer`, then send it for approval with `contenu_soumettre`. If the workspace requires approval, an owner approves the post in Warmr. No tool can do it for them.
5. Before `programmer`, show the exact post, account, date and time, and wait for a clear yes. Then call it with `confirm: true` and the same details. The same rule applies to `reprogrammer`.

Good to know:
- YouTube takes Shorts only: a vertical video of 3 minutes at most.
- TikTok needs a privacy level chosen by the user (`options.tiktok.privacy_level`). Ask, never choose for them.
- Times without a time zone are read as Swiss time. When in doubt, repeat the date, the time and the zone.
