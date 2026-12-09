---
id: term:state-mark
type: term
title: "Zustandsmarke"
term_de: "Zustandsmarke"
description: "Ein HMAC aus dem Anfrage-Schlüssel über Konto und Zustand, der beweist, dass der Zustand „wird ausgeschaltet“ oder „aus“ nicht in der Datenbank umgeschrieben wurde."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:key-per-request
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-08T16:56:27+01:00 }
---

# Zustandsmarke

Ein HMAC aus HKDF(R, „state“) über Konto und Zustand, beide längenpräfixiert kodiert, der Zustand als feste Kennung. Die Anwendung bildet ihn selbst, er ist kein Schlüssel im [Schlüsseldienst](key-service.md). Nur das Ausschalten des [Tresors](vault.md) schreibt ihn: zu Beginn für „wird ausgeschaltet“, am Ende für „aus“. Ist die Zustandsmarke unstimmig, antwortet der Server mit 409 und schreibt nichts. Zusammen mit dem Beweis durch die Verpackung kann, wer nur in die Datenbank schreiben kann, den Zustand nicht still wechseln. Ein Zurücksetzen der Datenbank auf einen alten Stand erkennt die Zustandsmarke nicht. Siehe [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md) und [Marke](mark.md).
