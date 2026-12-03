---
codex: 1
project: Mods.GTFO.SkipDrop
code: G.SD
layer: stories
status: living
updated: 2026-10-16
---
<!-- GENERATED from MindAttic.Tickets/data/Tickets.db by `tickets db render`. Do not edit: this file is rewritten from the database; change stories and tickets with the tickets CLI. -->

# Mods.GTFO.SkipDrop — User Stories
> ✅ done (shipped & tested) · 🟡 partial · ⬜ planned. Every ✅ cites the test.

## Priority backlog
_Nothing recorded yet._

## Tickets
> Permanent log of every change and fix — this repo's ticket system. Rows are append-only: never
> delete or reword one; only move its Status (open → closed / wont-do) and fill in Ref. Status is
> a word, not a glyph, so tickets don't count toward the story index. Keep this section last.

| ID | Date | Type | Status | Summary | Ref |
|---|---|---|---|---|---|
| G.SD-T1 | 2026-10-16 | docs | closed | Start the permanent ticket log in the workflow database | — |
| G.SD-T2 | 2026-10-16 | chore | closed | install.ps1 adds this repo's 15 .prose/commands stubs, AGENTS.md pointer for the shared global commands, so any LLM client finds them | mindattic-agent-standard/install.ps1 run 2026-10-16 |
| G.SD-T3 | 2026-10-16 | chore | closed | Bug hunt: run an exhaustive /bughunt over the whole repo and fix every real bug found (each fix under its own fix ticket), then hunt again; close this only when a full pass finds nothing | bughunt full pass 2026-10-19 on fed6270: 0 bugs; dotnet test 16/16 pass, 0 warnings |
| G.SD-T4 | 2026-10-16 | chore | closed | Run the full unit test suite and fix every failure (each under its own fix ticket) until it passes; put the passing run in --ref. No test project: close this wont-do saying so | dotnet test tests/GTFO.SkipDrop.Tests: Passed 16/16, 0 failed, at origin/main fed6270 |
| G.SD-T5 | 2026-10-16 | chore | closed | Clean up code and docs: remove dead code, stale comments and outdated or duplicated docs, and simplify where behaviour doesn't change (/simplify); tests stay green | 3a9239d |
| G.SD-T6 | 2026-10-16 | docs | closed | Bring README.md up to date with the code as it is now (what it is, setup, usage, commands, current state), following codex-standard/README-STYLE.md; README.htm regenerated if the repo has one | 28919ff |
| G.SD-T7 | 2026-10-16 | chore | closed | Add logo.png, icon.png, tests; Update README.md, USER_STORIES.md, CHANGELOG.md, manifest.json, Plugin.cs | — |
| G.SD-T8 | 2026-10-18 | feature | closed | Master switch: [0. Mod] Enabled as the cfg's first entry; off means the mod loads nothing (user request) | — |
| G.SD-T9 | 2026-10-18 | fix | closed | A drop cut short (leaving or the expedition ending mid-drop) restores the fast-elevator dev flag when the elevator is cleaned up, instead of leaving it on until the next drop | cd683c2 |
| G.SD-T10 | 2026-10-19 | chore | wont-do | Convert tracked source files to LF line endings via .gitattributes, per HOUSE-LAW-13 (low priority) | — |
| G.SD-T11 | 2026-10-20 | chore | closed | Bump GTFO.SkipDrop to v5.0.0 for release: changelog for the corrected Thunderstore description (user request) | 123ffa0 |
| G.SD-T12 | 2026-10-20 | docs | closed | Publish GTFO.SkipDrop docs to GitHub Pages via the shared Agency DocFX pipeline: run adopt-docs-site.ps1 (README.md as home page, docs/*.md as articles, API reference only where the code builds in CI), enable Pages with build_type=workflow, set the repo homepage URL, retire tools/build-readme.ps1 and README.htm, confirm the docs Actions run is green and https://mindattic.github.io/GTFO.SkipDrop/ returns 200. Depends on MAT-T8. | — |
| G.SD-T13 | 2026-10-22 | docs | closed | Update USER_STORIES.md | — |
| G.SD-T14 | 2026-10-24 | docs | closed | Update USER_STORIES.md | — |
| G.SD-T15 | 2026-10-24 | chore | closed | Joins the GTFO.EZ family's v17 release (previously numbered independently); no functional change | package/manifest.json |
| G.SD-T16 | 2026-10-26 | fix | closed | Bughunt: RestoreAfterDrop now only clears the saved FastElevator flag after a successful restore, so a failed SetValue no longer permanently discards the real original value | Plugin.cs |
| G.SD-T17 | 2026-10-26 | chore | closed | Cut the v18 release: fold in the FastElevator restore-flag bug fix, bump VERSION/manifest, rebuild and repackage dist/ | package/CHANGELOG.md |
| G.SD-T18 | 2026-11-01 | chore | closed | Rename repo to Mods.GTFO.SkipDrop for mod organization (GitHub + folder + refs) | 835fda95fe604ee30b53e177ea78ce3b13ca7b0f |
| G.SD-T19 | 2026-11-01 | chore | closed | Cut v19 release: bump VERSION/manifest, rebuild and repackage dist/ | f979e28 on main; dotnet build 0 warnings/0 errors; dist/GTFO.SkipDrop-19.0.0.zip built |
| G.SD-T20 | 2026-11-02 | docs | closed | Adopt MindAttic.Agency docs-site pipeline, publish README to GitHub Pages (HOUSE-LAW-14) | — |
| G.SD-T21 | 2026-11-02 | fix | closed | Bughunt sweep, two passes: find and fix real bugs across tracked source (user request 2026-11-02) | — |
| G.SD-T22 | 2026-11-05 | chore | closed | Bump BepInExPack_GTFO dependency to 3.2.4 and release v20.0.0 | already done: 88b55bb (v20.0.0, BepInExPack 3.2.4) |
| G.SD-T23 | 2026-11-05 | docs | closed | Audit README(s) for accuracy against current code/config and v20 release | already done: dfb7890 (README v20 audit) |
| G.SD-T24 | 2026-11-10 | chore | closed | Crash recovery: commit the command-catalog sync (.agent/commands/*.md) and regenerated docs/USER_STORIES.md left uncommitted by the session crash | — |
| G.SD-T25 | 2026-11-10 | chore | closed | Adopt the shared docs-site pipeline: turn on GitHub Pages | — |
| G.SD-T26 | 2026-11-17 | docs | closed | Update USER_STORIES.md | — |
| G.SD-T27 | 2026-11-24 | fix | wont-do | Hunt the whole repo for real bugs with no time limit and fix every confirmed one | portfolio reset: open-ended bughunt loop, no concrete defect |
| G.SD-T28 | 2026-11-27 | feature | closed | Players find and install SkipDrop from its Thunderstore listing | children done |
| G.SD-T29 | 2026-11-27 | feature | closed | The overview and the Thunderstore page send players to the listing, with build-from-source kept for contributors | children done |
| G.SD-T30 | 2026-11-27 | docs | closed | docs/overview.md Try-it line: install GtfoSkipDrop from https://thunderstore.io/c/gtfo/p/MindAttic/GtfoSkipDrop/ instead of building it; keep build.ps1 as the developer path | a898eaf |
| G.SD-T31 | 2026-11-27 | feature | wont-do | MS-67 check #2 (exists) fails: Thunderstore listing MindAttic/GtfoSkipDrop shows the milestone release | portfolio reset: covered by the milestone's own tasks; the check passes when they are done (steward does not re-propose a declined check ticket) |
| G.SD-T32 | 2026-11-29 | feature | closed | Replace the README-rendered GitHub Page with a marketing brochure (.github/brochure.json, shared Agency generator, MAT-T356) | a0b5179 |
| G.SD-T33 | 2026-11-29 | chore | closed | README.md becomes the standard short pointer to the repo's MindAttic docs wiki page; its full content moves to docs/overview.md, the wiki front page (MAT-T355) | — |
| G.SD-T34 | 2026-11-30 | feature | closed | Built: the elevator drop skipped and shortened, published on Thunderstore | built: v20.0.0 on Thunderstore (88b55bb); docs/overview.md Features |
| G.SD-T35 | 2026-11-30 | feature | closed | Built: the opening animation skipped and the fall shortened, safely | built: v20.0.0 on Thunderstore (88b55bb); docs/overview.md Features |
| G.SD-T36 | 2026-11-30 | feature | closed | As a player, I want the drop's opening animation skipped through the game's own SkipPreReleaseSequence, so that a level starts sooner | built: v20.0.0 on Thunderstore (88b55bb); docs/overview.md Features |
| G.SD-T37 | 2026-11-30 | feature | closed | As a player, I want no forced minimum fall time or cage-release wait, so that the drop is short | built: v20.0.0 on Thunderstore (88b55bb); docs/overview.md Features |
| G.SD-T38 | 2026-11-30 | feature | closed | As a player, I want the game-wide fast-elevator flag restored afterwards, so that nothing else changes | built: v20.0.0 on Thunderstore (88b55bb); docs/overview.md Features |
| G.SD-T39 | 2026-11-30 | feature | closed | As a player, I want each drop's time and per-phase breakdown in the log, so that I can see the saving | built: v20.0.0 on Thunderstore (88b55bb); docs/overview.md Features |
| G.SD-T40 | 2026-11-30 | feature | closed | As a player, I want [0. Mod] Enabled to turn the mod off without uninstalling it | built: v20.0.0 on Thunderstore (88b55bb); docs/overview.md Features |
| G.SD-T41 | 2026-11-30 | feature | closed | Built: GtfoSkipDrop on Thunderstore | built: https://thunderstore.io/c/gtfo/p/MindAttic/GtfoSkipDrop/ |
| G.SD-T42 | 2026-11-30 | feature | closed | A developer builds the plugin and packages the Thunderstore zip with build.ps1 | built: f32290a (build.ps1) |
| G.SD-T43 | 2026-12-03 | chore | closed | Commit the regenerated docs/USER_STORIES.md before the workspace reset (MAT-T541) | b22f926 |
| G.SD-T44 | 2026-12-03 | chore | open | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | — |
| G.SD-T45 | 2026-12-03 | chore | closed | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | children done |
