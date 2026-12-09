---
id: term:run
type: term
title: "Lauf"
term_de: "Lauf"
description: "Ein Arbeitsgang des KI-Dienstes mit einem oder mehreren Modellaufrufen."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:key-per-request
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T13:59:07+01:00 }
---

# Lauf

Ein Arbeitsgang des KI-Dienstes mit einem oder mehreren Modellaufrufen, zum Beispiel eine Antwort der [Figur](figure.md). Ein Lauf kann weitere Läufe starten. Seine längste erlaubte Laufzeit heißt Lauf-Frist; für den Schlüssel gibt es ein [Lauf-Fach](run-slot.md). Läufe ohne Anfrage des Nutzers heißen [Hintergrundlauf](background-run.md). Siehe [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md).
