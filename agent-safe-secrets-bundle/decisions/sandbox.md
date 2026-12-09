---
id: decision:sandbox
type: decision
title: "Sandbox oder getrennter Benutzer als Pflicht oder als Zusatz?"
description: "Ob eine harte Grenze gegen den Agenten Voraussetzung ist oder eine zusätzliche Schicht, und was ohne harte Grenze die sicherste Zwischenlösung ist."
tags: [entscheidung]
relations:
  - predicate: constrains
    target: concept:threat-model
  - predicate: constrains
    target: concept:defense-layers
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02T16:02:58+01:00 }
sources:
  - id: claude-sandbox
    resource: https://code.claude.com/docs/en/sandboxing
    title: Claude Code, Sandboxing
  - id: cursor-sandbox
    resource: https://cursor.com/blog/agent-sandboxing
    title: Cursor, Agent sandboxing
  - id: unix-7
    resource: https://man7.org/linux/man-pages/man7/unix.7.html
    title: unix(7), Linux manual page
---

# Sandbox oder getrennter Benutzer als Pflicht oder als Zusatz?

## Kontext

Das [Bedrohungsmodell](../concepts/threat-model.md) sagt: Ein Agent als derselbe Benutzer ist nicht hart abgrenzbar. Eine Sandbox oder ein getrennter Benutzer wäre die harte Grenze. Fraglich ist, ob sie Voraussetzung sein soll oder nur eine zusätzliche Schicht neben den [Schichten gegen Versehen](../concepts/defense-layers.md).

## Optionen

1. **Pflicht.** Der Agent läuft nur in einer Sandbox, einem Container oder unter einem getrennten Benutzer. Kostet: Einrichtung und Pflege, eingeschränkte Werkzeuge im Alltag, Reibung bei Dateien und Rechten, und die Frage, wie die Arbeit in die Sandbox hineinkommt.
2. **Zusatz.** Die Schichten gegen Versehen sind der Standard, die Sandbox ist freiwillig und wird für riskante Arbeit gewählt. Kostet: Es bleibt die Lücke gegen einen gezielt handelnden Agenten, und es hängt an der Disziplin der Nutzer, wann sie die Sandbox wählen.
3. **Keine Sandbox, nur dokumentierte Grenze.** Das Verfahren verlässt sich auf die Schichten und sagt die Grenze offen (siehe [Grundsatz 9](../concepts/honest-limits.md)). Kostet: kein Schutz gegen gezielte Angriffe, dafür der geringste Aufwand.

## Was „hart“ heißt

Hart ist nur, was der Kernel oder ein anderer Benutzer durchsetzt und was der Agent nicht über die eigene Konfiguration abschalten kann. Alles andere (Leseregeln, Ignore-Dateien, Hooks, Befehlsmuster, Erkennung von Agent-Prozessen) ist eine Heuristik. Zwei Wege sind belegt:

**Sandbox des Agent-Werkzeugs im strengen Modus.** Manche Werkzeuge bringen eine Sandbox mit, die Shell-Befehle auf Betriebssystemebene einschränkt. Damit sie als Grenze taugt, gilt:
- Sie muss **ohne Ausweichmöglichkeit** laufen: Fehlt eine Voraussetzung, darf das Werkzeug nicht ohne Sandbox weiterlaufen, und ein Wiederholen eines Befehls ohne Sandbox darf nicht möglich sein. Manche Werkzeuge erlauben beides in der Voreinstellung.
- Sie muss **ausdrücklich verbieten**, was geschützt ist: Standardmäßig ist fast die ganze Maschine lesbar, auch die Ablagen für Zugangsdaten. Es gibt keine eingebaute Liste. Der Zugang zum [Wächter](../glossary/guard.md) und die Schlüsselablage gehören auf die Verbotsliste.
- Sie deckt **nur Shell-Befehle** und deren Kindprozesse. Datei-Werkzeuge, Hooks und Tool-Server der Agenten laufen außerhalb und brauchen weiter die Leseregeln. Von Hand eingegebene Befehle im Werkzeug laufen meist ungesichert.
- Andere Werkzeuge gehen ähnliche Wege (bei Cursor etwa Landlock mit Ignore-Dateien). Welche Standardwerte dort gelten, ist im Einzelfall zu prüfen.

**Wächter unter eigenem Benutzer.** Der Wächter läuft unter einem anderen Benutzer als der Agent und lauscht auf einem lokalen Socket. Der Kernel liefert zu jeder Verbindung Prozess-, Benutzer- und Gruppenkennung der Gegenstelle (Peer-Credentials). Entscheidet der Wächter nach der Benutzerkennung, ist das kernelgestützt. Kostet: ein zweiter Benutzer auf dem Rechner und seine Pflege. Ob der Mechanismus in jeder Umgebung ohne Besonderheiten arbeitet, etwa in einer virtuellen Linux-Umgebung unter Windows, ist zu prüfen.

Ein **Container oder eine Maschine ohne die Secrets** ist ebenfalls hart, solange die Secrets nicht hineingemountet werden. Er schützt nur, was draußen bleibt.

## Ohne harte Grenze: das Beste herausholen

Wer Option 2 oder 3 wählt, entscheidet sich bewusst für eine Zwischenlösung: Sie schützt gegen Versehen, nicht gegen einen Agenten, der gezielt handelt. Innerhalb dieser Grenze lässt sich trotzdem viel gewinnen. Die sicherste Zwischenlösung ohne Sandbox und ohne getrennten Benutzer kombiniert:

- **Alle Schichten gegen Versehen**, nicht nur eine (siehe [Grundsatz 7](../concepts/defense-layers.md)): Agenten erkennen, Leseregeln, Hooks vor Werkzeugaufrufen, Prüfung vor dem Commit.
- **Klartext nur im Wächter, gegen Speicherabbilder gesperrt**, und **Auslagerung abgeschaltet oder verschlüsselt** (siehe [Grundsatz 4](../concepts/guard-process.md)). Bei einer virtuellen Linux-Umgebung gilt das für den Auslagerungsspeicher der virtuellen Maschine, der oft auf dem Host liegt.
- **Freigabe nur durch einen Menschen**, befristet, mit einem Nachweis, den ein Programm nicht selbst erbringen kann (siehe [Grundsatz 5](../concepts/human-proof.md)).
- **Werkzeuge ohne bekannte Lücken:** Werkzeugstände regelmäßig pflegen, damit keine bekannte Lücke offen bleibt (siehe [Grenzen](../reference/limits.md)).
- **Nachvollziehen und vorbereiten:** ein Protokoll je Freigabe, ein Scan auf Secrets vor dem Commit und in der Historie, ein Notfallplan mit Rotation beim Zieldienst (siehe [Grundsatz 10](../concepts/accountability.md)).
- **Die Grenze offen sagen** (siehe [Grundsatz 9](../concepts/honest-limits.md)): Wer mit dem Verfahren arbeitet, weiß, dass es eine Zwischenlösung ist, und gibt dem Agenten keine Aufgaben, bei denen ein gezielter Missbrauch großen Schaden anrichten würde.

Kostet: Die Lücke gegen einen gezielt handelnden Agenten bleibt. Was diese Liste bringt, ist, dass Versehen selten werden, dass Spuren auf der Platte fehlen und dass ein Abfluss bemerkt und schnell behoben wird.

## Worauf es ankommt

- Wie hoch ist der Schaden, wenn ein Wert in falsche Hände gerät?
- Welchen Agenten und welchen Eingaben vertraust du?
- Wie viel Reibung nimmt dein Team im Alltag in Kauf?
- Sind die geschützten Werte wirklich nötig auf dem Rechner, auf dem der Agent arbeitet?
