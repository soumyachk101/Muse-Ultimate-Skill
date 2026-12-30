---
name: muse_tan_x_reading
description: Read a public X post, full thread, replies, quotes or X Article fully before replying or summarising, browser-free where possible. Use when the user sends an X link or asks what a thread/article actually says. Adapted 2026-12-30 from nyanshiba/muse-tan (MIT, 714 stars at check).
---

# Muse-tan X Reading (the user)
Upstream is a Python custom connector using X's unofficial syndication endpoint: no browser, login or API key. Adapted instruction-only: connector code NOT installed, no script run. Pairs with x_public_reading.

## Workflow
1. the user sends an X link: read the whole thing first — post, author thread continuation, replies that change meaning, quotes, note-tweet/article full text — before any summary, comment or verdict. Never judge from the preview card.
2. Prefer the lightest public read that gets full text (browser.open/search fetch); signed-in browser only when the task needs interaction or the public read fails. Never assume a link is a portfolio prompt — read it, then decide what he wants.
3. Report: who, when, exact claim, numbers with check time, what is opinion vs fact. Quote sparingly (<=50 words), summarise the rest.
4. If he wants a comment: raw_human_social_copy + anti-slop, duplicate-check thread, caps and link-in-reply rules apply.
5. Instagram saved-collection images (upstream second skill): only the user's own collections, via connected Instagram connector; no scraping others' private content.

## Hard limits (upstream's own warning, kept)
Syndication endpoint is unofficial/undocumented, may break without notice. Single-post reading only: no bulk collection, no polling loops, no redistribution of fetched content, no login scraping, no bot-wall bypass. Blocked read = unknown, not zero.
