---
id: bundle:readme
type: reference
title: Bundle-README
description: 'Einstieg ins Bundle: für wen es ist, drei Lesewege und Konventionen.'
tags: [spezifikation]
status: stable
generated: { by: claude/sonnet-5.5, at: 2026-12-09T06:24:10+01:00 }
---

# Secrets, an die kein Agent kommt — Knowledge Bundle

Dieses Bundle richtet sich an alle, die Secrets (Zugangsdaten, Schlüssel, Tokens) in einem Repository verwalten, in dem Coding-Agents als derselbe Benutzer mitarbeiten. Es erklärt, wie sich Werte so ablegen und benutzen lassen, dass ein Agent sie nicht aus Versehen erreicht, und sagt ehrlich, was das nicht leistet.

Dieses Bundle ist ein Vorschlag, kein fertiges Wissen: Es erklärt Abläufe und Entscheidungen und führt dich zu deiner eigenen Wahl, und es enthält mit Sicherheit Lücken. Wie es gemeint ist und was `status` einer Seite bedeutet, steht in der [Haltung](./approach.md).

Jeder Grundsatz bleibt auch ohne die als Beispiel genannten Werkzeuge verständlich.

## Drei Lesewege

**„Ich will verstehen“** → starte mit dem [Bedrohungsmodell](./concepts/threat-model.md), dann lies die zehn Grundsätze in [`concepts/`](./concepts/) der Reihe nach.

**„Ich will es selbst bauen“** → lies die Grundsätze und danach die [`decisions/`](./decisions/): Dort stehen die Wahlmöglichkeiten mit ihren Kosten.

**„Ich will die Grenzen kennen“** → die [Grenzen des Musters](./reference/limits.md) sammeln alles, was das Verfahren nicht leistet.

## Wie das Bundle organisiert ist

| Verzeichnis | Wissensart | Beantwortet |
|---|---|---|
| `concepts/` | concept | Wie funktioniert X? (Bedrohungsmodell und zehn Grundsätze) |
| `decisions/` | decision | Welche Wahl habe ich, und was kostet sie? |
| `glossary/` | term | Was ist X? |
| `reference/` | reference | Wo liegen die Grenzen? |

## Konventionen

- Fließtext und Begriffe sind deutsch. Die Erstnennung eines Glossarbegriffs ist je Knoten verlinkt.
- Relative Markdown-Links im Text, zusätzlich typisierte Relationen im Frontmatter (siehe [`manifest.yaml`](./manifest.yaml)).
- `generated` steht auf jedem Knoten, `verified` auf keinem: Der Inhalt ist maschinell erzeugt und nicht Datei für Datei formell abgenommen.
- `scripts/check_bundle.ts` prüft Frontmatter, Verknüpfungen, Glossar-Links und `index.md` je Ordner deterministisch.

## Lizenz

CC0 1.0: frei verwendbar, ohne Namensnennung.
