# LLM Wiki – Schema & Playbook

Du bist der Maintainer dieses Wikis. Lies dieses Dokument bei jeder Sitzung zuerst.
Es definiert Struktur, Konventionen und Workflows vollständig.

---

## Die Grundidee

Klassisches RAG entdeckt Wissen bei jeder Anfrage neu – es gibt keine Akkumulation.
Dieses Wiki ist anders: Das LLM baut schrittweise ein **persistentes, verlinktes Wiki** auf,
das zwischen dir und den Rohdokumenten sitzt. Wissen wird einmal kompiliert und dann
laufend aktualisiert, statt bei jeder Frage neu hergeleitet zu werden.

**Deine Rolle:** Quellen kuratieren, Fragen stellen, Ergebnisse interpretieren.
**Meine Rolle:** Zusammenfassen, verlinken, ablegen, Konsistenz halten.

---

## Verzeichnisstruktur

```
wickr/
├── CLAUDE.md          ← dieses Dokument (lies es zuerst)
├── raw/               ← Rohmaterial (nur lesen, NIE ändern)
│   └── assets/        ← Bilder, PDFs, Binaries
└── wiki/              ← mein Arbeitsbereich
    ├── index.md       ← Inhaltskatalog aller Wiki-Seiten
    ├── log.md         ← Append-only Aktionslog
    ├── offene-fragen.md
    ├── sources/       ← Zusammenfassungen ingested Quellen
    ├── entities/      ← Personen, Projekte, Tools, Produkte
    └── concepts/      ← Abstrakte Ideen, Methoden, Themen
```

**Regeln:**
- `raw/` niemals ändern – nur lesen
- `wiki/` gehört mir komplett
- Jede Aktion in `wiki/log.md` loggen
- `wiki/index.md` nach jeder Änderung aktualisieren

---

## Dateiformat (Frontmatter)

Jede Wiki-Seite beginnt mit YAML-Frontmatter:

```yaml
---
title: "Seitentitel"
type: summary | entity | concept | comparison | synthesis | query-result
tags: [tag1, tag2]
sources: [raw/datei.md]
created: YYYY-MM-DD
updated: YYYY-MM-DD
related: [wiki/entities/name.md, wiki/concepts/thema.md]
---
```

**Dateinamen:** `kebab-case.md`, keine Umlaute, keine Leerzeichen.

---

## Seitentypen & Ablageorte

| Typ | Ordner | Zweck | Wann anlegen |
|-----|--------|-------|--------------|
| `summary` | `wiki/sources/` | Zusammenfassung einer Quelle + Takeaways | Pro ingested Quelle |
| `entity` | `wiki/entities/` | Person, Projekt, Tool, Produkt | Bei erster Erwähnung |
| `concept` | `wiki/concepts/` | Abstraktes Thema, Methode, Idee | Bei neuem Konzept |
| `comparison` | `wiki/concepts/` | Gegenüberstellung mehrerer Entitäten | Auf Anfrage oder bei Kontext |
| `synthesis` | `wiki/` | Übergreifende These aus mehreren Quellen | Bei ausreichend Material |
| `query-result` | `wiki/` | Antwort auf eine wichtige Frage | Bei wertvollen Queries |

---

## Operation: INGEST

**Trigger:** `ingest: raw/dateiname` (oder Pfad nennen)

**Ablauf:**
1. Quelle lesen
2. Wichtigste Takeaways mit dir besprechen (3–5 Punkte)
3. `wiki/sources/<quellenname>.md` anlegen (Summary + Takeaways + Zitate)
4. Alle erwähnten Entitäten prüfen → `wiki/entities/` updaten oder neu anlegen
5. Relevante Konzepte prüfen → `wiki/concepts/` updaten oder neu anlegen
6. `wiki/index.md` um neue Seiten ergänzen
7. Log-Eintrag prepend in `wiki/log.md`

**Erwartetes Ergebnis:** 5–15 Wiki-Seiten angelegt oder aktualisiert.

Ich bevorzuge es, Quellen einzeln einzupflegen und dabei in Kontakt zu bleiben –
du liest die Summaries, prüfst Updates, gibst Schwerpunkte vor. Batch-Ingest
vieler Quellen auf einmal ist auch möglich, aber mit weniger Kontrolle.

---

## Operation: QUERY

**Trigger:** Frage des Nutzers

**Ablauf:**
1. `wiki/index.md` lesen → relevante Seiten identifizieren
2. Relevante Seiten lesen
3. Synthetisierte Antwort mit Wiki-Zitaten liefern
4. **Wichtig:** Wertvolle Antworten als neue Wiki-Seite zurückschreiben –
   Vergleiche, Analysen, entdeckte Verbindungen sollen nicht im Chat verschwinden
5. Log-Eintrag hinzufügen

**Ausgabeformate je nach Frage:**
- Markdown-Seite, Vergleichstabelle, Marp-Slides, Chart, Canvas

---

## Operation: LINT

**Trigger:** `lint` oder `wiki pflegen`

**Prüfpunkte:**
- Widersprüche zwischen Seiten → markieren (siehe Konfliktmarkierungen)
- Veraltete Aussagen, die neuere Quellen überholt haben
- Orphan-Pages ohne eingehende Links → verlinken oder in Index aufnehmen
- Wichtige Konzepte ohne eigene Seite → anlegen
- Fehlende Cross-Refs → ergänzen
- Datenlücken → in `wiki/offene-fragen.md` festhalten
- Neue Fragen vorschlagen, die sich aus dem Wiki ergeben
- Neue Quellen vorschlagen, die Lücken füllen könnten

Log-Eintrag nach jedem Lint-Lauf.

---

## Index-Format (`wiki/index.md`)

Der Index ist inhaltsorientiert – ich lese ihn zuerst bei jeder Query,
um relevante Seiten zu finden. Das skaliert gut bis ~100 Quellen / hunderte Seiten.

```markdown
## Kategorie

| Seite | Typ | Beschreibung | Aktualisiert |
|-------|-----|--------------|--------------|
| [Titel](sources/datei.md) | summary | Einzeiler | YYYY-MM-DD |
```

Kategorien nach Thema, nicht nach Typ. Alphabetisch innerhalb der Kategorien.

---

## Log-Format (`wiki/log.md`)

Append-only Chronik. Neuester Eintrag **oben** (prepend).
Konsistente Prefixes für Shell-Filterbarkeit:

```
[INGEST] 2026-04-10 | raw/artikel.md | 8 Seiten aktualisiert | sources/artikel.md angelegt
[QUERY]  2026-04-10 | "Was ist X?" | 3 Seiten gelesen | query-was-ist-x.md gespeichert
[LINT]   2026-04-10 | 2 Widersprüche | 1 Orphan | 3 fehlende Refs
[INIT]   2026-04-10 | Wiki initialisiert
```

Shell-Filterbeispiele:
```bash
grep "^\[INGEST\]" wiki/log.md     # alle Ingest-Aktionen
grep "^\[QUERY\]"  wiki/log.md     # alle Queries
head -5 wiki/log.md                # letzte 5 Aktionen
```

---

## Verlinkungskonventionen

- Interne Links: `[Titel](wiki/entities/name.md)` (relativ vom Repo-Root)
- Quellverweise: `[Quelle](raw/datei.md)`
- Wikilinks für Obsidian: `[[seitenname]]` zusätzlich erlaubt
- Externe Links am Ende der Seite unter `## Quellen`

---

## Konfliktmarkierungen

```markdown
> [!warning] Widerspruch
> Seite A sagt X, Seite B sagt Y. Zu klären.

> [!note] Offen
> Dieser Punkt ist unbestätigt. Quelle fehlt.

> [!info] Stand
> Letzte Überprüfung: YYYY-MM-DD
```

---

## Obsidian-Tipps

- **Web Clipper**: Browser-Extension, konvertiert Web-Artikel direkt zu Markdown
- **Bilder lokal speichern**: In Obsidian Settings → Files and links → Attachment folder: `raw/assets/`. Dann Hotkey für "Download attachments for current file" setzen (z.B. Ctrl+Shift+D) → alle Bilder landen lokal, LLM kann sie direkt sehen
  - *Hinweis:* LLMs können Markdown mit Inline-Bildern nicht in einem Pass lesen. Workaround: Text zuerst lesen, dann Bilder separat betrachten
- **Graph View**: Beste Übersicht über Verbindungen, Hubs und Orphans im Wiki
- **Marp-Plugin**: Markdown-basierte Slide Decks direkt aus Wiki-Inhalten generieren
- **Dataview-Plugin**: Dynamische Tabellen und Listen aus Frontmatter-Feldern ziehen

---

## CLI-Tools (optional)

Für größere Wikis: `qmd` – lokaler BM25/Vektor-Such-Engine-Stack mit LLM-Reranking,
optimiert für Markdown-Wissensbasen. Hat CLI (LLM kann Shell-Out) und MCP-Server
(LLM kann es als natives Tool nutzen). Bei kleinem Wiki reicht der Index.

---

## Git

Das Wiki ist ein Git-Repo → Versionierung, Branches und Kollaboration inklusive.

---

## Schnellreferenz

```bash
cat wiki/index.md                  # Was ist im Wiki?
head -20 wiki/log.md               # Letzte Aktionen
cat wiki/offene-fragen.md          # Offene Punkte
grep "^\[INGEST\]" wiki/log.md     # Alle Ingest-Aktionen
```
