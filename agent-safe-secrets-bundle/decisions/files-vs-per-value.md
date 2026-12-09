---
id: decision:files-vs-per-value
type: decision
title: "Getrennte Dateien je Schutzstufe oder Verschlüsselung je Wert?"
description: "Wie feingranular die Schutzstufen im Speicher abgebildet werden."
tags: [entscheidung]
relations:
  - predicate: constrains
    target: concept:protection-levels
  - predicate: constrains
    target: concept:encrypted-at-rest
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02T14:59:56+01:00 }
sources:
  - id: age-pq
    resource: https://age-encryption.org/pq-warning
    title: Age and Post-Quantum Cryptography
  - id: age-spec
    resource: https://raw.githubusercontent.com/C2SP/C2SP/main/age.md
    title: C2SP age-encryption.org/v1 Spezifikation
---

# Getrennte Dateien je Schutzstufe oder Verschlüsselung je Wert?

## Kontext

[Grundsatz 3](../concepts/protection-levels.md) trennt offene und geschützte Werte nach der [Schutzstufe](../glossary/protection-level.md). Technisch lässt sich das auf zwei Grundarten abbilden, jeweils im Rahmen von [Grundsatz 1](../concepts/encrypted-at-rest.md): Geschützte Werte liegen nie als Klartext vor.

## Optionen

1. **Getrennte Dateien je Schutzstufe.** Eine Datei für offene Werte im Klartext, eine für geschützte, ganz verschlüsselt. Kostet: das Wechseln der Stufe heißt, eine Variable zwischen Dateien zu verschieben, die verschlüsselte Datei lässt sich nicht lesbar vergleichen, und Dateinamen und Aufbau sind sichtbar. Dafür liegen die Namen geschützter Variablen nur verschlüsselt vor.
2. **Verschlüsselung je Wert.** Eine Datei, in der einzelne Werte verschlüsselt sind und andere offen. Kostet: Namen geschützter Variablen sind lesbar, nur ihre Werte sind verschlüsselt. Das Werkzeug muss einzelne Werte unterstützen, und ein Fehler bei der Markierung lässt einen Wert offen.
3. **Je Wert und je Datei kombiniert.** Dateien getrennt nach Umgebung, darin je Wert verschlüsselt. Kostet: mehr Regeln und mehr Fehlermöglichkeiten bei der Zuordnung.

Häufige Wahl: Option 1 wegen der klaren Trennung, Option 2 wegen der besseren Lesbarkeit im Verlauf.

## Zusatzfrage: Empfänger gegen spätere Entschlüsselung

Ein committetes Chiffrat bleibt für immer im Verlauf. Wer es heute kopiert, kann es später entschlüsseln, wenn die zugrunde liegende Verschlüsselung bricht („jetzt sammeln, später entschlüsseln“). Das trifft Verfahren mit klassischen Schlüsseln, nicht die Verschlüsselung mit einer [Passphrase](../glossary/passphrase.md). Neuere Fassungen von age kennen **hybride Post-Quanten-Empfänger**, die klassische und quantenresistente Verfahren verbinden. Optionen: dabei bleiben und den Zeitpunkt der Umstellung offenlassen, oder neue Empfänger hybrid anlegen und bestehende Dateien beim nächsten Neuverschlüsseln umstellen. Kostet: Es gibt neue Schlüsselformen mit eigener Pflege, die Spezifikation rät davon ab, dieselbe Datei zusätzlich an nicht quantensichere Empfänger zu verschlüsseln, und jedes Werkzeug, das die Dateien liest oder schreibt, muss die neue Form unterstützen.

## Worauf es ankommt

- Dürfen die Namen geschützter Variablen sichtbar sein?
- Wie oft wechselt eine Variable die Schutzstufe?
- Wie gut unterstützt dein Verschlüsselungswerkzeug Einzelwerte?
- Wie leicht lässt sich ein versehentlich offener Wert erkennen?
