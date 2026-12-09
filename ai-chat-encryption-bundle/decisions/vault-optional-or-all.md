---
id: decision:vault-optional-or-all
type: decision
title: "Tresor wahlweise oder für alle?"
description: "Ob jedes Konto den Tresor bekommt, nur wer ihn wählt, oder nur ausgewählte Konten, und was mit Konten ohne Geheimnis ist."
tags: [entscheidung, tresor]
relations:
  - predicate: constrains
    target: concept:protection-levels
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T14:18:51+01:00 }
sources:
  - id: apple-adp
    resource: https://support.apple.com/en-us/102651
    title: Apple Support, Advanced Data Protection for iCloud
  - id: eff-adp
    resource: https://www.eff.org/deeplinks/2023/05/how-enable-advanced-data-protection-ios-and-why-you-should
    title: EFF, How to enable Advanced Data Protection
  - id: nextcloud-encryption
    resource: https://docs.nextcloud.com/server/latest/admin_manual/configuration_files/encryption_configuration.html
    title: Nextcloud Admin Manual, Encryption configuration
  - id: sok-recovery
    resource: https://www.petsymposium.org/popets/2025/popets-2025-0113.php
    title: SoK, Web Authentication and Recovery in the Age of End-to-End Encryption
---

# Tresor wahlweise oder für alle?

## Kontext

Der [Tresor](../glossary/vault.md) ist die strengere der zwei [Schutzstufen](../glossary/protection-level.md): Der Schlüssel liegt nur beim Nutzer, und der Betreiber soll die gespeicherten Chats nicht lesen können (mit Grenzen, siehe [Grenzen je Schutzstufe](../reference/limits.md)). Dafür gibt er Funktionen ab (siehe [Was es kostet](../reference/costs.md)), und wer das Geheimnis vergisst und keine Kopie hat, verliert den Verlauf. Die Frage: Wer bekommt ihn? Das Konzept dazu steht in [Drei Schutzstufen](../concepts/protection-levels.md). Der [Grundschutz](../glossary/baseline-protection.md) gilt in jedem Fall für alle.

Beispiel: Eine Nutzerin schreibt mit einer [Figur](../glossary/figure.md) sehr persönliche Dinge. Sie möchte, dass das nicht einmal der Betreiber lesen kann. Ein anderer Nutzer will, dass die Figur sich nachts von selbst meldet und auf alte Gespräche zurückgreift; das geht im Tresor nur eingeschränkt.

## Optionen

1. **Wahlweise je Konto.** Wer will, schaltet den Tresor über die Einstellungen ein und aus.
   - **Vorteile:** Funktionen und Wiederherstellung bleiben für alle, die den Tresor nicht brauchen; man kann ihn zunächst für Freiwillige anbieten und Erfahrung sammeln.
   - **Nachteile:** Viele Konten werden voraussichtlich im Grundschutz bleiben, weil die Funktion manuell einzuschalten ist (Erwartung, keine belegte Rate); je Konto gibt es einen Zustand mehr.
   - **Kostet an Funktion:** zwei Wege für Hintergrundarbeit, Verwaltung und Suche, solange beide Stufen leben.
2. **Für alle Konten.** Schon beim Anlegen des Kontos entstehen Geheimnis und [Wiederherstellungswörter](../glossary/recovery-words.md).
   - **Vorteile:** Es gibt nur eine Stufe; kein Konto bleibt für gespeicherte Daten zum Betreiber hin offen ([Rückruf-Umschlag](../glossary/callback-envelope.md) und geänderte Anwendung bleiben Ausnahmen, siehe [Grenzen je Schutzstufe](../reference/limits.md)).
   - **Nachteile:** Das vergessene Geheimnis trifft alle Nutzer; ein Weg zurück zum Verlauf fehlt für jeden. Die Figur meldet sich für alle nur nach Regeln, die Chat-Einsicht der Verwaltung entfällt für alle.
   - **Kostet an Funktion:** das Hintergrundverhalten und die Missbrauchsprüfung für alle Konten; der Grundschutz bliebe nur Zwischenstufe.
3. **Nur für ausgewählte Konten.** Der Tresor steht nur Konten zur Verfügung, die eine Bedingung erfüllen (zum Beispiel eine bestimmte Gruppe oder Stufe).
   - **Vorteile:** Er lässt sich als besondere Leistung einer Gruppe anbieten.
   - **Nachteile:** Privatsphäre wird an eine Bedingung geknüpft; eine zusätzliche Regel dafür, was beim Wegfall der Bedingung geschieht, denn das Ausschalten geht nur mit dem Schlüssel.
   - **Kostet an Funktion:** Logik für die Bedingung und Sonderfälle beim Wegfall.

### Konten ohne Geheimnis

Ein Konto ohne Geheimnis, ohne E-Mail-Adresse und ohne Wiederherstellungsweg kann keinen Tresor haben. Wer den Tresor will, richtet vorher ein Geheimnis ein. Auch solche Konten haben im Grundschutz einen eigenen [Nutzerschlüssel](../glossary/user-key.md).

## Was andere tun

Apple verlangt vor der erweiterten Datenschutz-Stufe für iCloud mindestens einen Wiederherstellungskontakt oder -schlüssel und sagt, Apple könne bei Verlust nicht helfen.[^apple-adp] Die EFF beschreibt die Funktion als manuell einzuschalten; eine Aktivierungsrate ist hier nicht belegt.[^eff-adp] Nextcloud kennt einen Modus mit Nutzerschlüsseln, in dem der Admin ohne Passwort nichts entschlüsseln kann und bei Passwort-Vergessen ohne Wiederherstellungsschlüssel Dateien verloren sind; das Modell mit einem Hauptschlüssel ist dort der Standard und serverseitig lesbar.[^nextcloud-encryption]

Eine Übersichtsarbeit zu 14 Anbietern fand Wiederherstellungs-Codes als häufigste Absicherung (11 von 14).[^sok-recovery] Daraus folgt nichts über Bedingungen: Ob Anbieter den strengen Modus an eine Bedingung binden, ist hier nicht untersucht.

## Worauf es ankommt

- Wie groß ist der Anteil der Nutzer, für den der Verlust des Verlaufs ein Schaden wäre, den sie nicht erwarten?
- Welche Funktionen eures Produkts fallen im Tresor weg oder verzögern sich, und sind sie für alle verzichtbar?
- Wer pflegt zwei Wege, wenn beide Stufen nebeneinander leben?
- Lässt sich der Zustand je Konto so bauen, dass ein späterer Wechsel zu „für alle“ möglich bleibt?
- Wie geht ihr mit Konten ohne Geheimnis um?

## Empfehlung

**Empfohlen:** Der Tresor ist wahlweise. Jedes Konto mit Geheimnis kann ihn einschalten, ohne weitere Bedingung. Der Grundschutz gilt für alle. Die Bausteine des Grundschutzes bekommen Leitplanken, damit der Tresor ohne Umbau obendrauf passt.

Begründung: Ohne ein zweites Geheimnis gibt es keine Wiederherstellung, und der Tresor kostet Funktion; beides für alle zu erzwingen träfe auch Nutzer, die es nicht brauchen. Der Zustand je Konto lässt einen späteren Wechsel zu. Die Bindung an eine Bedingung wird verworfen, weil sie Privatsphäre an eine Leistung knüpft und eine Regel für den Wegfall erzwingt.

Wähle stattdessen Option 2, wenn dein Produkt ohne [Hintergrundlauf](../glossary/background-run.md) auskommt und alle Nutzer ein Wiederherstellungsgeheimnis sicher bewahren können. Wähle stattdessen Option 3, wenn du den Tresor als Leistung für eine bestimmte Gruppe willst und die Regel für den Wegfall der Bedingung bauen kannst.

## Stand

**Empfohlen:**

- Tresor wahlweise für Konten mit Geheimnis, ohne weitere Bedingung. Ob der Tresor später für alle gelten soll, ist ausdrücklich offen (siehe unten).

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Wartungs- und Reparaturroutinen“.

**Ungeprüft oder offen:**

- Ob der Tresor später für alle Konten gelten soll, ist offen und eine spätere Entscheidung.
- Wie viele Nutzer ihn einschalten würden, ist nicht bekannt; eine Aktivierungsrate für vergleichbare Funktionen ist nicht belegt.
- Die rechtliche Einordnung (Informationspflicht vor dem Einschalten, Verfügbarkeit bei Schlüsselverlust) ist offen und nicht geprüft.

[^apple-adp]: Apple Support, Advanced Data Protection for iCloud, https://support.apple.com/en-us/102651
[^eff-adp]: EFF, How to enable Advanced Data Protection, https://www.eff.org/deeplinks/2023/05/how-enable-advanced-data-protection-ios-and-why-you-should
[^nextcloud-encryption]: Nextcloud Admin Manual, Encryption configuration, https://docs.nextcloud.com/server/latest/admin_manual/configuration_files/encryption_configuration.html
[^sok-recovery]: SoK, Web Authentication and Recovery in the Age of End-to-End Encryption, https://www.petsymposium.org/popets/2025/popets-2025-0113.php
