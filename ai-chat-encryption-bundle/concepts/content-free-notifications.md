---
id: concept:content-free-notifications
type: concept
title: "Mitteilungen ohne Inhalt"
description: "Push und E-Mail sollen nur melden, dass etwas da ist, nie was: Warum der Chattext nicht in die Mitteilung gehört."
tags: [push, mitteilung, metadaten]
relations:
  - predicate: uses
    target: concept:background-without-key
  - predicate: uses
    target: concept:protection-levels
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T14:18:51+01:00 }
sources:
  - id: eff-push
    resource: https://www.eff.org/deeplinks/2026/04/how-push-notifications-can-betray-your-privacy-and-what-do-about-it
    title: How push notifications can betray your privacy and what to do about it (EFF)
  - id: threema-push
    resource: https://threema.com/en/faq/privacy-push
    title: Threema FAQ, welche Daten gehen über Push-Dienste
  - id: arxiv-medium
    resource: https://arxiv.org/abs/2407.10589
    title: The Medium is the Message, how secure messaging apps leak sensitive data to push notification services
  - id: fcm-types
    resource: https://firebase.google.com/docs/cloud-messaging/customize-messages/set-message-type
    title: Firebase Cloud Messaging, Nachrichtentypen festlegen
  - id: apple-imessage
    resource: https://support.apple.com/guide/security/sec70e68c949
    title: Apple Platform Security, iMessage-Sicherheit
  - id: wyden-letter
    resource: https://www.wyden.senate.gov/imo/media/doc/wyden_smartphone_push_notification_surveillance_letter.pdf
    title: Wyden, Brief zur Überwachung von Push-Mitteilungen auf Smartphones
  - id: rfc8291
    resource: https://www.rfc-editor.org/rfc/rfc8291
    title: RFC 8291, Message Encryption for Web Push
  - id: rfc8030
    resource: https://www.rfc-editor.org/rfc/rfc8030
    title: RFC 8030, Generic Event Delivery Using HTTP Push
  - id: apple-transparency
    resource: https://www.apple.com/legal/transparency/us/h2-2025.html
    title: Apple Transparency Report, Push-Token-Anfragen, zweite Jahreshälfte 2025
  - id: webkit-declarative
    resource: https://webkit.org/blog/16535/meet-declarative-web-push/
    title: Meet Declarative Web Push (WebKit)
---

# Mitteilungen ohne Inhalt

## Worum es geht

Eine Mitteilung auf dem Handy läuft über fremde Hände: bei Web Push über den Push-Dienst des Browsers, bei Apps über den Dienst von Apple oder Google. Steht der Chattext darin, hat ihn ein Dritter gesehen, und er liegt auf dem Sperrbildschirm für jeden sichtbar. Für [Konten mit Tresor](../glossary/vault.md) ist das ein Widerspruch zum Ziel, dass der Server keine Inhalte liest. Die Regel im Entwurf ist deshalb einfach: Mitteilungen sagen, dass etwas da ist, nicht was.

## Wie es funktioniert

- **Allgemeiner Text.** Statt der Vorschau steht ein fester Satz wie „Die [Figur](../glossary/figure.md) hat dir geschrieben“ in der Mitteilung. Eine Einstellung je Nutzer, die Vorschau wieder zuzulassen, soll es im Tresor nicht geben.
- **Der Sperrbildschirm liest mit.** Auch ein allgemeiner Text ist dort lesbar. Deshalb nennt er keinen Inhalt, keinen Verlauf und kein Wort „Tresor“.
- **Feste Texte auch für Sicherheitshinweise.** Wird zum Beispiel ein Antrag mit Wartezeit gestellt (Leeren des Verlaufs, siehe [Was passiert bei vergessenem Geheimnis?](../decisions/forgotten-secret.md)), erscheint nur: „Sicherheitshinweis zu deinem Konto. Öffne die App.“ Die Einzelheiten stehen in der App.
- **E-Mail ebenso.** Hinweis-Mails nennen kein Chat-Zitat. Ob Hinweis-Mails Chattext tragen, ist je System zu prüfen.
- **Die Nachricht entsteht erst beim Öffnen.** Der Zusammenhang mit der Hintergrundarbeit steht in [Hintergrundarbeit ohne Schlüssel](background-without-key.md): Die Mitteilung kündigt an, die Nachricht entsteht, wenn der [Anfrage-Schlüssel](../glossary/request-key.md) R da ist ([Schlüssel nur während einer Anfrage oder eines Laufs](key-per-request.md)).

Die übliche Gestaltung ist ein Weckruf ohne Inhalt: Die App holt die Nachricht selbst, entschlüsselt sie auf dem Gerät und baut die Mitteilung lokal. Das ist App-Gestaltung, kein Zwang.[^eff-push]

## Was Push-Dienste sehen

- **Bei Apps:** Der Dienst von Google erlaubt höchstens 4096 Byte Nutzdaten; die Verbindung ist verschlüsselt, aber nicht Ende-zu-Ende, sensible Daten muss die App selbst verschlüsseln.[^fcm-types] Ohne eigene Verschlüsselung sieht Google den Inhalt (eigene Folgerung, nicht belegt). Bei iMessage sind Metadaten wie Zeitstempel und Routing nicht verschlüsselt.[^apple-imessage]
- **Inhaltsfrei ist kein Standard.** Eine Studie an 21 Android-Messengern fand bei 11 Apps Metadaten in der Mitteilung (10 Kennungen, 7 Namen von Absendern oder Empfängern, 2 Telefonnummern); 4 Apps gaben Nachrichteninhalt preis, nichts davon in den Datenschutzangaben.[^arxiv-medium]
- **Herstellerangaben:** Signal beschreibt seine Mitteilung als Weckruf ohne Absender;[^eff-push] Threema nennt für iOS verschlüsselte Nutzdaten mit Kennung und Spitzname des Absenders, für Android leere Nutzdaten.[^threema-push] Beides sind Angaben der Hersteller, die hier nicht unabhängig geprüft sind.
- **Auch ohne Inhalt bleiben Metadaten:** welche App sendete, wann, an welches Gerät und Konto. Das stützt sich auf einen Brief eines US-Senators und auf Presseberichte (der Brief selbst war nicht abrufbar); Zeitpunkt und Häufigkeit folgen daraus, ein Beleg speziell zur Häufigkeit fehlt.[^wyden-letter]
- **Web Push:** Der Inhalt ist nach RFC 8291 verschlüsselt (ECDH P-256, HKDF-SHA-256, AES-128-GCM); der Push-Dienst kann ihn nicht lesen. Zeit, Länge und das Paar aus Absender und Empfänger bleiben sichtbar; die Länge verbirgt nur Auffüllen.[^rfc8291] Verfallszeit, Dringlichkeit und Themenwerte liegen im Klartext, die Verbindung kann Anfragen demselben Browser zuordnen.[^rfc8030]
- **iPhone:** Web Push erlaubt keine stillen Weckrufe. Jede Nachricht muss sichtbar werden, sonst entzieht WebKit das Abonnement. Deklaratives Web Push (iOS 18.4) legt die Mitteilung als JSON in den Push. Der Push ist nach RFC 8291 verschlüsselt, nur der Browser auf dem Gerät liest das JSON im Klartext; der Inhalt muss dort für den Browser lesbar sein. Stilles Wecken ohne sichtbaren Inhalt ist damit auf dem iPhone nicht möglich (eigene Folgerung, nicht belegt).[^webkit-declarative]

## Was es nicht leistet

- **Metadaten:** Wann, wie oft und an welche Geräte eine Figur schreibt, sehen Push-Dienst und Betreiber weiterhin.
- **Behördenzugriff:** Apple und Google verlangen laut EFF eine richterliche Anordnung für Push-Daten;[^eff-push] in Apples Transparenzbericht für die zweite Jahreshälfte 2025 stehen 192 Anfragen zu Push-Tokens, bei denen in 97 Fällen (51 Prozent) Daten herausgegeben wurden.[^apple-transparency] Das zeigt, dass die Metadaten gefragt sind. Aussagen zur Speicherdauer bei den Push-Diensten sind nicht belegt.
- **Bequemlichkeit:** Wer die Vorschau wünscht, bekommt sie im Tresor nicht.
- **Sperrbildschirm:** Der feste Text verrät, dass es eine Mitteilung gab.

Siehe auch [Grenzen je Schutzstufe](../reference/limits.md) und [Was es kostet](../reference/costs.md).

## Stand

**Empfohlen:**

- Mitteilungen ohne Vorschau für Tresor-Konten; feste Texte auch für Sicherheitshinweise; eine Einstellung je Nutzer wurde verworfen, ebenso eine je Gerät verschlüsselte Vorschau (eigener Aufwand, Text auf dem Sperrbildschirm).
- Zusätzliche Mitteilung beim Antrag mit Wartezeit, am Start und rechtzeitig vor Ablauf, damit der Nutzer noch reagieren kann (Regel, keine Zahl).

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Benachrichtigungen“.

**Ungeprüft oder offen:**

- Die Angaben zu Apples Push-Diensten stammen aus Zusammenfassungen und sind vor dem Gebrauch gegenzuprüfen; Signal und Threema sind Herstellerangaben.
- Offen: Push-Nutzdaten von WhatsApp, Speicherdauer von Metadaten bei Push-Diensten, Zahlen von Google, Gültigkeit der 4-KB-Grenze bei neueren iOS-Versionen.
- Das Verhalten auf Safari und iPhone ist nicht getestet. Gesamtstand: [Grenzen je Schutzstufe](../reference/limits.md).

Weiter mit [Sperren nur auf dem Gerät](device-lock.md).

[^eff-push]: How push notifications can betray your privacy and what to do about it (EFF), https://www.eff.org/deeplinks/2026/04/how-push-notifications-can-betray-your-privacy-and-what-do-about-it
[^threema-push]: Threema FAQ, welche Daten gehen über Push-Dienste (Herstellerangabe), https://threema.com/en/faq/privacy-push
[^arxiv-medium]: The Medium is the Message, how secure messaging apps leak sensitive data to push notification services, https://arxiv.org/abs/2407.10589
[^fcm-types]: Firebase Cloud Messaging, Nachrichtentypen festlegen, https://firebase.google.com/docs/cloud-messaging/customize-messages/set-message-type
[^apple-imessage]: Apple Platform Security, iMessage-Sicherheit, https://support.apple.com/guide/security/sec70e68c949
[^wyden-letter]: Wyden, Brief zur Überwachung von Push-Mitteilungen auf Smartphones, https://www.wyden.senate.gov/imo/media/doc/wyden_smartphone_push_notification_surveillance_letter.pdf
[^rfc8291]: RFC 8291, Message Encryption for Web Push, https://www.rfc-editor.org/rfc/rfc8291
[^rfc8030]: RFC 8030, Generic Event Delivery Using HTTP Push, https://www.rfc-editor.org/rfc/rfc8030
[^apple-transparency]: Apple Transparency Report, Push-Token-Anfragen, zweite Jahreshälfte 2025, https://www.apple.com/legal/transparency/us/h2-2025.html
[^webkit-declarative]: Meet Declarative Web Push (WebKit), https://webkit.org/blog/16535/meet-declarative-web-push/
