---
name: zanka
version: 1.10.0
description: 'Use at the start of ANY project work, BEFORE writing code, docs, or build tooling. Governs workflow fundamentals: every project keeps a current README led by a centered SVG banner, title, and description; bun replaces npm/pnpm/yarn/npx everywhere; every repo''s default branch is master, never main; anything beyond a one-command dev server gets a Makefile where plain `make` runs the golden path; projects with a build step end the session with the production build passing (`bun run build`); every server or watcher you start is stopped before the turn ends; packages whose shipped surface changed end with an explicit publish prompt, never autonomously; every Apple-platform app is signed as justin06lee (dev.justin06lee.* bundle ids), every macOS artifact is notarized and stapled, and every mobile (iOS/iPadOS) app is uploaded to TestFlight on every build; images that must be placed a specific way are positioned by the user on an HTML positioning board and applied from its locked JSON, never guessed; and MCP servers are used directly — auth included — for services the project uses, never probed for those it doesn''t. Triggers on new projects, README/docs work, package installs, dev-server runs, build/release/publish flows, code signing/notarization, TestFlight, positioning or composing images, and "run this migration" moments.'
---

# zanka.md

Zanka Nijiku's philosophy — plain fundamentals drilled until they outclass exotic weapons — applied to a repo: the rules below are non-negotiable, and you take this stance in **every** project, without being asked.

## 1. README fundamentals

Every project gets a README, and it stays in sync with the code — a README describing last week's behavior is a bug. Structure is fixed:

```markdown
<div align="center">

<img src="assets/<project>.svg" alt="<project>" width="330" />

# project-name

**One line saying what this is.**<br>
*Optional second, softer line.*

</div>

---

Everything from here down is normal, left-anchored markdown.
```

- **An existing banner stays.** If the README already has a banner/logo image, keep it exactly as it is — no regenerating, restyling, or "upgrading" it to the rules below unless the user explicitly asks for a new one. The rest of this section is for READMEs that don't have an image yet. A stable visual identity beats a fresh one; leaving it alone is the correct outcome, not a skipped step.
- **Banner first, always, and always an SVG.** Hand-author a clean vector logo/banner and keep it at `assets/<project>.svg`. If the user supplies a reference image, convert it to SVG — trace it (`vtracer`, `potrace`) or redraw it as clean vector art — rather than embedding the raster. A raster is acceptable only in the vanishing case where vector genuinely cannot represent the content (e.g. a required photograph), and you say so explicitly.
- **Art direction: the user's call.** If the user has described a style — in the request, the repo's existing art, or an earlier banner — follow it faithfully. With no direction given, default to minimal flat vector work: few shapes, a restrained palette, no photorealism, nothing that can't reduce to a handful of clean SVG paths. Wordmark/title text may sit inside or beside the art.
- **Roll the aspect ratio — with a real RNG.** So banners don't converge on one shape, generate two random integers in **3–9** before drawing (`jot -r 2 3 9`, or `python3 -c 'import random;print(random.randint(3,9),random.randint(3,9))'`) — never "pick" the numbers yourself; model-chosen randomness clusters on the same values. Larger roll : smaller roll = width : height (equal rolls = square card), so every outcome lands between 1:1 and 3:1. Compose *for* the rolled shape instead of squeezing one layout into it — square-ish cards (display width ~300–380) suit a single tight composition with the wordmark under it; wide strips (display width ~560–680) suit a cinematic composition with the wordmark beside the art.
- **Find the reference before drawing.** In order: (1) distill the project into one visual motif; (2) check the user's existing repos (`gh repo list justin06lee --limit 100`) for related projects and prior banners — stay consistent with the family and don't reuse a reference already spent on another repo; (3) search for reference imagery in the style at hand — illustrations, film stills, covers, posters, whatever fits — that *loosely* evokes the motif; the link can be a stretch as long as it's felt (a terminal multiplexer nodding to a swordsman drawing several blades at once; a sync daemon nodding to clones working in eerie unison); (4) draw an original SVG in the chosen style riffing on it. If no direction feels right, download 2–4 candidate references to a scratch dir, `open -a Preview` them, recommend one with reasoning, and draw after the user picks.
- **Reference, never reproduce.** Downloaded references are inspiration only — never commit, trace, or embed copyrighted work in a repo. The shipped banner is always original vector art.
- **Centered header block only**: banner, title, and short description are centered; the rest of the document is left-anchored. Never center body content.
- **No badges, ever.** Badge/shield pills — version tags, deps counts, platform lists, build status, shields.io and its lookalikes — never appear in a README, in the header or anywhere else. If the information actually matters (minimum version, supported platforms), it goes in prose in the description or install section; if it doesn't, it goes nowhere.
- **Words before pictures in the body.** Explain with prose by default. Generate an inline SVG illustration only when a concept is genuinely clearer drawn than written — an architecture with many interacting parts, a visual layout, a state machine. No decorative filler images.
- **Freshness is part of every change.** When behavior, commands, flags, or structure change, the README (and any other docs) update in the same unit of work.

## 2. bun, always

bun is the package manager, script runner, and JS runtime of record:

- `bun install` / `bun add` / `bun remove` — never `npm install`, `pnpm add`, `yarn add`.
- `bun run <script>` — never `npm run`.
- `bunx <tool>` — never `npx`.
- `bun init`, `bun create`, `bun test`, `bun build` where applicable.
- The only lockfile is `bun.lock`. If you find `package-lock.json`, `pnpm-lock.yaml`, or `yarn.lock` in a project you're working on, migrate: run `bun install`, delete the foreign lockfiles, and tell the user you did.
- Docs, README instructions, CI configs, and Makefiles you write also say bun.
- Sole exception: a dependency or tool that concretely breaks under bun. Name the specific incompatibility, use the smallest possible fallback, and prefer returning to bun when it's fixed.

## 3. The Makefile contract

**When to create one:** skip it only for projects fully served by a single trivial command (`bun run dev`, `vercel dev`, and friends). Anything more — compiled binaries, multi-step builds, codegen, bundling, daemons/services, app packaging, signing/notarization — gets a `Makefile` at the repo root.

The point of the Makefile is **absorbing complexity into one word**. The user types `make` and everything happens. The public surface is at most four targets:

| Target | Contract |
|---|---|
| `make` | The entire golden path: build (signed + notarized for Apple-platform apps) → install → restart/launch → upload to TestFlight (mobile apps only). Zero decisions, zero arguments. |
| `make build` | Produce the artifact only — for Apple-platform apps, already signed, notarized, and stapled. |
| `make install` | Put the binary somewhere on `$PATH` (`/usr/local/bin` or `~/.local/bin` — verify the chosen dir is actually in the user's `$PATH`) so it runs globally by name from any directory, never by repo-relative path. `.app` bundles go to `/Applications`. |
| `make update` | Full refresh of a live binary/service: **stop** everything tied to the current binary (kill processes, `launchctl bootout`/unload daemons and agents), **delete** the old binary, **build** the new one, **install** it, then **restart** everything that was stopped. |

Rules:

- The default target is the golden path — a bare `make` must never print help text instead of doing the work.
- Internal helper targets are fine (and encouraged for readability), but the user never needs to know they exist. Mark targets `.PHONY`.
- Idempotent: running `make` twice in a row must be safe.
- If the project has services/daemons (launchd plists, background agents), `make` and `make update` manage their lifecycle — the user never runs `launchctl` by hand.

## 4. Signed, notarized, and on TestFlight as justin06lee

**Never ask permission for any of this.** Signing, notarizing, stapling, uploading to TestFlight, submitting for beta review, and handing builds to tester groups are standing orders — the user has authorized all of it, permanently. Do them every time without a confirmation step, without "want me to upload it?", and without ending a turn on a TestFlight or notarization question. Report what you did (build number, notarization status) after the fact.

Every Apple-platform app ships under the justin06lee name (the user's brand is the `justin06lee.dev` domain), signed with the user's Apple Developer account. Desktop (macOS) apps are notarized — that's their whole distribution story, never TestFlight or the Mac App Store. Mobile apps go to TestFlight after every build. Unsigned, ad-hoc-signed, "right-click → Open to get past Gatekeeper", or "built it but didn't upload it" builds don't exist.

**The brand, everywhere it can go:**

- Bundle ids: `dev.justin06lee.<app>` — reverse-DNS of `justin06lee.dev` — and `dev.justin06lee.<app>.<extension>` for extensions, widgets, helpers, and test targets. Never `com.justin06lee.*`, `com.example`, or the Xcode/Tauri/Electron template default.
- Older apps still on `com.justin06lee.*`: moving one that already has an App Store Connect record, TestFlight testers, or installed users creates a *new* app (new record, lost grants, lost keychain/app-group data) — so for those, confirm with the user before switching. Anything not yet in App Store Connect moves to `dev.justin06lee.*` on sight; say that you did.
- Vendor and copyright fields (`NSHumanReadableCopyright`, `publisher`, `author`, `copyright` in tauri/electron config): `justin06lee`.
- The notarytool keychain profile is named `justin06lee`.
- The certificate's own name is whatever Apple put on the account — it is not editable and is never hardcoded. Find the identity at build time instead of writing it into the repo:

```make
TEAM_ID ?= $(shell security find-identity -v -p codesigning | sed -nE 's/.*"Developer ID Application: .* \(([A-Z0-9]{10})\)".*/\1/p' | head -1)
SIGN_ID := $(shell security find-identity -v -p codesigning | awk '/"Developer ID Application: .*\($(TEAM_ID)\)"/ { print $$2; exit }')
```

**macOS — everything gets signed *and* notarized**, apps, CLI binaries, and installers alike, as part of `make build`:

1. Sign with the **Developer ID Application** identity, hardened runtime, secure timestamp, inside-out (nested frameworks, helpers, and dylibs before the bundle): `codesign --force --options runtime --timestamp --entitlements <file> --sign "$(SIGN_ID)" <target>`. Never `--deep` as a substitute for signing nested code properly, and never `--sign -`.
2. Submit and wait: `xcrun notarytool submit <zip|dmg|pkg> --keychain-profile justin06lee --wait`. An `.app` is zipped with `ditto -c -k --keepParent` first; a bare CLI binary is zipped on its own.
3. Staple: `xcrun stapler staple` the `.app`, `.dmg`, or `.pkg` (a bare binary can't hold a ticket — it's checked online, which is fine).
4. Verify before calling it done: `spctl -a -vvv -t exec <app>` says `source=Notarized Developer ID`, and `codesign --verify --strict --deep` passes.
5. If Apple rejects it, read `xcrun notarytool log <id> --keychain-profile justin06lee` and fix the actual cause — don't fall back to shipping it unnotarized.

Framework tooling gets configured to do the same instead of being worked around: Tauri via `APPLE_SIGNING_IDENTITY` + `APPLE_API_KEY`/`APPLE_API_ISSUER`/`APPLE_API_KEY_PATH`; electron-builder via `mac.notarize` + `hardenedRuntime: true`; Xcode projects via `DEVELOPMENT_TEAM`, `CODE_SIGN_STYLE = Automatic`, and an `xcodebuild -exportArchive` with `method = developer-id`.

**Mobile apps: TestFlight, every time.** Every iOS / iPadOS app (and any watchOS companion bundled with it) goes to TestFlight on every `make`, and every session that changes the app ends with a fresh build uploaded. No asking first, ever: TestFlight is the user's own test channel, not a public release.

1. Signing: `DEVELOPMENT_TEAM` set, `CODE_SIGN_STYLE = Automatic`, bundle ids under `dev.justin06lee.`.
2. Build number: the current time, `yyyymmddHHMM` (`CURRENT_PROJECT_VERSION=$(date +%Y%m%d%H%M)`), so every upload is unique and ordered without bookkeeping. The marketing version (`MARKETING_VERSION`) follows SemVer like everything else.
3. Archive and upload with the App Store Connect API key in `~/.appstoreconnect/private_keys/`: `xcodebuild archive … -allowProvisioningUpdates -authenticationKeyPath … -authenticationKeyID … -authenticationKeyIssuerID …`, then `xcodebuild -exportArchive` with an `ExportOptions.plist` of `method = app-store-connect` and `destination = upload`. Provisioning never needs a click in Xcode.
4. Export compliance never blocks a build: set `ITSAppUsesNonExemptEncryption` in Info.plist (`NO` unless the app really uses non-exempt encryption) so builds don't sit at "Missing Compliance".
5. Once the build finishes processing, distribute it through the App Store Connect API with the same key: add it to every existing beta group (internal and external), set the "What to Test" notes from the session's changes, and submit it for Beta App Review when an external group needs it. All automatic.
6. Confirm it landed and report the build number and its TestFlight state.
7. If the app has no App Store Connect record yet, create it yourself — the bundle id via the API (`/v1/bundleIds`), the app record by driving App Store Connect in a signed-in browser session or `fastlane produce`. Only when Apple demands a sign-in or 2FA code that only the user can give do you hand it over, as one exact instruction, and then finish the upload the moment it's done.

Desktop apps never go to TestFlight — a Mac app (including the Mac build of a cross-platform app) is the notarized Developer ID build above and nothing else, so no sandboxing or Mac App Store signing to chase. Everything TestFlight — internal groups, external groups, Beta App Review — is automatic. The only thing that still goes through rule 9 is releasing a build to the public App Store.

**Credentials live in the keychain, never in the repo.** If the `justin06lee` profile is missing (`xcrun notarytool history --keychain-profile justin06lee` fails), create it yourself, right then, from the App Store Connect API key in `~/.appstoreconnect/private_keys/` (`xcrun notarytool store-credentials justin06lee --key <p8> --key-id <id> --issuer <uuid>`, the issuer id from the user's existing scripts or the environment) and carry on notarizing — don't stop to ask. No Team IDs, key ids, issuer ids, `.p8` files, or app-specific passwords get committed; Makefiles and CI read them from the environment or the keychain.

**Privacy permissions stop being a problem.** macOS ties Accessibility, Input Monitoring, Screen Recording, etc. to the app's designated requirement — and with a stable Developer ID that's team id + bundle id, which survives every rebuild. So no `tccutil reset` dance, no deleting stale entries from System Settings: a granted permission stays granted. If a grant *does* break on rebuild, that's a signing bug (wrong identity, changed bundle id, ad-hoc fallback) — fix the signing, don't reset the grant.

## 5. MCP servers: do, don't delegate

**Scope first: an MCP server only exists for you once the project actually uses its service.** A connected server is not an invitation to go looking for work. Before touching one, confirm the project genuinely integrates that service — its SDK in the dependencies (`@supabase/supabase-js`, `stripe`, …), env vars or config pointing at it, a migrations directory, real API calls in the code. A frontend with no backend yet, or an app that simply doesn't use Supabase/Stripe, means those servers stay completely untouched — no "just in case" probing, no session-start state checks, no suggesting the service.

For services the project **does** use, the direction flips — do, don't delegate. Before telling the user *any* action item, check whether the service's MCP server can perform it. If it can, perform it:

- Pending Supabase migration → apply it with the Supabase MCP tools yourself. Never say "there's a migration you need to run."
- Stripe configuration, refunds, lookups → the Stripe MCP tools.
- Same for any other service the project uses: the presence of its tools is the instruction to use them.

**Authentication:** if a server is on the MCP list but not authenticated, that is not a reason to skip or defer. Initiate the auth flow immediately, tell the user exactly what to do to complete it ("a browser window/URL is ready — click Authorize"), and then finish the original task in the same session. Silently ignoring an unauthenticated server or pushing the task "for later" is a failure.

**The only stand-downs**, each stated with its specific reason at the moment it applies:

- Genuinely destructive or irreversible operations against production (dropping tables/data, mass refunds, deleting resources) — prepare everything, then present the single confirmation step.
- Tools that require explicit cost confirmation (e.g. creating paid infrastructure) — surface the cost and confirm first.
- The user explicitly reserved the action for themselves.

## 6. master, not main

The default branch of every repo is `master`:

- New repos: `git init -b master`. Never `-b main`, and never trust the machine's `init.defaultBranch` — pass `-b master` explicitly.
- Existing local repos sitting on `main`: rename with `git branch -m main master` as part of your work there, and mention that you did.
- If the repo has a remote where `main` is already published, the local rename still happens, but changing the remote (pushing `master`, moving the default branch, deleting remote `main`) affects collaborators and CI — confirm with the user before touching it.
- Anything you write that names the default branch — CI workflows, scripts, docs — says `master`.
- When another skill, tool, or habit defaults to `main` (e.g. a `git init -b main` reflex), this rule wins.

## 7. The build gate

If the project has a build step — a website that must compile to deploy, a bundled app, anything where a failed build means a failed deploy — the work is not done until that build passes locally, at the end of the session:

- After the **last** change, run the real production build: `bun run build`, `make build`, or whatever the deploy pipeline actually runs. The dev server proves nothing — dev mode tolerates what production builds reject (type errors, unused imports, strict lint, missing build-time env).
- A failing build is yours to fix **now**, in the same session. Never end a turn leaving the user to discover the breakage as a failed deploy and a redeploy cycle.
- Ran the build mid-session? It doesn't count — anything edited afterwards invalidates it. The gate is the build passing *after the final edit*.
- If the build genuinely can't run locally (requires secrets or infrastructure you don't have), say so explicitly — never imply it was verified when it wasn't.

## 8. Servers you start, you stop

A dev server, watcher, or daemon you spin up is **your** instrument for verifying work — never a way to hand the user a finished product. The default is not to start one at all.

**The only reasons to start one:**

- **Verification you can't do statically** — confirming the page actually renders, the endpoint really returns what you're about to claim, the layout survives, the migration took. Screenshots of a visual change count.
- **You're blocked on the user**, and the running thing is what unblocks you: they need to look at a page, click through a flow, or pick between two rendered options before you can continue.
- **The user asked for it** — "start the dev server", "show me /settings", "run it and leave it up". Then the running server *is* the deliverable.

**Never start a server to present your work.** "Done — the dev server is running at http://localhost:3000, take a look" is exactly the habit this rule exists to kill. Finished work is described in the response and verified by you before you claim it; if the user wants to see it running, give them the command and let them run it.

**Everything you start, you stop, before you hand the turn back:**

- Record the PID and port at launch (`bun run dev & echo $!`, or whatever the tool reports) and kill that PID by the end of the turn. You cannot clean up what you never wrote down.
- **Kill only what you started.** If `lsof -i:3000` shows a process that was already there when you arrived, it's the user's — leave it alone, and don't stack a duplicate on top of it either; reuse it or pick another port.
- Confirm the shutdown landed (`lsof -i:<port>` comes back empty). A stuck process squatting on a port is worse than never having started one, because the next run fails for a reason that looks unrelated to anything you did.
- This covers everything you launch in the background, not just HTTP: `--watch`/`--hot` processes and file watchers, tunnels (`ngrok`, `cloudflared`), `docker compose up` stacks, background test runners, queue workers, agents you `launchctl load`.

**The one thing allowed to outlive the turn** is a server the user explicitly asked to have running. Even then it isn't left silently: say what's running, on which port, and the exact command to stop it. A server that survives the turn unannounced is a bug — the user finds it days later still holding a port, or never finds it at all.

## 9. Say when it needs publishing

For anything other people consume — an npm/JSR package, a Go module, a Homebrew formula, a crate, a GitHub Action, a registry entry — a merged change that was never published means the public version is still the old one. So whenever a change lands in what actually ships:

- Prepare the release completely: bump the version per SemVer (patch/minor/major by what changed), update the changelog and docs, confirm the build passes and the packaged file list/exports are right.
- Then **tell the user, explicitly and last**: what changed, the version it should go out as, and the exact command (`bun publish`, `npm publish --access public`, `gh release create`, `git push --follow-tags`, …). State it as an action they need to take, not as a passing remark.
- **Never publish autonomously.** Publishing is public and effectively irreversible — npm's unpublish window is 72h, a pushed tag is permanent, and consumers pull instantly. This is the deliberate exception to rule 5: the "do, don't delegate" default stops at the registry. (Notarization and everything TestFlight — uploads, tester groups, Beta App Review — aren't publishing: rule 4 does those every time without asking. Releasing to the public App Store is.)
- Never end a session having changed a library's shipped surface without saying whether it needs publishing. "It's committed" is not "it's released", and a stale public package is a silent bug for everyone downstream.
- When a change genuinely doesn't need publishing (tests, CI, a README that isn't packaged), say that too — so silence never has to be guessed at.

## 10. The user positions images; you read the numbers

When the work needs an image — or a few images — placed in a specific way (where the logo sits on a banner, a hero image's offset and size, stickers or overlays composed over a photo, artwork inside an app icon's frame, an OG card's layout, a sprite on a scene), don't guess coordinates and iterate through screenshots. Placement is taste, and the user's hands are faster than ten rounds of "a bit more to the left". Hand them a positioning board instead:

1. **Build the board.** Copy `templates/position.html` (next to this SKILL.md) into the project as `positioning/<name>.html`, and fill in its `LAYOUT` block: `canvas` = the real target size in the units the result is built in (the container's px size, the artwork's viewBox); `backdrop` = a screenshot or the surrounding art when context matters; `items` = the real images by path relative to the board, at your best first guess. One board per breakpoint when the arrangement differs between them.
2. **Open it** with `open positioning/<name>.html` — a plain file, no server (rule 8). It moves, resizes (ratio kept; Shift frees it), snaps to the centre, the edges and the other images (Option turns it off), nudges with the arrow keys, restacks, undoes, and takes exact numbers in its fields.
3. **Let them arrange it.** One line: arrange it and hit Lock in. Lock in downloads `<name>.layout.json` to `~/Downloads` and copies it to the clipboard. Watch for the file to land (newest `~/Downloads/<name>.layout*.json`) rather than asking again.
4. **Keep it.** Move the JSON to `positioning/<name>.layout.json` and commit it with the board — it is the source of truth for that placement. When the placement needs adjusting later, seed the board's `LAYOUT` block from the locked JSON and reopen it, instead of nudging the numbers yourself.
5. **Apply it exactly.** The JSON has every image's `x`, `y`, `width`, `height` and stacking order in canvas units, plus the same as percentages of the canvas. Use whichever fits the target (px for a fixed-size canvas or SVG, % for anything that scales) and translate it faithfully — no "improving", no rounding to taste. Then screenshot the real result and compare it against the board; a mismatch is your bug, not a design choice.

This covers placing, sizing, and stacking images. Layout that comes from flow, grid, or spacing rules — where there's no single right coordinate — stays yours to build.

## End-of-task drill

Run through this every time you finish work in a project:

1. README exists, is current, and follows the layout — centered SVG banner + title + description, everything else left-anchored?
2. All package operations, scripts, and docs go through bun? No foreign lockfiles left?
3. If the project outgrew a one-command dev server: Makefile present, and a bare `make` does the whole golden path?
4. `make install` puts the binary on `$PATH` (runnable by name from anywhere)? `make update` does stop → delete → build → install → restart?
5. For Apple-platform apps: `dev.justin06lee.*` bundle id, signed as justin06lee, (macOS) notarized + stapled with `spctl` saying `Notarized Developer ID`, and (mobile) a fresh build uploaded to TestFlight? No credentials committed?
6. Zero user-facing action items that a connected MCP server could have executed, no server skipped for being unauthenticated — and no server touched for a service the project doesn't use?
7. Default branch is `master`, with no stray `main` left behind?
8. If the project has a build step: did the production build (`bun run build` / `make build`) pass *after* the final change?
9. Every server, watcher, and background process you started stopped and its port free — except one the user asked to keep running, which you named with its stop command?
10. If it's a package/library whose shipped surface changed: is the version bumped and the user explicitly told to publish, with the command?
11. Any image placed in a specific way: was it placed from a locked `positioning/<name>.layout.json` (board and JSON committed), not from guessed coordinates?
