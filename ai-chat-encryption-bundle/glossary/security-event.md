---
id: term:security-event
type: term
title: "Sicherheitsereignis"
term_de: "Sicherheitsereignis"
description: "Eine Meldung des Systems, wenn eine Prüfung unstimmig ist, etwa eine ungültige Marke."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:key-service
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-08T16:56:27+01:00 }
---

# Sicherheitsereignis

Eine Meldung des Systems an den Betrieb, wenn eine Prüfung unstimmig ist, zum Beispiel eine ungültige [Marke](mark.md) oder eine unstimmige [Zustandsmarke](state-mark.md). Bei einer ungültigen Marke wird das Bild verworfen oder nicht versiegelt; bei der Marke Auftrag wird nichts abgeholt und der Auftrag beim Bilddienst gelöscht; die Prüfung wird nicht wiederholt; bei einer unstimmigen [Zustandsmarke](state-mark.md) antwortet der Server mit 409 und schreibt nichts. Zusätzlich gilt für die Marke Briefkasten-Schlüssel: In der nächsten Anfrage mit R leitet die Anwendung den richtigen öffentlichen Schlüssel ab, setzt ihn samt neuer Marke und meldet das Ereignis, einmal je Nachholen. Siehe [Getrennter Schlüsseldienst](../concepts/key-service.md), [Briefkasten für spätere Ergebnisse](../concepts/mailbox.md) und [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md).
