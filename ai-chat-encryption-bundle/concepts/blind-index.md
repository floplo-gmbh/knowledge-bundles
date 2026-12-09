---
id: concept:blind-index
type: concept
title: "Suchwert mit geheimem Schlüssel"
description: "Exakte Suche über verschlüsselte Werte wie E-Mail-Adressen, ohne dass der Klartext in der Datenbank steht."
tags: [suche, identität]
relations:
  - predicate: uses
    target: concept:key-service
  - predicate: decided_in
    target: decision:email-handling
  - predicate: decided_in
    target: decision:search-strategy
status: draft
generated: { by: claude/fable-5.2, at: 2026-12-09T08:15:03+01:00 }
sources:
  - id: ciphersweet-sec
    resource: https://ciphersweet.paragonie.com/security
    title: CipherSweet, Security Properties
  - id: ciphersweet-bi
    resource: https://ciphersweet.paragonie.com/internals/blind-index
    title: CipherSweet, Blind index internals
  - id: openbao-transit-api
    resource: https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/secret/transit.mdx
    title: "OpenBao, Transit API (HMAC ohne context, key_version)"
  - id: ankane-bi
    resource: https://github.com/ankane/blind_index
    title: ankane/blind_index, README
---

# Suchwert mit geheimem Schlüssel

## Worum es geht

Verschlüsselte Spalten lassen sich nicht durchsuchen. Trotzdem muss die Anwendung manche Werte exakt wiederfinden: Wer meldet sich mit dieser E-Mail-Adresse an? Zu welchem Konto gehört dieser [Deckname](../glossary/pseudonym.md) ([Deckname zwischen zwei Systemen](pseudonym.md))? Ein [Suchwert](../glossary/blind-index.md) (englisch „blind index“) beantwortet genau diese Frage: Neben dem verschlüsselten Wert steht ein zweiter, aus dem Klartext gebildeter Prüfwert. Gesucht wird nach dem Prüfwert, nicht nach dem Klartext.

## Wie es funktioniert

- **Bildung.** Die Anwendung normalisiert den Wert (zum Beispiel Kleinschreibung bei Adressen) und bildet daraus einen HMAC, also einen Prüfwert mit geheimem Schlüssel. Der Schlüssel soll im [Schlüsseldienst](../glossary/key-service.md) liegen, nie in der Datenbank. Er ist ein eigener Schlüssel nur für den Suchwert; die HMAC-Schnittstelle des Dienstes kennt keinen `context`, deshalb ist er nicht abgeleitet. Die Eingabe ist der normalisierte Wert, ohne Konto, denn bei der Anmeldung ist das Konto noch nicht bekannt.[^openbao-transit-api] Felder mit überlappenden Wertebereichen (etwa E-Mail-Adresse und Anmeldekennung) nehmen eine feste Feldkennung in die Eingabe auf (Domänentrennung), sonst ergeben gleiche Werte in verschiedenen Feldern denselben Suchwert; die Zahl der Schlüssel bleibt gleich. Die Normalisierung ist festgelegt und gilt überall gleich: Leerzeichen am Rand entfernen, Kleinschreibung, Unicode-Normalform NFC.
- **Gleicher Wert, gleicher Suchwert.** Daran findet die Datenbank per Gleichheit den passenden Datensatz. Ohne den Schlüssel lässt sich der Suchwert nicht berechnen, also auch nicht für geratene Adressen vorab ausprobieren.
- **Gekürzt, außer bei der Anmeldung.** Der Suchwert wird gekürzt. Dann treffen gelegentlich mehrere Werte denselben Suchwert (Falschtreffer), aber ein richtiger Wert wird nie verfehlt. Die Anwendung entschlüsselt die Treffer und vergleicht den Klartext. Der Suchwert, über den sich ein Konto anmeldet, wird ungekürzt gespeichert und trägt eine Eindeutigkeits-Bedingung (UNIQUE) in der Datenbank: Zwei Konten dürfen nicht denselben Wert haben, und eine Anmeldung darf nicht ein fremdes Konto treffen. Die Falschtreffer-Regel gilt auch für den Deckname: Die Anwendung vergleicht nach dem Treffer den entschlüsselten Wert, bevor sie ein Konto nimmt.
- **Schnell oder langsam.** Die Bibliothek CipherSweet kennt schnelle Verfahren (BLAKE2b, PBKDF2 mit einer Runde) und langsame (Argon2id, PBKDF2 mit vielen Runden).[^ciphersweet-bi] Langsame bremsen Angreifer, die Werte durchprobieren wollen. Die Bibliothek `blind_index` empfiehlt Argon2id als Standard.[^ankane-bi]
- **Wechsel des Schlüssels.** Neue Spalte anlegen, beim Schreiben beide füllen, Bestand nachfüllen, umschalten, alte Spalte löschen.[^ankane-bi] Der Dienst dreht seine Schlüssel automatisch; deshalb steht die Schlüsselversion fest: Wer einen gespeicherten Suchwert nachrechnet oder einen neuen bildet, gibt die Schlüsselversion mit (`key_version`), und ein Wechsel der Version läuft nur über eine neue Spalte, nie still.[^openbao-transit-api]
- **Einsatz.** E-Mail-Adressen und Kennungen von Anmeldekonten (Anmeldung per E-Mail-Code bleibt möglich), der Deckname beim [Rückruf](../glossary/callback.md), die Kennung des Chats.

## Was ein Suchwert verrät

- **Gleichheit.** Gleiche Klartexte ergeben gleiche Suchwerte. Wer die Datenbank hat, sieht, welche Konten dieselbe Adresse haben. Laut `blind_index` ist die Leckage dieselbe wie bei deterministischer Verschlüsselung.[^ankane-bi]
- **Häufigkeit.** Wie oft ein Wert vorkommt, ist sichtbar.
- **Zu viele Suchwerte.** Mehrere oder zu lange Suchwerte auf einem Feld verstärken die Leckage. CipherSweet nennt als Richtwert für erwartete Zufallstreffer 2 bis unter die Wurzel der Zeilenzahl.[^ciphersweet-sec] Bei kleinem Eingaberaum bringt ein längerer Wert nichts: Er verrät höchstens so viele Bit, wie der Eingaberaum hat.
- **Wer den Schlüssel hat,** kann geratene Werte prüfen. Das Durchprobieren ist dann so schnell wie die Berechnung selbst (eigene Folgerung). Wer den Zugang der Anwendung hat, kann über `hmac` geratene Werte abfragen; deshalb sind Sammelanfragen gesperrt und der Alarm zählt „verschiedene Suchwerte“ (siehe [Getrennter Schlüsseldienst](key-service.md)).

## Was es nicht leistet

- **Keine Suche im Freitext.** CipherSweet unterstützt weder ordnungserhaltende Verschlüsselung noch Volltextsuche noch serverseitige Sortierung.[^ciphersweet-sec] Für Chat-Texte gilt deshalb [Suche und Vektorvergleich in der Anwendung](search-in-application.md).
- **Keine Teilsuche.** Gesucht wird nur der ganze, normalisierte Wert.
- **Kein Löschen per Schlüsselvernichtung.** Der Suchwert stammt aus einem Schlüssel für alle Konten, nicht aus dem [Nutzerschlüssel](../glossary/user-key.md). Wird ein Konto gelöscht, bleibt er stehen, bis seine Zeile gelöscht ist (siehe [Schlüssel je Nutzer und Umschläge](per-user-keys.md)).
- **Kein Schutz bei offenem Schlüssel.** Der Suchwert hängt am [getrennten Schlüsseldienst](key-service.md). Das gilt im [Grundschutz](../glossary/baseline-protection.md) wie im [Tresor](../glossary/vault.md): Auch ein Suchwert kommt nicht aus dem Schlüssel des Nutzers, denn die Anwendung muss ihn vor der Anmeldung bilden können. Aus demselben Grund ist offen, mit welchem Schlüssel eine zugehörige verschlüsselte Adresse im Tresor geschützt wird (siehe [E-Mail verschlüsseln oder auslagern?](../decisions/email-handling.md)).

Welche Wahl der Entwurf zur E-Mail trifft: [E-Mail verschlüsseln oder auslagern?](../decisions/email-handling.md).

## Stand

**Empfohlen:**

- HMAC des normalisierten Werts mit einem eigenen, nicht abgeleiteten Suchwert-Schlüssel im Schlüsseldienst, Eingabe ohne Konto (mit Feldkennung bei überlappenden Wertebereichen), für E-Mail, Anmeldekennungen, Deckname und Chat-Kennung; bei der Anmeldung ungekürzt und eindeutig.
- Ein Test soll prüfen, dass gleiche Eingabe gleichen Suchwert und ohne Schlüssel keinen berechenbaren ergibt.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Suchindizes und abgeleitete Daten“.

**Ungeprüft oder offen:**

- Bibliotheken sind Kandidaten; eine Bibliothek mit Suchwert-Unterstützung und nachweislich gleichem Format in jeder beteiligten Umgebung ist zu suchen und nicht belegt.
- Ob die HMAC-Funktion des Schlüsseldienstes die Anforderung erfüllt, ist an der eingesetzten Version zu belegen.
- Die Zahl der Suchwerte je Feld und die Kürzung sind nicht festgelegt.

Weiter mit [Suche und Vektorvergleich in der Anwendung](search-in-application.md).

[^ciphersweet-sec]: CipherSweet, Security Properties, https://ciphersweet.paragonie.com/security
[^ciphersweet-bi]: CipherSweet, Blind index internals, https://ciphersweet.paragonie.com/internals/blind-index
[^ankane-bi]: ankane/blind_index, README, https://github.com/ankane/blind_index
[^openbao-transit-api]: OpenBao, Transit API, https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/secret/transit.mdx
