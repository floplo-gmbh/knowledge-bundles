---
id: concept:defense-layers
type: concept
title: "Grundsatz 7: Mehrere Schichten gegen Versehen"
description: "Agenten erkennen, Leseregeln der Agent-Werkzeuge, Hooks vor Werkzeugaufrufen und eine Prüfung vor dem Commit: alles Heuristiken, keine Grenze."
tags: [grundsatz]
relations:
  - predicate: uses
    target: concept:threat-model
  - predicate: uses
    target: concept:honest-limits
  - predicate: decided_in
    target: decision:sandbox
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02T14:59:56+01:00 }
sources:
  - id: claude-sandbox
    resource: https://code.claude.com/docs/en/sandboxing
    title: Claude Code, Sandboxing
  - id: session-history
    resource: https://www.backslash.security/blog/secrets-in-ai-agent-session-history
    title: "Your Keys Have a Second Home: Your AI Agent's Session History"
  - id: permission-file
    resource: https://venturebeat.com/security/did-claude-codes-dont-ask-again-option-accidentally-expose-your-enterprises-passwords-and-keys
    title: Did Claude Code's "don't ask again" option accidentally expose your enterprise's passwords and keys
---

# Grundsatz 7: Mehrere Schichten gegen Versehen

## Worum es geht

Mehrere voneinander unabhängige Schichten verringern das Risiko, dass ein [Coding-Agent](../glossary/coding-agent.md) geschützte Werte aus Versehen berührt:

- **Agenten erkennen.** Ein Werkzeug schließt aus der Umgebung, der Kette der Elternprozesse oder dem Terminal, ob ein Agent aufruft, und verhält sich dann vorsichtiger oder verweigert.
- **Leseregeln der Agent-Werkzeuge.** Viele Agent-Werkzeuge, etwa Claude Code, kennen Regeln, welche Dateien und Befehle sie nicht anfassen. Dort werden geschützte Pfade und Entschlüsselungsbefehle gesperrt.
- **Hooks vor Werkzeugaufrufen.** Ein Hook prüft einen Aufruf, bevor er ausgeführt wird, und lehnt ihn ab, wenn er geschützte Werte berührt.
- **Prüfung vor dem Commit.** Ein Prüfschritt sucht vor dem Einchecken nach Klartextwerten und Mustern, die nach Zugangsdaten aussehen.

Zu den Schichten gehört auch die Frage, **wo ein Agent selbst Secrets ablegt**. Zwei Orte sind belegt:

- **Sitzungsverläufe der Agenten.** Nach einem Bericht von Backslash Security stammen rund drei Viertel der Secrets in diesen Dateien aus Tool-Ergebnissen, also aus gelesenen Dateien und Befehlsausgaben, nur etwa jedes zehnte wurde getippt. Ein Secret, das der Agent nur gelesen hat, steht dann im Verlauf.
- **Lokale Einstellungsdateien der Agenten.** Werden Freigaben für einen Befehl dauerhaft gespeichert, steht der ganze Befehl samt eingebetteter Zugangsdaten in einer Datei, die versehentlich im Repository landen kann. Apiiro fand so Zugangsdaten in öffentlichen Repositories (berichtet über VentureBeat).

Diese Ablagen gehören in das Scannen und aus Sicherungen und Repositories heraus (siehe [Grundsatz 10](accountability.md)).

## Warum

Keine einzelne Schicht ist dicht. Erkennung kann umgangen werden, Leseregeln gelten nur im jeweiligen Werkzeug, Hooks nur dort, wo sie eingerichtet sind, und eine Prüfung findet nur, wonach sie sucht. Mehrere Schichten fangen unterschiedliche Fehler ab, und jede Schicht macht einen Versehen-Fehler unwahrscheinlicher.

## Entscheidungen, die du triffst

- **Welche Schichten setzt du ein?** Alle vier sind unabhängig. Kostet: Pflege je Schicht, falsche Alarme und Reibung im Alltag.
- **Wie streng reagiert eine Schicht?** Warnen, verweigern oder nachfragen. Strenge verhindert mehr, stört aber die Arbeit.
- **Brauchst du zusätzlich eine harte Grenze?** Siehe [Sandbox oder getrennter Benutzer](../decisions/sandbox.md).

## Grenzen

- Alle diese Schichten sind **Heuristiken, keine Grenze**. Ein Agent, der als derselbe Benutzer läuft und gezielt handelt, kann sie umgehen (siehe [Bedrohungsmodell](threat-model.md)).
- Jede Schicht hat ihre eigene Grenze, die offen zu nennen [Grundsatz 9](honest-limits.md) verlangt.
- Erkennungsmerkmale hängen von Werkzeugen ab, die sich ändern. Was heute ein Agent verrät, kann morgen fehlen.
- Eine Prüfung vor dem Commit schützt nicht vor Werten, die schon auf der Platte liegen.
- Die Sandbox eines Agent-Werkzeugs ist keine dieser Heuristiken, sondern im strengen Modus ohne Rückfall auf ungesicherte Ausführung und mit Leseverbot für die geschützten Pfade eine harte Grenze; sie deckt aber nur Shell-Befehle ab (siehe [Sandbox oder getrennter Benutzer](../decisions/sandbox.md)). Datei-Werkzeuge, Hooks und Tool-Server der Agenten laufen außerhalb. Für sie bleiben die Leseregeln dieser Schicht die einzige Sperre.

Weiter: [Grundsatz 8: Ausrollen ohne Platte](deploy-without-disk.md).
