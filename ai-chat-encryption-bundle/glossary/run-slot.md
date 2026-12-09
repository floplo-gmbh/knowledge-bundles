---
id: term:run-slot
type: term
title: "Lauf-Fach"
term_de: "Lauf-Fach"
description: "Ein befristeter Platz im flüchtigen Speicher, in dem Schlüsselmaterial für genau einen Lauf liegt."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:key-per-request
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T13:59:07+01:00 }
---

# Lauf-Fach

Ein befristeter Platz im flüchtigen Speicher des KI-Dienstes, in dem der [Teilschlüssel](sub-key.md) und der [Rückruf-Umschlag](callback-envelope.md) für [Rückrufe](callback.md) für genau einen [Lauf](run.md) liegen. Er hat eine Wartefrist (bis ein Worker den Lauf greift) und eine Lauf-Frist (die längste erlaubte Laufzeit), wird am Ende gelöscht und liegt nie in einer Warteschlange. Siehe [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md).
