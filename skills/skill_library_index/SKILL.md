# Skill Library Index
Created 2026-12-30 to use skill libraries safely. Libraries are catalogs of hundreds/thousands of SKILL.md files; bulk-installing unaudited would bury the user's tuned skills and import login/remote-control/credential patterns. This index is the safe way they get all of them: pick on demand, audit, adapt, install individually.
## Known libraries (verified exist 2026-12-30)
- aicodedecode/awesome-muse-skills — large Muse catalog, originals + curated imports; imports often lack source in index, treat as leads to verify.
- muse-skill-collection/muse-skills-collection — 293 skills in 10 themed packs; licences mostly MIT/Apache, some share-alike/non-commercial flagged, some unstated.
- AdityaRaj2434/awesome-muse-ai-skills — 66 curated, practical subset advice.
- jasonbitsmith/muse-skills — 300 Chinese skills (per secondary listing, unverified here).
Exact 5 libraries from mayorxbt article: unverified, article full list not retrievable.
## On-demand install procedure (every time)
1. Name the job; search libraries + web for matching skill; prefer original repo over import copy.
2. Read full SKILL.md + repo: licence, author, activity, scripts/binaries, network calls, credential/login/remote-control asks.
3. Reject/flag: opaque binaries, install scripts piping to shell, credential harvesting, remote device control, scraping signed-in accounts, licence unstated for reuse.
4. Adapt markdown instructions into ~/workspace/custom-skills/<name>/SKILL.md tuned to the user rules; do not run untrusted code.
5. Add to ~/workspace/personalization/SKILLS-ALWAYS-USE.md with when-to-use; report installed + skipped reasons.
Bulk npx skill links the user sends become a saved skill via this same audit.
