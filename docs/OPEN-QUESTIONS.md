# Open questions

Decisions only the maintainer can make. A run adds an entry under **Open**; the maintainer fills
in `- Answer:`; the next run applies it and moves the entry under **Answered**.

## Open

### Where should the routine get `GEMINI_API_KEY` from now?

- Asked: 2026-12-30 by ai-recipes-roadmap
- Context: it was a Windows user variable; on 2026-12-30 it is set neither there nor in a `.env` in this
  clone. Without it the Gemini model-default move cannot be verified, and the TTS default shuts down on
  **2027-01-30**. Gemini CLI and Antigravity runs need it too. Recommendation: put it in a gitignored
  `.env` at the root of your clone and say so here (a run works in a worktree, so also say it may read that file).
- Answer:

## Answered

### Drop `--dir {workdir}` from the OpenCode profile now that 2.x removed it?

- Asked: 2026-11-28 by ai-recipes-cli-upstream
- Context: the OpenCode installed here is v2.3.2 (the `opencode-ai` npm `latest` is still 1.19.6), and
  `python scripts/check_clis.py opencode` reports `--dir` missing from `opencode run --help`. A PONG
  prompt run on 2.3.2 without `--dir` (`run --auto --format json -f .prompt.md -- ...`) printed JSONL
  whose `type: text` event carried `part.text: "PONG"`, the shape the profile already parses. The
  runner starts every CLI with `cwd=workdir` (`core/engines/cli.py`), so `--dir` is redundant and
  removing it should work on 1.x and 2.x alike, but I could not run 1.x here to prove that half.
  You said stay on 1.x (2026-11-03), so I changed nothing. Recommendation: drop `--dir` after one
  PONG run on 1.19.6.
- Answer: Yes (Mike, 2026-12-08): drop it.
- Applied: 2026-12-08 by ai-recipes-roadmap (profile edited, bundle 0.12.12; not re-run on 1.19.6)

### Move the OpenCode profile to OpenCode 2, or stay on 1.x?

- Asked: 2026-10-31 by ai-recipes-cli-upstream
- Context: OpenCode 2 is released (v2.2.5 on 2026-10-30, https://github.com/anomalyco/opencode/releases)
  and the CLI docs say `opencode upgrade --major` upgrades to 2 and removes 1
  (https://opencode.ai/docs/cli/). The npm `latest` tag of `opencode-ai` is still 1.19.5, which is
  what the profile is verified against (`run --auto --format json --dir -f`, JSONL `type: text`
  events). The v2 CLI page does not list `run`'s flags or its JSON event shape, so nothing in the
  profile is shown to break and nothing is shown to hold. Recommendation: stay on 1.x until
  `opencode-ai@latest` moves to 2.x, then install it, run `python scripts/check_clis.py opencode`
  and a PONG prompt, and fix the profile from what that prints. Decide whether you want that done
  before `latest` moves.
- Answer: Stay on 1.x, as recommended. (Mike, 2026-11-03)
- Applied: 2026-11-04 by ai-recipes-roadmap

### Can you switch on private vulnerability reporting for the repo?

- Asked: 2026-10-28 by ai-recipes-roadmap
- Context: `SECURITY.md` tells reporters to use the Security tab's "Report a vulnerability" button.
  The API says private vulnerability reporting is disabled, so the button doesn't exist yet. Settings →
  Code security → Private vulnerability reporting → Enable. The file has a fallback (an issue asking
  for a private channel) until then.
- Answer: Done 2026-11-03: private vulnerability reporting is enabled, so the Security tab shows "Report a vulnerability".
- Applied: 2026-11-04 by ai-recipes-roadmap
