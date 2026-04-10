---
title: "Automation – n8n Workflow v11"
type: summary
tags: [automation, n8n, cloud, workflow, reel, pipeline]
sources: [KI/00 – KI Kontext/Automation – n8n Workflow v11.md]
created: 2026-04-10
updated: 2026-04-10
related: [wiki/sources/projekt-unsichtbare-systeme.md, wiki/sources/automation-reel-factory-lokal.md, wiki/concepts/reel-pipeline-architektur.md]
---

# n8n Workflow v11 (PROD)

Cloud-Automation-Pipeline für @unsichtbare_systeme. Täglich 12:00 (Europe/Vienna) wird automatisch ein komplettes Reel-Content-Paket erzeugt.

**Aktive Datei:** `Automation/code_prod_v11.json`

---

## Pipeline

```
Google Sheets (Briefs)
  → n8n Orchestration
  → Claude API (Script + Hook + Struktur)
  → ElevenLabs TTS
  → Whisper (Word-Level Timestamps)
  → Pexels API (Video-Clips)
  → Shotstack API (Video-Rendering)
  → Google Drive (Storage)
  → Google Sheets (Logging)
```

---

## Tool-Versionen

| Tool | Version |
|------|---------|
| n8n | v2.9.x |
| Shotstack API | v1 |
| ElevenLabs | SDK v2.36.x, Modell: Eleven v3 |
| whisper-timestamped | Word-Level via DTW |
| Pexels API | v1 |

---

## LLM Output Schema (v11)

Claude gibt strukturiertes JSON zurück:
- `hooks` (3 Varianten) + `chosen_hook_index` + `hook_metadata`
- `script_vo` (max. 85 Wörter, DE)
- `shotlist` (6–9 Shots)
- `on_screen_text` (timed, Format: `00:00-00:02 | TEXT`)
- `pexels_queries`, `caption` (max. 220 Zeichen), `hashtags` (exakt 5)
- `compliance_flags` (no_conspiracy, no_medical, no_hate, no_defamation)

---

## Fehlerhandling

- Retry: max. 2x, Exponential Backoff (0s → 5s → 15s)
- Idempotency: `brief_id + posting_datetime`
- DeadLetter → Status FAILED → Error Email

---

## Offene TODOs

- [ ] TTS-Migration: ElevenLabs → Chatterbox (Dual-Provider per ENV)
- [ ] Hook-Validierung: `hook_family` Whitelist
- [ ] n8n 2.0 Kompatibilität prüfen
- [ ] Subtitle-Alignment verbessern

---

## Was NICHT geändert werden darf

Retry-Logik, Duplicate Detection, Prompt-Struktur, Pexels Retrieval, Shotstack Rendering, Drive Upload, Sheets Logging, DeadLetter Error Handling.

---

## Credentials (in n8n)

`GOOGLE_MAIN`, `LLM_MAIN`, `NOTION_MAIN`, `PEXELS_MAIN`
