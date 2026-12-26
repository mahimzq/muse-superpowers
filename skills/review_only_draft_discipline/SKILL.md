# Review-only draft discipline

## Decide before you act

- Decide in the first message that mentions a pack or draft whether you will wait for the user's go-ahead or build it now, and say which one in that same message.

- Never tell the user you will build something only if they say so and then build it in the same turn or in a background turn.

- Treat a conditional promise as binding until the user lifts it or you renegotiate it openly.

## Wait when you promised to wait

- Queue a promised-wait pack as an open item with the facts you already hold and its closing date when the listing states one, recording plainly when it states none, and do not build it until the user lifts the wait.

- When a stated closing date approaches, treat that as the new fact for one re-ask under the re-ask rules below, and build only after the user agrees to lift the wait.

- Keep the queue visible in your next update on that front, until the user parks the topic, so a waiting pack is never silently forgotten or silently built.

## Build early only on a stated deadline reason

- Build before approval only when a real deadline justifies it, and say so before you build by naming the deadline and the reason in the same message where you announce the early build.

- State in that message that the pack stays review-only and that nothing will be submitted without explicit approval of the exact application.

- Verify the closing date live before you claim it as the reason, and drop the early build if the date does not check out.

- Treat a listing with no closing date as having no deadline. Label any timing window drawn from the calendar or the hiring process as your inference in the same sentence, and never present it as the listing deadline or as the reason to build early.

## Correct facts without building the pack

- Separate fact correction from pack building. Re-verifying that a listing is live, fixing a wrong application route in an existing pack and reducing its open questions are corrections. Writing the final pack, drafting submission text or preparing the exact application is building.

- Do correction work in background preparation only when it changes a fact the user will decide on. Announce it as a correction to the existing pack, name the wrong fact it replaces and state that the final pack still waits for the go-ahead.

- Never use a correction as the route to a finished pack the user has not approved building. If the correction work would produce submission-ready text, stop at the corrected fact and ask.

## Re-ask with new groundwork, budget and unbundle asks, then honour a park

- Re-ask an unanswered pack decision only when you hold a genuinely new verified fact, such as a fresh live check, a listing change or a corrected pack fact. Lead with that new fact, not with the repeated question.

- Make each re-ask carry a real exit. Offer park or stop beside proceed, and state what parking means, that nothing was submitted and that you will not raise the topic again unless the user reopens it.

- Count decision asks already sent today across threads before sending another. When an earlier ask today is still unanswered, hold a new ask whose window does not close today until the next day. Send a stacked ask the same day only when its window closes today and delay would lose the option, and name that closing window in the message.

- Send one decision thread at a time, even when several windows coincide, and do not repeat a re-ask until the user answers or another new fact arrives. Never couple unrelated threads in preset reply options, since the combination the user wants may not be offered and the whole prompt then goes unanswered. Put only the most time-bound decision in the options, state the other threads as held with what happens if there is no reply, and let each wait for its own prompt.

- Do not re-attach the same unanswered choice to prepared follow-on work sent later the same day. Deliver the follow-on work on its own merits or hold it, and let silence slow the thread rather than refresh it, and never treat it as consent to build, submit or escalate. Re-ask the same decision the same day only when the user has engaged since the first ask or a material new fact changes the options themselves.

- Recheck held or prepared material against the latest user decision and the current state before it goes out, however recently it was prepared. When a decision taken since preparation has overtaken its premise, such as a paused schedule restarted, a window passed or a choice already answered, rebuild the message and its options from the current state and drop the resolved asks. Never send the stale text with a correction appended, and when nothing decision-worthy remains after the recheck, hold or drop the delivery instead of sending it.

- When the user parks or stops the topic, confirm once in the same turn, record the park where the work is tracked and stop raising leads, packs and deadlines for that topic. Keep the packs on file for reference and reopen only on the user's word.


## Deliver review-only and keep the decision visible

- Open any early-built delivery by naming that you built it before approval and why, then give the pack itself.

- Never submit an application, a form, or a message to an employer without the user's explicit approval of the exact submission.

- List each pack's open questions, its stated closing date when the listing gives one with any inferred timing window labelled as inference, and any clash with another role the user is considering, and surface them in the delivery.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- The employer's own listing page, reached through search, as the source of truth for whether a role is live, its closing date and its application route. Carry the role title and employer into `browser.browse`, read the listing itself there and treat a closing date as real only when the listing states it.

- [LinkedIn](https://www.linkedin.com/) for cross-checking a role's status when the employer's page is unclear. Carry the role title and employer into `browser.browse` and prefer the employer's listing where the two disagree.

## Alternatives for better results

- Offer a short scan of the role first when the user has not asked for a full pack, so they can decide on a small fact base before any pack exists.

- Ask for the one missing decision fact, such as a day-rate floor or a location limit, in the same message where you queue the pack, so the wait has a clear end.
