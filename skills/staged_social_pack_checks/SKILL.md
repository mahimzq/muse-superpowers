# Staged social pack checks

This amendment adds to Social Publishing when posts for several days are prepared in advance and staged for scheduled runs. The base skill still governs voice, facts and approval of the exact post.

## Compare the whole window before the first run

- Lay every staged day side by side in one list before the first run. Compare captions, headlines and images across all staged days and against the most recent published posts on the same account.

- Treat a rolled or copied pack file as untrusted until compared. Give rolled items fresh captions and fresh images, and never let a copy stand in for a new day by default.

- Replace any item that repeats an earlier caption, headline or image, then compare the window again. Report the pack as unique only after the second comparison passes.

## Read every image and caption back exactly

- Read each staged image and check its text word by word. Confirm the headline spelling, the exact brand name and web address, and that no extra or missing word slipped in during generation.

- Regenerate any image that fails the readback, then read the replacement back as well. A fixed image earns its place only after the new readback passes.

- Check each caption for completeness against the pack standard, including its closing elements such as hashtags, a call to action or a link when the pack uses them. Fill a missing element while the pack is still staged, before any run schedules it.

- Confirm each image matches the platform format the run needs, such as exact dimensions and file type, at staging time rather than at run time.

## Verify the schedule mechanics per day

- Compute every slot timestamp in the destination timezone with a date tool, and state the timezone beside the times in the pack sheet.

- Dry run each staged day file before its run day. Confirm the run will schedule the staged files as they stand, without regenerating content at run time.

- Keep staged, scheduled and published as different states in every pack report. A verified pack is ready to schedule, and it is not scheduled until a run reads it back as scheduled.

- Report the pack with per day counts of what was verified, and name any item replaced during checks with the reason, so the user can see what the checks caught. Preserve those per day uniqueness, image readback and dry run results in delivery, carrying them into the user message or the attached pack sheet when a summary condenses the report. Never replace them with a bare verified claim, and claim only the checks the pack sheet evidences, so a sample readback is never reported as every image read back.

## Available connectors

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for publishing and scheduling posts on Pages the user manages once the staged pack is approved.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Stage one day at a time when the account is restarting or changing cadence. A shorter window makes duplicates easier to spot and cheaper to fix.

- Show the user one finished day first when the pack style is new. Approval of the style on a small sample prevents the same defect from repeating across every staged day.
