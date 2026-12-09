---
id: term:user-key
type: term
title: "Nutzerschlüssel"
term_de: "Nutzerschlüssel"
description: "Der eigene Schlüssel je Konto, mit dem alle Inhalte dieses Kontos verschlüsselt sind."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:per-user-keys
status: draft
generated: { by: claude/fable-5.2, at: 2026-12-09T08:15:03+01:00 }
---

# Nutzerschlüssel

Der eigene Schlüssel je Konto. Er soll nie offen neben den Daten liegen, sondern nur verpackt in einem [Umschlag](envelope.md). Wer ein Konto löschen will, vernichtet seinen Schlüssel und löscht zusätzlich, was nicht unter ihm liegt, etwa [Suchwert](blind-index.md) und [Deckname](pseudonym.md). Siehe [Schlüssel je Nutzer und Umschläge](../concepts/per-user-keys.md).
