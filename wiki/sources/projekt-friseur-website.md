---
title: "Projekt – Friseur Website"
type: summary
tags: [website, frontend, friseur, prototyp, vanilla-js]
sources: [KI/00 – KI Kontext/Projekt – Friseur Website.md]
created: 2026-04-10
updated: 2026-04-10
related: [wiki/concepts/frontend-prototyp.md]
---

# Friseur Website

One-Pager Prototyp für einen Friseursalon. Minimalistisches Design mit smooth Animationen, vollständig in Vanilla HTML/CSS/JS – keine Dependencies.

**Ordner:** `KI/Friseur Website Prototyp/Prototyp 1/`

---

## Sektionen

- `#hero` – Salonname, Claim, Termin buchen
- `#services` – Leistungskarten mit Preisen
- `#team` – Platzhalter-Stylist:innen
- `#gallery` – Grid mit Platzhalter-Kacheln
- `#booking` – Terminanfrage-Formular (DSGVO-freundlich, Demo)
- `#contact` – Adresse, Öffnungszeiten
- `#impressum` / `#datenschutz`

---

## Design

- Viel Weißraum, gedeckte Farbpalette (max. 2–3 Farben + Grautöne)
- Typografie: System-Stack (`-apple-system, BlinkMacSystemFont, Segoe UI`)
- Smooth-Scrolling, Fade-In/Slide-Up via `IntersectionObserver`
- Hover: `translateY(-2px) scale(1.01)`, weicher Schatten

---

## Hinweise

- Separates Kundenprojekt, kein Bezug zu FiAMi
- Prompt für Generierung: `KI/Friseur Prot/v1/prompt.txt`
- Formular: Inline-Validierung, kein `alert`, Demo-Modus (Konsole)
