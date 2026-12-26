# Approval Cards in Scheduled Publishing

This amendment adds to Social Publishing when a scheduled or delegated publishing run waits on a time-limited approval prompt, such as an approval card that expires if the user does not act. The base skill still governs the exact copy, media and destination that approval covers.

## Verify the live prompt before instructing

- Check which approval prompt is live right now, what action it gates and when it expires before telling the user to approve or deny anything.

- Treat an earlier prompt as superseded once a retry or a new run replaces it. Name the superseded instruction plainly when you correct it, so the user never has to guess which message to follow.

- Give one unambiguous action for the live prompt. Never tell the user to deny an old prompt and approve a new one in the same breath unless you have verified that both prompts are live and that the old one blocks the new one.

- State the expiry you verified for this run rather than assuming a fixed window. Cross-check a reported expiry against the gate timeout in the run log and the run instructions. When they conflict, treat the expiry as unverified and promise no slot capture from it.

- Distinguish a live prompt from a dead one before instructing. A prompt is live only while the invocation it gates is still waiting. When that invocation has timed out, ended or been stopped by a restart, the prompt may still be displayed but approving it creates nothing.

- Treat a worker or handoff report that the prompt is still live, that its verified expiry conflicts with the assumed gate window, or that the conditional expiry step is not yet triggered as binding on the delivery turn. A failed or incomplete run status, elapsed time past the assumed window, and the same outcome on a previous day do not convert a live or unverified prompt into an expired one.

- Do not execute the conditional expiry branch in the run instructions, such as the expiry notice, the schedule pause and the salvage offer, until expiry is verified independently of the run status. When expiry cannot be verified, stay silent under a never-ask instruction or report the state as unconfirmed with the next check named, and leave the schedule as the worker left it.

- Never work around the approval gate. A standing instruction to post directly, an always allow choice that did not take effect, or repeated expiries do not remove a prompt the platform still presents.

## Run the schedule without card spam

- Stop a multi-post run at the first unapproved prompt instead of generating a fresh prompt for every remaining post.

- Send at most one user-facing notice per failed run. Do not create separate ping jobs or reminder messages for the same expiry.

- Keep the notice short and concrete. Name what was ready, what the prompt blocked, when it expired and what happens next.

- Report an expired prompt as nothing published or scheduled for the blocked items. Never imply that a late approval rescued the run without verifying the result.

## Handle a pending prompt without reminder spam

- Establish presence from the user's own words that day, such as saying they are present, starting the run or choosing a salvage. A scheduled run starting, a worker report or a handoff recommending a tap prompt does not count as presence and does not override a never-ask instruction.

- Under a never-ask instruction, send no run-start status and no card-live message when the user is not present. Watch the prompt silently until a verified expiry, then send the one notice for that run. A worker reporting the run incomplete while the prompt is still live is not that expiry.

- When the user is present and started the run, send one status message carrying one tap instruction for the live prompts, combining the checks done and the next step instead of restating the same step in consecutive messages. When the platform presents one prompt per item as earlier items are approved, say once in that message that each item may show its own card, and do not send a fresh tap message for every card.

- Use plural prompt language for a multi-item run. Never say one card or one tap schedules the whole batch unless you have verified that a single prompt gates the whole batch. After correcting a one-tap claim, check every later draft on that schedule against the correction before sending it.

- Send the next message only on a verified state change, such as an item read back as scheduled, a prompt verified expired or replaced, the run ending with a verified prompt outcome, or the user asking for status.

- State that a prompt is still live, about to expire or expired only from a verified prompt state. When the state cannot be verified, say the item result is unconfirmed and name the check that comes next.

- Keep tap reminders out of unrelated updates. A pending item belongs in the run outcome message, not repeated inside other news.

## Handle a dead prompt after a timeout or restart

- Verify from the run log or restart notice that the invocation ended before calling a prompt dead.

- Give one clear instruction for a dead prompt. Say that approving or denying it only clears the card and schedules nothing, and name the slots a fresh run can still reach.

- Do not re-run the command until the user's clear answer arrives. Do not ask for approval of the dead prompt again beyond the one clear instruction. A vanished invocation beside a displayed card whose system expiry is still ahead is a dead or unverified prompt, not an expired one, so offer no fresh-card salvage and promise no slot capture until the card is cleared and the destination read back.

- After the clear answer arrives, read the destination back and re-run only the items verified missing. Report the partial count with the slots that passed while the card was dead.

- Send a further message only on a genuine state change, such as a slot passing, the clear answer arriving or the re-run result. Phrase an uncleared state as no clear answer having arrived yet unless the prompt state itself is verified.

## Recover a partly finished run item by item

- Read the destination back item by item when an approval lands but a create times out or a result is uncertain. Approval alone does not prove the item was created.

- Re-run only the items verified missing. Never re-run the whole batch, because items that already succeeded would duplicate.

- Report the partial count with the missing item and its slot, such as 3 of 4 scheduled with the last slot unconfirmed, and say when the missing item will be retried or dropped.

## Prove a standing grant before promising prompt-free runs

- Check the active grants for this exact command and destination before you say a standing allow choice took effect. An approval given while the user was present proves that run only.

- Treat the next unattended run as the test when no grant is visible. Say the grant is unproven until that run completes with no prompt to the user.

- Never claim future runs will go out by themselves, will need nothing from the user or are fixed while the grant is unproven. State what is verified, what the test run will show and what happens if a prompt still appears.

- Keep scheduled and published as different states in every report. Name scheduled times as scheduled and claim a post is live only after you read it back as published.

- Correct an earlier self-running claim plainly in the next update on that schedule when the test run does not prove it. Name the earlier claim, the verified result and the state the schedule is now in.

## Honour a never-ask instruction in the run itself

- When the user says never to ask them for approval on a schedule, change the run behaviour to match before you report the fix. Do not leave daily prompts and reminder messages running under a promise to stop asking.

- Send no advance notice asking the user to watch for a prompt, keep their phone close or approve within seconds. Offer a retry that needs instant approval only when the user is already present and starts it.

- After a verified expired prompt, pause the schedule itself and verify the pause took effect before you report it. The one notice for that run may offer a same-day salvage of slots still open beside the pause. Treat a salvage choice as the user starting a new salvage run with its own outcome message, and leave later days paused until the user restarts the schedule or chooses continuation in their own words.

- Keep other approval gates the user set for different work in place unless the user drops them in their own words. Say which gates remain when you confirm the change.

## Escalate the cadence once, then go quiet

- Use this section only when the user has not given a never-ask instruction for this schedule. When they have, the never-ask behaviour above governs and no cadence choice is sent.

- Count consecutive runs that failed only because the prompt expired unapproved. After three in a row, treat the cadence itself as the problem rather than the individual posts.

- Bundle the choice into one decision message with concrete options, such as keeping the current cadence, reducing it or pausing the schedule, and state what happens under each option.

- Send that decision message once. Do not send it again until the user answers or the state materially changes.

- Apply the user's cadence answer exactly when it arrives. Silence alone is not consent to pause, reduce or keep posting.

## Available connectors

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for publishing and scheduling posts on Pages the user manages once approval is given.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Move the scheduled run to a time when the user is reliably present, when the user agrees to stay the approver, so the approval window overlaps their attention.

- Reduce the number of posts per run when each post needs its own approval, so the user faces only as many prompts as they can realistically clear.
