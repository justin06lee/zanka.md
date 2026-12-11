# zanka.md — architecture

The shape of this project, for a model that has never seen it: where to change what, the stack it is built as, how the parts connect, where things are, how to run it. Where the work stands — git, decisions, what worked and what didn't, what's open — is in catchup.md beside this file.
Don't edit this file: ruri writes it. `ruri architecture` prints it with every line numbered, and once you have read it that way you can put right what your work changed — `ruri architecture add|set|drop <section> …`. The user corrects it on the architecture page.

Read from the repo at a115bbc; folded forward from finished turns since. Where it and the code disagree, the code is right.

zanka.md is a Claude Code skill that sets non-negotiable workflow fundamentals for every project Claude touches: READMEs, bun, Makefiles, Mac code signing and notarization, branches, build checks, and server cleanup. It's for people who want Claude to work the same way on every project, without exotic tricks.

## The stack, top to bottom

1. **Skill** — Markdown skill file that Claude Code loads when /zanka is invoked or project work triggers it (`SKILL.md`)
2. **Docs** — GitHub README with centered SVG banner, install steps, the fundamentals, and project lore (`./, assets/ · 1 file`)
3. **Runtime** — Claude Code and the bmo package manager that installs the skill; no code of its own

## How it flows

- **Install and trigger:** bmo add justin06lee/zanka.md → bmo installs the repo as the zanka skill → /zanka in Claude Code, or automatic trigger at the start of project work → SKILL.md fundamentals applied to the project

## Where things are

- SKILL.md — the skill instructions Claude loads as /zanka
- README.md — project overview, install steps, the fundamentals, and lore
- assets/ — README banner artwork (zanka.svg)

## How to run it

- bmo add justin06lee/zanka.md — installs the zanka skill from GitHub
- bmo add . — installs the zanka skill from a local clone

## Conventions

- Use bun for installs and scripts; never npm, pnpm, yarn, or npx
- Default branch is master; rename stray main branches on sight
- Never end a session on a broken build; run the production build first
- Stop any dev server you started and confirm its port is free
- Never publish a package; flag the exact publish command for the user
- Keep an existing README banner unless explicitly asked for a new one
- No badge or shield pills in READMEs

## What it does

- Enforces fixed workflow fundamentals across every project Claude touches
- Centered SVG README banners with RNG-rolled aspect ratios
- Bans badge and shield pills; anything worth saying goes in prose
- Uses bun exclusively and migrates foreign lockfiles on sight
- Requires a Makefile golden path: make, build, install, update
- Signs and notarizes Mac builds automatically under Developer ID
- Auto-uploads mobile apps to TestFlight on every make via API key
- Bundle IDs use dev.justin06lee.<app>; existing apps need approval
- Uses MCP servers only for services the project actually integrates
- Defaults repositories to master and renames stray main branches
- Runs the production build before ending any session
- Stops dev servers it started and confirms their ports are freed
- Flags publishing for the user; never publishes autonomously
- Provides make update: stop, delete, build, install, restart
