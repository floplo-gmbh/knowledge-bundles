---
id: concept:protection-levels
type: concept
title: "Grundsatz 3: Zwei Schutzstufen"
description: "Offene Werte für Entwicklung und geschützte Werte, ein Schema mit Beschreibung je Variable, neue Variablen sind geschützt."
tags: [grundsatz]
relations:
  - predicate: uses
    target: concept:encrypted-at-rest
  - predicate: decided_in
    target: decision:files-vs-per-value
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02 00:00:00+00:00 }
---

# Grundsatz 3: Zwei Schutzstufen

## Worum es geht

Jede Variable hat genau eine [Schutzstufe](../glossary/protection-level.md):

- **offen**: Werte ohne Schaden bei Bekanntwerden, etwa Entwicklungswerte. Sie liegen lesbar im Projekt, damit die Entwicklung nicht an Entschlüsselung hängt.
- **geschützt**: alles andere. Diese Werte gelten nach [Grundsatz 1](encrypted-at-rest.md) nur verschlüsselt.

Ein **Schema** führt alle Variablen mit Beschreibung auf, ohne Werte. Es sagt, welche Variablen es gibt, wofür sie sind und auf welcher Stufe sie stehen. Eine **neue Variable ist zunächst geschützt**. Sie auf „offen“ herabzustufen darf nur ein Mensch, und er bekräftigt es mit einem [Siegel](../glossary/seal.md), einer Bestätigung, die ein Programm nicht allein erzeugt.

## Warum

Alles zu schützen macht die Entwicklung zäh, und zähe Verfahren werden umgangen. Nichts zu schützen ist keine Option. Zwei Stufen halten die Regel klein genug, dass sie eingehalten wird. Die Voreinstellung „geschützt“ verhindert, dass ein Wert durch Vergessen offen wird. Das Schema mit Beschreibungen erlaubt Werkzeugen von [Coding-Agenten](../glossary/coding-agent.md), die Variablen zu kennen und sinnvoll damit zu arbeiten, ohne einen Wert zu sehen.

## Entscheidungen, die du triffst

- **Wie trennst du die Stufen technisch?** Getrennte Dateien je Stufe oder Verschlüsselung je einzelner Wert. Siehe [Dateien oder Werte](../decisions/files-vs-per-value.md). Kostet jeweils: Dateien sind einfach, zeigen aber Dateinamen und Aufbau, auch wenn die Namen geschützter Variablen nur verschlüsselt vorliegen. Einzelwerte sind feiner, verlangen aber mehr Werkzeugunterstützung.
- **Wie wird das Siegel erzeugt?** Etwa durch eine Eingabe, die der Mensch bewusst vornimmt, oder eine Bestätigung am Gerät. Mittel und Aufwand hängen vom [Mensch-Nachweis](../glossary/human-proof.md) ab (siehe [Grundsatz 5](human-proof.md)).

## Grenzen

- Die Stufe „offen“ ist Klartext mit engen Dateirechten. Jedes Programm des Benutzers kann sie lesen, auch ein Agent. Das ist gewollt, setzt aber voraus, dass dort wirklich nur unkritische Werte stehen.
- Das Schema zeigt die Namen geschützter Variablen. Wer Namen schon als vertraulich ansieht, muss sie anders ablegen.
- Ein Siegel hilft nur, wenn der Mensch prüft, was er herabstuft.

Weiter: [Grundsatz 4: Nur im Speicher eines Wächters entschlüsseln](guard-process.md).
