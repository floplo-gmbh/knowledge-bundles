---
id: term:callback
type: term
title: "Rückruf"
term_de: "Rückruf"
description: "Eine Anfrage des KI-Dienstes an die Anwendung während eines Laufs."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:key-per-request
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T13:59:07+01:00 }
---

# Rückruf

Eine Anfrage des KI-Dienstes an die Anwendung während eines [Laufs](run.md), zum Beispiel nach Profil, Beiträgen oder der Erzeugung eines Bildes. Weil die Anwendung dafür keinen eigenen Speicher hat, bekommt der KI-Dienst beim Start des Laufs einen [Rückruf-Umschlag](callback-envelope.md) mit, den er bei Rückrufen zurückreicht. Siehe [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md).
