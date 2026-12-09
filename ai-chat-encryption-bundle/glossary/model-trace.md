---
id: term:model-trace
type: term
title: "Mitschrift"
term_de: "Mitschrift"
description: "Die Kopie eines Modellaufrufs im System: Anfrage, Antwort, Werkzeug-Argumente, Fehlertexte, Protokolle."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:delete-model-traces
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T13:59:07+01:00 }
---

# Mitschrift

Jede Spur eines Modellaufrufs, die das System selbst aufbewahrt: Anfrage, Antwort, Werkzeug-Argumente, Fehlertexte, Ereignisprotokolle und Puffer. Sie ist eine Klartext-Kopie des Chats und gehört nach dem [Lauf](run.md) gelöscht. Siehe [Mitschriften der Modellaufrufe löschen](../concepts/delete-model-traces.md).
