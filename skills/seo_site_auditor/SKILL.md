---
name: seo_site_auditor
description: Technical SEO audit by triage — crawlability, indexability, metadata, structured data, Core Web Vitals, prioritized fixes. Use for your-portfolio.dev, chkthe user.in redirect checks, launches and migrations. Adapted 2026-12-30 from aicodedecode/awesome-muse-skills seo-site-auditor (original, MIT).
---

# SEO Site Auditor (the user)
Triage, not a 200-line checklist: crawl → find what blocks indexing/ranking → verify high-impact basics → prioritize by traffic at stake × effort. Search Console is the only source of truth for how Google sees the site; check it live, never quote rankings from memory.

## Workflow
1. Crawlability: robots.txt, meta robots, status codes, redirect chains (>2 hops = fix), JS-rendering (critical content in initial HTML, not only after JS). chkthe user.in + www must 301 to your-portfolio.dev — verify, he handles domains himself, advise/check only.
2. Indexability: noindex only where intended (staging leak to prod is the most expensive one-line SEO bug — check after every deploy), absolute self-referencing canonicals, accurate sitemap (no 404s/noindexed pages), Search Console coverage + Request Indexing actually clicked when they ask, not test-only.
3. Page-level (top pages): unique title 50-60 chars, meta description ~150 chars that earns the click, one H1, heading hierarchy, OG/Twitter cards render (OG 1200x630 under 90 KB, no PR counts on Open Source image), JSON-LD valid, image alt/compression/dimensions set (CLS).
4. Performance per template, not just homepage: LCP < 2.5s, INP < 200ms, CLS < 0.1; field data beats lab. Fix images/fonts/JS bloat first.
5. Content: thin/duplicate pages, keyword cannibalization (consolidate), internal linking depth ≤3 clicks. Keyword by type: exact-domain vs developer-portfolio vs OSS queries rank differently — report per query type with date checked.
6. Prioritize: blocking (noindex leaks, 5xx) → quick wins (titles, canonicals) → structural (linking, speed) → content.

## Hard stops
No keyword stuffing, no invented rankings/traffic, no chasing Lighthouse 100 over useful content. Portfolio UI stays the user's current design; he updates it himself, Muse checks/prompts and opens review PRs only, never merge/deploy unasked.
