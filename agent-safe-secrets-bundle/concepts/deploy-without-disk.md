---
id: concept:deploy-without-disk
type: concept
title: "Grundsatz 8: Ausrollen ohne Platte"
description: "Beim Ausrollen schreibt der Arbeitsrechner geschützte Werte nie auf die Platte. Auf dem Zielserver liegen sie als Datei mit engen Rechten."
tags: [grundsatz]
relations:
  - predicate: uses
    target: concept:guard-process
  - predicate: uses
    target: concept:honest-limits
  - predicate: decided_in
    target: decision:local-vs-service
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02 00:00:00+00:00 }
---

# Grundsatz 8: Ausrollen ohne Platte

## Worum es geht

Beim Ausrollen entschlüsselt der Arbeitsrechner geschützte Werte nur im Speicher und übergibt sie über einen **verschlüsselten Kanal** an den Zielserver. Auf dem Arbeitsrechner entsteht keine Klartextdatei, auch keine temporäre. Auf dem **Zielserver** liegen die Werte dann als Datei mit engen Rechten, weil die dortigen Programme sie von der Platte lesen.

## Warum

Das Ausrollen ist der Moment, in dem Klartext am leichtesten auf die Platte gerät: ein temporäres Verzeichnis, eine Datei, die „später“ gelöscht wird. Gerade dort lesen [Coding-Agenten](../glossary/coding-agent.md) mit, wenn sie im selben Verzeichnis arbeiten. Der Weg über den Speicher und den verschlüsselten Kanal hält den Arbeitsrechner frei von Klartext (siehe [Grundsatz 4](guard-process.md)).

## Entscheidungen, die du triffst

- **Wie kommen die Werte zum Server?** Über eine Verbindung, die ohnehin verschlüsselt ist, etwa eine Shell-Sitzung, deren Standardeingabe die Werte aufnimmt. Alternativ ein Secret-Dienst, den der Server selbst abfragt (siehe [Lokal verschlüsselt oder externer Dienst](../decisions/local-vs-service.md)). Kostet: ein zusätzlicher Dienst gegen mehr Eigenbau.
- **Welche Rechte hat die Datei auf dem Server?** So eng, dass nur das benötigende Programm sie liest.

## Grenzen

- Auf dem Zielserver liegen die Werte als Datei mit engen Rechten. Wer dort Rechte des Programms oder Administratorrechte hat, liest sie.
- Der Arbeitsrechner hält die Werte kurz im Speicher, mit den Grenzen aus [Grenzen des Musters](../reference/limits.md).
- Der verschlüsselte Kanal schützt unterwegs, nicht an den Enden.

Weiter: [Grundsatz 9: Grenzen offen sagen](honest-limits.md).
