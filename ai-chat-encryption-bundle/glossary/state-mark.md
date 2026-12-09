---
id: term:state-mark
type: term
title: "Zustandsmarke"
term_de: "Zustandsmarke"
description: "Ein HMAC aus dem Anfrage-Schlüssel über Konto, Zustand und Wechselnummer, an dem sich eine gefälschte Marke für „wird ausgeschaltet“ oder „aus“ erkennen lässt; ein „aus“ ohne Marke erkennt sie nicht."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:key-per-request
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-09T13:33:19+01:00 }
---

# Zustandsmarke

Ein HMAC aus HKDF(R, „state“) über Konto, Zustand und [Wechselnummer](rotation-number.md), alle längenpräfixiert kodiert, der Zustand als feste Kennung. Die Anwendung bildet ihn selbst, er ist kein Schlüssel im [Schlüsseldienst](key-service.md). Nur das Ausschalten des [Tresors](vault.md) schreibt ihn: zu Beginn für „wird ausgeschaltet“, am Ende für „aus“. Ist die Zustandsmarke unstimmig, antwortet der Server mit 409 und schreibt nichts. Zusammen mit dem Beweis durch die Verpackung kann, wer nur in die Datenbank schreiben kann, keine gültige Marke bilden und den Zustand nicht auf „wird ausgeschaltet“ oder auf „aus“ mit Marke setzen, ohne dass es auffällt. Grenzen: Er kann „aus“ ohne Marke setzen; das ist vom rechtmäßigen Neuanfang nicht zu unterscheiden, löst kein [Sicherheitsereignis](security-event.md) aus, und ein Gerät, das sich danach ab- und neu anmeldet, schreibt im [Grundschutz](baseline-protection.md). Ein Zurücksetzen der Datenbank auf einen alten Stand erkennt die Zustandsmarke ebenfalls nicht. Eigene Folgerung aus dem Entwurf, nicht erprobt. Siehe [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md) und [Marke](mark.md).
