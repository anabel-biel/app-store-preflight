# App Store Preflight

**Does your listing promise the same app a reviewer will open?**

A free skill for your **first iOS App Store submission**. It checks the entire path from search result to first use, then helps you explain the parts a reviewer might otherwise have to guess.

**[Read or copy the skill](skills/app-store-preflight/SKILL.md)** · **[Download the ZIP](downloads/app-store-preflight.zip?raw=1)**

## Try it on your app

Open the project in your coding agent. Attach [SKILL.md](skills/app-store-preflight/SKILL.md) or paste its contents, then send this prompt.

> This is my app’s first submission to Apple. Run App Store Preflight. Tell me what you think the app does from my listing alone, then check that against the build. Ask me about anything you can’t verify. Show me what could block review, what would make the listing stronger and exactly what to record.

The agent gives you **two decisions**. Is the submission ready for review? Do the listing and reviewer materials tell a complete, credible story? You can have work left on the second even if the first looks good.

## What you get

- A comparison of your icon, search result, product page header, screenshots, copy and actual first use.
- A permission-by-permission check of what the app asks for, why, what happens to the data and how the app behaves when access is denied.
- Prioritized fixes with evidence and retest steps, plus private **Notes for Review** and a first-person recording script.

The narrated walkthrough is for the reviewer. It is separate from a public App Store preview. A walkthrough, a custom header and search creative are part of this editorial checklist. Apple describes [header and search assets as optional](https://developer.apple.com/help/app-store-connect/manage-app-information/manage-your-app-store-assets) and has [specific evidence requirements for some apps](https://developer.apple.com/help/app-review/before-submitting-for-review/complete-review/).

## Install for future launches

Unzip the download and put the entire `app-store-preflight` folder in your project's skills directory. Start a new session there.

| Agent | File after installation | Run |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/app-store-preflight/SKILL.md` | `$app-store-preflight` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/app-store-preflight/SKILL.md` | `/app-store-preflight` |

One Markdown file. No scripts, dependencies or App Store Connect credentials required. The skill asks your agent to work read-only and never submit. Check your agent's data-sharing settings before using a private project.

For new apps before their first submission only. Independent of Apple. Review time and approval are up to Apple.
