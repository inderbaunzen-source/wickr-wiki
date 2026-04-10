---
title: "Reel-Pipeline Architektur"
type: concept
tags: [pipeline, automation, reel, architektur, vergleich]
created: 2026-04-10
updated: 2026-04-10
related: [wiki/sources/automation-n8n-v11.md, wiki/sources/automation-craft-meme-pipeline.md, wiki/sources/automation-reel-factory-lokal.md]
---

# Reel-Pipeline Architektur

Drei parallele Pipelines für @unsichtbare_systeme – unterschiedliche Trade-offs.

## Vergleich

| | n8n v11 | craft-meme-pipeline | reel-factory |
|--|---------|---------------------|--------------|
| **Typ** | Cloud | Lokal | Lokal |
| **Sprache** | n8n (JSON) | TypeScript | Python |
| **Trigger** | Täglich 12:00 automatisch | Manuell (npm run worker) | CLI / Watch-Mode |
| **LLM** | Claude API | Templates (keine LLM) | Groq → Ollama |
| **TTS** | ElevenLabs v3 | edge-tts (Mock) | Chatterbox → Piper |
| **Video** | Shotstack (Cloud) | Remotion (lokal) | Remotion (lokal) |
| **Kosten** | API-Kosten | Kostenlos | Kostenlos |
| **Status** | Produktiv | In Entwicklung | In Entwicklung |

## Gemeinsame Elemente

Alle drei nutzen:
- Pexels für B-roll
- Remotion-Konzept (1080×1920, 30fps)
- Word-Level Subtitles
- 7-Schritt-Reel-Dramaturgie
- Strict JSON Output Schema (hooks, script_vo, shotlist, pexels_queries, caption, hashtags)

## Strategie

n8n ist die produktive Pipeline. craft-meme und reel-factory sind lokale Alternativen für schnelle Iteration ohne API-Kosten.
