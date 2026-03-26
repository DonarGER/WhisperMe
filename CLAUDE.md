# WhisperMe

Lokales Speech-Toolkit für AI Agents – STT (Speech-to-Text), Speaker Diarization und TTS (Text-to-Speech). Läuft vollständig lokal auf Apple Silicon ohne Cloud-Abhängigkeit.

## Einstieg

1. Lies `PROGRESS.md` – zeigt den aktuellen Stand und nächsten Schritt
2. Lies `docs/PLAN.md` – vollständiger Implementierungsplan

## Tech-Stack

- **STT-Engine**: whisper.cpp (C/C++, Metal GPU) via Homebrew
- **Diarization**: pyannote-audio (Python, PyTorch MPS)
- **Wrapper**: Bash (CLI-Tool `stt`) + Python (Diarization-Bridge)
- **Paketmanager**: uv (Python-Dependencies)
- **Tests**: pytest + Bash-basierte Integrationstests
- **Zielplattform**: macOS mit Apple Silicon (M1+)

## Konventionen

- Alle Änderungen auf Feature-Branches, nie direkt auf main
- Commit-Messages auf Englisch, Conventional-Commits-Format
- Keine Dateien committen die Secrets enthalten (.env, HuggingFace-Tokens)
- Nach jedem abgeschlossenen Task: `PROGRESS.md` aktualisieren und committen
- Shell-Scripts müssen mit macOS Bash 3.2 kompatibel sein (kein `set -e` mit `&&`-Patterns, keine associative arrays)
- Modell-Dateien (.bin, .onnx) gehören NICHT ins Repo – nur Download-Instruktionen

## Projektstruktur

```
WhisperMe/
├── CLAUDE.md              # Diese Datei
├── AGENTS.md              # Cross-Agent-Kompatibilität
├── PROGRESS.md            # Fortschritt über Sessions
├── docs/
│   └── PLAN.md            # Implementierungsplan
├── bin/
│   └── stt                # CLI-Wrapper (Bash)
├── whisperme/             # Python-Paket (Diarization, TTS)
│   ├── __init__.py
│   ├── diarize.py         # pyannote Speaker Diarization
│   └── merge.py           # Merge STT + Diarization Output
├── tests/
│   ├── __init__.py
│   ├── test_stt.py
│   └── test_diarize.py
├── pyproject.toml
└── .gitignore
```

## Befehle

| Aufgabe | Befehl |
|---------|--------|
| Dependencies installieren | `uv sync` |
| Tests ausführen | `uv run pytest` |
| STT ausführen | `bin/stt audio.wav` |
| STT mit Diarization | `bin/stt --diarize audio.wav` |
| Modelle herunterladen | `bin/stt --download-models` |
