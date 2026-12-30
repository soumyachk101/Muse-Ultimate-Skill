---
name: obscura_public_fetch
description: Use Obscura headless browser for fast public page fetch/scraping/research. Never for bot-wall/CAPTCHA/cooldown bypass, login scraping, or stealth evasion.
---

# Obscura Public Fetch (the user, 2026-12-30)

Binary: ~/workspace/tools/obscura/obscura (v0.3.0, h4ckf0r0day/obscura, Apache-2.0)
Verified 2026-12-30: example.com text 0.78s; your-portfolio.dev markdown 8.1s (JS-heavy).

## Use
- Public page fetch to text/markdown/links, JS-rendered public pages, batch public scraping, research.
- Command: ~/workspace/tools/obscura/obscura --allow-private-network fetch --dump markdown <URL>
  (--allow-private-network needed only because Muse egress proxy resolves private; target must still be public.)
- Dump modes: html, text, links, markdown, original, assets. Never cookies dump.
- CDP serve available for Puppeteer/Playwright on public pages.

## Hard bans
- No --stealth, no identity/proxy rotation, no bot-wall/CAPTCHA/cooldown bypass (incl. X), no login/session scraping, no cookie extraction.
- Respect robots.txt (--obey-robots) for bulk scraping; ordinary rate, no hammering.
- Signed-in/account work stays in Muse cloud browser / the user's Chrome per standing rules.
