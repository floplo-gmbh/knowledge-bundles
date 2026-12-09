---
id: concept:encrypted-at-rest
type: concept
title: "Grundsatz 1: Verschlüsselt ablegen"
description: "Geschützte Werte liegen verschlüsselt im Repository und nie als Klartextdatei auf der Platte."
tags: [grundsatz]
relations:
  - predicate: uses
    target: concept:threat-model
  - predicate: uses
    target: concept:honest-limits
  - predicate: decided_in
    target: decision:local-vs-service
  - predicate: decided_in
    target: decision:files-vs-per-value
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02 00:00:00+00:00 }
---

# Grundsatz 1: Verschlüsselt ablegen

## Worum es geht

Geschützte Werte liegen **verschlüsselt** im Repository. Es gibt keine Klartextdatei mit geschützten Werten auf der Platte, auch keine temporäre, keine Sicherungskopie und keine „nur kurz“ entpackte Datei. Wo ein Programm den Klartext braucht, bekommt es ihn über den Speicher, nicht über eine Datei (siehe [Grundsatz 4](guard-process.md)).

## Warum

Das Repository wird gelesen, kopiert, gesichert und von [Coding-Agenten](../glossary/coding-agent.md) durchsucht. Ein Klartextwert in einer Datei ist für jedes Programm des Benutzers lesbar und landet leicht in einem Commit, einer Sicherung oder einer Suchausgabe. Ist der Wert nur verschlüsselt vorhanden, ist ein Fund in diesen Quellen wertlos, solange der Schlüssel fehlt. Das passt zum [Bedrohungsmodell](threat-model.md): Der Schutz setzt dort an, wo ein Agent zuerst hinschaut, in den Dateien.

## Entscheidungen, die du triffst

- **Wo liegt die verschlüsselte Quelle?** Direkt im Repository oder in einem externen Dienst. Beides erfüllt den Grundsatz, wenn auf der Platte kein Klartext entsteht. Siehe [Lokal verschlüsselt oder externer Dienst](../decisions/local-vs-service.md).
- **Wie fein wird verschlüsselt?** Ganze Dateien oder einzelne Werte. Siehe [Dateien oder Werte](../decisions/files-vs-per-value.md).
- **Mit welchem Werkzeug?** Es gibt mehrere ausgereifte Verschlüsselungswerkzeuge, etwa SOPS oder age. Der Grundsatz verlangt keines davon.

## Grenzen

- Beim Entschlüsseln liegt der Klartext kurz im Speicher des entschlüsselnden Programms und, je nach Werkzeug, in dessen Kindprozessen. Er ist dort nur kurz, aber nicht unsichtbar (siehe [Grenzen des Musters](../reference/limits.md)).
- Werte, die bewusst offen bleiben, etwa Entwicklungswerte ohne Schaden, liegen im Klartext (siehe [Grundsatz 3](protection-levels.md)).
- Verschlüsselt ablegen schützt nicht vor einem Schlüssel, der selbst offen herumliegt. Darum folgen die Grundsätze zum Schlüssel, und [Grundsatz 9](honest-limits.md) sammelt die Grenzen des ganzen Musters.

Weiter: [Grundsatz 2: Schreiben ohne Lesen](asymmetric-encryption.md).
