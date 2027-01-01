---
name: github_repo_improvement
description: Audit, improve and publish GitHub repositories and sites, proving access, push, deploy and live state separately.
---

# GitHub Repo Improvement

## Inventory and access first

- List every repository in scope before improving any of them. Record public and private counts, the default branch, whether each one publishes a site, and which ones the user wants kept, hidden or removed.

- Verify access to each target repository with a real read. A connected account, an installation click or an all repositories selection does not prove a private repository is reachable.

- Explain approval prompts once and batch the work behind them. Selecting all repositories grants reach, while each write can still ask for its own approval, so repeated cards are not the same question being asked again.

- Confirm the exact account before acting on a repository, a registrar or a hosting dashboard. When the signed in account or a saved login belongs to a different identity, stop and name it instead of trying passwords against it.

## Improve without breaking what exists

- Read the current README, site and recent commits before changing a repository. Preserve working behaviour and unrelated files, and fix broken links, stale identity details and missing setup steps before adding new features.

- Search code, profile pages and published sites for any name, handle or link the user wants removed everywhere. Report where it was found and where the search came back clean, rather than assuming one edit covered every place.

- Keep private repositories private through every improvement and report. Never quote private repository contents in a public README, profile or site while improving them.

- Test or build each changed project where it can be tested, then read the pushed result back. After an uncertain write or a timeout, inspect the current state before retrying, because the first attempt may have landed.

- Give short stage updates while many repositories run in parallel. Name what is finished, what is still running and what is waiting on the user, so silence does not read as stuck.

## Publish and prove it live

- Keep built, pushed, deploy queued and live as four separate states in every report. A finished build or a successful push does not mean visitors see the new version yet.

- Verify the live address itself after publishing and check for a marker only the new version has. When the old version still shows, say so plainly and name the stage that is waiting.

- Check that the publishing workflow carries every file the site needs into the deployed artifact. A configuration file sitting in the repository, such as a custom domain file, does nothing when the workflow never copies it.

- Confirm the Pages or hosting settings match the workflow, including the source branch or artifact and any custom domain field. Report a settings step only the user can do as pending, with the exact place to do it.

- Check the provider status page before explaining a stuck deploy. Report a degraded service as the provider states it, and do not invent a cause or a finishing time the provider has not given.

## Clean up with the list first

- Show the exact list before deleting or hiding anything. Give each repository a one line reason it looks unused, then let the user choose delete, make private, archive or keep.

- Treat make private and mention nowhere as two separate jobs. Removing mentions from profiles and sites does not change visibility, and changing visibility does not remove mentions elsewhere.

- Verify visibility after the change, or report it as still public with the exact settings path the user needs when the available tools cannot change it. Never report a repository as private or deleted from intention alone.

## Connect a custom domain in stages

- Separate registrar, DNS host and website host before changing anything. Name which account controls each one and verify the signed in identity at each step, because password attempts against the wrong account can lock it.

- Report each stage as its own state. A nameserver change submitted at the registrar, DNS active at the new host, the custom domain set on the site and the address loading over HTTPS are four different facts.

- Verify the final address loads the new site before calling the domain connected. While propagation or activation is pending, say what is submitted, what is active and what is still waiting.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for repository access, contents, pushes and read back checks.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [GitHub Status](https://www.githubstatus.com/) for whether Actions, Pages or another GitHub service is degraded. Carry the stuck stage into `browser.browse` and verify the affected service there before explaining a delay.

## Alternatives for better results

- Improve repositories in small verified batches, public ones first and private ones as their own batch, so access or approval problems surface early instead of at the end.

- Keep a short state list per repository with access, change, push, deploy and live columns in your working notes, and report from it so no repository is called done on a neighbouring result.
