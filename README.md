<div align="center">

<img src="assets/zanka.svg" alt="zanka.md" width="330" />

# zanka.md

**A Claude Code skill that drills workflow fundamentals until they're reflex.**<br>
*Named after Zanka Nijiku of Gachiakuta — the Cleaners' drillmaster, whose ordinary stick outclasses every exotic weapon.*

</div>

---

[zanka.md](https://github.com/justin06lee/zanka.md) sets the non-negotiable basics for every project Claude touches. No exotic tricks — just the fundamentals, executed the same way every single time.

## The fundamentals

1. **READMEs done right.** Every project keeps an up-to-date README headed by a centered SVG banner, then the title, then a short description — everything below is left-anchored. Banners are always SVGs (reference images get converted to vector) in whatever style you describe (minimal flat vector by default), art-directed from reference imagery that loosely evokes the project — found by checking the user's existing repos for the style family, then hunting references for inspiration (candidates get opened in Preview to pick from when the direction is unclear). References are inspiration only; the committed art is always original vector work, and each banner's aspect ratio is rolled with a real RNG (two integers in 3–9, larger:smaller = width:height) so repos don't all converge on the same shape. A README that already has a banner keeps it untouched unless you explicitly ask for a new one. Badge/shield pills are banned outright — anything worth saying goes in prose instead. Body illustrations are generated only when words genuinely can't carry it.
2. **bun, always.** `bun install`, `bun run`, `bunx` — never npm, pnpm, yarn, or npx. Foreign lockfiles get migrated on sight.
3. **Complexity absorbed into `make`.** Anything beyond a one-command dev server gets a Makefile where a bare `make` runs the entire golden path. The full public surface is `make`, `make build`, `make install` (binary lands on `$PATH`, runnable from anywhere), and `make update`.
4. **Signed, notarized, and on TestFlight as justin06lee.** Every Apple-platform app ships under `dev.justin06lee.*` bundle ids, signed with the Developer ID. macOS apps, CLI binaries, and installers are notarized and stapled inside `make build` — Gatekeeper never blinks — and every mobile app gets a fresh, timestamp-numbered TestFlight build on every `make`. Desktop apps are notarized only — never TestFlight. None of it asks for permission: signing, notarizing, TestFlight uploads, tester groups, and beta review all just happen, and Claude reports the build number afterwards. A stable signature means Accessibility/Screen Recording grants survive every rebuild, so there's no permission-reset dance at all. Credentials stay in the keychain, never in the repo.
5. **MCP servers get used, not mentioned — but only when the project uses the service.** If the project actually integrates Supabase, Stripe, etc., Claude applies the migration or runs the operation itself instead of handing it back as a to-do — initiating authentication itself when a server isn't authed yet. Servers for services the project doesn't use are never probed.
6. **master, not main.** Every repo's default branch is `master` — new repos are initialized with `git init -b master`, and stray `main` branches get renamed on sight.
7. **No session ends on a broken build.** If the project has a build step, Claude runs the real production build (`bun run build` / `make build`) after its final change and fixes any failure before calling the work done — so a deploy never fails on something the session could have caught.
8. **Servers get stopped, not left running.** A dev server is Claude's instrument for verifying work — checking a page renders, taking a screenshot, getting you to look at something it's blocked on — never a way to present a finished product. "It's running at localhost:3000, take a look" is the habit this kills. Whatever gets started gets recorded and killed before the turn ends, its port confirmed free, and anything that was already running when Claude arrived is left alone. The one exception is a server you explicitly asked to keep up — and even then Claude names it, its port, and the command to stop it.
9. **Publishing gets flagged, never done silently — or autonomously.** When a package or library's shipped surface changes, Claude preps the release (version bump, changelog, passing build) and then tells you explicitly that it needs publishing, with the exact command. It never publishes for you: that's public and effectively irreversible, so it's the one place the do-it-yourself default stops.
10. **You position the images; Claude reads the numbers.** When something needs an image placed a specific way, Claude doesn't guess coordinates and loop on screenshots. It opens a positioning board — a plain HTML file with your real images on the real canvas size — where you drag, resize, snap, and restack until it's right, then hit **Lock in**. That saves a `.layout.json` Claude applies exactly, and the board stays in the repo so you can re-adjust later.

## `make update`

For live binaries and services, `make update` performs the full refresh cycle: stop every process, daemon, and agent tied to the current binary → delete the old binary → build the new one → install it → restart everything that was stopped.

## Install

With [bmo](https://github.com/justin06lee/bmo):

```bash
bmo add justin06lee/zanka.md
```

Or from a local clone:

```bash
bmo add .
```

Installs as the `zanka` skill (`/zanka` in Claude Code). It also triggers automatically at the start of project work — scaffolding, docs, builds, dev-server runs, installs, releases, and signing/notarization.

## Who is Zanka?

[Zanka Nijiku](https://gachiakuta.fandom.com/wiki/Zanka_Nijiku) is a Cleaner of Team Akuta in *Gachiakuta*, appointed to train the protagonist Rudo in the fundamentals of wielding Vital Instruments. He's regarded as the best Vital Instrument handler among the Cleaners — his weapon, the Lovely Assistaff (愛棒), is a plain wooden staff mastered so thoroughly it needs to be nothing more. That's the whole thesis of this skill.
