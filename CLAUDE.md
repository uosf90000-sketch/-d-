# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This repository contains no application source code, build system, or tests. It holds two things:

1. **`.agents/skills/`** — a collection of 343 agent skills installed via the [`skills` CLI](https://www.npmjs.com/package/skills). Each skill lives in its own directory containing a `SKILL.md` (the skill definition with YAML frontmatter) plus optional `references/`, `scripts/`, `assets/`, and `agents/` subdirectories.
2. **`@ysubhis-organization_-suppiyon — Expo`** — an MHTML browser snapshot of the Expo dashboard page for the project `@ysubhis-organization/-suppiyon` (saved from expo.dev). It is a saved web page, not source code; do not try to parse or build it.

## Managing skills

Skills are managed with the `skills` CLI, which installs into `.agents/skills/` and records provenance in `skills-lock.json` (source repo, path within that repo, and content hash for each skill).

```bash
# Install every skill from a repo
npx skills add https://github.com/<owner>/<repo>

# Install one named skill from a repo
npx skills add https://github.com/<owner>/<repo> --skill <skill-name>

# List / remove
npx skills ls
npx skills remove <skill-name>
```

Installed skills come from five sources (recorded in `skills-lock.json`):

- `alirezarezvani/claude-skills` — the bulk of the collection (engineering, marketing, compliance, C-level advisor skills, etc.)
- `anthropics/skills` — `frontend-design`, `theme-factory`, `brand-guidelines`, `skill-creator`, `canvas-design`
- `heroui-inc/heroui` — `heroui-react`, `heroui-native`, `heroui-migration`
- `vercel-labs/skills` — `find-skills`
- `ComposioHQ/awesome-claude-skills` — `file-organizer`

## Working with skills (required workflow)

Before starting any substantive task, check whether an installed skill covers it and use that skill:

1. **Match the task against installed skills first.** Browse `.agents/skills/` (or the loaded skill list) for a relevant skill — e.g. design work → `frontend-design`, `heroui-react`, `heroui-native`, `theme-factory`, `ui-design-system`; reviews → `code-reviewer`, `pr-review-expert`; business/strategy → the advisor skills. Read the skill's `SKILL.md` and follow its instructions rather than working from scratch.
2. **If no installed skill fits, search the ecosystem** using the `find-skills` skill (`.agents/skills/find-skills/SKILL.md`): run `npx skills find <keywords>`, prefer well-known sources (`anthropics`, `vercel-labs`) and high install counts, then install with `npx skills add <owner>/<repo> --skill <name>` and use it.
3. **Only proceed without a skill** when neither step yields a relevant match.

After installing new skills, commit `.agents/skills/` together with `skills-lock.json`.

## Conventions

- Do not hand-edit files under `.agents/skills/` — they are vendored copies whose hashes are tracked in `skills-lock.json`. To change a skill, reinstall or update it via the `skills` CLI so the lockfile stays consistent.
- Keep `skills-lock.json` committed together with any change to `.agents/skills/`.
- Third-party skills run with full agent permissions; review a skill's `SKILL.md` and any `scripts/` before invoking it.
