---
title: "Automation – craft-meme-pipeline"
type: summary
tags: [automation, typescript, remotion, lokal, video]
sources: [KI/00 – KI Kontext/Automation – craft-meme-pipeline.md]
created: 2026-04-10
updated: 2026-04-10
related: [wiki/sources/automation-reel-factory-lokal.md, wiki/sources/automation-n8n-v11.md, wiki/concepts/reel-pipeline-architektur.md]
---

# craft-meme-pipeline

Lokales TypeScript/Remotion-Tool für kurze Craft-Videos (Instagram/TikTok). Kein n8n, kein Zapier. Jobs als JSON-Dateien in `/jobs/`.

**Ordner:** `KI/craft-meme-pipeline/`

---

## Datenfluss

```
Job-JSON → worker.ts → Coverr (Hintergrundvideo) → TTS → Subtitles → Remotion → MP4
```

Job-Lebenszyklus: `PENDING` → `RENDERED` / `FAILED`

---

## Stack

| Modul | Datei | Funktion |
|-------|-------|----------|
| Job-Management | src/jobs.ts | Job laden/speichern |
| Hintergrundvideo | src/coverr.ts | Coverr-Adapter (aktuell Mock) |
| TTS | src/tts.ts | Mock oder edge-tts (Python-CLI) |
| Untertitel | src/subtitles.ts | Text-Splitting 2–4 Chunks |
| Rendering | src/render.ts | `npx remotion render` |
| Templates | src/templates.ts | 20 Hook- + 20 Kommentar-Templates (DE) |
| Orchestrierung | src/worker.ts | Sequenziell alle Module |

**Remotion:** id `CraftVideo`, 1080×1920, 30fps, 540 Frames

---

## Befehle

```bash
npm install && cp example.env .env
npm run worker     # Alle PENDING-Jobs rendern
npm run studio     # Remotion Preview
```

---

## Offene TODOs

- [ ] Coverr API – `fillBackgroundFromCoverr()` – Suchlogik vorbereitet, API fehlt
- [ ] ElevenLabs TTS – `TTS_PROVIDER=elevenlabs` wirft noch Fehler
- [ ] Whisper-Timestamps – aktuell gleichmäßige Splits, kein echtes Timing

---

## Wichtige Hinweise

- `targetDurationSeconds` steuert Remotion-Dauer UND Subtitle-Verteilung → konsistent halten
- Props via temporäre JSON-Datei, nicht als Shell-Argument
