# AGENTS.md — ai-automation-recipes

Public recipes for scheduled Claude Code automations, importable into Cronsole. These rules are for
every coding agent (Claude Code, Codex, Gemini CLI, opencode). Read
`docs/ARCHITECTURE.md` before changing `core/`.

- **This repo is meant to be public.** Never add personal names, domains, hostnames, home paths or
  private repo references. Run `python scripts/check_public.py` before every commit.
- **`registry/` is generated.** Edit `recipes/*/cronsole.json` or `cronsole/*.json`, then
  `python scripts/build_registry.py`. Never hand-edit `registry/`: Cronsole verifies sha256 over
  exact bytes, and the files must stay LF. It also writes each recipe README's *Import into Cronsole*
  block; edit `links_block()`, not the README. `homepage.yml` publishes `registry/` at `/registry/`,
  where the Cronsole gallery reads it.
- **Templates never carry secrets.** No parameter may hold an API key; keys come from the
  environment (`.env` or Cronsole task secrets).
- **Skills are named, not pasted.** `.claude/skills/` is the source of truth; a prompt carries only
  the carve-outs a skill can't know.
- **Recipe names say what they make, never how often** (`browser-game`, not `weekly-browser-game`).
  Schedules belong to whoever imports the template; READMEs and the recipe index don't list them.
- **Docs follow the repo-docs-builder layout:** every folder has a README index with a header,
  catalog table and footer nav. A new recipe also goes into `recipes/README.md` and `CATEGORY_PACKS`.
- **Agents get the narrowest tool list that works.** No `Bash` in a recipe without a reason in its
  README. Tool names are Claude Code's; Codex and Gemini treat the list as advisory.
- **Any CLI, one contract.** Every engine is a JSON profile in `core/engines/clis/` read by
  `core/engines/cli.py`; a recipe never knows which it got, and a CLI fact lives only in its
  profile. Add or fix a CLI by editing a profile, then `python scripts/check_clis.py <name>`;
  `scripts/new_cli.py <binary>` drafts a profile for a new one. Runs use the profile on `main` when
  they can fetch it (`RECIPES_CLI_REMOTE=0` turns that off), so a merged profile fix is live for
  everyone within a day. Claude, Codex, Gemini and Antigravity have run recipes for real; each profile's `verified`
  block says how far the others got.
- **Two editions per recipe.** The clone edition is `recipes/<name>/cronsole.json`. The Cronsole
  edition (`recipe-<name>-cronsole`) is generated from it plus `cronsole/native-body.py` for every
  recipe in `NATIVE` in `scripts/build_registry.py`; never hand-write one.
- **The runtime bundle is pinned.** Anything under `core/`, `recipes/` or `.claude/skills/` (except
  a recipe's `README.md`) changes the bundle the Cronsole editions download, so it needs a new `VERSION` (patch bump) and a
  `build_registry.py` run in the same change. CI fails a changed bundle under a released version.
- **Recipe-local data lives beside the four files** (`themes.md`, `topics.json`) and is read by
  `run.py`, never pasted into a prompt. `ImageSpec(optional=True)` is for images that are a bonus:
  the run publishes text-only without an image key instead of failing.
- **The run diagram is pinned to code.** `docs/diagrams/recipe-run-flow.json` cites `core/runner.py`
  and friends by line; edit only the JSON, then `node scripts/build-diagram.mjs --pin-head` (it also
  refreshes `homepage/diagram/`). `--check` names cited files that changed; see `docs/diagrams/README.md`.
- Python 3.10+, stdlib `unittest` (`python -m unittest discover -s tests`), `logging` not `print`
  (the dry-run prompt dump is the one exception).
- Before a PR: dry-run the recipe you touched, run the tests, `build_registry.py --check`,
  `check_public.py`.

## Docs site

User docs live on `https://ai-automation-recipes.ai-automation-tools.dev/docs/`, in this repo's
`homepage/docs/` (same repo as the homepage, so one PR carries the code and the page). Project docs
(`ARCHITECTURE`, `ROADMAP`, `CHANGELOG`, `OPEN-QUESTIONS`, `UPSTREAMS`, diagrams) and the folder
READMEs (recipe index, per-recipe, `core/`, `registry/`) stay in the repo, and no guide is kept in both places.

- **A change needs a page update when** it adds or changes how a user writes a recipe: the four
  files, a `Recipe(...)` field or hook, the checks before a PR, or a command those steps name.
  Refactors, tests and changes nobody can notice need none.
- **Page map:** `adding-a-recipe.html` covers writing a recipe (`prompt.md`, `run.py`,
  `cronsole.json`, the recipe README, the checks before a PR). `index.html` is the introduction.
- **How:** edit the HTML by hand (the pages are the source; never re-run the converter). A new
  `h2`/`h3` needs an `id`, `tabindex="-1"` and an outline entry. The sidebar is repeated in every
  page, so adding, renaming or removing a page edits every page's sidebar and its neighbours' pagers.
  `grep -c 'data-page' homepage/docs/*.html` must give the same count for each page.
- **Links** to a guide point at the docs page, never a repo `.md`.
- **Every PR body has a `Docs site:` line:** `same PR`, or `no change` and why.
