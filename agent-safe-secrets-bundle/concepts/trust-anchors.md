---
id: concept:trust-anchors
type: concept
title: "Grundsatz 6: Vertrauensanker gegen untergeschobene Schlüssel"
description: "Ein Vertrauensanker bindet den öffentlichen Schlüssel an einen geprüften Stand, damit niemand unbemerkt einen eigenen unterschiebt."
tags: [grundsatz]
relations:
  - predicate: uses
    target: concept:asymmetric-encryption
  - predicate: uses
    target: concept:human-proof
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02T14:59:56+01:00 }
sources:
  - id: sops-key-management
    resource: https://getsops.io/docs/usage/key-management/
    title: SOPS Docs, Key management
  - id: age-authentication
    resource: https://words.filippo.io/age-authentication/
    title: age authentication
  - id: age-spec
    resource: https://raw.githubusercontent.com/C2SP/C2SP/main/age.md
    title: C2SP age-encryption.org/v1 Spezifikation
---

# Grundsatz 6: Vertrauensanker gegen untergeschobene Schlüssel

## Worum es geht

Wer den öffentlichen Schlüssel ändern kann, bestimmt, für wen neue Werte verschlüsselt werden (siehe [Grundsatz 2](asymmetric-encryption.md)). Ein [Vertrauensanker](../glossary/trust-anchor.md) hält dagegen einen Stand fest, dem du vertraust, und prüft später, ob der Schlüssel dazu passt. Drei Mittel, die sich kombinieren lassen:

- **Bindung an den festgeschriebenen Stand.** Der Schlüssel gilt nur in der Form, die in einem bestimmten Commit steht. Eine spätere Änderung fällt als Abweichung auf.
- **[Vertrauen beim ersten Gebrauch](../glossary/tofu.md).** Beim ersten Gebrauch wird der Schlüssel (oder sein Fingerabdruck) vom Menschen bestätigt und festgehalten. Jede spätere Abweichung verlangt eine neue Bestätigung.
- **Probe an vorhandenen geschützten Dateien.** Der Schlüssel wird gegen eine bereits vorhandene verschlüsselte Datei geprüft: Passt er nicht dazu, ist er nicht der Schlüssel, mit dem die Werte entstanden sind.

Zwei Wege, auf denen ein Empfänger untergeschoben wird, sind belegt:

- **Die Regeldatei des Verschlüsselungswerkzeugs.** Bei SOPS übernimmt die Aktualisierung der Empfänger die Liste aus der Konfigurationsdatei des Repositories, zeigt die Änderung und fragt nach. Die Rückfrage lässt sich mit einer Option überspringen. Wer die Konfigurationsdatei ändern kann und einen Berechtigten dazu bringt, die Aktualisierung ohne Rückfrage auszuführen, schiebt einen Empfänger unter. Es schützt nur die Prüfung der Datei im Review. **Eine solche Änderung wird deshalb nie automatisch bestätigt.**
- **Kein Absender im Format.** age und vergleichbare Formate haben keine Absender-Authentifizierung. Wer den öffentlichen Schlüssel kennt, kann eine gültige Datei für diese Identität erzeugen oder eine vorhandene ersetzen. Die Datei selbst beweist nicht, wer sie geschrieben hat. Das fängt nur ein Vertrauensanker oder die Prüfung im Review ab.

## Warum

Ein untergeschobener öffentlicher Schlüssel ist ein unauffälliger Angriff. Es wird nichts entschlüsselt, es werden nur neue Werte für den falschen Empfänger verschlüsselt. Ohne Anker bemerkt das niemand, bis der Angreifer die neuen Werte liest.

## Entscheidungen, die du triffst

- **Welchen Anker nutzt du?** Bindung an den Commit ist nachvollziehbar, aber nur so stark wie der Schutz des Repositorys. Das Vertrauen beim ersten Gebrauch ist einfach, verlangt aber einen aufmerksamen ersten Moment. Die Probe an vorhandenen Dateien braucht keinen früheren Anker, aber vorhandene geschützte Dateien. Kostet jeweils: Aufwand beim Einrichten und bei jeder gewollten Schlüsseländerung.
- **Wer bestätigt eine gewollte Änderung?** Ein Mensch, mit dem Mittel aus [Grundsatz 5](human-proof.md).

## Grenzen

- Ohne früheren Anker hält nur die Probe. Gibt es noch keine geschützte Datei und keinen festgehaltenen Stand, ist der erste Schlüssel nicht prüfbar.
- Der Anker ist so verlässlich wie der Ort, an dem er liegt. Kann ein Angreifer ihn ebenfalls ändern, ist er wertlos.
- Eine Bestätigung beim ersten Gebrauch hilft nur, wenn der Mensch wirklich prüft.
- Eine Bestätigung, die ein Programm automatisch erteilt (etwa eine Option, die jede Rückfrage überspringt), ist keine. Wo das Werkzeug eine solche Option hat, darf sie nur nach der Bestätigung durch einen Menschen laufen.

Weiter: [Grundsatz 7: Mehrere Schichten gegen Versehen](defense-layers.md).
