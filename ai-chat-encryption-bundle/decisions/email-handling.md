---
id: decision:email-handling
type: decision
title: "E-Mail verschlüsseln oder auslagern?"
description: "Wie die E-Mail-Adresse eines Kontos gespeichert wird: im Klartext, verschlüsselt mit Suchwert, in einer versiegelten Box, gar nicht oder in einem eigenen Dienst."
tags: [entscheidung, identitaet, email]
relations:
  - predicate: constrains
    target: concept:blind-index
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T14:18:51+01:00 }
sources:
  - id: ankane-blind-index
    resource: https://github.com/ankane/blind_index
    title: ankane/blind_index (README)
  - id: ciphersweet-security
    resource: https://ciphersweet.paragonie.com/security
    title: CipherSweet, Security Properties
  - id: libsodium-sealed
    resource: https://libsodium.gitbook.io/doc/public-key_cryptography/sealed_boxes
    title: libsodium, Sealed boxes
  - id: mullvad-cash
    resource: https://mullvad.net/en/blog/cash-still-king
    title: Mullvad, Cash is still king
  - id: gdpr-art33
    resource: https://gdpr-info.eu/art-33-gdpr/
    title: Art. 33 GDPR (Abdruck)
  - id: gdpr-art34
    resource: https://gdpr-info.eu/art-34-gdpr/
    title: Art. 34 GDPR (Abdruck)
  - id: edpb-9-2022
    resource: https://www.edpb.europa.eu/system/files/2023-04/edpb_guidelines_202209_personal_data_breach_notification_v2.0_en.pdf
    title: EDPB Guidelines 9/2022 on personal data breach notification (Version 2.0)
---

# E-Mail verschlüsseln oder auslagern?

## Kontext

Eine E-Mail-Adresse verrät meist, wer jemand ist. Steht sie neben den Chats in der Datenbank, verbindet ein Diebstahl Person und Chat, auch wenn die Chats verschlüsselt sind. Das ist der Grund, warum die Identität zum [Bedrohungsbild](../concepts/threat-model.md) gehört. Die Adresse wird aber gebraucht: für die Anmeldung per Code, für Belege und Hinweise.

Der [Suchwert](../glossary/blind-index.md) ist ein mit geheimem Schlüssel gebildeter Fingerabdruck der Adresse; er erlaubt, ein Konto über die Adresse zu finden, ohne sie lesbar zu speichern. Das Konzept steht in [Suchwert mit geheimem Schlüssel](../concepts/blind-index.md).

## Optionen

1. **Im Klartext speichern.**
   - **Vorteile:** nichts zu bauen; Suche und Versand gehen sofort.
   - **Nachteile:** Wer die Datenbank liest, sieht jede Adresse; ein Diebstahl verrät Identitäten.
   - **Kostet an Funktion:** nichts.
2. **Verschlüsselt, mit Suchwert für die Anmeldung.** Die Adresse liegt verschlüsselt (Schlüssel je Nutzer, Hülle über den [Schlüsseldienst](../glossary/key-service.md)), daneben ein Suchwert.
   - **Vorteile:** Der Server kann für den Versand entschlüsseln, kein Anmeldeweg fällt weg; ein Baustein für alles.
   - **Nachteile:** Der Schutz hängt am Schlüsseldienst; wer ihn mitbenutzen kann, kann lesen. Der Suchwert verrät Gleichheit. Welcher Schlüssel die Adresse im [Tresor](../glossary/vault.md) schützt, ist eine eigene Frage: Der [Nutzerschlüssel](../glossary/user-key.md) des Kontos lässt sich dort nur mit dem [Tresorschlüssel](../glossary/vault-key.md) öffnen, die Anmeldung per E-Mail-Code braucht die Adresse aber vor dem Entsperren. Ein eigener, immer vom Schlüsseldienst geöffneter Schlüssel für die Adresse löst das (siehe Empfehlung).
   - **Kostet an Funktion:** nichts; die Suche läuft nur über genau passende Adressen.
3. **Versiegelte Box mit Offline-Schlüssel.** Die Adresse wird für einen öffentlichen Schlüssel des Betreibers verpackt; den privaten Teil hat nur der Betreiber offline.
   - **Vorteile:** stärkster Schutz; ein Diebstahl der Datenbank oder ein übernommener Anwendungsserver soll die Adresse nicht offenlegen (eine geänderte Anwendung könnte die Adresse bei der Eingabe abgreifen).
   - **Nachteile:** Der Server kann die Adresse nicht mehr entschlüsseln.
   - **Kostet an Funktion:** Anmeldung per E-Mail-Code und Versand von Hinweisen brechen, es sei denn, ein getrennter Mail-Dienst mit eigenem Schlüssel übernimmt den Versand.
4. **Konten ganz ohne E-Mail.** Anmeldung über eine zufällige Kontonummer oder einen [Passkey](../glossary/passkey.md); eine Adresse ist freiwillig und nur für die Wiederherstellung.
   - **Vorteile:** Es gibt keine Adresse zu stehlen.
   - **Nachteile:** Ohne E-Mail gibt es keine klassische Rücksetzung; Kontonummer verloren heißt Konto verloren, wenn keine Wiederherstellung dazukommt.
   - **Kostet an Funktion:** ein eigenes Wiederherstellungs-Konzept und mehr Hilfe für Nutzer.
5. **E-Mail in einen eigenen Dienst auslagern.** Adresse und Versand liegen in einem getrennten System; die Anwendung kennt nur eine Referenz.
   - **Vorteile:** Chat-Datenbank und Adresse sind getrennte Beute.
   - **Nachteile:** ein weiterer Dienst mit Betrieb und Schlüssel.
   - **Kostet an Funktion:** Betriebsaufwand; die Referenz ist selbst ein Pseudonym (siehe [Deckname zwischen zwei Systemen](../concepts/pseudonym.md)).

### Anzeigename

Ein weiterer Punkt am Rand: Der öffentliche Anzeigename sollte nicht aus der Adresse entstehen. Der Teil vor dem „@“ als Name macht die Identität öffentlich, auch wenn die Adresse verschlüsselt ist.

## Was andere tun

Das Muster „Adresse verschlüsselt, daneben ein Suchwert“ beschreiben die Bibliotheken `blind_index` und CipherSweet: Der Suchwert ist ein schlüsselabhängiger, gekürzter Hash des normalisierten Werts, die Suche geht auf Gleichheit. Gleiche Klartexte ergeben gleiche Suchwerte; das verrät Gleichheitsmuster. Langsame Verfahren (Argon2id) verteuern das Raten; gekürzte Indizes erzeugen absichtlich Zufallstreffer.[^ankane-blind-index] CipherSweet nennt als Zielwert für erwartete Zufallstreffer 2 bis unter die Wurzel der Zeilenzahl und rät von zu vielen oder zu langen Indizes auf einem Feld ab; Volltextsuche, Sortierung und ordnungserhaltende Verfahren gehen damit nicht.[^ciphersweet-security] Bei kleinem Eingaberaum bringt ein längerer Hash nichts (gleiche Quelle). Mit Schlüssel lassen sich Adresslisten trotzdem prüfen.

Eine versiegelte Box bildet der Absender mit einem Wegwerf-Schlüsselpaar und löscht den geheimen Teil sofort; so kann auch der Absender nicht mehr entschlüsseln. Es gibt keine Absender-Authentifizierung.[^libsodium-sealed]

Mullvad vergibt als Konto-Kennung eine zufällige 16-stellige Kontonummer ohne Benutzername, Passwort und E-Mail; der Beitrag ist von 2019 und trägt einen Hinweis „womöglich veraltet“ (Herstellerangabe).[^mullvad-cash]

Rechtlich entfällt die Benachrichtigung der Betroffenen bei einer Datenpanne, wenn geeignete Schutzmaßnahmen, etwa Verschlüsselung, die Daten für Unbefugte unlesbar machen.[^gdpr-art34] Die Meldung an die Aufsichtsbehörde regelt Art. 33 getrennt, mit einer eigenen Schwelle: Sie entfällt, wenn die Verletzung voraussichtlich nicht zu einem Risiko führt, sonst gilt eine kurze Frist, möglichst binnen drei Tagen nach Bekanntwerden.[^gdpr-art33] Verschlüsselung allein befreit also nicht automatisch von der Meldung nach Art. 33; ob sie im Einzelfall genügt, ist zu bewerten. Der EDSA sieht eine Verletzung bei mit Stand-der-Technik verschlüsselten Daten, deren Schlüssel nicht kompromittiert ist, voraussichtlich ohne nachteilige Folgen; die Bewertung ist laufend zu prüfen.[^edpb-9-2022] Ob eine Verschlüsselung gilt, bei der die Anwendung selbst übernommen wird und den Schlüsseldienst weiter ruft, ist nicht geklärt. Das ist eine Quellensammlung, keine Rechtsberatung.

## Worauf es ankommt

- Muss der Server die Adresse selbst lesen können, etwa für Anmeldecodes und Hinweise?
- Wer kann den Schlüssel für die Verschlüsselung der Adressen nutzen, und was bleibt bei einem Einbruch auf dem Anwendungsserver?
- Wie viele Suchwerte braucht ihr und über welchen Eingaberaum? Zu viele Suchwerte auf einem Feld schwächen den Schutz.
- Bekommt auch der Zahlungsdienstleister die Adresse (siehe [Zahldaten in einen eigenen Dienst?](payment-separation.md))? Dann bleibt sie dort.
- Was ist mit Adressen, die schon im Klartext gespeichert sind: nachverschlüsseln oder nach dem Umstieg löschen?

## Empfehlung

**Empfohlen:** Die Adresse liegt nicht im Klartext, und der Anzeigename entsteht nicht aus ihr, sondern als neutraler Name, nicht aus dem Teil vor dem „@“. Gewählt wird Option 2: Die Adresse liegt verschlüsselt unter einem eigenen Schlüssel, den immer der [Schlüsseldienst](../glossary/key-service.md) öffnet (nicht der Nutzerschlüssel), daneben ein Suchwert für die Anmeldung per E-Mail-Code. Für diesen Suchwert gilt: ungekürzt (die volle Länge der HMAC-Ausgabe) und eindeutig (eine UNIQUE-Bedingung in der Datenbank), weil eine Anmeldung kein Konto verwechseln darf und gekürzte Suchwerte absichtlich Zufallstreffer erzeugen. Die Normalisierung der Adresse wird einmal festgelegt und danach nie geändert (Leerraum am Rand entfernen, einheitliche Groß- und Kleinschreibung, Unicode NFC), sonst findet die Anmeldung alte Konten nicht mehr. Zusätzlich empfohlen: Konten ohne E-Mail sind möglich (Kontonummer oder [Passkey](../glossary/passkey.md)), die Adresse ist dann freiwillig und nur für die Wiederherstellung.

Begründung: Option 2 ist der kleinste Bau, bricht keinen Anmeldeweg und nutzt den Baustein für Feldverschlüsselung, der ohnehin gebraucht wird. Option 3 wäre stärker, bricht aber den Versand. Das ist eine eigene Folgerung, kein erprobtes Verfahren. Grenze: Weil der Schlüsseldienst die Adresse auch im Tresor öffnet, ist sie dort die Ausnahme, die der Betreiber mit Datenbank und Zugang zum Schlüsseldienst lesen kann; nur Option 3 oder 5 schützt sie dagegen.

Wähle stattdessen Option 3, wenn der Versand ohnehin über einen getrennten Mail-Dienst mit eigenem Schlüssel läuft und Anmeldung per E-Mail-Code nicht gebraucht wird. Wähle stattdessen Option 4, wenn deine Nutzer auch ohne klassische Rücksetzung zurechtkommen und du ein eigenes Wiederherstellungs-Konzept bauen willst. Wähle stattdessen Option 5, wenn ein getrennter Dienst für Adresse und Versand schon betrieben wird oder Chat-Datenbank und Adresse unterschiedliche Betreiber haben sollen.

## Stand

**Empfohlen:**

- Adresse nicht im Klartext, neutraler Anzeigename statt Teil der Adresse, Option 2 mit eigenem, immer vom Schlüsseldienst geöffneten Schlüssel, ungekürztem und eindeutigem Suchwert für die Anmeldung und fester Normalisierung; Konten ohne E-Mail zusätzlich möglich.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Protokolle, Spuren und Fehlerberichte“ und „Benachrichtigungen“.

**Ungeprüft oder offen:**

- Der Anmeldeweg ohne E-Mail (Kontonummer, Passkey oder beides) ist nur als Richtung beschrieben.
- Ob die gewählte Bibliothek auf allen beteiligten Seiten dasselbe Format erzeugt, ist je System zu prüfen.
- Adressen, die schon im Klartext liegen: nachverschlüsseln oder nach dem Umstieg löschen, ist eine eigene Wahl.
- Der Zahlungsdienstleister kann die Adresse für Belege behalten; ob man das hinnimmt, bleibt eine offene Wahl.
- Die rechtlichen Angaben zu Art. 33 und 34 sind eine Quellensammlung, keine Rechtsberatung.

[^ankane-blind-index]: ankane/blind_index (README), https://github.com/ankane/blind_index
[^ciphersweet-security]: CipherSweet, Security Properties, https://ciphersweet.paragonie.com/security
[^libsodium-sealed]: libsodium, Sealed boxes, https://libsodium.gitbook.io/doc/public-key_cryptography/sealed_boxes
[^mullvad-cash]: Mullvad, Cash is still king, https://mullvad.net/en/blog/cash-still-king
[^gdpr-art33]: Art. 33 GDPR (Abdruck), https://gdpr-info.eu/art-33-gdpr/
[^gdpr-art34]: Art. 34 GDPR (Abdruck), https://gdpr-info.eu/art-34-gdpr/
[^edpb-9-2022]: EDPB Guidelines 9/2022 on personal data breach notification (Version 2.0), https://www.edpb.europa.eu/system/files/2023-04/edpb_guidelines_202209_personal_data_breach_notification_v2.0_en.pdf
