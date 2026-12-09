---
id: decision:stored-passphrase
type: decision
title: "Passphrase ohne Mensch-Nachweis speichern?"
description: "Ob die Passphrase im Schlüsselbund des Systems oder per Tastatur-Makro hinterlegt werden darf."
tags: [entscheidung]
relations:
  - predicate: constrains
    target: concept:human-proof
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02 00:00:00+00:00 }
---

# Passphrase ohne Mensch-Nachweis speichern?

## Kontext

Die [Passphrase](../glossary/passphrase.md) ständig von Hand einzugeben, ist lästig. Es gibt Abkürzungen, die ohne [Mensch-Nachweis](../glossary/human-proof.md) arbeiten. Die Frage ist, ob sie vertretbar sind (siehe [Grundsatz 5](../concepts/human-proof.md)).

## Optionen

1. **Schlüsselbund des Systems.** Das Betriebssystem hält die Passphrase und gibt sie nach der Anmeldung heraus. Kostet: Für jedes Programm des Benutzers ist sie abrufbar, also auch für einen Agenten. Der Schutz entspricht dem der Benutzeranmeldung.
2. **Tastatur-Makro oder Eingabehilfe.** Ein Programm tippt die Passphrase ein. Kostet: Sie liegt irgendwo gespeichert, häufig im Klartext oder schwach geschützt, und jedes Programm, das lesen oder auslösen kann, erreicht sie.
3. **Nicht speichern, von Hand eingeben.** Kostet: Aufwand bei jedem Entsperren, und die Gefahr, dass die Passphrase zu einfach gewählt wird, damit das Tippen erträglich bleibt.

Keine Option ersetzt den Nachweis eines Menschen. Wer 1 oder 2 wählt, akzeptiert, dass ein Programm des Benutzers die Passphrase ohne Zutun eines Menschen bekommt.

## Worauf es ankommt

- Ist ein Agent als derselbe Benutzer bei dir zugelassen? Dann ist jede abrufbare Passphrase auch für ihn abrufbar.
- Wie hoch ist der Schaden, wenn sie in falsche Hände gerät?
- Gibt es einen vertretbaren Mittelweg, etwa ein Nachweis-Mittel für die Passphrase und die Handeingabe als Rückfall?
