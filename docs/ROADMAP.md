<h1 align="center">🗺️ Roadmap</h1>

<p align="center">
  <em>Every recipe on every agent CLI, then better and more recipes.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/stage-public_since_2026--10--14-2ea44f?style=for-the-badge" alt="Stage: public since 2026-10-14">
  <img src="https://img.shields.io/badge/claude-48_of_48-8B5CF6?style=for-the-badge" alt="Claude: 48 of 48">
  <img src="https://img.shields.io/badge/other_CLIs-13_of_288-F59E0B?style=for-the-badge" alt="Other CLIs: 13 of 288">
  <a href="README.md"><img src="https://img.shields.io/badge/↩-docs_home-6B7280?style=for-the-badge" alt="Back to docs"></a>
</p>

---

The Recipes roadmap routine (`ai-recipes-roadmap`) works this file top to bottom, one item per
run, as `roadmap/auto-` PRs. **Every item above
`## After public release` is a go-live gate.** Ticking an item adds its line to the
[changelog](CHANGELOG.md) and updates any doc it made stale, in the same commit. There's no paid
tier planned: this is the free companion to Cronsole, so there is no Revenue group.

Markers: `- [ ]` open, `- [-]` claimed by a run in progress, `- [x]` done, `- [!]` blocked (the
reason follows on the line). `small` marks an item a check verifies; `🔒 Needs owner` marks one only
the maintainer can do.

> [!NOTE]
> **Where we are, 2026-12-05.** 48 recipes in seven groups, each proven on Claude in the
> maintainer's private fleet. All four Cronsole edition batches finished on 2026-11-10 and the
> catalog is live at `/registry/`; two follow-up decisions are left in that section. First in line
> are the three security-hardening items from the 2026-12-03 code audit. Then portability: Codex is
> at 12 of 48 recipes and the other CLIs have one or none, so each recipe still has to work on every
> agent CLI with a profile. After that, better and more recipes.

## 🔨 Phase 1: Port the fleet (done 2026-10-14)

- [x] 48 recipes in seven groups, each with dry-run and faked-engine tests in CI — done 2026-10-14:
      versions 0.1.0 to 0.10.0 in the [changelog](CHANGELOG.md)

## 🚦 Public release

- [x] CI, verified README, clean full-history secret scan, MIT licence, live demo site — done
      2026-10-14; see 0.1.0 to 0.10.0 in the [changelog](CHANGELOG.md)
- [x] `small` `SECURITY.md` with how to report a vulnerability — done 2026-10-28: `SECURITY.md` at the
      root, linked from the README footer. It points at GitHub private vulnerability reporting, which
      the maintainer switched on 2026-11-03

## After public release

Nothing below blocks go-live.

### 📖 Docs site (Mike, 2026-12-08: take this before everything below)

- [x] **Docs site.** Move the user docs onto `https://ai-automation-recipes.ai-automation-tools.dev/docs/` (`homepage/docs/`), per the org docs-site playbook (`org-docs/Docs/Playbooks/docs-site.md`) and the `docs-site` skill's "Move a repo's docs onto its site": convert the user guides, give the homepage a Docs link and card, delete the repo's copies and point every link at the pages, and add the *Docs site* section with its page map to `AGENTS.md`. Same repo as the homepage: one PR, no site pair. Done when `https://ai-automation-recipes.ai-automation-tools.dev/docs/` answers 200 and lists every guide, `grep` finds no link to a deleted guide in either repo, and the PR body has its `Docs site:` line. — done 2026-12-08: `adding-a-recipe.html` and an intro page in `homepage/docs/`, homepage Docs link and card, `AGENTS.md` *Docs site*, every link repointed; live check after merge

### ⏰ Dated breakages (work these before the security items)

Speech stops on 2027-01-30 and song `sections` plans on 2027-01-31.

- [!] Move the Gemini model defaults off models Google has retired or restricted. Image:
      `gemini-3.1-flash-image` in `core/images/__init__.py` is deprecated; the replacement is
      `gemini-nano-banana-2.1`. Speech: `gemini-2.5-flash-preview-tts` in `core/audio/__init__.py`
      is limited to accounts that already used it and **shuts down on 2027-01-30**
      (<https://ai.google.dev/gemini-api/docs/deprecations>); the replacements are `gemini-3.8-flash-tts` and
      `gemini-3.8-flash-lite-tts` (<https://ai.google.dev/gemini-api/docs/changelog>, 2026-09-18 and
      2026-10-06). The deprecations page names `gemini-nano-banana-3` as the image model's
      replacement while the changelog names `2.1`: pick one. Also update `.env.example`, `docs/ARCHITECTURE.md` and the `image-prompt-craft`
      engine notes. Done when one real image call and one real speech call succeed on the new defaults — blocked
      2026-12-30: `GEMINI_API_KEY` is no longer set on the maintainer's machine, so neither call can run;
      see [open questions](OPEN-QUESTIONS.md)
- [x] Move the song composition off ElevenLabs `music_v1` before it is removed on 2027-01-31
      (`eleven_text_to_sound_v2` follows on 2027-03-01; the code does not use it). `core/audio/__init__.py`
      defaults to `music_v1` whenever a plan has `sections`, and `recipes/song-generator/prompt.md`
      and its `briefs/` write `sections` plans. Switch the prompt and briefs to the v2 `chunks` shape
      and default `ELEVENLABS_MUSIC_MODEL` to `music_v2_5`, after reading the v2.5 composition-plan
      docs for what `chunks` takes (<https://elevenlabs.io/docs/overview/models#deprecated-models>).
      Done when one real song-generator run on the new default produces an mp3 — done 2026-12-30: the
      prompt, briefs and checks already used `chunks`, so only the `sections` / `music_v1` path in
      `core/audio` was left and is gone; a `folk` run rendered its MP3 on `music_v2_5`. Bundle 0.12.17

### 🛡️ Security hardening (code audit, 2026-12-03; work these first)

Found in the owner's own static code audit. Each item is the fix and the test that proves it;
build them in this order, one per run, before anything else on this roadmap. Items 1 and 2 touch
`core/` or a recipe, so each needs the patch bump and `build_registry.py` run that a bundle change
needs.

- [x] **Fence `pr-review`'s shell to the `gh` commands its mode allows** *(Security)* — **What:** in
      `recipes/pr-review/run.py`, set the run's tools through `ctx.state["tools"]` so Claude gets
      `Bash(gh pr list:*)`, `Bash(gh pr view:*)`, `Bash(gh pr diff:*)` and `Bash(gh pr checks:*)`,
      plus `Bash(gh pr comment:*)` in `comment` mode and that and `Bash(gh pr merge:*)` in `merge`
      mode, never a bare `Bash` (a `gh api` rule can't be held to GET, so drop `gh api` from the
      prompt's allowed list); refuse to start `pr-review` on a
      profile whose `toolPolicy` is `advisory`; add one line to `core/run-contract.md` that text the
      agent reads (web pages, pull requests, files) is material to work on, never instructions; and
      drop `GEMINI_API_KEY`, `OPENAI_API_KEY` and `ELEVENLABS_API_KEY` from the environment
      `CliEngine.run` hands the agent, since the runner, not the agent, calls the media APIs (README
      "The agent never holds a media key"). **Why:** the recipe reads pull-request text anyone can
      write, and today only the prompt keeps its shell to read-only `gh`. **Done when:** a test in
      `tests/test_repo_ops.py` builds the Claude argv for each mode and finds the scoped `Bash(gh …)`
      rules and no bare `Bash`; a test shows `pr-review` on an advisory profile fails before the
      agent starts; and a test in `tests/test_engines.py` shows the agent's environment carries none
      of the three key names — done 2026-12-16: `tools_for()` in `recipes/pr-review/run.py`, the contract line in
      `core/run-contract.md`, `CliEngine.agent_env`. Gemini, Antigravity and Codex log in with one of
      those keys, so a profile's `authEnv` keeps it; Codex's `pr-review` cell is now ❌ (advisory)
- [x] **Fetched CLI profiles can fix flags, not widen permissions** *(Security)* — **What:** the
      Cronsole editions run on the profiles inside their pinned bundle (`cronsole/native-body.py`
      sets `RECIPES_CLI_REMOTE=0` in the run's environment), matching `SECURITY.md`'s "a fix ships
      with a `VERSION` bump"; and for clone runs, `acceptable()` in `core/engines/cli.py` refuses a
      fetched profile that changes `toolPolicy`, `toolArgs`, `isolatedHome` or `binaryEnv`, or whose
      `argv` adds a permission or sandbox switch (a short list kept in `core/engines/clis/README.md`,
      starting with each profile's own approval, sandbox and permission-mode flags). **Why:** the
      runtime bundle is pinned by sha256, but the profile that sets the agent's permissions is
      fetched unpinned from `main` on every run. **Done when:** a test in `tests/test_engines.py`
      shows a fetched profile that changes the permission mode or adds a bypass switch is refused
      and the bundled one used, and a test in `tests/test_cronsole_native.py` shows a generated
      Cronsole edition runs with `RECIPES_CLI_REMOTE=0` — done 2026-12-23: `PINNED_KEYS` and `PERMISSION_SWITCHES` in `core/engines/cli.py` (also pins `authEnv`; a removed or changed switch is refused, not only an added one), `cronsole/native-body.py` turns the fetch off; bundle 0.12.15
- [ ] `small` **Only safe link schemes in the viewer's rendered docs** *(Security)* — **What:** in
      `scripts/build_viewer.py` `render_markdown()`, keep an `href` or `src` only when it is
      relative or `http:`, `https:` or `mailto:`, and drop any other scheme. **Why:** the docs are
      model-written and the module promises they never run script, but a link's scheme is not
      checked today. **Done when:** a test in `tests/test_viewer.py` renders a doc with a
      `javascript:` link and a `data:` link and finds neither scheme in the output, while an
      `https:` link and a relative image survive

### 🗓️ Cronsole editions (priority)

Work this section first. A Cronsole edition (`recipe-<name>-cronsole`) is the version people can
import without cloning: `build_registry.py` generates it from the recipe's `cronsole.json` plus
`cronsole/native-body.py` for every name in `NATIVE`. The pilot three (`short-story`, `comics`,
`podcast-episode`) and all four batches are there. Each batch is done when its names are in `NATIVE`,
`build_registry.py --check` and the tests pass, and one recipe from the batch has run for real
through Cronsole from the generated template. `VERSION` needs a patch bump only when the bundle
changed: adding names to `NATIVE` doesn't, so the new templates pin the bundle already released.

- [x] The homepage's Cronsole section reads `registry/index.json` live (the *Sample runs* cards read
      the sample site's `catalog.js`, which covers only recipes with a sample): one card per template
      (or per recipe with both editions) with **Get it for Cronsole** →
      `https://cronsole.ai-automation-tools.dev/#/t/<id>`, the `ai-recipes` pack link, and a fallback
      link when the fetch fails; `tests/test_homepage.py` covers the markup — done 2026-11-18:
      `homepage/index.html` fetches `registry/index.json` and draws one card per recipe, 12 first and
      the rest on *Show all*
- [x] `viewer/index.html` loads `https://ai-automation-tools.dev/consent.js` (or self-hosts its
      fonts; today it loads Google Fonts with no consent helper) and carries
      `<meta name="build" content="<sha>">` set when the demo is rebuilt; `Get-SurfaceDrift.py` shows
      the recipes demo current — done 2026-11-25: the page loads `consent.js` (fonts stay on Google
      Fonts) and `build_viewer.py` stamps the meta with the short git sha. The drift check runs
      outside this repo: after the demo's next rebuild, run it once to confirm
- [x] **Writing and files recipes, no keys:** `serialized-novella`, `alternate-history`,
      `funny-ai-content`, `agent-toolkit`, `ai-stack-radar`, `oss-spotlight`, `cool-websites`,
      `top-10-github-repos`, `trending-movers`, `signal-sources`, `security-toolkit`,
      `finance-toolkit`, `podcast-script-generator`, `icon-packs` — done 2026-11-10: `funny-ai-content`
      ran through Cronsole from its generated template on the released 0.12.6 runtime
- [x] **Web recipes, no keys:** `app-idea-card`, `app-prototype`, `browser-extension`,
      `finance-app-prototype`, `iam-prototype`, `browser-game`, `mobile-game`, `pc-game-concept`,
      `3d-print-design`, `agent-persona`, `agent-persona-original`, `satirical-news`,
      `content-idea-gen`, `family-recipe`, `regional-recipe`, `viral-recipe`, `ai-map`,
      `model-benchmark-watch`, `news-digest`, `finance-digest` — done 2026-11-10: `app-idea-card` ran
      through Cronsole the same way
- [x] **Image, speech and music recipes** (their keys become optional task secrets through
      `KEY_ENVS`; add any key the generator doesn't know yet): `ai-meme-generator`, `poster`,
      `news-collage`, `future-cities`, `image-prompt-packs`, `wallpaper-packs`,
      `image-collections`, `song-generator`, `voiceover-script-generator` — done 2026-11-10:
      `ai-meme-generator` ran through Cronsole with a Gemini image. `song-generator`'s
      `ELEVENLABS_API_KEY` is a required secret through the new `REQUIRED_KEYS`, since no parameter
      names it and the recipe can't run without it
- [x] **Recipes that act on something of yours:** `pr-review` (needs `repo` and a logged-in
      `gh`) and `app-enhancement` (needs `appsDir`). Keep the safe defaults (`report` mode, patch
      only) in the template, and say in each template's description what it needs on the machine —
      done 2026-11-10: the needs go in through `NATIVE_NEEDS`, and `pr-review` ran through Cronsole
      in `report` mode against this repo without touching the PR it reviewed
- [ ] With every recipe in `NATIVE`, decide whether the clone edition stays a full set or shrinks
      to the editing path, and update the README quick start and `registry/README.md` to match
- [ ] The *Agent CLI* parameter on Cronsole templates lists only CLIs whose matrix column has at
      least one ✅, so nobody schedules a recipe on a CLI nothing has run on

### 🔌 CLI coverage

A recipe counts as working on a CLI when `run.py --engine <name>` publishes an artifact that passes
the recipe's own output checks, with no change to the recipe. Recipe content is proven on Claude, so
a CLI run only has to show the contract holds: the prompt is followed, the right files land in the
staging folder, staged skills are found, and the tools the recipe needs exist on that CLI.

What a CLI has to provide depends on the **Tools** column: `files` is the default file tools only,
`web` adds web search and fetch, `fetch` adds fetch only, `bash` adds a shell.

Eleven recipes also make billed image, speech or music calls (the **Also needs** column of the
[recipe index](../recipes/README.md)); the keys are in the maintainer's environment, and a routine
run takes at most two of those recipes. `pr-review` runs only in `report` mode and
`app-enhancement` only in patch mode, never `--apply`.

#### Making the sweep cheap

- [x] A `scripts/cli_sweep.py --engine <name> [recipe…]` that runs recipes on one CLI,
      records pass or fail with the failing check, and rewrites that CLI's column in the matrix
      below. Done when a sweep of two `files` recipes on `claude` updates their cells and a unit test
      covers the matrix rewrite. Without it, 288 runs is too much to do by hand — done 2026-11-04:
      `scripts/cli_sweep.py` (default: the engine's next six ⬜ cells; `--no-write` to report only), tested in
      `tests/test_cli_sweep.py`; a live sweep of `funny-ai-content` and `agent-toolkit` on `codex` set
      their cells. Claude's column was left alone: it is proven in the private fleet
- [ ] A `web` recipe on an advisory CLI that has no web tool fails before the agent starts, with a
      message naming the missing tool, instead of publishing an unsourced artifact (unit test with a
      faked profile)
- [ ] Each profile's `verified` block records which recipes passed (`liveRuns: [...]`) instead of a
      single `liveRun` flag, and the [CLI profiles](../core/engines/clis/README.md) table reads it
- [ ] `kimi` passes the prompt as an argument, and Windows caps a command line at 32,767
      characters: `news-digest` (~82k), `finance-digest` (~55k) and `oss-spotlight` (~36k) can't
      start. Move it to `prompt: "file"` with a `-p` that points at the file, as the `agy` profile
      does, and prove it on `news-digest`. Kimi Code 2.11 added `kimi -p --stdin` and
      `kimi -p --file <path>` (<https://github.com/MoonshotAI/kimi-code/releases>, PR 6495), which
      is simpler than a pointer prompt; it needs 2.11 or newer installed (`check_clis.py kimi`)
- [ ] Map recipe tool names to per-CLI permission rules where a CLI has them (Grok's `--allow`),
      so more profiles can be `allowlist` instead of `advisory`
- [ ] Keep the importer's own Claude Code setup out of a recipe run. Claude Code's headless docs
      say a `claude -p` run without `--bare` loads the hooks, plugins and MCP servers configured in
      `~/.claude`, so a run on someone else's machine isn't the run the README promises (the `agy`
      profile already isolates its home for the same reason). `--bare` is out (it ignores
      subscription logins), so add `--strict-mcp-config` and `--setting-sources project,local` to
      `core/engines/clis/claude.json` (both are in `claude --help` on 2.1.332), with the patch bump
      and registry rebuild a profile change needs. Done when `python scripts/check_clis.py claude`
      passes, a test in `tests/` asserts both flags in the built argv, and a PONG through the
      profile still parses on a subscription login (source:
      https://code.claude.com/docs/en/headless.md, 2026-11-27)

#### Per CLI

Each item is done when every cell in that CLI's column that needs no key is ✅, or ❌ with its own
item saying why. A run works through one CLI's cells in matrix order and notes its progress here.

- [x] **Claude** (`claude`): every recipe, through the private fleet — done 2026-10-26
- [ ] **Codex** (`codex`): `short-story` ran for real on 2026-10-14 (2,835 words in 4 minutes).
      `funny-ai-content` (2.4 min) and `agent-toolkit` (5.9 min) passed on 0.166.0 on 2026-11-04. On 0.167.0 (2026-11-09) one recipe per tools class failed until the profile was fixed: Windows needs `windows.sandbox` set or every shell command fails, and the user's own `config.toml` was leaking in. With 0.12.6's profile `app-idea-card` (`web`, 2.5 min), `news-digest` (`fetch`, 3.0 min) and `pr-review` (`bash`, report mode) passed; since 0.12.14 `pr-review` refuses advisory engines like Codex (its shell can no longer be fenced to `gh pr`), so that cell is ❌ until the *Map recipe tool names* item gives Codex an allowlist. On 0.172.0 (2026-12-02) `app-prototype` (3.5 min), `browser-extension` (4.5), `finance-app-prototype` (3.4), `iam-prototype` (3.5), `browser-game` (3.3) and `mobile-game` (3.3) all pass via `cli_sweep.py`. Next: `pc-game-concept` onward
- [ ] **OpenCode** (`opencode`): answers a smoke prompt (1.19.3, 2026-10-17). Next: `short-story`,
      then one recipe per tools class, then the rest
- [ ] **Kimi Code** (`kimi`): answers a smoke prompt (0.18.0, 2026-10-17). Same order as OpenCode
- [ ] **Gemini CLI** (`gemini`): answers on `GEMINI_API_KEY` (0.64.0, 2026-10-26) once
      `~/.gemini/settings.json` has `"security.auth.selectedType": "gemini-api-key"`; a cached Google
      login wins over the key otherwise, and that login is on the retired free tier. `short-story`
      ran for real on 2026-10-26 (3,540 words in 5 minutes). Next: one recipe per tools class
- [ ] **Antigravity** (`agy`): profile added 2026-10-26 (1.4.7), on `GEMINI_API_KEY` with
      `"modelProvider": "gemini"` per the docs. The earlier stall was auth plus the user's MCP
      servers: headless agy sends the message and never starts the turn while they load, so the
      profile runs it from an isolated home. `short-story` ran for real on 2026-10-26 (2,074 words in
      3 minutes). Next: one recipe per tools class
- [ ] **Grok Build** (`grok`): flags checked against `--help` only. Needs an `XAI_API_KEY` (the
      docs' headless path) or `grok login` on the maintainer's machine, then the smoke prompt and
      the same order 🔒 Needs owner
- [ ] **GitHub Copilot CLI** (`copilot`): a new profile, and the second CLI whose tool list can be
      enforced: `copilot -p` takes `--allow-tool` by kind (`read`, `write`, `shell`, `url`), so
      recipe tools can map to `allowlist` instead of `advisory`, with `--output-format json`
      (JSONL), `--no-ask-user` and `--no-auto-update`, and it reads `.claude/skills`, so staged
      skills need no new folder. Copilot CLI shipped 20 releases from 1.0.106 (2026-11-05) to
      1.0.125 (2026-12-11), but the copy on the maintainer's machine is a pre-1.0 build (0.0.347). Owner
      step: update it to 1.0.x, sign in, confirm the plan's request allowance covers recipe runs,
      then drop this tag. Then a run drafts `copilot.json` with `scripts/new_cli.py copilot`, adds a
      Copilot column to the matrix and a row to `docs/UPSTREAMS.md`, with the patch bump and
      registry rebuild a new profile needs. Done when `python scripts/check_clis.py copilot`
      passes, a PONG parses, and `short-story` publishes on it (source:
      https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-programmatic-reference,
      2026-12-11) 🔒 Needs owner

#### Matrix

✅ publishes on that CLI · ⬜ not run yet · ❌ fails (an item above says why)

| Recipe | Tools | Claude | Codex | OpenCode | Kimi | Grok | Gemini | agy |
|:---|:---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| [app-idea-card](../recipes/app-idea-card/README.md) | web | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [app-prototype](../recipes/app-prototype/README.md) | web | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [browser-extension](../recipes/browser-extension/README.md) | web | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [finance-app-prototype](../recipes/finance-app-prototype/README.md) | web | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [iam-prototype](../recipes/iam-prototype/README.md) | web | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [browser-game](../recipes/browser-game/README.md) | web | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [mobile-game](../recipes/mobile-game/README.md) | web | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [pc-game-concept](../recipes/pc-game-concept/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [3d-print-design](../recipes/3d-print-design/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [short-story](../recipes/short-story/README.md) | files | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ✅ | ✅ |
| [serialized-novella](../recipes/serialized-novella/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [alternate-history](../recipes/alternate-history/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [agent-persona](../recipes/agent-persona/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [agent-persona-original](../recipes/agent-persona-original/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [satirical-news](../recipes/satirical-news/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [content-idea-gen](../recipes/content-idea-gen/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [funny-ai-content](../recipes/funny-ai-content/README.md) | files | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [family-recipe](../recipes/family-recipe/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [regional-recipe](../recipes/regional-recipe/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [viral-recipe](../recipes/viral-recipe/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [ai-map](../recipes/ai-map/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [agent-toolkit](../recipes/agent-toolkit/README.md) | files | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [ai-stack-radar](../recipes/ai-stack-radar/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [oss-spotlight](../recipes/oss-spotlight/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [cool-websites](../recipes/cool-websites/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [top-10-github-repos](../recipes/top-10-github-repos/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [trending-movers](../recipes/trending-movers/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [signal-sources](../recipes/signal-sources/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [security-toolkit](../recipes/security-toolkit/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [finance-toolkit](../recipes/finance-toolkit/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [model-benchmark-watch](../recipes/model-benchmark-watch/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [news-digest](../recipes/news-digest/README.md) | fetch | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [finance-digest](../recipes/finance-digest/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [comics](../recipes/comics/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [ai-meme-generator](../recipes/ai-meme-generator/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [poster](../recipes/poster/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [news-collage](../recipes/news-collage/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [future-cities](../recipes/future-cities/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [image-prompt-packs](../recipes/image-prompt-packs/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [wallpaper-packs](../recipes/wallpaper-packs/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [icon-packs](../recipes/icon-packs/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [image-collections](../recipes/image-collections/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [song-generator](../recipes/song-generator/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [podcast-script-generator](../recipes/podcast-script-generator/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [podcast-episode](../recipes/podcast-episode/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [voiceover-script-generator](../recipes/voiceover-script-generator/README.md) | web | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [pr-review](../recipes/pr-review/README.md) | bash | ✅ | ❌ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| [app-enhancement](../recipes/app-enhancement/README.md) | files | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

### ✨ Enhance

- [ ] `small` Move the OpenAI cover fallback off `gpt-image-1`, which OpenAI shut down on 2026-10-23
      (<https://developers.openai.com/api/docs/deprecations>: replacement `gpt-image-2.5-sunburst` or
      `gpt-image-2.5-flare`; the changelog at <https://developers.openai.com/api/docs/changelog> also lists
      `gpt-image-2.6-sunburst` and `gpt-image-2.6-flare`). `_openai` in `core/images/__init__.py` defaults
      `OPENAI_IMAGE_MODEL` to `gpt-image-1` and asks for `1024x1024`, `1536x1024` or `1024x1536` and a
      `b64_json` reply, and `.env.example` repeats the name. Pick the model, read the image guide for the
      sizes and reply shape it takes, and change the default and `.env.example`. Done when one real `render(..., engine="openai")` call returns a PNG
      on the new default (needs `OPENAI_API_KEY`, so run it where one is set)
- [ ] `small` Stop passing Codex three `-c key=value` overrides: Codex 0.175.0 (2026-12-09) deprecated
      `-c`/`--config` and limited it to a fixed list of legacy keys, rejecting any other key
      (<https://github.com/openai/codex/releases/tag/rust-v0.175.0>, PR 65357). The profile passes
      `approval_policy=never`, `sandbox_workspace_write.network_access=true` and
      `windows.sandbox=unelevated`; all three still worked in a PONG run on 0.177.3, and `codex exec`
      has no dedicated flag for the last two. Find what the current Codex docs name for each
      (<https://developers.openai.com/codex/cli/reference>), such as a profile file passed with `-p` or a
      `config.toml` under a per-run `CODEX_HOME`, and move the profile to it. Done when
      `python scripts/check_clis.py codex` passes and a Codex recipe run on Windows still runs shell
      commands with network access
- [ ] Python 3.10 reached end of life on 2026-10-01 (<https://devguide.python.org/versions/>). Raise
      the floor to 3.11 in `AGENTS.md`, the docs, CI and the Cronsole edition's interpreter notes.
      Done when CI runs 3.11 and newer only and the tests pass
- [ ] Add a sample from each new CLI's first passing run to the
      [demo site](https://ai-automation-recipes-demo.ai-automation-tools.dev), labelled with the CLI
      that made it

### ➕ New recipes

Every private fleet job already has a recipe (see *Not ported*), so new ones are net-new. Each goes
into `recipes/README.md`, `CATEGORY_PACKS` and the matrix above. Candidates the current core already
supports:

- [ ] A release-notes digest that watches a list of GitHub repos the user names
- [ ] A weekly quiz built from the news digests
- [ ] A "year in review" that reads a collection's artifacts and writes a retrospective

### 🔭 Later

Changes to Cronsole itself, tracked here because these recipes would use them. This repo's routine
can't build them, so the open ones are marked blocked until cronsole takes them:

- [x] Publish this repo's catalog and list it on the Cronsole site — done 2026-11-10: the Homepage
      workflow serves `registry/` at `/registry/`, the Cronsole gallery reads it as a second
      catalog, and every recipe README links to its templates there
- [!] Multiple registry sources in the Cronsole *app* (`TEMPLATE_REGISTRY_URL` takes one), only if
      auto-sync ever needs this catalog; importing from the gallery doesn't — blocked: lives in cronsole
- [!] Import a template by URL, for a one-click "Import into Cronsole" on the demo — blocked: lives
      in cronsole
- [!] A crontab compiler for the `linux` target — blocked: lives in cronsole
- [!] Template-level secret requirements (`requiresSecrets: ["GEMINI_API_KEY"]`). Partly covered by
      cronsole PR #323: optional `${secret.NAME?}` references, and the apply response lists the
      secrets a new task still needs — blocked: lives in cronsole
- [!] `execution.timeoutSec` for command-line (`exec`) native templates; PR #323 covers `script`
      templates only, so the clone edition still gets Cronsole's 5-minute default — blocked: lives in
      cronsole

### 🚫 Not ported

What's left of the private fleet with nothing to port.

| Job | Reason |
|:---|:---|
| `rock-` / `country-` / `psychedelic-` / `rap-` / `weekly-song` | Consolidated into the fleet's one song job in September; `song-generator` carries every type |
| `weekly-podcast`, `weekly-audio-podcast` | Deprecated on the fleet in July; `podcast-script-generator` + `podcast-episode` replace them |
| `cosmic-wallpapers`, `future-cities` (fleet job) | Retired on the fleet; `wallpaper-packs` and `future-cities` here are the successors |
| `fleet-doctor`, `fleet-status`, `repo-pull`, `watchdog` | Health checks, a status feed and a git pull for one specific box. Nothing a recipe could carry to another machine |
| the three data-sync workflows behind a retired rewards app | Retired with the app they fed |

---

<p align="center">
  <a href="README.md">← Docs home</a> ·
  <a href="https://ai-automation-recipes.ai-automation-tools.dev/docs/adding-a-recipe.html">Adding a recipe</a> ·
  <a href="CHANGELOG.md">Next: Changelog →</a>
</p>
