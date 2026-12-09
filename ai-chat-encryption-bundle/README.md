---
id: bundle:readme
type: reference
title: Bundle-README
description: 'Einstieg ins Bundle: für wen es ist, der Warnhinweis zum Referenzentwurf, vier Lesewege und Konventionen.'
tags: [spezifikation]
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-09T06:24:10+01:00 }
---

# KI-Chats verschlüsseln, obwohl die KI auf dem Server rechnet — Knowledge Bundle

Dieses Bundle richtet sich an alle, die eine KI-Chat-Anwendung bauen (zum Beispiel mit [Figuren](./glossary/figure.md) oder Assistenten) und die Chats so verschlüsseln wollen, dass ein Diebstahl der Datenbank möglichst nichts verrät und auf Wunsch auch der Betreiber gespeicherte Chats nicht lesen können soll. Das gilt nur für gespeicherten Bestand und nur, solange niemand während eines [Laufs](./glossary/run.md) so zugreift, auch nicht mit einem noch geltenden Umschlag aus einem früheren Lauf, und die Anwendung nicht geändert ist: Gegen einen Betreiber, der es darauf anlegt, schützt der Tresor nicht, denn wer Schlüsseldienst und Datenbank hat, entpackt während eines Laufs den [Rückruf-Umschlag](./glossary/callback-envelope.md) und hat damit den Nutzerschlüssel dauerhaft (siehe [Grenzen je Schutzstufe](./reference/limits.md)). Die Schwierigkeit: Das Modell rechnet auf dem Server und braucht den Klartext. Das Bundle beschreibt einen Referenzentwurf dafür, nennt je Entscheidung die Optionen mit Kosten und eine Empfehlung und nennt, was der Entwurf nicht leistet.

> **Warnung: Referenzentwurf, kein Sicherheitsversprechen.** Dieses Bundle ist ein Referenzentwurf. Er ist nicht erprobt und nicht unabhängig begutachtet. Verlass dich nicht darauf als Sicherheitsversprechen und prüfe vor dem Nachbau selbst, zum Beispiel mit der [Prüfliste](./reference/key-reach-checklist.md). Es gibt sicher Lücken, die noch niemand gefunden hat; was ungeprüft ist und was der Entwurf nicht schützt, steht in den [Grenzen je Schutzstufe](./reference/limits.md). Zahlen sind begründete Startwerte, keine Ergebnisse; Zeiten, die einem Angreifer beim Ausweichen helfen würden, stehen als Regel ohne Zahl. Fehler und bessere Wege sind ausdrücklich erwünscht.

Dieses Bundle ist ein Vorschlag, kein fertiges Wissen: Es erklärt Abläufe und Entscheidungen und führt dich zu deiner eigenen Wahl, und es enthält mit Sicherheit Lücken. Wie es gemeint ist und was `status` einer Seite bedeutet, steht in der [Haltung](./approach.md).

Es verspricht keine Ende-zu-Ende-Verschlüsselung, weil die KI auf dem Server rechnet.

## Vier Lesewege

**„Ich will verstehen“** → starte mit dem [Bedrohungsbild](./concepts/threat-model.md), dann lies die [Drei Schutzstufen](./concepts/protection-levels.md) und die übrigen Konzepte in [`concepts/`](./concepts/).

**„Ich will es selbst bauen“** → lies die Konzepte und danach die [`decisions/`](./decisions/): Dort stehen die Wahlmöglichkeiten mit ihren Kosten. Dazu gehört [Was es kostet](./reference/costs.md).

**„Ich will die Grenzen kennen“** → die [Grenzen je Schutzstufe](./reference/limits.md) sammeln alles, was der Entwurf nicht schützt, dazu die ungeprüften Annahmen und die offenen Rechtsfragen.

**„Ich will mein System prüfen“** → die [Prüfliste](./reference/key-reach-checklist.md) hilft, jede Stelle zu finden, die Nutzerinhalte liest, ohne den Schlüssel zu haben.

## Wie das Bundle organisiert ist

| Verzeichnis | Wissensart | Beantwortet |
|---|---|---|
| `concepts/` | concept | Wie funktioniert X? (Bedrohungsbild und 13 Konzepte) |
| `decisions/` | decision | Welche Wahl habe ich, und was kostet sie? |
| `glossary/` | term | Was ist X? |
| `reference/` | reference | Wo stehen Kosten, Grenzen und die Prüfliste? |

## Wie der Stand gekennzeichnet ist

Jeder Knoten unter `concepts/` und `decisions/` endet mit dem Abschnitt **Stand** in drei Gruppen:

- **Empfohlen:** im Entwurf als Richtung empfohlen. Empfohlen heißt nicht richtig.
- **Typische übersehene Stellen:** Arten von Stellen, die man bei diesem Thema leicht übersieht, zum Beispiel ein Zwischenspeicher oder ein Protokoll, das Inhalte hält. Das ist als allgemeine Lehre gemeint.
- **Ungeprüft oder offen:** Annahmen, Startwerte, offene Messungen und Fragen.

Der Entwurf ist nicht erprobt und nicht gemessen. Alle Knoten haben deshalb `status: draft`.

## Konventionen

- Fließtext und Begriffe sind deutsch, in einfacher Sprache. Die Erstnennung eines Glossarbegriffs ist je Knoten verlinkt.
- Relative Markdown-Links im Text, zusätzlich typisierte Relationen im Frontmatter (siehe [`manifest.yaml`](./manifest.yaml)).
- Aussagen über fremde Produkte, Standards und Studien tragen eine Fußnote mit Quelle. Was nicht belegt ist, steht als „nicht belegt“ da. Eigene Rechnungen sind als solche gekennzeichnet.
- Der Rahmen ist jede KI-Chat-Anwendung; Lehren sind allgemein gefasst, als Arten von Stellen, die man leicht übersieht. Begriffe wie [Figur](./glossary/figure.md), [Lauf](./glossary/run.md), [Rückruf](./glossary/callback.md) und [Embedding](./glossary/embedding.md) stehen im [Glossar](./glossary/).
- `generated` steht auf jedem Knoten, `verified` auf keinem: Der Inhalt ist maschinell erzeugt und nicht Datei für Datei formell abgenommen.
- `scripts/check_bundle.ts` prüft Frontmatter, Verknüpfungen, Glossar-Links und `index.md` je Ordner deterministisch.

## Herkunft

Der Entwurf stammt aus eigener Praxis und ist hier verallgemeinert. Arten von Fundstellen und das Vorgehen zum Prüfen stehen in der [Prüfliste](./reference/key-reach-checklist.md), die Grenzen in den [Grenzen je Schutzstufe](./reference/limits.md).

## Lizenz

CC0 1.0: frei verwendbar, ohne Namensnennung.
