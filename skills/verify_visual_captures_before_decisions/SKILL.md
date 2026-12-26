# Verify visual captures before decisions

## Capture in the conditions the viewer will see

- Match the capture to the rendering the decision rests on. Use the viewport widths the viewer will use, including a mobile width when the page will be seen on a phone.

- Wait for fonts, icon fonts, images and scripts to finish loading before capturing. Check the page for failed font or image loads when the capture environment reports them.

- Treat a capture environment that cannot reach a font or image source as a known distortion risk. Inject the font locally, embed the assets in the page, or capture through a browser that loads them, and keep the original page unchanged while you do it.

- Capture every version in a comparison under the same conditions. Recapture all versions when the conditions differed, so no version loses for a capture artifact.

## Inspect every capture as evidence

- Read each capture image before it is shown. Look for fallback artifacts such as icon names rendered as words, blank or missing hero images, placeholder boxes, and text wrapping caused by a fallback font.

- Check the layout claims the capture will be used for. Count visible navigation items, confirm nothing overflows or hides, and compare the capture against live measurements such as element widths or item counts when they are available.

- Recapture when inspection finds an artifact. Keep the flawed capture on disk as a record, and mark the corrected capture as corrected with the reason.

- Hold the decision when a faithful capture cannot be produced yet. A delayed decision costs less than a choice made on distorted evidence.

## State what the capture can and cannot prove

- Name the capture conditions with the decision material, including the viewports used and any asset the capture still could not load.

- Keep visual evidence separate from other receipts. Report logic tests, measurements and live checks as their own facts, and do not let a clean test result stand in for a faithful picture.

- Say plainly when an earlier capture was misleading and what changed in the recapture. Name the artifact, such as icons rendering as words, so the viewer knows why the first picture differed.

- Ask for the viewer's own live check before a client showing when capture limits remain. Give them the live page or an offline file with the assets embedded, and say which parts their check still needs to cover.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Build the comparison as one page the viewer can open, with both versions at the same width, when stills keep hiding interaction states such as open menus or scrolled sections.

- Pair each capture with one measured receipt, such as a navigation fit count or a logic test result, when the picture alone cannot prove the layout holds.

- Show the live page in the browser beside the captures when the decision is close. A live view settles rendering questions that stills cannot.
