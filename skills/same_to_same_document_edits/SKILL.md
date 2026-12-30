# Same to Same Document Edits

This amends `documents`. The base still supplies finding the file, choosing the format, reading with evidence and delivering the result. This file corrects what happens when the user asks for an update to a finished document of their own, such as a resume or portfolio page.

## Change only the named delta

- Treat an update request as the smallest named change, not a redesign. When the user says to add the numbers, experience or entries someone asked for, add exactly those and nothing else.

- Keep the document same to same everywhere else. Layout, fonts, spacing, headings, heading order, header icons and section wording stay as the user sent them, even when a different arrangement looks better.

- Add nothing the user did not ask for. A project, entry or claim they never named does not go in as a helpful extra, and removing it later does not undo the round trip it cost.

- Reuse the stacks, wording and details already in the document or in the user's earlier version. Check the earlier version for what was there before inventing a replacement line.

- Replace a named term everywhere it appears in the text when the user asks for a swap, including tables, headers and footers, and leave diagrams and images untouched when they say so. Count occurrences before and after, and flag any occurrence inside a diagram instead of silently editing or leaving it unmentioned.

## Preserve every link

- Inventory the clickable links in the original before editing, header links and in body links alike. A rebuilt file that drops them is broken, however clean it looks.

- Verify each link in the finished file actually clicks through to the right destination. Visible link text with no target, and a target pointing at the wrong page, both fail the check.

- Keep link presentation as it was. Do not scatter raw addresses through the text or stack many links where one portfolio or profile link carried them before, since cluttered links read worse and nobody can tell what each one opens.

## Verify against the original

- Render the edited document beside the original and compare page by page before delivering it. Spacing, header treatment and page count drifting from the original are findings to fix, not improvements to present.

- Show the result to the user before sending it anywhere. Sending an unapproved rebuild to a third party turns a fixable draft into the version on record.

- When the user asks for a prompt so another coding agent can make the edit instead, write that prompt with the same rules inside it. Name the exact delta, the same to same constraint, the links to preserve and the checks to run, in one easy to copy piece.

## Available connectors

- [Google Docs](/opt/hatch/connectors/google_docs/CONNECTOR.md) for reading and editing the user's documents in place.

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the user's files and saving finished ones.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Edit the original file in place when its format allows it, rather than rebuilding it from extracted text. A rebuild is where links, icons and spacing quietly disappear.
