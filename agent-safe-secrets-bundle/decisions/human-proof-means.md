---
id: decision:human-proof-means
type: decision
title: "Welches Mittel für den Mensch-Nachweis?"
description: "Mehrere Mittel, die ein Programm allein nicht erbringen kann, mit ihren Kosten und Plattformen."
tags: [entscheidung]
relations:
  - predicate: constrains
    target: concept:human-proof
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02T14:59:56+01:00 }
sources:
  - id: webauthn-3
    resource: https://www.w3.org/TR/webauthn-3/
    title: Web Authentication Level 3 (W3C)
  - id: nist-800-63b
    resource: https://pages.nist.gov/800-63-4/sp800-63b.html
    title: NIST SP 800-63B-4, Authentication and Authenticator Management
  - id: piv-policies
    resource: https://docs.yubico.com/yesdk/users-manual/application-piv/pin-touch-policies.html
    title: PIV PIN, touch and bio policies
  - id: age-plugin-piv
    resource: https://github.com/str4d/age-plugin-yubikey
    title: age-plugin-yubikey
  - id: age-plugin-hmac
    resource: https://github.com/olastor/age-plugin-fido2-hmac
    title: age-plugin-fido2-hmac
  - id: approval-broker
    resource: https://kovyrin.net/2026/06/04/agent-secret/
    title: "Making 1Password accessible to coding agents: Touch ID is not enough"
---

# Welches Mittel für den Mensch-Nachweis?

## Kontext

[Grundsatz 5](../concepts/human-proof.md) verlangt für den bequemen Abruf der [Passphrase](../glossary/passphrase.md) einen [Mensch-Nachweis](../glossary/human-proof.md), lässt aber das Mittel offen. Keine der folgenden Optionen ist vorgeschrieben.

## Optionen

1. **Hardware-Schlüssel mit FIDO2/WebAuthn.** Der Schlüssel kann die Anwesenheit prüfen (meist per Berührung) und je nach Gerät auch die Person (PIN oder Biometrie). Kostet: ein Gerät je Mensch, ein Ersatzschlüssel gegen Verlust, und Unterstützung durch das Betriebssystem und die Software, die den Nachweis abfragt. Ob eine Berührung oder eine Prüfung der Person verlangt wird, legt das abfragende Programm fest. Ein Programm desselben Benutzers kann den Schlüssel je nach Gerät auch ohne Berührung anfragen. Bindend ist nur, was das Gerät selbst erzwingt, etwa eine PIN oder Biometrie, die in das Ergebnis eingeht, oder eine fest eingestellte Berührungspflicht. Eine PIN belegt Wissen, nicht Anwesenheit: Wer sie mitliest, kann die Anfrage ohne den Menschen wiederholen, solange keine Berührung erzwungen ist. Auf Windows, Linux und macOS verbreitet, die Einbindung unterscheidet sich.
2. **Hardware-Schlüssel mit [Challenge-Response](../glossary/challenge-response.md).** Ein Schlüssel beantwortet eine Anfrage mit einem geheimen Wert im Gerät, etwa bei älteren YubiKeys ohne FIDO2. Der Wert wird beim Einrichten gesetzt und lässt sich nicht auslesen. Kostet: ein eigenes Verfahren mit eigener Einrichtung, weniger verbreitet als FIDO2. Ohne einen Ersatzschlüssel mit demselben Wert (je nach Gerät beim Einrichten möglich) ist bei Verlust kein Zugang mehr da. Die Berührungspflicht ist meist eine Einstellung beim Einrichten: Ist sie nicht eingeschaltet, antwortet das Gerät jedem Programm, und der Mensch-Nachweis entfällt.
3. **Anmeldung des Betriebssystems**, etwa Windows Hello. Kostet: keine zusätzliche Hardware, aber eine Bindung an die Plattform. Auf einem anderen Betriebssystem fehlt das Mittel, und die Qualität hängt von den Einstellungen des Systems ab.
4. **Smartcard.** Ein Chip mit PIN und Schlüsselspeicher. Kostet: Leser und Karte, Verwaltung der Karten und PINs, und mehr Einrichtung als bei einem Hardware-Schlüssel.
5. **Biometrie.** Fingerabdruck oder Gesicht, meist über das Betriebssystem oder ein Gerät. Kostet: Fehlerraten, Ersatzwege bei Ausfall, rechtliche und persönliche Bedenken bei biometrischen Daten, und je nach Aufbau Fälschbarkeit.

6. **Schlüssel, der das Gerät nie verlässt.** Der private Schlüssel liegt in einem Hardware-Schlüssel mit Chipkartenanwendung (PIV oder OpenPGP-Karte) oder wird über eine FIDO2-Erweiterung abgeleitet. Das Verschlüsselungswerkzeug entschlüsselt über ein Plugin, das das Gerät anspricht. Die **stärkste Variante** ist der Schlüssel auf einer Chipkartenschnittstelle (PIV oder OpenPGP-Karte): Er verlässt das Gerät nie, es gibt keine getippte Passphrase und keinen Schlüssel im Arbeitsspeicher des [Wächters](../glossary/guard.md), und je nach Richtlinie wird je Entschlüsselung berührt. Die FIDO2-Ableitung ist eine eigene, schwächere Spielart: Die abgeleitete Identität liegt bei der Entschlüsselung kurz im Rechnerspeicher, und ob je Entschlüsselung berührt werden muss, ist nicht belegt. Bei PIV legt man die Richtlinien beim Erzeugen oder Importieren fest und kann sie danach nicht mehr ändern: Berührung nie, immer oder zwischengespeichert (nur nötig, wenn die letzte Berührung nicht kurz zurückliegt); PIN nie, immer oder einmal je Sitzung. Kostet:
   - **Bedienkomfort.** Jede Entschlüsselung braucht eine Berührung. Wer viele Dateien am Stück entschlüsselt, berührt oft. Die zwischengespeicherte Richtlinie verlangt eine Berührung nur, wenn die letzte nicht kurz zurückliegt; innerhalb des kurzen Zeitfensters laufen weitere Entschlüsselungen ohne neue Berührung, auch für andere Programme. Kostet: In diesem Fenster genügt auch einem fremden Programm der Zugriff auf das Gerät.
   - **Plattformzugriff.** Das Gerät muss für das Programm erreichbar sein, das entschlüsselt, etwa auch in einer virtuellen Maschine oder einem Container unter Linux. Ob und wie das geht, hängt von System und Treiber ab.
   - **Firmware.** Einzelne Richtlinien setzen neuere Firmware voraus, ältere Geräte kennen sie nicht.
   - **Reife der Plugins.** Die Autoren der FIDO2-Variante nennen sie ausdrücklich experimentell. Sie überträgt die abgeleitete Identität bei der Entschlüsselung in den Rechnerspeicher; wer sie von dort abgreift, entschlüsselt auch ohne das Gerät. Die PIV-Variante hält den Schlüssel im Gerät.
   - **Verlust.** Ohne Ersatzschlüssel mit zweiter Identität ist bei Verlust kein Zugang mehr da.

Welches Mittel auf deinen Plattformen (Windows, Linux, macOS) wie gut läuft, musst du prüfen. Häufige Wahl: ein Hardware-Schlüssel mit FIDO2.

## Anwesenheit oder Verifikation

Alle Optionen belegen mindestens die **Anwesenheit** (jemand hat berührt). Erst PIN oder Biometrie machen daraus eine [Nutzerverifikation](../glossary/user-verification.md) und, nach NIST SP 800-63B-4, mit dem Besitz des Geräts einen zweiten Faktor. Entscheide, ob dir die Anwesenheit genügt (das Muster bleibt dann gegen lautlose Nutzung gesichert, nicht gegen eine Anfrage eines anderen Programms, die der Mensch bestätigt) oder ob du die Person prüfen willst. Eine **Anfrage mit Zweck** hilft in beiden Fällen: Zeigt die Freigabe, welcher Befehl welches Secret will, kann der Mensch eine fremde Anfrage erkennen. Eine bloße Berührung oder Biometrie zeigt das nicht, und ein Vermittler, der Befehl und Verzeichnis vor der Freigabe anzeigt, schlägt sie darin.

## Worauf es ankommt

- Läuft das Mittel auf allen Plattformen, die dein Team nutzt?
- Was passiert bei Verlust oder Ausfall des Mittels?
- Erzwingt das Gerät selbst die Berührung oder die Prüfung der Person, oder entscheidet das abfragende Programm darüber?
- Kann ein Programm die Berührung selbst auslösen oder anfordern? Der Nachweis bestätigt dann nicht die Absicht (siehe [Grenzen des Musters](../reference/limits.md)).
- Wie viel Aufwand ist je Entsperren zumutbar, und wie viel je Entschlüsselung?
- Wird eine Anwesenheit belegt oder die Person geprüft, und zeigt die Freigabe, wofür sie gilt?
