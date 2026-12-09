---
id: term:envelope
type: term
title: "Umschlag"
term_de: "Umschlag"
description: "Eine verpackte Schlüsselkopie: der Schlüssel liegt verschlüsselt neben den Daten."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:per-user-keys
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T13:59:07+01:00 }
---

# Umschlag

Ein Schlüssel, der verschlüsselt neben den Daten liegt. Nur wer die äußere Schicht öffnen kann, kommt an den [Nutzerschlüssel](user-key.md) oder den [Tresorschlüssel](vault-key.md) darin. Im [Tresor](vault.md) heißt auch das verpackte Schlüsselmaterial für [Rückrufe](callback.md) so ([Rückruf-Umschlag](callback-envelope.md)), siehe [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md). Siehe [Schlüssel je Nutzer und Umschläge](../concepts/per-user-keys.md).
