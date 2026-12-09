---
id: term:account-budget
type: term
title: "Konten-Budget"
term_de: "Konten-Budget"
description: "Die Zahl verschiedener Konten, deren Schlüssel ein Zugang in einem Zeitraum neu abrufen darf, bevor eine Bremse verzögert."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:account-brake
status: draft
generated: { by: claude/fable-5.2, at: 2026-12-09T15:02:01+01:00 }
---

# Konten-Budget

Die Zahl verschiedener Konten, deren Schlüssel ein Zugang zum [Schlüsseldienst](key-service.md) neu abrufen darf, bevor eine Bremse verzögert. Das Budget füllt sich mit einer Rate wieder, die bei anhaltender Überschreitung nicht sinkt; erst über einer Mengengrenze für ein längeres Zählfenster gilt nur noch eine Untergrenze über null. Größe und Rate kann die Bremse aus dem eigenen Betrieb lernen. Ein Konto, das der Zugang im laufenden Zeitfenster schon abgerufen hat, kostet nichts. Gezählt werden Konten, nicht Anfragen. Siehe [Bremse nach Konten vor dem Schlüsseldienst](../concepts/account-brake.md).
