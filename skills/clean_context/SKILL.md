# Clean Context (token hygiene)
Adapted 2026-12-30 from @mayorxbt list: Defuddle (kepano/defuddle), MarkItDown (microsoft/markitdown), Repomix (yamadashy/repomix), Gitingest (coderamp-labs/gitingest), RTK (rtk-ai/rtk), ripgrep, jq, DuckDB.
## Use when
Reading web pages, PDFs/docs, whole repos, or long command output for PRs, GSoC research, study notes.
## Steps
- Prefer clean markdown extraction over raw HTML; strip nav/ads/boilerplate before summarizing.
- For a repo, read targeted files with ripgrep first; pack whole repo only when structure truly needed, exclude secrets/.env/vendor, check output for credentials before sharing.
- Convert documents to markdown before analysis; keep source file untouched.
- Trim command output to relevant lines (errors, counts, failing tests); never paste huge logs into chat.
- Cite source URL/file for every claim taken from cleaned context.
Safety: do not install/run these tools from install scripts without audit; use already-available tools/browser fetch first. Never send private repo content to third-party ingest sites.
