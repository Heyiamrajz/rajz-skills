---
name: find_skills
description: Find Skills. Discover and safely evaluate installable agent skills from the open skills ecosystem when the user asks how to do something, whether a skill exists, or wants the agent's capabilities extended.
---

# Find Skills

Adapted from vercel-labs/skills find-skills.

Use when the user asks "how do I do X", "find a skill for X", "is there a skill for X", "can you do X", or wants a new capability, tool, template, or workflow.

## Workflow

1. Identify the domain and exact task.
2. Search the agent's existing skills first with muse.skill_search. Do not install a duplicate.
3. Check skills.sh leaderboard and search the open ecosystem. The Skills CLI is `npx skills`; useful commands are `npx skills find [query]`, `npx skills add <package>`, and `npx skills update`.
4. Verify quality before recommending: prefer 1K+ installs, reputable sources such as vercel-labs, anthropics, or microsoft, and a healthy GitHub repo. Be cautious under 100 installs or 100 stars.
5. Read the full SKILL.md and inspect every script or executable file before installing. Never run unknown install scripts, API-key collectors, auto-posting code, scrapers, or credential handlers. If a skill needs those, remove that part or build an original safe version.
6. Present the user the skill name, what it does, source, install count, and risk in the user's current language.
7. Install only after the user approves that exact skill. Install into ~/workspace/custom-skills/<skill_name>/SKILL.md, adapting paths and rules to the agent.
8. Verify with muse.skill_search that the installed skill is discoverable, then report what was installed and what was removed or changed.

## Safety rules

- No API keys, tokens, scraping, or auto posting unless the user explicitly asks and approves the exact setup.
- Draft first for public posts and messages; the user approves exact text.
- Prefer original safe versions over copying risky bundles.
- Keep reports short and concrete: found, checked, installed, verified.
