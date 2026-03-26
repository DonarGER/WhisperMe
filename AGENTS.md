# Agent Instructions

## Getting Started

1. Read `PROGRESS.md` first – shows current state and next step
2. Read `docs/PLAN.md` for the full implementation plan

## Rules

- Work on feature branches, never commit directly to main
- Commit messages in English, Conventional Commits format
- Never commit model files (.bin, .onnx), secrets (.env), or HuggingFace tokens
- After completing each task: update `PROGRESS.md` (status, branch, next step) and commit
- Shell scripts must be compatible with macOS Bash 3.2 (no `set -e` with `&&` shorthand, no associative arrays)
- Ask before making architectural decisions not covered in the plan

## Task Dependencies

```
Task 1 (migrate stt) ──→ Task 2 (tests) ──→ Task 3 (refactor)
                                               ↓
Task 4 (pyannote) ──→ Task 5 (merge) ──→ Task 6 (--diarize flag)
                                               ↓
                                          Task 7 (MCP server)
                                               ↓
                                          Task 8+ (TTS, future)
```

## Commands

| Task | Command |
|------|---------|
| Install dependencies | `uv sync` |
| Run tests | `uv run pytest` |
| Run STT | `bin/stt audio.wav` |
| Lint | `uv run ruff check .` |
| Format | `uv run ruff format .` |
