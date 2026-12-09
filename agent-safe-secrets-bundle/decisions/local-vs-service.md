---
id: decision:local-vs-service
type: decision
title: "Lokal verschlüsselt im Repository oder externer Secret-Dienst?"
description: "Zwei Wege, geschützte Werte zu verwalten, mit den Kosten beider."
tags: [entscheidung]
relations:
  - predicate: constrains
    target: concept:encrypted-at-rest
  - predicate: constrains
    target: concept:deploy-without-disk
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02 00:00:00+00:00 }
---

# Lokal verschlüsselt im Repository oder externer Secret-Dienst?

## Kontext

[Grundsatz 1](../concepts/encrypted-at-rest.md) verlangt, dass geschützte Werte nie als Klartext auf der Platte liegen. Das lässt offen, wo die verschlüsselte Quelle der Wahrheit steht: im Repository oder in einem Dienst, den das Projekt abfragt. Das wirkt auch auf das Ausrollen (siehe [Grundsatz 8](../concepts/deploy-without-disk.md)).

## Optionen

1. **Lokal verschlüsselt im Repository.** Die verschlüsselten Werte liegen neben dem Code, mit dem Verlauf des Repositorys. Kostet: Schlüsselverwaltung und Rotation liegen bei dir, jeder Klon trägt die verschlüsselten Werte, und ein Zurückziehen eines Zugangs bedeutet neu verschlüsseln.
2. **Externer Secret-Dienst.** Die Werte liegen im Dienst, das Projekt fragt sie bei Bedarf ab. Kostet: ein zusätzlicher Dienst mit eigener Verfügbarkeit und eigenem Zugang, ein Anmeldegeheimnis für den Dienst, das selbst geschützt werden muss, und eine Abhängigkeit vom Anbieter oder vom Betrieb.
3. **Mischform.** Der Dienst hält die Werte der Produktion, das Repository nur Entwicklungswerte und Verweise. Kostet: zwei Wege, die beide gepflegt und verstanden sein müssen.

Häufige Wahl bei kleinen Projekten: Option 1. Bei vielen Diensten und Teams: Option 2 oder 3.

## Worauf es ankommt

- Wie viele Menschen und Systeme brauchen Zugriff, und wie oft ändert sich das?
- Wer betreibt den Dienst, und was passiert, wenn er ausfällt?
- Wie sicher ist das Anmeldegeheimnis zum Dienst, und liegt es nicht selbst im Klartext auf der Platte?
- Wie nachvollziehbar sollen Änderungen sein?
