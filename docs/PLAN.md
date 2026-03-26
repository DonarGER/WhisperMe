# WhisperMe – Implementierungsplan

## Projektziel

Lokales Speech-Toolkit für AI Agents auf Apple Silicon. Konvertiert Audiodateien zu Markdown-Transkripten mit optionaler Sprecherzuordnung. Langfristig auch Text-to-Speech.

## Architektur

```
Audio → [ffmpeg convert] → [whisper.cpp STT] → timestamps + text
                                                      ↓
Audio → [pyannote diarization] → speaker segments ──→ [merge] → Markdown mit Sprecher
```

- **STT**: whisper.cpp (C/C++, Metal GPU) – bewährt, schnell, stabil auf Apple Silicon
- **Diarization**: pyannote-audio (Python, PyTorch) – De-facto-Standard, MPS-Backend
- **Merge**: Python-Script das STT-Timestamps mit Diarization-Segmenten matched
- **CLI**: Bash-Wrapper `stt` orchestriert alles

## Versionen

### v0.1 – STT Baseline (Migration)

Bestehende funktionierende Lösung ins Repo überführen und stabilisieren.

### v0.2 – Speaker Diarization

pyannote-audio integrieren, Sprecherzuordnung in Transkripte einbauen.

### v0.3 – MCP Server

STT als Tool für AI Agents direkt aufrufbar machen.

### v0.4+ – TTS (Zukunft)

Text-to-Speech Gegenstück. Scope wird später definiert.

---

## Tasks

### Task 1: stt-Wrapper migrieren (v0.1)

**Ziel:** Bestehenden `~/.local/bin/stt` Wrapper ins Repo als `bin/stt` überführen.

**Dateien:**
- `bin/stt` – Kopie des bestehenden Wrappers, Pfade anpassen
- `bin/download-models` – Separates Script für Modell-Downloads

**Änderungen:**
- Model-Pfad konfigurierbar via `WHISPER_MODEL_DIR` (default: `~/.local/share/whisper-models/`)
- Symlink-Instruktion in README für `~/.local/bin/stt → repo/bin/stt`

**Akzeptanzkriterien:**
- `bin/stt audio.wav` produziert identischen Output wie bisheriges Script
- `bin/stt --help` zeigt alle Optionen
- `bin/download-models` lädt ggml-large-v3.bin herunter

---

### Task 2: Integrationstests schreiben (v0.1)

**Ziel:** Testbare Basis schaffen für zukünftige Änderungen.

**Dateien:**
- `tests/test_stt_integration.sh` – Bash-basierte Integrationstests
- `tests/fixtures/` – Kurze Test-Audiodateien (generiert via `say`)

**Tests:**
- Kurze deutsche Audiodatei transkribieren → Text prüfen
- Kurze englische Audiodatei transkribieren → Text prüfen
- MP3-Input → automatische Konvertierung
- Timestamp-Modus → Markdown mit Timestamps
- Raw-Modus → Reiner Text auf stdout
- Lange Datei (>11 Min.) → Chunking wird aktiviert

**Akzeptanzkriterien:**
- Alle Tests laufen mit `bash tests/test_stt_integration.sh`
- Exit code 0 bei Erfolg, 1 bei Fehler

---

### Task 3: stt-Wrapper refactoren (v0.1)

**Ziel:** Code-Qualität verbessern, Edge Cases abfangen.

**Änderungen:**
- Fehlerbehandlung verbessern (fehlende Modelle, fehlende Audiodateien, fehlendes ffmpeg)
- Fortschrittsanzeige bei Chunking (Prozent oder ETA)
- `--version` Flag
- Cleanup von Temp-Dateien bei Abbruch (trap)

**Akzeptanzkriterien:**
- Alle Tests aus Task 2 laufen weiterhin
- `Ctrl+C` während Chunking räumt Temp-Dateien auf
- `bin/stt --version` gibt Versionsnummer aus

---

### Task 4: pyannote Diarization (v0.2)

**Ziel:** Speaker Diarization als eigenständige Python-Komponente.

**Dateien:**
- `whisperme/__init__.py`
- `whisperme/diarize.py` – Wrapper um pyannote-audio Pipeline
- `pyproject.toml` – Dependencies: pyannote.audio, torch, torchaudio

**Funktionalität:**
```python
from whisperme.diarize import diarize
segments = diarize("meeting.wav")
# → [{"start": 0.0, "end": 3.5, "speaker": "SPEAKER_00"}, ...]
```

**Anforderungen:**
- HuggingFace-Token via `HF_TOKEN` Umgebungsvariable oder `--hf-token` Parameter
- MPS-Backend bevorzugen, CPU-Fallback wenn MPS instabil
- Output als JSON-Datei oder Python-Liste

**Akzeptanzkriterien:**
- `uv run python -m whisperme.diarize audio.wav` gibt Sprecher-Segmente aus
- Funktioniert auf Apple Silicon (MPS oder CPU)
- Tests in `tests/test_diarize.py`

---

### Task 5: Merge STT + Diarization (v0.2)

**Ziel:** Whisper-Transkript mit Sprecher-Segmenten zusammenführen.

**Dateien:**
- `whisperme/merge.py` – Matching-Algorithmus

**Algorithmus:**
1. Lade whisper.cpp Output (Timestamps + Text)
2. Lade pyannote Output (Sprecher-Segmente)
3. Für jedes Transkript-Segment: finde den Sprecher dessen Zeitfenster am meisten überlappt
4. Zuordnung: `[SPEAKER_00] [00:00:00 → 00:00:03] Text hier`

**Akzeptanzkriterien:**
- Merge produziert korrekte Sprecherzuordnung bei Test-Audio mit 2+ Sprechern
- Überlappende Segmente werden zum dominanten Sprecher zugeordnet
- Tests in `tests/test_merge.py`

---

### Task 6: --diarize Flag im stt-Wrapper (v0.2)

**Ziel:** Diarization nahtlos in den CLI-Workflow integrieren.

**Änderungen in `bin/stt`:**
- `--diarize` Flag hinzufügen
- Wenn gesetzt: nach STT automatisch Diarization laufen lassen und mergen
- `--hf-token TOKEN` Flag für HuggingFace-Authentifizierung
- `--num-speakers N` optional
- Markdown-Output mit Sprecherkennung:
  ```markdown
  **[SPEAKER_00]** [00:00:00 → 00:00:03] Also ich war ein bisschen unglücklich...
  **[SPEAKER_01]** [00:00:03 → 00:00:06] Ja, das verstehe ich.
  ```

**Akzeptanzkriterien:**
- `bin/stt --diarize -t meeting.wav` produziert Markdown mit Sprechern
- Ohne `--diarize` bleibt Verhalten identisch zu v0.1
- Integrationstests erweitert

---

### Task 7: MCP Server (v0.3)

**Ziel:** STT als MCP-Tool für AI Agents bereitstellen.

**Dateien:**
- `whisperme/mcp_server.py` – MCP Server mit `transcribe` und `diarize` Tools
- Konfiguration in `.mcp.json`

**MCP Tools:**
- `transcribe(file_path, lang?, timestamps?, diarize?)` → Markdown-Transkript
- `list_models()` → Verfügbare Modelle

**Akzeptanzkriterien:**
- MCP Server startet und registriert Tools
- Claude Code kann `transcribe` Tool aufrufen
- Tests für MCP-Protokoll

---

## Constraints

- **macOS Bash 3.2**: Shell-Scripts müssen kompatibel sein (kein `set -e` mit `&&`, keine associative arrays)
- **Keine Modelle im Repo**: Nur Download-Scripts und Pfad-Konfiguration
- **HuggingFace-Token**: Diarization braucht pyannote-Lizenzakzeptanz auf HuggingFace
- **MPS-Stabilität**: PyTorch MPS-Backend auf macOS kann instabil sein – immer CPU-Fallback vorsehen
- **Kein Cloud-Dependency**: Alles läuft lokal
