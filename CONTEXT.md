# whisper-ollama-enricher — context

## Now (2026-12-08)
PROTOTYPE v0.6.0. Pipeline, install (systemd/launchd), Docker, CI (3.11–3.14 × Ubuntu/macOS) work.
All HTTP in tests is mocked; no live integration coverage yet.

## Next
- [ ] Live integration test against a real Ollama (opt-in, not in default CI).
- [ ] Tag-driven release workflow (now manual `gh release create`).

## Not now
- Cloud LLMs / API keys — against the project concept.
- Changing the `.retry/` → `.failed/` scheme — works, leave it.

## Open questions
- Minimum supported model set (gemma3:1b minimum, mistral recommended?).

## Decisions
- Design decisions with rationale: `docs/ARCHITECTURE.md` §Design decisions.
- Collision suffix is check-then-write (not atomic) — acceptable because the instance lock serializes writes.

## Related
- Input producer: `local-whisper-obsidian` (separate repo).
