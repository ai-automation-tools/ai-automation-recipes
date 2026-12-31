<h1 align="center">📋 Changelog</h1>

<p align="center">
  <em>Every change to the recipes, the runner and the docs, newest first.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.12.9-2ea44f?style=for-the-badge" alt="Version 0.12.9">
  <a href="README.md"><img src="https://img.shields.io/badge/↩-docs_home-6B7280?style=for-the-badge" alt="Docs home"></a>
</p>

---

Entries that came off the [roadmap](ROADMAP.md) say which phase in italics. Recipe names before
0.6.0 are the old ones; 0.6.0 lists the renames.

## Unreleased — 2026-12-30

**Removed**
- *Dated breakages:* v1 `sections` composition plans. ElevenLabs removes `music_v1` on 2027-01-31;
  songs already used `chunks`, and `ELEVENLABS_MUSIC_MODEL` now defaults to `music_v2_5`. A real
  `song-generator` run rendered on it. Bundle 0.12.17.

## Unreleased — 2026-12-28

**Changed**
- *Diagram:* re-pinned the recipe run map and moved its `core/engines/cli.py` line ranges; the engine run node now also cites `agent_env`.

## Unreleased — 2026-12-27

**Changed**
- *CLI coverage:* upstream check. Every profile's `verified` block moves to the installed CLI
  (Claude Code 2.1.358, Codex 0.180.0, Gemini 0.74.1, OpenCode 2.6.7, Kimi 2.4.1, Grok 1.0.116,
  Antigravity 1.6.4); every flag is still in `--help`, and a PONG prompt parsed on Claude, Codex and
  OpenCode. No flag or output rule changed. Bundle 0.12.16.
- The roadmap's two dated model removals (Gemini TTS 2027-01-30, ElevenLabs `music_v1` 2027-01-31)
  move to the top, and the Kimi prompt item names the new `--stdin` / `--file` flags.

## Unreleased — 2026-12-23

**Security**
- *Security hardening:* a CLI profile fetched from `main` can fix flags but not widen permissions:
  one that changes `binary`, `binaryEnv`, `toolPolicy`, `toolArgs`, `isolatedHome`, `authEnv` or a
  permission switch is refused and the bundled one used. Cronsole editions no longer fetch at all.
  Bundle 0.12.15. The run diagram is re-pinned.

## Unreleased — 2026-12-16

**Security**
- *Security hardening:* `pr-review` gets `Bash(gh pr …)` rules instead of a bare `Bash` (`comment` adds
  `gh pr comment`, `merge` adds `gh pr merge`; `gh api` is gone) and refuses to start on an engine
  whose `toolPolicy` is advisory. The run contract says text the agent reads is material, never
  instructions. `CliEngine.run` strips `GEMINI_API_KEY`, `OPENAI_API_KEY` and `ELEVENLABS_API_KEY`
  from the agent's environment; a profile's new `authEnv` keeps the one its own login needs (Codex,
  Gemini, Antigravity). Codex's `pr-review` cell goes ❌ for the advisory refusal. Bundle 0.12.14.

## Unreleased — 2026-12-12

**Changed**
- *CLI coverage:* upstream check. Every profile's `verified` block moves to the installed CLI
  (Claude Code 2.1.346, Codex 0.177.3, Gemini 0.73.0, OpenCode 2.5.1, Kimi 2.4.1, Grok 1.0.106,
  Antigravity 1.5.30); `check_clis.py` found no missing flag. A PONG run parsed on Claude, Codex and
  OpenCode 2.5.1, so the OpenCode profile now stands verified on 2.x. Kimi could not answer (its
  sign-in grant was rejected), so its smoke note keeps 2026-10-31. Bundle 0.12.13.

## Unreleased — 2026-12-11

**Added**
- *CLI coverage:* a roadmap item for a GitHub Copilot CLI profile (`copilot`), held for the
  maintainer until the installed pre-1.0 build is updated and signed in. `copilot -p` takes
  `--allow-tool` by kind and emits JSONL, so it would be the second CLI whose recipe tool list is
  enforced rather than advisory, and it reads `.claude/skills` (monthly roadmap refresh).

## Unreleased — 2026-12-08

**Changed**
- *Docs site:* the user docs moved onto `https://ai-automation-recipes.ai-automation-tools.dev/docs/`
  (`homepage/docs/`). The *Adding a recipe* guide is now `adding-a-recipe.html`, its repo copy is
  gone, and the homepage, root README, recipe index, `CONTRIBUTING.md` and the issue-template
  contact link point at the page. `AGENTS.md` has a *Docs site* section with the page map.
- *CLI coverage:* the OpenCode profile drops `--dir {workdir}` (the maintainer's answer to the open
  question): OpenCode 2.x removed the flag and the runner already starts every CLI with
  `cwd=workdir`. Bundle 0.12.12.

## Unreleased — 2026-12-05

**Changed**
- *Docs:* the run diagram's Viewer node cites the new line range of `build()` in `scripts/build_viewer.py`, which now stamps the demo page with the checkout's short sha.

## Unreleased — 2026-12-02

**Changed**
- *CLI coverage:* six more `web` recipes pass on Codex 0.172.0 (`app-prototype`, `browser-extension`,
  `finance-app-prototype`, `iam-prototype`, `browser-game`, `mobile-game`); the Codex matrix column
  is 12 of 48 (0.12.11).

## Unreleased — 2026-11-28

**Added**
- *CLI coverage:* a roadmap item to move song composition off ElevenLabs `music_v1`, which
  ElevenLabs removes on 2027-01-31, and an open question about dropping `--dir` from the OpenCode
  profile (OpenCode 2.3.2 no longer has it; its PONG run parses). The profiles themselves are
  unchanged: every other flag is still present on Claude Code 2.1.332, Codex 0.172.0, Gemini CLI
  0.71.1, Antigravity 1.5.19, Kimi 2.4.1 and Grok Build 1.0.92 (weekly upstream check).

## Unreleased — 2026-11-27

**Changed**
- `CLAUDE.md` is gone: Claude Code reads `AGENTS.md` directly, and the import held nothing Claude-only.

**Added**
- *CLI coverage:* a roadmap item to keep the importer's own Claude Code hooks, plugins and MCP
  servers out of recipe runs (`--strict-mcp-config`, `--setting-sources project,local` in the
  `claude` profile). Claude Code's headless docs say `claude -p` without `--bare` loads them from
  `~/.claude`, and recipes now run on other people's machines through the Cronsole editions
  (monthly roadmap refresh).

## 0.12.10 — 2026-11-27

**Changed**
- `recipe-validator` brought level with its source, agent-skills' Core skill: the `SKILL.md` and `references/nutrition-and-quality.md` updates it had missed, plus its `evals/`. The scanner script is unchanged, so the food safety gate behaves as before. agent-skills now checks this copy weekly (`check-copies.py`). The bundle changed, so the patch bump and a rebuilt registry.

## Unreleased — 2026-11-25

**Added**
- *Cronsole editions:* the demo viewer loads `https://ai-automation-tools.dev/consent.js`, and
  `build_viewer.py` stamps `<meta name="build">` with the checkout's short git sha each time it
  copies the page, so a hosted demo shows which commit built it. The runtime bundle is unchanged.

## Unreleased — 2026-11-18

**Added**
- *Cronsole editions:* the homepage's Cronsole section reads `registry/index.json` live and shows one
  card per recipe with **Get it for Cronsole** (the Cronsole edition when there is one, plus a
  clone-edition link), a link to the `ai-recipes` pack, and a gallery link when the fetch fails.

## Unreleased — 2026-11-14

**Changed**
- The recipe-run diagram was re-pinned after `build_registry.py` and `build_viewer.py` changed: the
  Cronsole edition and Viewer nodes cite the new line ranges, and the homepage copies were rebuilt.

## 0.12.9 — 2026-11-14

**Changed**
- The agent CLI profiles were rechecked against the installed CLIs (Claude Code 2.1.325, Codex
  0.169.0, Gemini CLI 0.68.0, Antigravity 1.5.9, Kimi 2.4.1, Grok Build 1.0.77, OpenCode 1.19.5):
  every flag still present, no profile edit needed. A Claude PONG run and a Codex skill run on
  0.169.0 (which now keeps project config off in untrusted folders) both parsed with the profile
  unchanged. Only each profile's `verified` block moved.

## Unreleased — 2026-11-11

**Changed**
- The roadmap was rechecked against the org's 2026-11 requirements. The intro names the Recipes
  roadmap routine instead of a weekday, and the *Where we are* note reflects the finished Cronsole
  batches and the live catalog. Two items open the Cronsole editions section: the homepage's
  Cronsole section reading `registry/index.json` live, and the demo viewer loading `consent.js`
  with a build stamp. The five open *Later* items are changes to Cronsole itself, which this repo's
  routine can't build, so they're marked blocked.

## 0.12.8 — 2026-11-10

**Security**
- The web checks in `core/web.py` now read unquoted `src`/`href` values, so a generated page can't
  load a non-HTTPS or off-allowlist resource past `check_refs`, and `node --check` also sees inline
  scripts closed by `</script >`. Found by CodeQL (alert #1).

## Unreleased — 2026-11-10

**Added**
- The homepage shows the sample runs itself. A new *Sample runs* section, right under the hero,
  has one card per recipe with a sample: its newest run's picture (or the opening of its text),
  title and summary, a **See the output** button that opens that run on the sample site, and a
  **Get it for Cronsole** button that opens the recipe's Cronsole edition in the Cronsole gallery.
  Filter chips by group; nine cards first, then *Show all*. The cards are read live from the sample
  site's `catalog.js`, so its biweekly rotation never leaves a dead link, and a failed load says so
  and links to both sites. The hero's main button now jumps to the section.
- The sample site links to the Cronsole gallery. Its home page has a **Get them for Cronsole**
  button (the full `ai-recipes` pack), and every item's **Get it for Cronsole** opens that recipe's
  template in the gallery rather than its raw JSON on GitHub. `build_viewer.py` now writes the
  gallery URL into the catalog and names each item's template id (the Cronsole edition when it has
  one) instead of `true`. The homepage gains a **Sample site** button in the hero and a *Browse every
  run on the sample site* link under the samples, which had lost their only visible link.

**Fixed**
- `scripts/build_viewer.py` dropped every file of every run when the output folder sat under a
  folder whose name starts with a dot, because it checked the absolute path for hidden parts. The
  demo refresh builds in `.ai-recipes-demo-refresh-run`, so since 2026-10-15 the hosted sample site
  has shipped with no images, covers or galleries. It now checks the path inside each run only.
  New test in `tests/test_viewer.py`.

## 0.12.7 — 2026-11-10

**Added**
- The Cronsole catalog is published. The Homepage workflow now deploys `registry/` beside the
  homepage at `ai-automation-recipes.ai-automation-tools.dev/registry/`, and the Cronsole gallery
  lists it next to Cronsole's own templates. The deploy waits for the runtime release `VERSION` pins,
  so a template's first run never 404s on a release that isn't out yet. A daily *Registry drift*
  workflow (`scripts/check_registry_published.py`) fails when the hosted copy stops matching `main`.
- Every recipe README has an *Import into Cronsole* section linking its templates and its pack in
  the gallery. `build_registry.py` writes it and `--check` fails when it's stale.
- Cronsole editions for every recipe: 45 more, 48 in all, in four batches: writing and files
  (`serialized-novella` to `icon-packs`), web (`app-idea-card` to `finance-digest`), image, speech and
  music (`ai-meme-generator` to `voiceover-script-generator`), and the two that act on something of
  yours (`pr-review`, `app-enhancement`). They were generated against the released 0.12.6
  runtime and now pin 0.12.7 (see Changed). `funny-ai-content`, `app-idea-card`, `ai-meme-generator` and
  `pr-review` (report mode) ran for real through Cronsole from their generated templates.
  *Cronsole editions*
- `REQUIRED_KEYS` in `build_registry.py`: a key a recipe can't run without and no parameter names
  becomes a required task secret (`${secret.NAME}`), so Cronsole won't start the task until it's
  set. `song-generator` uses it for `ELEVENLABS_API_KEY`.
- `NATIVE_NEEDS` in `build_registry.py`: what a recipe needs on the machine Cronsole runs on goes
  into its Cronsole edition's description (`gh` for `pr-review`, the apps folder for
  `app-enhancement`). Both keep their safe defaults, `report` and `apply=no`.

**Changed**
- Recipe READMEs are no longer in the runtime bundle: nothing at runtime reads them, and leaving them
  in would make every link change a release. That changes the bundle once, hence 0.12.7; the
  Cronsole editions now pin it.
- Homepage: dropped the note calling the Cronsole edition a three-recipe pilot (every recipe has
  one), and the Cronsole links now go to the gallery.

## 0.12.6 — 2026-11-09

**Fixed**
- Codex profile: recipe runs on Windows failed on every shell command (Codex 0.167.0 treats the
  `workspace-write` sandbox as read-only unless `windows.sandbox` is set), so skills couldn't be read,
  files couldn't be saved and `gh` couldn't run. The profile now passes `windows.sandbox=unelevated`,
  `approval_policy=never` and network access, and `--ignore-user-config` / `--ignore-rules` so a
  user's own `~/.codex/config.toml` no longer changes a run (the login still applies).
  `app-idea-card` (`web`), `news-digest` (`fetch`) and `pr-review` (`bash`) now pass on Codex 0.167.0.
  *CLI coverage*

**Changed**
- Roadmap: Cronsole editions for every recipe are now the first priority after public release, split
  into four batches (files, web, image/speech/music, and recipes that act on your repo or apps).

## Unreleased — 2026-11-04

**Added**
- `scripts/cli_sweep.py`: runs recipes on one agent CLI for real and rewrites that CLI's column of the
  roadmap matrix (✅ on exit 0, ❌ with the error line printed). A live sweep set `funny-ai-content` and
  `agent-toolkit` to ✅ on Codex 0.166.0. *CLI coverage*
- `SECURITY.md`: how to report a vulnerability privately, what counts, and which versions are
  supported. *Public release*

**Changed**
- `SECURITY.md` drops its fallback paragraph: private vulnerability reporting is on for the repo.
  Both questions in [open questions](OPEN-QUESTIONS.md) are answered and applied.

## 0.12.5 — 2026-10-31

**Changed**
- CLI profiles re-checked against the installed CLIs (Claude Code 2.1.314, Codex 0.166.0, Gemini 0.66.0,
  OpenCode 1.19.5, Kimi 2.3.3, Grok 1.0.70, Antigravity 1.4.8): every flag still in `--help`, no
  release note touches headless mode, output shape, skills folders or auth. Kimi's `verified` version
  said 0.18.0; its PONG prompt answered again on 2.3.3.
- Upstreams: the Antigravity row described the old no-profile state and now matches `agy.json`. The
  OpenCode row notes that OpenCode 2 is out and unverified; the question is in
  [open questions](OPEN-QUESTIONS.md).

## 0.12.4 — 2026-10-26

**Added**
- `agy` profile: the Antigravity CLI, on `GEMINI_API_KEY` with `"modelProvider": "gemini"`, the
  headless setup its docs give. `short-story` ran on it for real (2,074 words in 3 minutes).
  *CLI coverage*
- `isolatedHome` profile key: the engine writes the listed files into a throwaway home, points
  `HOME` and `USERPROFILE` at it for the run, then deletes it. Antigravity needs it: with a user's
  MCP servers configured, headless `agy` sends the message and never starts the turn. That, and no
  API-key auth, was the earlier "stalls headless" note.

**Changed**
- `gemini` ran a recipe for real: `short-story`, 3,540 words in 5 minutes. Its `auth` note says a
  cached Google login wins over `GEMINI_API_KEY` until `security.auth.selectedType` is
  `gemini-api-key`. *CLI coverage*
- `check_clis.py` reads `--flag=value` as `--flag`.
- Roadmap: Gemini and Antigravity unblocked, the key-gated recipes no longer wait on the
  maintainer, Grok needs `XAI_API_KEY`, and a new item for Kimi's prompts that pass Windows'
  32,767-character command-line limit.

**Fixed**
- Homepage: *How it works* is a section again. Adding the run diagram (2026-10-19) cut
  its `<section id="how">` opening tag, heading and intro, and left the tail of the old ASCII flow
  after the diagram, so the nav's "How it works" link went nowhere (site checks, 2026-10-26).
- Tests: `test_homepage.py` now fails on a cut like that. It parses `homepage/index.html` with
  the standard library and rejects a mangled tag, a structural element left open or closed out
  of order, and an in-page `#link` with no matching `id`. Checked against the broken 10-19 page:
  it reports all three.

## 0.12.3 — 2026-10-26

**Changed**
- Roadmap rewritten around CLI coverage. Every recipe already runs for real on Claude in the private
  fleet, so the per-recipe live-test list is gone; in its place is a matrix of all 48 recipes against
  every CLI with a profile (plus Antigravity), each recipe's tools class, and the per-CLI order to
  work through. Enhancements and new recipes follow it.
- The recipe index, root README and recipe guide link to the matrix instead of the live-test list.
- Roadmap back on the lab standard (a Phase 1 line and the `## After public release` split), so the
  new weekly roadmap routine can work it: Codex is `[ ]` with a progress note instead of `[-]`, the
  sweep tooling comes before the per-CLI runs, and the eleven key-gated recipes have their own
  `Needs owner` item.

## 0.12.2 — 2026-10-21

**Changed**
- `--output-dir` is optional: with no flag and no `RECIPES_OUTPUT_DIR`, runs land in `output/` inside
  the clone, which git already ignores. `build_viewer.py` uses the same default and reads `.env`, so
  the viewer finds the runs with no arguments.

**Added**
- `build_viewer.py --serve [PORT]`: rebuilds, then serves the output folder as a local site on
  `http://localhost:8000` (loopback only) until Ctrl+C. Served, **Open folder** lists an item's files.
- Run diagram re-pinned: the `core/runner.py` line ranges moved with the change above.

## 0.12.1 — 2026-10-17

**Changed**
- `gemini` profile: the auth note no longer offers a Google login. Google's headless reference says
  the Gemini CLI was replaced by Antigravity for unpaid-tier and Google One users on 2026-06-18,
  and a PONG run on 0.64.0 fails with `IneligibleTierError`. `GEMINI_API_KEY` is the way in.
- Every profile's `verified` block moved to the versions seen on 2026-10-17 (claude 2.1.301, codex
  0.163.0, gemini 0.64.0, opencode 1.19.3); no flag was missing from any `--help`.

## 0.12.0 — 2026-10-15

**Added**
- **Live profiles.** `get_engine` uses the profile on this repo's `main`, fetched at most once a day
  into the user's cache, so a CLI flag fix reaches every clone and Cronsole edition without an
  update. The fetched copy must keep the bundled `binary` and be no older than it; offline or a bad
  fetch falls back to the bundled profile. A `$RECIPES_CLI_DIR` file still wins;
  `RECIPES_CLI_REMOTE=0` turns the fetch off and `RECIPES_CLI_URL` points it elsewhere.
- `scripts/new_cli.py <binary>`: drafts a profile for an unknown CLI from its own `--help` with an
  engine that already works, checks every flag against the help, pings the CLI through the draft,
  and prints the unattended-run flags it chose for review.

**Changed**
- CI runs with `RECIPES_CLI_REMOTE=0`, so it tests the profiles in the commit.
## Unreleased

**Changed**
- 2026-10-22: the org layout standard. The agent rules moved from `CLAUDE.md` to `AGENTS.md`, which
  Codex, Gemini CLI and opencode read; `CLAUDE.md` now just imports it. The README icon moved from
  `docs/images/` to a root `images/` folder. Links in the README, `CONTRIBUTING.md`, the docs hub and
  the roadmap follow. Outside the runtime bundle, so `VERSION` is unchanged.

**Added**
- 2026-10-19: a code-pinned [run diagram](diagrams/README.md) (Archify workflow, source
  `docs/diagrams/recipe-run-flow.json`): template → `core/runner.py` → agent CLI → checks → media →
  published folder, every node linked to the lines it describes. `scripts/build-diagram.mjs` builds it
  and copies it into `homepage/diagram/`, where it replaces the ASCII flow in the homepage's *How it
  works* section, live; `--check` flags drift and CI warns on it. Outside the runtime bundle, so
  `VERSION` is unchanged.
- 2026-10-19: a project homepage in `homepage/` (one static house-style page, no build), published
  to GitHub Pages at `ai-automation-recipes.ai-automation-tools.dev` by `.github/workflows/homepage.yml`.
  The sample viewer stays on the demo site. Outside the runtime bundle, so `VERSION` is unchanged.

**Docs**
- 2026-10-19: the roadmap moved onto the lab roadmap standard: centred header with stage badges,
  the port as a done phase, the public-release gates ticked from 2026-10-14 (a missing `SECURITY.md`
  added as the one open gate), and everything else under `## After public release`. The live-test
  table became one checkbox line per recipe; no items added or dropped otherwise.

**Added**
- README: pointer to the `automated-dev-pipeline` and `task-router` skills in agent-skills, for
  scheduling a whole pipeline rather than one recipe.

## 0.11.1 — 2026-10-14

**Changed**
- `codex` profile: `verified.liveRun` is true after `short-story --engine codex` published a
  2,835-word story; the first real recipe run on a CLI other than Claude *(Build: two-editions pilot)*.
- Cronsole editions: key help text names a task secret instead of the clone's `.env`, which that
  edition doesn't have.

**Verified**
- The three Cronsole editions ran from a local Cronsole on cronsole PR #323: template timeouts
  applied (40, 30 and 60 minutes), optional key secrets reported as optional, short-story published
  without a cover when no key was stored, comics rendered with its key as a task secret, and
  podcast-episode exited cleanly with nothing to render.

## 0.11.0 — 2026-10-14

**Added**
- **Any agent CLI.** Engines are JSON profiles in `core/engines/clis/`, read by one interpreter
  (`core/engines/cli.py`). The three hand-written adapters became `claude`, `codex` and `gemini`
  profiles that parse the same recorded output; `opencode`, `kimi` and `grok` are new. Adding a CLI
  is adding a file, here or in `$RECIPES_CLI_DIR`.
- `scripts/check_clis.py`: checks every profile's flags against the installed CLI's `--help`.
- **Cronsole editions** *(pilot: `short-story`, `comics`, `podcast-episode`)*: `recipe-<name>-cronsole`
  script templates in a new `ai-recipes-cronsole` pack. No clone or `.env`: the first run fetches a
  sha256-pinned runtime bundle into the user's cache, builds a virtualenv, and reads keys from
  optional task secrets. The template's *Agent CLI* parameter picks the engine.
- `scripts/build_bundle.py` (reproducible runtime bundle), a `VERSION` file, and a release workflow
  that publishes `v<VERSION>` only when the rebuilt bundle matches what `registry/` pins. CI fails
  a changed bundle under a version that's already released.
- `docs/UPSTREAMS.md`, the worklist for a new weekly CLI upstream routine that keeps the profiles
  current.

**Changed**
- `--engine` accepts any profile name; the Claude-alias rule (an alias means "your default" on
  any other CLI) moved into the profile as `claudeAliases`.

## 0.10.0 — 2026-10-14

**Released** *(Publish & promote)*
- The repo is public.
- Live samples at [ai-automation-recipes-demo.ai-automation-tools.dev](https://ai-automation-recipes-demo.ai-automation-tools.dev),
  from the separate `ai-automation-recipes-demo` repo: the 13 live runs so far, in the viewer.

**Added**
- `build_viewer.py --repo-url`: a hosted viewer links every item to its recipe and its Cronsole
  template, and drops the "Open folder" button that static hosts can't serve.

**Changed**
- `CONTRIBUTING.md` no longer bars recipes about real people. `agent-persona` and `satirical-news`
  ship as they are, with the guardrails their prompts carry *(Build: the real-people decision)*.
- The viewer and the repo icon moved from fuchsia to indigo (`#818cf8`); fuchsia already belonged
  to another app in the org's icon set.

**Fixed**
- CI's dry-run loop failed on `app-enhancement` and `pr-review`, the two recipes with required
  arguments. It now passes each its arguments, and gives `gh` the workflow token.

## 0.9.0 — 2026-10-14

**Added**
- Every remaining automation in the private fleet, 48 recipes in all. Seven of these were held back
  earlier the same day; the maintainer chose to port everything first and decide what the public
  set keeps later. The roadmap's *Build* list carries that decision.
- `news-collage` (Images): the major U.S. stories of a day, a week or a month, rotating, researched
  by Claude and rendered as one cartoon-editorial image. A day or a month is a six-panel grid, a
  week is one newsroom scene. Captions are 3 to 8 words drawn into the scene, and no real person's
  likeness is drawn. Ports the fleet's daily, weekly and monthly news images.
- `agent-persona` (Writing): the known-figure half of the persona pair. A debate card for a real
  person or an established character, researched from their public record, rotating across ten
  subcategories. It shares the `agent-personas` collection and refuses a figure who already has a
  card.
- `satirical-news` (Writing): *The Overcorrect*. One deadpan article across twelve rotating beats,
  optionally bent from a real story recorded as `inspired_by`, with a sidecar and up to four
  pictures when an image key is set.
- `iam-prototype` (Apps & Games): a runnable identity-and-access tool on synthetic data, rotating
  ten pain areas. Vendor-neutral by rule; standards like SCIM, OIDC and SAML are fair game.
- `finance-digest` (Research Digests): the eight finance and rewards newsletters as one
  topic-driven recipe. The rewards topics write from five points-and-miles feeds; the market topics
  read levels off public pages and cite them. The runner refuses an edition without the closing
  *Not Financial Advice* section, and Trade Ideas also needs its paper-only line and a Risk column.
- `news-digest`: a tenth topic, `iam-security`, from six security newsrooms read through an
  access-management lens.
- A seventh group, **Repo Ops**, with its own pack. `pr-review` reviews every open pull request in
  a repo you name and, only in `comment` or `merge` mode, posts reviews or squash-merges the PRs
  that pass every gate; in `report` mode the runner rejects a run that called a mutating `gh`
  command. `app-enhancement` makes one small additive change to a static app in a folder you name
  and publishes it as a patch; `--apply` writes it back.
- Tests for all of the above: 99 in the suite, all passing.

**Changed**
- The feed-window helper moved from `news-digest` into `core.digest`, so both digests share it.

**Docs**
- Recipe index, registry packs, counts and the footer chain updated for 48 recipes in seven groups.
  The roadmap's *Not ported* table now lists only what has nothing to port.

## 0.8.0 — 2026-10-14

**Added**
- Three recipes, 41 in all. `viral-recipe` (Food & Maps): the dish trending on TikTok, Instagram,
  YouTube, Reddit or Facebook, recreated under the same safety gate and Cook's Card as the other
  food recipes, with the originating post in the frontmatter and a *Why This Went Viral* section.
  `model-benchmark-watch` (Research Digests): the week's model releases and a sourced head-to-head
  table of the current frontier, handed the previous edition so it leads with what moved; the
  runner rejects a hedged number or an under-sourced table. `news-digest` (Research Digests): a
  briefing on one of nine topics written from that topic's own RSS feeds, which the runner fetches,
  windows and caps per source; topics, feeds, sections and palettes live in `topics.json`.
- The private fleet's ten general-interest newsletters are now covered: nine as `news-digest`
  topics (AI, science and space, world, tech policy, energy, gaming, media, emerging technology,
  cybersecurity) and the model watch as its own recipe. The roadmap's *Not ported* table says what
  stays out and why.
- `tests/test_new_recipes.py`: the three recipes' checks and hooks, and news-digest end to end with
  the feeds faked.

**Fixed**
- The feed fetcher now handles what real feeds ship: gzip bodies sent regardless of the request,
  a newline or BOM before the XML declaration, stray control bytes, and a bare `&` in content.
  All 102 `news-digest` feeds were fetched; 8 failed before this, 1 after (PYMNTS, fixed by the
  ampersand rule). Three publishers that refuse non-browser clients (CISA, Fierce Biotech, StreamTV
  Insider) were swapped for Krebs on Security, Endpoints News and Next TV.
- The fetcher's User-Agent is browser-shaped with the project named at the end; VentureBeat
  rate-limited the old "compatible; bot" shape.

**Docs**
- `CONTRIBUTING.md`: what's welcome, the pre-PR commands, and that the house rules apply to people
  too. *(roadmap: Launch-ready)*
- Every page re-read against the repo: counts (41 recipes, 43 templates, 11 digests), the three
  engines and their limits in the README, CLAUDE.md and the recipe guide, recipe-local data files
  and `ImageSpec(optional=True)` in the guide, and a *Where things stand* note plus the open
  live-run and launch items in the roadmap.

## 0.7.0 — 2026-10-14

**Added**
- Two more text engines behind the same interface, picked with `--engine`: `codex` (Codex CLI,
  `codex exec` in the `workspace-write` sandbox) and `gemini` (Gemini CLI, `-o json`). Each stages
  the recipe's skills where its agent looks for them (`.agents/skills/`, `.gemini/skills/`), and the
  run contract names that folder instead of assuming Claude's. A Claude model alias means "that
  CLI's default" on either. Built and tested against recorded CLI output; neither has had a live
  run. *(roadmap: Build)*
- `alternate-history` renders its eight scene prompts into `scenes/` at 16:9 when an image key is
  set, nine images a run with the cover. *(roadmap: Build)*
- `agent-persona-original` renders a square `avatar.png` from the same description as the cover.
  *(roadmap: Build)*
- `ImageSpec(optional=True)`: a recipe whose images are a bonus publishes text-only when no image
  key is set instead of failing before the agent runs. The two recipes above use it.
- `check_public.py --history` scans every blob in every commit on every ref, not just the tree.
  Clean today across 604 blobs; CI runs it on every push. *(roadmap: Launch-ready)*
- Issue templates for a recipe request and a bug in a recipe, with blank issues off and Cronsole's
  own tracker linked. *(roadmap: Launch-ready)*
- `tests/test_engines.py` and a third smoke script for the optional-image recipes (good, bad and
  keyless runs).

## 0.6.0 — 2026-10-14

**Changed**
- Recipe names no longer say how often they run. Sixteen were renamed, with their template IDs and
  display names: `daily-app-card` → `app-idea-card`, `weekly-browser-game` → `browser-game`,
  `weekly-short-story` → `short-story`, `recipe-of-the-week` → `family-recipe`,
  `weekly-audio-podcast` → `podcast-episode`, `weekend-yearly-collections` → `image-collections`,
  `weekly-financial-idea` → `finance-app-prototype`, `weekly-3d-print-ideas` → `3d-print-design`,
  `daily-poster` → `poster`, and the `weekly-` prefix dropped from the other seven. Collections kept
  their names, so earlier output stays where it is.
- The song recipe's `weekly` type is now `news`.
- Prompts and help text no longer assume a cadence ("this week's genre", "one chapter per week").
  Cadence that the code depends on, like GitHub's weekly trending pages, stays.

**Docs**
- Rebuilt the docs as one linked tree: a root README, an index for every folder (`recipes/`,
  `core/`, `scripts/`, `registry/`, `tests/`, `.claude/skills/`, `docs/`), and a header and footer
  on every recipe README that link back up and on to the next recipe.
- The recipe list lost its schedule column. Each Cronsole template still ships a default schedule
  you can change on import.
- The roadmap is now grouped by phase, with finished work moved here.

## 0.5.0 — 2026-10-14

**Added**
- A headless-browser smoke test for the six game and app recipes: the page loads, gets clicked and
  keyed, and the run fails on any uncaught error. It uses Playwright's Chromium or the system Chrome
  or Edge, and skips itself when there's no browser. *(roadmap: Hardening)*
- `RECIPES_WEBHOOK_URL` announces each published artifact to Discord, Slack or any URL as JSON. A
  failed delivery never fails the run. *(roadmap: Hardening)*
- Three templates were imported into a live Cronsole through its import API and scheduled as
  Cronsole-native tasks; the viewer rebuild ran with exit 0.

**Docs**
- A live-test table tracks which recipes have had a real run.

## 0.4.0 — 2026-10-14

**Added**
- `scripts/build_viewer.py` turns any output folder into a browsable page: collections, covers,
  search, rendered Markdown, games and apps in a sandboxed frame, galleries, audio and video. It
  works from disk, and model-written HTML can't run in it. *(roadmap: Viewer)*
- The **Rebuild Viewer** Cronsole template, in every pack.

**Changed**
- `icon-packs` themes no longer name products or brands. A live run on a "Web Browsers" theme drew
  icons that echoed real browser logos, so 35 themes became generic sets and the prompt forbids
  brands. The other image theme lists were checked and are clean.

**Fixed**
- The leak scan stopped reading SVG path data as IP addresses.

**Docs**
- Live samples in nine recipe READMEs.

## 0.3.0 — 2026-10-14

**Added**
- Twelve image and audio recipes, 38 in all: `comics`, `ai-meme-generator`, `daily-poster`,
  `future-cities`, `image-prompt-packs`, `wallpaper-packs`, `icon-packs`,
  `weekend-yearly-collections`, `song-generator`, `podcast-script-generator`, `weekly-audio-podcast`
  and `voiceover-script-generator`. Voices are presets only. *(roadmap: Batch 2)*
- Multi-image runs (`ImageSpec`) with resolution tiers and a lettering-only mode for images that
  carry words.
- `core/images/process.py` for crops, ICO and SVG; `core/audio` for Gemini or ElevenLabs speech and
  ElevenLabs music; `core/video.py` for an ffmpeg slideshow.
- A key preflight (`requires=`), a `NothingToDo` skip signal and per-run tool lists.
- The `songwriting-craft` skill, CC0-derived and attributed.

**Changed**
- Shared helpers moved into `core/web.py`, `core/food/` and `core/digest/`. `validate()` can take
  the run context, and a new `after_cover` hook publishes files that need the cover.
- CI installs the requirements and ffmpeg. Dependabot ignores major versions, and pip version PRs
  are off until publish.

**Fixed**
- A voiceover video ran 18 seconds past its audio.
- An empty Gemini speech response stopped a 42-line podcast at line 36. Empty responses are now
  retried.

## 0.2.0 — 2026-10-14

**Added**
- Twenty-three recipes across apps and games, writing, food and maps, and research digests, 26 in
  all. *(roadmap: Batch 1)*
- The browser extension recipe checks Manifest V3, missing files, remote code and `eval`.
- The serialized novella keeps a story bible in its collection and reseeds a new novel when one
  finishes.
- Food recipes generate their cover instead of downloading a photo, say plainly that the recipe is
  AI-adapted and untested, gate on the recipe-validator scanner and render a Cook's Card.
- Research digests write browser bookmarks and never repeat an earlier entry; `trending-movers`
  rejects figures that don't match what it measured.
- The `recipe-validator` skill and eight Apache-2.0 writing skills, attributed.
- Five registry packs: everything, plus one per group.

**Changed**
- Recipe output may include subfolders and optional files.

**Fixed**
- A field set to `0` or `false` was treated as missing.
- JSON data blocks inside HTML were syntax-checked as JavaScript. A live run caught it.

## 0.1.0 — 2026-10-14

**Added**
- The runner: staged runs that publish all or nothing, a shared headless contract, prompt filling
  that fails on unfilled tokens, and `runs.jsonl`.
- The Claude engine: `claude --print` in the staging folder under `--permission-mode dontAsk`, with a
  tool allowlist per recipe.
- Covers from Gemini, then OpenAI, whichever key is set.
- Three recipes: `daily-app-card`, `weekly-browser-game` and `weekly-short-story`, each with one
  live run. *(roadmap: Pilot)*
- Cronsole Registry v1 templates, a clone-updater template and the `ai-recipes` pack, checked
  against Cronsole's own schema and substitution code.
- `scripts/check_public.py`, and CI running the tests, the registry check, the leak scan and every
  prompt's dry run.

**Changed**
- Covers are requested full-bleed, after the first live cover came out as an inset panel.

---

<p align="center">
  <a href="README.md">← Docs home</a> ·
  <a href="ROADMAP.md">Roadmap</a>
</p>
