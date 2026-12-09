---
id: concept:guard-process
type: concept
title: "Grundsatz 4: Nur im Speicher eines Wächters entschlüsseln"
description: "Entschlüsselt wird nur im Speicher eines Wächter-Prozesses, der den Schlüssel nie herausgibt und seinen Zwischenspeicher zeitlich begrenzt."
tags: [grundsatz]
relations:
  - predicate: uses
    target: concept:human-proof
  - predicate: uses
    target: concept:honest-limits
  - predicate: decided_in
    target: decision:sandbox
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02T14:59:56+01:00 }
sources:
  - id: man-dumpable
    resource: https://man7.org/linux/man-pages/man2/PR_SET_DUMPABLE.2const.html
    title: PR_SET_DUMPABLE(2const), Linux manual page
  - id: man-mlock
    resource: https://man7.org/linux/man-pages/man2/mlock.2.html
    title: mlock(2), Linux manual page
  - id: man-memfd-secret
    resource: https://man7.org/linux/man-pages/man2/memfd_secret.2.html
    title: memfd_secret(2), Linux manual page
  - id: man-madvise
    resource: https://man7.org/linux/man-pages/man2/madvise.2.html
    title: madvise(2), Linux manual page
  - id: man-core
    resource: https://man7.org/linux/man-pages/man5/core.5.html
    title: core(5), Linux manual page
  - id: ctypes-docs
    resource: https://docs.python.org/3/library/ctypes.html
    title: ctypes, A foreign function library for Python
  - id: wsl-config
    resource: https://learn.microsoft.com/en-us/windows/wsl/wsl-config
    title: Advanced settings configuration in WSL
---

# Grundsatz 4: Nur im Speicher eines Wächters entschlüsseln

## Worum es geht

Ein [Wächter](../glossary/guard.md) ist ein eigener, lang laufender Prozess. Nur er entschlüsselt geschützte Werte, und das **nur im Speicher**. Er gibt den Schlüssel nie heraus, weder an Aufrufer noch an Dateien. Aufrufer bekommen vom Wächter genau das Ergebnis, das sie brauchen: den entschlüsselten Wert für ein Programm, das ihn benötigt, nicht den Schlüssel.

Damit nicht bei jedem Zugriff ein Mensch gefragt werden muss, darf der Wächter den Schlüssel oder entschlüsselte Werte **zeitlich begrenzt zwischenspeichern**. Zwei Grenzen gelten: eine **Leerlaufzeit**, nach der der Zwischenspeicher verfällt, wenn niemand ihn benutzt, und eine **Höchstdauer**, die auch bei dauernder Nutzung nicht überschritten wird. Konkrete Zahlen sind Sache deiner Umgebung.

Der Prozess des Wächters wird gegen **Speicherabbilder** gehärtet: kein Auslesen des Speichers durch andere Prozesse des Benutzers, wo das Betriebssystem es zulässt, keine Absturzabbilder mit Klartext.

## Speicher: was wogegen hilft

Die Mittel unter Linux wirken gegen verschiedene Wege und sind nicht austauschbar:

| Mittel | Wirkt gegen | Wirkt nicht gegen |
|---|---|---|
| Debugger-Sperre des Prozesses (`PR_SET_DUMPABLE`) | Anhängen eines Debuggers und Lesen des Speichers über das Prozessdateisystem durch andere unprivilegierte Prozesse; zugleich keine Absturzabbilder dieses Prozesses | Prozesse mit Administratorrechten; Kindprozesse der Verschlüsselungswerkzeuge, denn solche Mittel wirken nur im eigenen Prozess |
| `mlock` oder `memfd_secret` | Auslagerung der Seiten auf die Platte | Lesen durch einen Prozess mit Rechten am Prozess; Ruhezustand kann gesperrte Seiten trotzdem schreiben (bei `memfd_secret` sperrt der Kernel ihn, solange der Speicher existiert) |
| `MADV_DONTDUMP` | Aufnahme des Speicherbereichs in Absturzabbilder | Auslagerung; Lesen durch andere Prozesse |
| Grenze für Absturzabbilder (`RLIMIT_CORE`) | Abbilddateien im Arbeitsverzeichnis | Absturzbehandlung, die Abbilder an ein Programm weiterreicht: dort greift das Limit nicht |

Gegen einen Prozess **desselben Benutzers** wirkt davon nur die Debugger-Sperre. Alles andere ist Hygiene: Es verhindert Spuren auf der Platte, aber nicht, dass ein Angreifer mit denselben Rechten den Prozess angreift. Eine echte Grenze entsteht nur durch einen **anderen Benutzer** für den Wächter oder durch eine **Sandbox** für den Agenten (siehe [Sandbox oder getrennter Benutzer](../decisions/sandbox.md)). Dazu kommt eine Eigenheit von Umgebungen mit virtueller Maschine: Die Auslagerungsdatei der Maschine kann auf dem Wirtssystem liegen, außerhalb der Reichweite von Mitteln des Gastsystems. Außerdem lassen sich Werte in unveränderlichen Zeichenketten mancher Sprachlaufzeiten nicht zuverlässig löschen. Wer einen Wächter in einer solchen Sprache baut, hält den Schlüssel besser in einem änderbaren, gesperrten Puffer und löscht ihn nach Gebrauch; Kopien im Laufzeitsystem deckt das nicht ab.

## Warum

Ein Schlüssel auf der Platte oder in einer Umgebungsvariable ist für jedes Programm des Benutzers erreichbar. Ein Prozess, der den Schlüssel hält und nur Ergebnisse herausgibt, verkleinert die Angriffsfläche auf einen einzigen Ort, den man härten und beobachten kann. Der zeitlich begrenzte Zwischenspeicher macht das Verfahren alltagstauglich und begrenzt zugleich, wie lange ein einmal freigegebener Schlüssel nutzbar bleibt.

## Entscheidungen, die du triffst

- **Wie lange darf der Zwischenspeicher leben?** Eine kurze Leerlaufzeit und Höchstdauer erhöhen die Zahl der Freigaben durch den Menschen. Lange Zeiten erhöhen das Fenster, in dem ein anderes Programm den Wächter benutzen kann. Kostet: Bequemlichkeit gegen Sicherheit, dein Maß.
- **Wie spricht der Aufrufer mit dem Wächter?** Über einen lokalen Kanal des Betriebssystems, den nur der Benutzer erreicht. Ein bekanntes Muster dafür ist die Arbeitsweise von ssh-agent.
- **Wer darf den Wächter ansprechen?** Je nach Plattform lässt sich der Aufrufer prüfen. Ein Programm desselben Benutzers kann das meist nicht ausschließen.

## Grenzen

- Der Wächter läuft als derselbe Benutzer. Ein Agent mit denselben Rechten kann ihn im Prinzip ansprechen, solange der Zwischenspeicher gültig ist (siehe [Bedrohungsmodell](threat-model.md)).
- Speicher kann in eine Auslagerungsdatei oder beim Ruhezustand auf die Platte gelangen. Absturzabbilder und Auslagerung sind nie ganz auszuschließen; Sperren des Speichers verringern das, schließen es aber nicht.
- Die genannten Speichermittel sind **Hygiene**, keine Grenze gegen einen Prozess desselben Benutzers (siehe Abschnitt „Speicher“).
- Kindprozesse der Verschlüsselungswerkzeuge halten den Klartext kurz und sind in dieser Zeit auslesbar.
- Ob eine harte Grenze gegen einen gezielt handelnden Agenten nötig ist, entscheidest du mit [Sandbox oder getrennter Benutzer](../decisions/sandbox.md); die offene Nennung solcher Grenzen verlangt [Grundsatz 9](honest-limits.md).
- Der Wächter ersetzt nicht die Freigabe durch den Menschen, er setzt sie voraus (siehe [Grundsatz 5](human-proof.md)).

Weiter: [Grundsatz 5: Passphrase nur durch einen Menschen](human-proof.md).
