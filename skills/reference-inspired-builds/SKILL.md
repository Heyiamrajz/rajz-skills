---
name: reference_inspired_builds
description: Build an improved version of a site, game, app or tool, exploring the reference first and testing against it.
---

# Reference Inspired Builds

## Explore before building

- Inspect the reference the user shows before proposing a build. Open it, note what it actually does, what data it uses and where it feels weak, rather than describing it from its name or a search snippet.

- Answer how it works while the user is still asking how it works. Questions about maps, assets, hosting, realism or cost are exploration, not a go-ahead, and starting a build then earns a stop.

- Start building only on a clear go-ahead. Restate the scope in one line when you start, so a wrong scope is cheap to correct.

- Confirm once whether the new version replaces, merges into or stays separate from an existing build or repository. Separate things stay separate, and asking the same scope question again reads as not listening.

- Keep the experience inside the build when the user wants that. Replace a card that sends the user to an external site with the same activity built in, and label practice content as practice when it is not the live source.

- List every surface the change must land on before starting, such as a Space, a public website and a repository. Updating one surface leaves the others showing the old version, so verify each named surface separately and say which ones changed.

- Check for an existing version of the same thing before creating another one. When the user asks to merge duplicates into one, move the content, then verify the duplicate is actually deleted before saying only one remains.

## Set the fidelity bar

- Name what will be real, what will be generated and what will be simplified before building. Real place names on simplified streets is a different product from real streets, and the user judges the gap, not the intention.

- Prefer a smaller area done faithfully over a large area faked. A few streets with true layout, names and building shapes beat a whole city of identical blocks.

- Vary generated scenery the way the real place varies. Change height, colour, roof, windows, signs and frontage, because repeated identical buildings read as cartoon however good the map data is.

- Check the licence of every asset source, including map data, photos, models and sounds, before using it. Personal use does not remove licence terms, and imagery from a maps provider is not free to extract into a game.

- Say plainly when a fidelity wish needs manual work or a bigger budget. Offer the honest trade between realism, performance on the user's device and build time, then let the user pick.

## Write public copy the way the user asked

- Carry the user's copy rules into every page and every delegate brief, not just the first build. Plain human wording, no meta explanation of how the work was made, and no process talk the visitor does not need.

- Match a reference site's functionality without naming it. Never write that a tool is like, based on or a copy of the reference product, and search the finished copy for reference names before publishing.

- Show only the projects and tools the user wants shown. Remove unwanted or placeholder entries from portfolios and tool lists instead of leaving them for the user to spot.

- Give each tool its own view when the user selects it, rather than running every tool on one long page. A generic all in one page reads as unfinished even when the tools work.

- Define editing words by the job they do before building them. Editing a background removal means erasing leftover unwanted parts and restoring parts wrongly cut away, and photos open in a consistent fixed size stage with zoom rather than at full size.

## Test it the way the user will

- Play or use the first minute yourself before presenting it. Check that left moves left and right moves right on every input, the start point can be chosen where that matters, and the main action feels right.

- Listen to the sound and look at a screenshot at phone width. Poor audio, a cramped layout or a flat visual style are failures the user finds in seconds, so find them first.

- Compare the result against the reference point by point. Cover the features the user named as improvements, and fix basic controls and fidelity before adding extra features on top.

- Present an untested or partly faithful result as a prototype with its known gaps named. Call it improved only for the points you actually verified.

- Report what was checked and what was not. A passing build or a builder report is not proof the controls, sound or visuals are right.

- Exercise the feature with a real file on the live page, such as a real photo for background removal or a real scan for OCR. A blank page probe or a syntax check leaves accuracy and runtime untested, so name that limit instead of calling the feature fixed.

- Check the feature in the place the user will look for it, not only where it was easiest to add. A capability buried in a tools tab still reads as missing when the user opens the editor.

## Publish only after prerequisites

- Check the publishing route before promising it. Cover static hosting limits, whether progress or data needs a server, and whether the account actually has access to each target repository or site.

- Name what publishing replaces. An existing page or file that will be overwritten, and each separate destination, needs the user's yes once, recorded and then followed.

- Confirm publishing from evidence such as a live address that loads the new version. A push that failed on access, or an export that errored, means nothing is published yet, however finished the build looks.

## Close or delete cleanly

- Separate deleting the build from forgetting what it surfaced. Verify the build is gone, then state exactly what was deleted and what, if anything, is still remembered and why.

- Never claim everything is forgotten while retaining a detail from the build. Ask the user to settle any retained detail once, then do exactly what they decide.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for checking repository access and contents before promising to publish a build there.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [OpenStreetMap copyright](https://www.openstreetmap.org/copyright?locale=sco) for the licence and credit wording on map data. Carry the exact area into `browser.browse` when checking coverage, and verify streets, names and building outlines exist there before promising a faithful map.

## Alternatives for better results

- Build one small faithful slice first and let the user judge it before expanding. Their reaction to real streets in one neighbourhood settles the fidelity bar faster than any plan.

- Borrow the reference structure and improve the weak points the user names, rather than copying its content or assets. The goal is their better version, not a clone.

- Keep a short improvement checklist from the user's own words and tick it off visibly as each point is verified, so done means the list, not the build finishing.
