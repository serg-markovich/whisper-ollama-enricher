# whisper-ollama-enricher — agent rules

Public repo. Watches an inbox for `local-whisper-obsidian` JSON transcripts,
enriches them via a local Ollama model, writes Markdown notes into an Obsidian vault.
Plain Python modules (`src/*.py` + `bin/run.py`); no framework, no async, no DB, no packaging.

## Never
- Never overwrite an existing note: new files go through `_unique_dest()` (`... (2).md`).
- Never delete the source `.md` before `write_note()` succeeds.
- Never remove or bypass the instance lock in `bin/run.py`.
- Never touch the real vault, inbox, or `~/.config/...` from tests: use `tmp_path` + mocks.
- Never add filename-based input filtering: input is detected by JSON content + Pydantic validation.
- Do not add `pyproject.toml`, frameworks, async, or cloud LLM APIs without asking.

## Commands
- Verify (lint + tests; creates `.venv` from `requirements-dev.txt` on first run): `make verify`
- `make test` / `make lint` use the installed venv and need a prior `make install`; agents use `make verify`.
- Single scan without watcher: `make once`
- `make install` changes the system (venv, systemd/launchd unit): run only when asked.

## Where things live
- `src/config.py` — all env parsing (import-time constants); `src/models.py` — Pydantic contracts.
- `src/watcher.py` — orchestration, retry (`.retry/`, `.failed/`), all file moves/deletes.
- `src/enricher.py` — the single Ollama `/api/generate` call; `src/writer.py` — rendering + REST/direct write.
- Design and failure modes: `docs/ARCHITECTURE.md`. Env vars: README config table.

## Code conventions
- Every `src` module starts with `from __future__ import annotations`; `log = logging.getLogger(__name__)`.
- Keep config constant names and import locations stable: tests patch them (`src.watcher.INBOX_PATH` etc.).
- Config errors: `SystemExit` with an actionable message. Per-file errors: log and continue.
- `run()` and `process_once()` share `_startup_scan()`; retry logic stays in `_retry_pass()`.
- New env var or Make target → update README config table and `CHANGELOG.md`.

## Done means
- `make verify` passes.

## Context
Read `CONTEXT.md` before planning, multi-file changes, or any task touching
status, roadmap, or past decisions. Skip it for small single-file fixes covered above.
- §Now / §Next — current state and next steps
- §Decisions — do not reverse without asking
After work that changes state, update §Now / §Next.

## Workspace baseline
- Docs and commits in English. Conventional Commits (`feat:`, `fix:`, `docs:`, `ci:`, `chore:`).
- Never read, print, or commit `.env`, keys, or tokens.
- Small, scoped changes; do not refactor unrelated code.
- Behavior change → add or update a test where the repo has tests; user-visible change → update docs.
- Do not push, merge, tag, or release unless asked. Cloud/remote session: work on a branch, open a PR.
