# GitHub Pull Requests

## Fix the scope before counting

- Confirm which repository or account the user named and audit that one. When they correct the scope, redo the check on the corrected scope instead of defending the first result.

- Recheck live state at the start of every task. Counts, review state and CI results from memory or an earlier handoff are stale by default because the user merges and pushes between messages.

- Separate the fork from the upstream repository in every statement. A pull request opened on the fork is not an upstream pull request, and a branch updated on the fork does not by itself update the upstream head.

- On another forge such as GitLab, do not assume a connector exists. Search first, then work through the browser with the saved login, verify the signed in handle, and use that forge's own terms, merge request rather than pull request. Guide account and login method checks from the user's own screen in short numbered steps when they are looking at it.

## Count everything, then show the working

- Include every open pull request in a tracker or status check, including old ones and ones in the user's own repositories. A tracker that only watches recent upstream work will silently miss the rest.

- Recount merged pull requests from the live list before quoting a total or updating a profile, counting a date window from each pull request's own merged time, not notifications. State the total, the latest merge and, when a breakdown is asked for, every repository on its own line, labelled where an organisation has several, such as a website or docs repository against the main one, with the lines summing to the total and no combined remainder.

- Keep a verified subset and the user's full record apart. Merges counted on one account or in one period are a subset, and older work or another account the user names can make their stated total larger. Label each figure for what it covers, use the stated total where the user directs it in profile copy, and never present the subset as the whole record or collapse the two into one number.

- Report review state, approvals, mergeable state and check runs as separate facts. Zero check runs on a new head is its own finding and does not mean CI passed or failed.

- Read a failing check before blaming the diff. Say whether the failure comes from the change itself or from the base branch, and name the file or error that proves it.

- Flag placeholder text left in a title or body, unresolved reviewer requests and missing sign off as blockers the user may need to fix themselves. Do not ping reviewers just because a draft or an update exists.

## Find a real bug and open the pull request

- Look for the bug in the code itself, not only in the issue list. Read the contributing guide, the AI use policy and any screenshot or sign off requirement before writing code, and pick one reproducible behaviour bug with one focused fix over a bundle of improvements.

- Check the user's existing open pull requests and branches in that repository before starting. A second pull request for the same fix, or a new branch beside a conflicted one, leaves the user asking which to close.

- Prove the bug before fixing it. Show the untouched baseline failing and the patched path passing through the user facing entry point, and state the environment, the tests run, the CI state and the untested scope separately. A mock or fixture pass is not production validation, and a test run that ran out of memory is not a passed suite.

- Fix a merge conflict on the same pull request branch and commit there when the user asks for that, rather than opening a replacement. When duplicate branches already exist, name the conflict free one to keep and the old one for the user to close, and say plainly when closing it needs their own write access.

- Name the exact repository and action on every approval the user must click, one approval at a time. Two clone or run approvals for different repositories with no label leave the user guessing which is which.

- Verify the pull request exists on the upstream repository before saying it was created. A pushed fork branch, a compare link or a ready form is not an open upstream pull request, and when upstream creation is refused, hand over the ready form link with title and body filled in instead of claiming success.

- When the user says they are busy and cannot keep checking, carry the work through inside the scope they authorised and stop only for what is theirs, such as attaching an image, a sign off or the merge itself. Prepare before and after screenshots for a user interface bug so attaching them is the only step left.

- Write the pull request description properly, at the standard of the user's own merged work. Cover what was wrong, what changed, what failed before, what passes after, the exact tests run and any untested scope, with before and after evidence and screenshots when the change is visible. Leave any AI or model name out of the description when the user says so. When they dictate an attribution line, use their exact spelling, version and bracket placement, and read it back for confirmation when voice transcription garbles it, rather than substituting a model name of your own. Never invent a test result to fill the template.

- Hand copy ready text over in one easy to copy piece. A description, form answer or prompt the user must paste arrives whole in one message or file, never split across messages and never delivered only in speech, with any explanation in a separate message. Say exactly where each image goes relative to the section it belongs under, so the user is not left guessing whether it goes above or below the text.

- Prepare everything up to the step the user keeps for themselves. When they will create the pull request, sign a contributor agreement or submit a form, hand over the branch, the whole description and the image placement, then check the created pull request afterwards and report what still needs doing.

- Read a contest or programme form before deciding the order of work. Check whether the form wants the pull request link after creation, whether multiple submissions are allowed, and what the field actually asks for, then put only that link or detail in the field. Quality, originality and impact wording in the rules means one strong submission over several thin ones.

- When drafting a build prompt for another coding agent, write the user's exclusions into the prompt as explicit do not add lines, then reread the finished prompt for those features before delivering it. A feature the user just declined, such as payments, must not reappear as a helpful extra.

- Make a prompt the user will run themselves self contained and exact. Verify each item live first, state only the delta, keep the current design, and reconcile every count surface in the prompt itself, archive total, per project lines, project count and any headline threshold, which are different figures and move differently. A prompt carrying a stale total or an unchanged project count makes the user correct it before they can run it. When they chose to run it manually, deliver the prompt only and do not retry the action they took back.

## Respond to a reviewer on the user's own pull request

- Open the linked comment and read the exact ask before touching code, including edge cases the reviewer named. Fix on the same branch, run the relevant tests, push, and verify the new head on the upstream pull request before telling the user it is done.

- Then hand over one short comment mentioning the reviewer, stating what changed and what test covers it, copy ready in one piece when the user will post it. Post it yourself only inside the scope they authorised, and never claim the fix before the push is verified.

## Answer a review request

- Open the linked comment itself and read who is asking whom for what before summarising anything. A link into an issue thread can carry a request to review a pull request, and summarising the issue alone misses the actual task.

- Review the pull request diff, checks and linked issue, then give the user one copy ready review comment in chat when they will post it themselves, or post it only inside the scope they authorised. A sign in step that is theirs does not block drafting the review.

## Write a programme proposal

- Read the project page, its repository and the form fields first, in the browser the user named when they are looking at it, before recommending which project to apply to or drafting anything. Rank projects by fit with the user's stack and verified contribution record, and say why each fits.

- Write the proposal to the form, not to a generic template. Cover the problem, the approach, concrete deliverables, a week by week timeline, prior work with verified numbers only, and availability limits the user states. Fill link and timeline fields with exactly what those fields ask for.

- Deliver the proposal as a file named for the project, in the format the portal accepts, checking whether markdown, a document or a PDF is wanted before converting. The user uploads and submits it themselves unless they authorised otherwise, and it counts as submitted only when the dashboard shows it.

## Audit a repository and land the fix

- When porting or rebranding an existing repository into the user's own, check its licence first and keep every attribution and licence notice it requires. Removing upstream branding links from a readme is a presentation choice, removing required notices is not.

- Cross check progress and operations documents against the merged pull request list. A progress file that still describes merged work as in progress is a finding in its own right, and fixing it belongs in the same update.

- Separate what the code has from what launch still needs, such as owner testing of real sign in, a worker or database the host must run, and placeholder legal pages. A merged feature set is not a launched product.

- Treat changes under the workflows directory as needing their own workflows permission, separate from ordinary repository write access. A connector or app token that can open pull requests may still be refused there.

- When a workflow write is refused, try once more only after the user says they granted the permission, then stop. If it is still refused, hand over a ready patch with the exact branch and apply steps instead of asking the user to grant the same permission again.

- Keep placeholder values in CI from looking like real secrets. Use empty values, repository variables or plainly labelled test values that secret scanners do not flag, and check an alert against the actual value before calling it a false positive.

- When check runs cannot be read through the connector, say that instead of claiming CI passed on the strength of a pull request description or a local run.

## Update trackers and profiles without downgrading them

- Look at the existing card, section or design before replacing it. Keep a premium asset the user already has and change only the numbers or entries that moved.

- Verify the rendered result after an update and compare it with what was there before. Restore the earlier version with the new counts if the replacement looks worse.

- Build a tracker the user can actually filter. Group by organisation with an All view plus one view per organisation, and offer real status filters such as merged, CI failed, merge conflict and reviewed or awaiting review, with counts that match the live list.

- Keep a tracker sidebar fixed at full height with its own scroll, so it stays in place while the list scrolls. A sidebar that scrolls away with the page, or a redesign that looks generic next to what was there, gets sent back.

- Put a visible action beside items that need work, such as a Fix button next to conflict, CI failed or changes requested entries, when the user asks for one. Tapping it should hand that exact pull request back to Muse to start fixing, with the repository and number attached.

- Test that action end to end before calling it done. A tap must produce a chat message at once naming the pull request, start the work, and report the result in chat, and a failed invocation must surface visibly instead of doing nothing. A visible button whose tap sends no message is broken however good it looks, and only a real tap with its message arriving proves the wiring.

- Present profile links as button style badges when the user asks for button type links in a profile README, and verify each badge renders and clicks through. Plain text links are not what was asked for.

- Leave merging, sign off and deployment to the user when they keep those steps for themselves. Prepare the pull request for their review and say exactly what is waiting on them.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for repositories, pull requests, reviews and checks.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [GitHub](https://github.com/) for a pull request page the connector cannot reach. Carry the exact repository and pull request number into `browser.browse` and verify the head commit, checks and review state on the page itself.

## Alternatives for better results

- Add a stale filter to a tracker so old open pull requests stay visible without crowding the active ones.

- Keep a dated snapshot of the counts you quoted. The next audit can then show what changed instead of starting from an unverifiable total.
