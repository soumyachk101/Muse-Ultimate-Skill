# MuseLink Remote Control (approvals-on, audit-first)
Source: Aenvo/MuseLink (MIT, 1,018 stars when checked 2026-12-30). Dispatches tasks to local coding agents / sandboxed commands on the user's own computer. Article flags highest-trust, audit first, approvals on. Instruction-only adaptation: bridge/app NOT installed, no token created, nothing dispatched.
## Hard rules
- Never dispatch to the user's computer, run remote commands, or read/write the user's local files without the user's explicit per-task say-so naming device, folder, and task.
- Audit first before any setup: source, signing, token storage, tunnel exposure (prefer private/Tailnet over public), folder scope minimal, command execution off by default.
- Approvals stay ON for every high-risk action; Muse never self-approves or widens authorized folders.
- Prefer the user's existing routes first: the user browser extension, cloud workspace for code. MuseLink only when local-only files/agents are genuinely needed and they ask.
