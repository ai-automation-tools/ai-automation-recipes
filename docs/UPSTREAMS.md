<h1 align="center">🌐 Upstreams</h1>

<p align="center">
  <em>Every agent CLI, API and runtime the recipes depend on, what the code assumes about each, and where to check that it still holds.</em>
</p>

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/↩-docs_home-6B7280?style=for-the-badge" alt="Docs home"></a>
</p>

---

The weekly **AI Recipes CLI Upstream Check** routine works from this file and opens
`upstream/auto-*` PRs. Keep it current by hand too: a new CLI profile is a new row.

**Last checked** is filled in only with a date the source was actually read. `—` means never.

## Agent CLIs

Each CLI is one profile in [`core/engines/clis/`](../core/engines/clis/README.md). A profile
fact (a flag, the prompt mode, the output shape, the skills folder) lives **only** in that
file; `python scripts/check_clis.py <name>` checks every flag against the installed CLI's
`--help`. A changed profile changes the runtime bundle, so the same PR bumps `VERSION` and
reruns `scripts/build_registry.py`. Installs read the profile from `main` at run time, so the fix is
live for everyone within a day of the merge, before any release.

| Upstream | What the profile assumes | Profile | Check at | Last checked |
|:---|:---|:---|:---|:---|
| **Claude Code** (`claude`) | `--print --output-format json --permission-mode dontAsk --allowedTools`; prompt on stdin; one JSON result with `result`, `is_error`, `subtype`, `modelUsage`; skills in `.claude/skills` | [`claude.json`](../core/engines/clis/claude.json) | code.claude.com/docs/en/cli-reference; github.com/anthropics/claude-code `CHANGELOG.md` | 2026-12-27 |
| **Codex CLI** (`codex`) | `exec --json --ephemeral --skip-git-repo-check -s workspace-write -C`; prompt on stdin (`-`); JSONL events, final message is the last `item.completed` `agent_message`; skills in `.agents/skills`; the three `-c key=value` overrides still work on 0.180.0 but `-c`/`--config` is deprecated and limited to legacy keys since 0.175.0 (2026-12-09) | [`codex.json`](../core/engines/clis/codex.json) | developers.openai.com/codex/cli/reference; github.com/openai/codex/releases | 2026-12-27 |
| **Gemini CLI** (`gemini`) | `-p "" -o json --approval-mode yolo --skip-trust`; prompt on stdin; one JSON object with `response`, `error`, `stats.models`; skills in `.gemini/skills` | [`gemini.json`](../core/engines/clis/gemini.json) | geminicli.com/docs/cli/headless/ (Google login retired for unpaid tiers 2026-06-18); github.com/google-gemini/gemini-cli/releases | 2026-12-27 |
| **OpenCode** (`opencode run`) | `--auto --format json -f <file>`; prompt as an attached file, working folder is the process `cwd`; JSONL events, final text is the last `type: text` event's `part.text`; works on 1.x and on 2.x (PONG parsed on 2.6.7, 2026-12-27; `upgrade --major` replaces 1.x); 2.x has no `--dir`, so the profile no longer passes it (2026-12-08) | [`opencode.json`](../core/engines/clis/opencode.json) | opencode.ai/docs/cli/; github.com/anomalyco/opencode/releases | 2026-12-27 |
| **Kimi Code** (`kimi`) | `-p <prompt> --output-format stream-json`; prompt mode refuses `--yolo`/`--auto`; JSONL, final text is the last `role: assistant` line's `content`; 2.11 adds `-p --stdin` and `-p --file` (not in the installed 2.4.1) | [`kimi.json`](../core/engines/clis/kimi.json) | moonshotai.github.io/kimi-code/; github.com/MoonshotAI/kimi-code/releases | 2026-12-27 |
| **Grok Build** (`grok`) | `--prompt-file --output-format plain --always-approve --cwd`; plain text output | [`grok.json`](../core/engines/clis/grok.json) | docs.x.ai | 2026-12-27 (help text only) |
| **Antigravity** (`agy`) | `--print=<prompt> --output-format json --dangerously-skip-permissions`; the prompt is a one-line pointer to `.prompt.md`; one JSON object with `response`, `status`; runs in an isolated home on `GEMINI_API_KEY` | [`agy.json`](../core/engines/clis/agy.json) | antigravity.google/docs/changelog; `agy changelog` (the CLI's own notes) | 2026-12-27 |

## Media APIs

| Upstream | What the code assumes | Code | Check at | Last checked |
|:---|:---|:---|:---|:---|
| **Gemini image + TTS** | `google-genai` SDK; image model `gemini-3.1-flash-image` (**deprecated 2026-10-06**, replacement `gemini-nano-banana-2.1`); TTS model `gemini-2.5-flash-preview-tts` (**limited to prior users since 2026-09-18, shut down 2027-01-30**); preset TTS voices | `core/images/`, `core/audio/` | ai.google.dev/gemini-api/docs/changelog; ai.google.dev/gemini-api/docs/deprecations | 2026-12-27 |
| **OpenAI images** | `openai` SDK image generation as the fallback cover engine; model `gpt-image-1` (**shut down 2026-10-23**, replacement `gpt-image-2.5-sunburst` or `gpt-image-2.5-flare`) | `core/images/` | developers.openai.com/api/docs/changelog; developers.openai.com/api/docs/deprecations | 2026-12-27 |
| **ElevenLabs music + speech** | Music v2.5 and TTS endpoints; `music_v1` (still the default for `sections` plans) is removed **2027-01-31** | `core/audio/` | elevenlabs.io/docs/changelog | 2026-12-27 |

## Platform

| Upstream | What the code assumes | Code | Check at | Last checked |
|:---|:---|:---|:---|:---|
| **Cronsole Registry v1** | `action: {kind: script, interpreter: python, body}` templates for `cronsole-native`; `{{param}}` pasted raw; `${secret.NAME?}` optional secrets and `execution.timeoutSec` honoured (cronsole PR #323); 60-minute native cap; first 2,000 characters of output kept | `scripts/build_registry.py`, `cronsole/native-body.py` | github.com/ai-automation-tools/cronsole `docs/` and `CHANGELOG.md` | 2026-12-27 |
| **Python** | 3.10+ for the runner (**3.10 is end of life since 2026-10-01**); the Cronsole edition runs as `python` | everywhere | devguide.python.org/versions | 2026-12-27 |

---

<p align="center">
  <a href="README.md">← Docs home</a> ·
  <a href="ARCHITECTURE.md">Architecture →</a>
</p>
