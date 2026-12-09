---
id: concept:human-proof
type: concept
title: "Grundsatz 5: Passphrase nur durch einen Menschen"
description: "Die Passphrase gibt ein Mensch frei. Wer sie bequem abrufbar hält, sichert sie mit einem Nachweis, den kein Programm allein erbringt."
tags: [grundsatz]
relations:
  - predicate: uses
    target: concept:guard-process
  - predicate: decided_in
    target: decision:human-proof-means
  - predicate: decided_in
    target: decision:stored-passphrase
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02T14:59:56+01:00 }
sources:
  - id: webauthn-3
    resource: https://www.w3.org/TR/webauthn-3/
    title: Web Authentication Level 3 (W3C)
  - id: nist-800-63b
    resource: https://pages.nist.gov/800-63-4/sp800-63b.html
    title: NIST SP 800-63B-4, Authentication and Authenticator Management
  - id: sendinput
    resource: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendinput
    title: SendInput function (winuser.h)
  - id: ykpersonalize
    resource: https://developers.yubico.com/yubikey-personalization/Manuals/ykpersonalize.1.html
    title: ykpersonalize(1) Manual
  - id: piv-policies
    resource: https://docs.yubico.com/yesdk/users-manual/application-piv/pin-touch-policies.html
    title: PIV PIN, touch and bio policies
  - id: age-plugin-piv
    resource: https://github.com/str4d/age-plugin-yubikey
    title: age-plugin-yubikey
---

# Grundsatz 5: Passphrase nur durch einen Menschen

## Worum es geht

Die [Passphrase](../glossary/passphrase.md), die den privaten Schlüssel entsperrt, gibt **nur ein Mensch** frei. Wer sie bequem abrufbar halten will, sichert den Abruf mit einem [Mensch-Nachweis](../glossary/human-proof.md): einer Handlung, die kein Programm allein erbringen kann, etwa die Berührung eines Hardware-Schlüssels, eine Geste oder eine biometrische Bestätigung. Welches Mittel das ist, bleibt offen (siehe [Welches Mittel für den Mensch-Nachweis](../decisions/human-proof-means.md)).

Ein mögliches Muster, ohne Namen: Ein Werkzeug hält die Passphrase **verschlüsselt im Speicher** und entschlüsselt sie erst, wenn ein Hardware-Schlüssel per [Challenge-Response](../glossary/challenge-response.md) antwortet. Die Berührungspflicht muss dabei am Gerät eingeschaltet sein. Es tippt sie dann in das Eingabefeld, ohne Umweg über Zwischenablage, Protokoll oder Platte.

## Anwesenheit und Verifikation

Zwei Dinge werden oft verwechselt. **Anwesenheit** heißt: Jemand hat das Gerät berührt. **[Nutzerverifikation](../glossary/user-verification.md)** heißt: Die richtige Person hat sich mit PIN oder Biometrie ausgewiesen. WebAuthn trennt beide Flaggen, und NIST SP 800-63B-4 wertet die bloße Berührung als Absicht, nicht als Faktor. Als Faktor zählen der Besitz des Schlüssels und ein Aktivierungsfaktor wie PIN oder Biometrie. Eine Berührung allein beweist, dass ein Mensch oder etwas, das die Taste auslösen kann, am Gerät war. Sie beweist weder, wer es war, noch, welches Programm die Anfrage gestellt hat.

## Warum

Die Passphrase ist das Ende der Kette. Wer sie hat, entschlüsselt alles, was der Schlüssel schützt. Ist sie für jedes Programm abrufbar, ist sie es auch für einen [Coding-Agenten](../glossary/coding-agent.md). Ein Mensch-Nachweis legt zwischen Passphrase und Programm einen Schritt, den nur ein anwesender Mensch ausführt.

## Entscheidungen, die du triffst

- **Welches Mittel?** Hardware-Schlüssel mit FIDO2/WebAuthn, Hardware-Schlüssel mit Challenge-Response, die Anmeldung des Betriebssystems, Smartcard, Biometrie. Alle haben verschiedene Kosten und laufen nicht auf jeder Plattform. Siehe [Welches Mittel für den Mensch-Nachweis](../decisions/human-proof-means.md).
- **Soll der Schlüssel im Hardware-Schlüssel bleiben?** Die stärkste Option ist, keine Passphrase zu tippen und keinen Schlüssel im Speicher zu halten: Der private Schlüssel bleibt im Gerät, eine Berührung gilt je Entschlüsselung. Das kostet Bedienkomfort und Plattformzugriff. Siehe [Welches Mittel für den Mensch-Nachweis](../decisions/human-proof-means.md).
- **Passphrase ohne Nachweis speichern?** Ein Schlüsselbund des Systems oder ein Tastatur-Makro ist bequem, aber für jedes Programm des Benutzers abrufbar. Siehe [Passphrase ohne Mensch-Nachweis speichern](../decisions/stored-passphrase.md).

## Grenzen

- **Nur beim Entsperren.** Der Nachweis gilt, wenn die Passphrase freigegeben wird, nicht bei jeder einzelnen Entschlüsselung danach. Solange der Zwischenspeicher des [Wächters](../glossary/guard.md) gültig ist, entschlüsselt der Wächter ohne neuen Nachweis (siehe [Grundsatz 4](guard-process.md)).
- **Eine Berührung bestätigt nicht die Absicht.** Ein Programm kann selbst eine Berührung anfordern oder sein Fenster in den Vordergrund holen, sodass der Mensch berührt, ohne zu wissen, wofür. Der Mensch muss prüfen, wofür er berührt. Kein technisches Mittel nimmt ihm das ab.
- **Nur was das Gerät selbst erzwingt, ist ein Mensch-Nachweis.** Bei Challenge-Response ohne eingeschaltete Berührungspflicht antwortet das Gerät jedem Programm. Bei FIDO2 legt das abfragende Programm fest, ob eine Berührung verlangt wird, und ein Programm desselben Benutzers kann je nach Gerät darauf verzichten. Bindend ist, was im Gerät fest eingestellt ist oder in das Ergebnis eingeht, etwa eine PIN oder Biometrie. Das prüft der Mensch beim Einrichten.
- **Jedes lokale Programm kann die Anfrage stellen.** Bei Challenge-Response ohne Herkunftsbindung kann jedes Programm des Benutzers mit Zugriff auf das Gerät eine Anfrage senden und die Antwort verwenden, sobald der Mensch berührt. Die Berührung verhindert nur die lautlose Nutzung. Eine Herkunftsbindung wie bei FIDO2 schützt gegen Phishing, nicht gegen lokale Programme, die das Gerät selbst ansprechen.
- **Getippte Passphrase ohne Zielbindung.** Wird die Passphrase per Tastatureingabe in ein Fenster gesendet, geht sie an das Fenster, das gerade den Fokus hat. Wechselt der Fokus zwischen Berührung und Eingabe, landet sie dort. Unter Windows kann die Eingabe an ein Fenster mit höheren Rechten still scheitern, ohne dass das Programm es merkt. Außerdem liegt die Passphrase vor dem Tippen im Klartext im Speicher des Werkzeugs, und der Eingabestrom ist für andere Programme des Benutzers sichtbar.
- **Berührung ohne Zweck.** Eine Berührung, die nicht anzeigt, wofür sie gilt, lässt sich nicht von der Anfrage eines fremden Programms unterscheiden. Besser ist eine Freigabe, die Befehl und Secret nennt.
- Ein Mensch-Nachweis schützt die Passphrase, nicht den entschlüsselten Wert im Speicher.

Weiter: [Grundsatz 6: Vertrauensanker gegen untergeschobene Schlüssel](trust-anchors.md).
