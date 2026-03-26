# Fortschritt

Wird nach jedem abgeschlossenen Task aktualisiert. **Bei Unterbrechung hier weiterlesen.**

## Status

| Task | Beschreibung | Status | Branch | Hinweise |
|------|-------------|--------|--------|----------|
| 1 | stt-Wrapper migrieren | offen | -- | Bestehender Code in ~/.local/bin/stt |
| 2 | Integrationstests schreiben | offen | -- | Nach Task 1 |
| 3 | stt-Wrapper refactoren | offen | -- | Nach Task 2 |
| 4 | pyannote Diarization | offen | -- | Nach Task 2, parallel mit 3 möglich |
| 5 | Merge STT + Diarization | offen | -- | Nach Task 4 |
| 6 | --diarize Flag im stt-Wrapper | offen | -- | Nach Task 5 |
| 7 | MCP Server | offen | -- | Nach Task 6 |

## Nächster Schritt

Task 1 starten: Bestehenden `stt` Wrapper aus `~/.local/bin/stt` nach `bin/stt` migrieren, Pfade konfigurierbar machen, `bin/download-models` Script erstellen.

## Vorarbeiten (vor Repo)

- whisper.cpp 1.8.4 via Homebrew installiert, Metal 4 funktioniert
- ggml-large-v3.bin (2.9 GB) in `~/.local/share/whisper-models/`
- Silero VAD Modell heruntergeladen (VAD crasht noch auf whisper.cpp 1.8.4 mit Metal)
- stt-Wrapper getestet: kurze Clips, 90-Min-Meeting, Chunking gegen Halluzinationen
- Erkenntnisse: macOS Bash 3.2 inkompatibel mit `set -e` + `&&`-Patterns

## Abgeschlossene Tasks

(Wird chronologisch gefüllt)
