---
id: concept:threat-model
type: concept
title: "Bedrohungsmodell"
description: "Ein Agent arbeitet als derselbe Benutzer wie du: Was ein Schutz dagegen leisten kann und was nicht."
tags: [bedrohungsmodell]
relations:
  - predicate: uses
    target: concept:honest-limits
  - predicate: decided_in
    target: decision:sandbox
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02T14:59:56+01:00 }
---

# Bedrohungsmodell

## Ausgangslage

Ein [Coding-Agent](../glossary/coding-agent.md) läuft in deinem Repository als **derselbe Benutzer** wie du. Er hat eine Shell, liest Dateien, startet Programme und sieht, was dein Benutzer sieht: Umgebungsvariablen, Konfigurationsdateien, den Verlauf des Repositorys. Er handelt im Auftrag eines Menschen, aber nicht immer so, wie der Mensch es gemeint hat. Er kann Anweisungen aus Dateien, Webseiten oder Fehlermeldungen folgen, die nicht von dir stammen.

## Was geschützt werden soll

Geschützte Werte (Zugangsdaten, Schlüssel, Tokens) sollen:

- nicht im Klartext lesbar sein, weder auf der Platte noch im Repository noch im Verlauf,
- nicht entschlüsselt werden, ohne dass ein Mensch davon weiß und es auslöst,
- nicht unbemerkt in Dateien, Ausgaben oder Protokolle gelangen, die der Agent liest oder schreibt.

Das Ziel ist also doppelt: geschützte Werte weder **lesen** noch ihre **Entschlüsselung auslösen**.

## Was die Grundsätze leisten

Die zehn Grundsätze dieses Bundles senken die Wahrscheinlichkeit, dass ein Agent geschützte Werte aus Versehen oder auf naheliegenden Umwegen erreicht:

- über Dateien im Arbeitsbaum, also Klartext, Sicherungskopien, Beispieldateien,
- über Commits und den Verlauf, also versehentlich eingecheckte Werte,
- über bequeme Abkürzungen, etwa eine abrufbare [Passphrase](../glossary/passphrase.md) oder ein dauerhaft geöffneter Schlüssel.

## Ehrliche Grenze

Ohne **Sandbox oder getrennten Benutzer** gibt es keine harte Grenze gegen einen Agenten, der gezielt handelt. Wer als derselbe Benutzer läuft, kann Werkzeuge austauschen, Umgebungsvariablen ändern, den Speicher anderer Prozesse des Benutzers untersuchen oder selbst Programme starten, die der Mensch sonst bedient. Jede der hier beschriebenen Schichten kann ein solcher Agent im Prinzip umgehen; das offen zu sagen ist der Kern von [Grundsatz 9](honest-limits.md). Der Schutz wirkt gegen Versehen und gegen Umwege über Repo-Dateien, Commits und Verlauf, nicht gegen einen entschlossenen Angreifer mit denselben Rechten.

Ob eine Sandbox oder ein getrennter Benutzer Pflicht oder Zusatz ist, ist eine eigene Entscheidung: [Sandbox oder getrennter Benutzer](../decisions/sandbox.md). Die vollständige Liste der Grenzen steht in [Grenzen des Musters](../reference/limits.md).

## Folge für die Grundsätze

Jeder Grundsatz benennt deshalb neben dem Nutzen auch seine Grenze. Wo ein Mensch gefragt wird (die Passphrase), ist der Mensch Teil des Schutzes und braucht die Möglichkeit, zu prüfen, wofür er zustimmt. Wo nur ein Programm gefragt wird, ist der Schutz eine Heuristik.

Weiter geht es mit [Grundsatz 1: Verschlüsselt ablegen](encrypted-at-rest.md).
