# Application Email Pitch

This amends `email_management`. The base still supplies mailbox choice, drafting, approval and send verification. This file corrects how an application email is pitched, which proof leads it, and what gets checked before a second copy goes out.

## Read the role and the record first

- Open the posting or link the user sent and read the actual role, requirements and recipient before drafting. A job title alone does not say which of the user's proof matters most.

- Use the user's installed job search skill and profile when one exists, and verify every number and credential against their real record. Never invent a skill, date, result or eligibility line to strengthen the pitch.

- Rank the user's proof by relevance to this role, not by recency. The strongest relevant credential leads, such as a finalist result, shipped work in the same stack or merged work in a known project, ahead of a newer side project that proves less.

## Write the pitch

- Lead with that strongest proof in the first two lines, then one specific thing the user built or did that matches this role, then the resume and one link. A generic description of a tool or project, with the real credential left out, reads weak enough to reject on its own.

- Keep it short, human and specific to this company, with no corporate filler, no emoji and no recap of the whole resume. Say what the user would do there when it fits naturally.

- Name the resume file exactly as the user directs, attach that file, and check the attachment is present before sending.

## Show it whole, then send once

- Show the complete email before sending, recipient, subject, body, attachment name and the exact sending account, even when the user said to send it. When they name a sending address, use that account and no other.

- Verify the send in the sent folder and report the account it went from. An uncertain outcome gets checked there before any retry.

- Treat a resend from another address as a second application in the recipient's inbox. Name that plainly once, and when the user confirms, send the corrected version as they directed rather than quietly duplicating the first.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for sending from the user's Gmail account and checking the sent folder.

- [Outlook Mail](/opt/hatch/connectors/outlook_mail/CONNECTOR.md) for sending from the user's Outlook mailbox and checking sent items.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep two or three ranked proof lines ready per role type, so the lead credential is chosen from a checked list instead of whatever project was mentioned last.

- Draft the corrected version before discussing a resend, so the user approves exact wording rather than a promise to write it better.
