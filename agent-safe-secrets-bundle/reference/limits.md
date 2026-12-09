---
id: reference:limits
type: reference
title: "Grenzen des Musters"
description: "Die gesammelten Grenzen als Eigenschaften des Musters, offen aufgelistet."
tags: [grenzen]
relations:
  - predicate: uses
    target: concept:honest-limits
  - predicate: uses
    target: concept:threat-model
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02T14:59:56+01:00 }
sources:
  - id: man-core
    resource: https://man7.org/linux/man-pages/man5/core.5.html
    title: core(5), Linux manual page
  - id: wsl-config
    resource: https://learn.microsoft.com/en-us/windows/wsl/wsl-config
    title: Advanced settings configuration in WSL
  - id: man-dumpable
    resource: https://man7.org/linux/man-pages/man2/PR_SET_DUMPABLE.2const.html
    title: PR_SET_DUMPABLE(2const), Linux manual page
  - id: age-advisory
    resource: https://github.com/FiloSottile/age/security/advisories/GHSA-32gq-x56h-299c
    title: "GHSA-32gq-x56h-299c, age: bösartige Plugin-Namen, Empfänger oder Identitäten"
  - id: sops-advisories
    resource: https://github.com/getsops/sops/security/advisories
    title: SOPS Security Advisories
  - id: session-history
    resource: https://www.backslash.security/blog/secrets-in-ai-agent-session-history
    title: "Your Keys Have a Second Home: Your AI Agent's Session History"
  - id: nist-800-63b
    resource: https://pages.nist.gov/800-63-4/sp800-63b.html
    title: NIST SP 800-63B-4, Authentication and Authenticator Management
---

# Grenzen des Musters

Diese Liste gehört zu [Grundsatz 9](../concepts/honest-limits.md). Sie beschreibt Eigenschaften des Musters, keine Fehler einer bestimmten Umsetzung. Wo ein Mittel offen bleibt, hängt die Grenze vom gewählten Mittel ab.

## Der Benutzer

- **Gleicher Benutzer, keine harte Grenze.** Ein [Coding-Agent](../glossary/coding-agent.md) als derselbe Benutzer kann Werkzeuge austauschen, Umgebungsvariablen ändern und eigene Programme starten. Ohne Sandbox oder getrennten Benutzer schützt das Muster gegen Versehen und Umwege, nicht gegen gezielte Angriffe (siehe [Bedrohungsmodell](../concepts/threat-model.md)).
- **Werkzeugcode, Suchpfad und Git-Konfiguration sind Code-Ausführung.** Wer sie ändern kann, kann Befehle einschleusen, die später mit den Rechten des Menschen laufen.
- **Docker-Zugriff ist faktisch Root.** Wer Container starten darf, erreicht die Dateien und Rechte des Rechners.

## Werte auf der Platte und im Speicher

- **Offene Werte sind Klartext mit engen Rechten.** Das ist gewollt, setzt aber voraus, dass dort nur Unkritisches steht.
- **Datei auf dem Zielserver.** Beim Ausrollen liegen geschützte Werte dort als Datei mit engen Rechten.
- **Kindprozesse der Verschlüsselungswerkzeuge** halten den Klartext kurz und sind in dieser Zeit auslesbar.
- **Auslagerung, Ruhezustand und Absturzabbilder** können Speicher mit Klartext auf die Platte bringen.
- **Auslagerung einer virtuellen Maschine liegt auf dem Wirtssystem.** Läuft die Arbeitsumgebung in einer virtuellen Maschine, kann deren Auslagerungsdatei außerhalb der Reichweite aller Mittel des Gastsystems liegen. Im Gast helfen nur das Abschalten der Auslagerung oder gesperrte Seiten; Mittel auf dem Wirtssystem erreicht der Gast nicht.
- **Absturzbehandlung umgeht Grenzen für Absturzabbilder.** Wo das System Abbilder an ein Programm weiterreicht, greift die Grenze für die Größe der Abbilddatei nicht. Dann bleiben nur die Debugger-Sperre und der Ausschluss einzelner Speicherbereiche.
- **Speichermittel sind Hygiene.** Gegen einen Prozess desselben Benutzers wirkt nur die Debugger-Sperre. Sperren gegen Auslagerung und der Ausschluss aus Abbildern verhindern Spuren auf der Platte, nicht den Angriff (siehe [Grundsatz 4](../concepts/guard-process.md)).
- **Zwischenablage.** Inhalte können im Verlauf der Zwischenablage landen, mit anderen Geräten synchronisiert werden oder, bei einem zweiten Betriebssystem auf demselben Rechner, dort sichtbar sein.
- **Speicher von Editor-Erweiterungen.** Erweiterungen laufen als Programme des Benutzers und können Inhalte des Editors lesen.
- **Sitzungsverläufe und lokale Einstellungsdateien der Agenten.** Secrets, die ein Agent liest oder die in einem gespeicherten Befehl stehen, landen in Dateien, die niemand als Ablage für Secrets im Blick hat. Die Mehrzahl der Funde stammt aus gelesenen Dateien und Befehlsausgaben (siehe [Grundsatz 7](../concepts/defense-layers.md)).

## Werkzeuge der Kette

- **Werkzeugversionen mit bekannten Lücken.** Das Verschlüsselungswerkzeug und der Editor für verschlüsselte Dateien haben Sicherheitsmeldungen. Ein Beispiel: In älteren Versionen von age konnte ein Plugin-Name mit Pfadtrenner beliebige Programme starten, wenn Empfänger oder Identität angreiferkontrolliert sind. Das trifft Empfängerlisten, die aus dem Repository kommen. Werkzeugstände gehören zur regelmäßigen Pflege, und mehrere Installationen desselben Werkzeugs im Suchpfad verdecken, welche läuft.
- **Chiffrate im Verlauf altern.** Mit klassischen Schlüsseln verschlüsselte Dateien im Repository sind dem Risiko „jetzt sammeln, später entschlüsseln“ ausgesetzt (siehe [Grundsatz 2](../concepts/asymmetric-encryption.md)).

## Der Mensch-Nachweis

- **Nur beim Entsperren.** Der [Mensch-Nachweis](../glossary/human-proof.md) gilt, wenn die [Passphrase](../glossary/passphrase.md) freigegeben wird, nicht bei jeder einzelnen Entschlüsselung. Solange ein Zwischenspeicher des [Wächters](../glossary/guard.md) gültig ist, entschlüsselt er ohne neuen Nachweis.
- **Berührung bestätigt Anwesenheit, nicht die Person.** Ohne PIN oder Biometrie, die in das Ergebnis eingehen, belegt eine Berührung nur, dass jemand das Gerät berührt hat (siehe [Nutzerverifikation](../glossary/user-verification.md)).
- **Jedes lokale Programm kann eine Anfrage stellen.** Bei [Challenge-Response](../glossary/challenge-response.md) ohne Herkunftsbindung kann ein Programm des Benutzers die Antwort nutzen, sobald der Mensch berührt.
- **Getippte Passphrase ohne Zielbindung.** Die Eingabe geht an das Fenster mit dem Fokus und kann an Fenstern mit höheren Rechten still scheitern.
- **Eine Berührung bestätigt nicht die Absicht.** Ein Programm kann selbst eine Berührung anfordern oder sein Fenster in den Vordergrund holen. Der Mensch muss prüfen, wofür er berührt.
- **Nur was das Gerät selbst erzwingt, ist ein Nachweis.** Ohne eingeschaltete Berührungspflicht antwortet ein Challenge-Response-Schlüssel jedem Programm. Bei FIDO2 legt das abfragende Programm fest, ob eine Berührung verlangt wird; je nach Gerät kann ein Programm desselben Benutzers darauf verzichten. Bindend sind nur eine fest eingestellte Berührungspflicht oder eine PIN bzw. Biometrie, die in das Ergebnis eingeht.

## Schlüssel

- **Der öffentliche Schlüssel erlaubt Ersetzen, nicht Lesen.** Ein untergeschobener Schlüssel öffnet alle danach geschriebenen Werte einem Angreifer. Ohne früheren [Vertrauensanker](../glossary/trust-anchor.md) hält nur die Probe an vorhandenen geschützten Dateien (siehe [Grundsatz 6](../concepts/trust-anchors.md)).
- **Die Schichten gegen Versehen sind Heuristiken** (siehe [Grundsatz 7](../concepts/defense-layers.md)).
