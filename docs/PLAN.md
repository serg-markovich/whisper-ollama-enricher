# PLAN — whisper-ollama-enricher

## Goal

Enrich transcripts produced by `local-whisper-obsidian` via a local Ollama model: title, summary, tags, action items → structured Markdown notes in Obsidian (REST API or direct file write). Local-only, no cloud.

## Status

PROTOTYPE (v0.6.0) — pipeline and deployment artifacts work and are tested; remaining gaps are live integration coverage and release automation.

## Next steps

- [ ] Live integration coverage (real runs against Ollama).
- [ ] Release automation (the remaining gap, per the README).
- [ ] TODO: extract remaining steps from `CONTEXT.md`.

## Not now

- Cloud LLMs / API keys — against the project concept.
- Changing the retry scheme (`.retry/` → `.failed/`) — it works, leave it alone.

## Open questions

- What is the minimum supported model set (gemma3:1b minimum, mistral recommended)?

## Links

- [AGENTS.md](../AGENTS.md), [CONTEXT.md](../CONTEXT.md), `docs/ARCHITECTURE.md`, `docs/MACOS.md`, `docs/TEMPLATES.md`
- Related: `../local-whisper-obsidian/` (source of transcripts); `../_hub/context/`.
