---
title: "Automation – reel-factory lokal"
type: summary
tags: [automation, python, lokal, reel, pipeline, kostenlos]
sources: [KI/00 – KI Kontext/Automation – reel-factory lokal.md]
created: 2026-04-10
updated: 2026-04-10
related: [wiki/sources/automation-craft-meme-pipeline.md, wiki/sources/automation-n8n-v11.md, wiki/concepts/reel-pipeline-architektur.md]
---

# reel-factory lokal (Python)

Vollständig lokale, kostenfreie Python-Pipeline für komplette Vertical-Video-Reels. Kein n8n, kein Cloud-Workflow.

**Ordner:** `KI/LOCAL_CONTENT_AUTOMATION/reel-factory/`
**Aktivierung:** `venv\Scripts\activate` (Windows)

---

## Pipeline

```
INPUT (topic + style + duration)
  → LLM Script (Groq → Ollama Fallback)
  → Validated JSON (strict schema, retry on fail)
  → TTS Audio (Chatterbox → Piper Fallback)
  → Subtitle Alignment (whisper-timestamped → estimated Fallback)
  → Pexels Video Fetch (portrait B-roll)
  → Remotion Composition (1080×1920, word-by-word subtitles)
  → FFmpeg Post-Processing (audio normalization)
  → OUTPUT + Logs
```

---

## Failover-Logik

| Komponente | Primary | Fallback |
|------------|---------|----------|
| LLM | Groq API | Ollama (lokal) |
| TTS | Chatterbox | Piper |
| Alignment | whisper-timestamped | Estimated timing |
| Assets | Pexels | Simplified retry |

---

## Befehle

```bash
python main.py --topic "5 Produktivitätstipps" --style educational
python main.py --topic "Wie KI Design verändert" --duration 45
python main.py --batch examples/batch_input.json
python main.py --watch --watch-dir ./watch
```

---

## API Keys (.env)

```
GROQ_API_KEY=gsk_...     # console.groq.com (kostenlos)
PEXELS_API_KEY=...        # pexels.com/api (kostenlos)
```

---

## Video-Komposition (Remotion Layers)

1. Background Clips – Pexels B-roll, Ken Burns Zoom
2. Gradient Overlay
3. Audio Track – TTS synchron
4. Hook Overlay – animierte Schrift, erste 3s
5. Word Subtitles – spring-animiert, aktuelles Wort gold
6. On-Screen Text – Key Points mit Slide-In
7. CTA Overlay – pulsierend, letzte 3s

---

## Design-Prinzipien

- Vollständig lokal, Zero-Cost, Deterministisch, Failure-safe, Modular
