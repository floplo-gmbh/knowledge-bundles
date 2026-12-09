---
id: concept:pseudonym
type: concept
title: "Deckname zwischen zwei Systemen"
description: "Der KI-Dienst kennt statt der Konto-Kennung nur einen Deckname, den ein geheimer Schlüssel außerhalb beider Datenbanken bildet."
tags: [identität, pseudonym]
relations:
  - predicate: uses
    target: concept:key-service
  - predicate: uses
    target: concept:blind-index
  - predicate: decided_in
    target: decision:email-handling
status: draft
generated: { by: claude/fable-5.2, at: 2026-12-09T08:15:03+01:00 }
sources:
  - id: edpb-pseudo
    resource: https://www.edpb.europa.eu/system/files/2025-01/edpb_guidelines_202501_pseudonymisation_en.pdf
    title: EDPB Guidelines 01/2025 on Pseudonymisation (Konsultationsfassung)
  - id: openbao-transit-api
    resource: https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/secret/transit.mdx
    title: "OpenBao, Transit API (HMAC ohne context)"
  - id: rfc9576
    resource: https://www.rfc-editor.org/rfc/rfc9576.html
    title: RFC 9576, The Privacy Pass Architecture
---

# Deckname zwischen zwei Systemen

## Worum es geht

Ein häufiger Aufbau trennt zwei Dienste: die **Anwendung** (Konten, Profile, Oberfläche) und den **KI-Dienst** ([Läufe](../glossary/run.md), Chatverlauf, Gedächtnis). Ohne Deckname würde der KI-Dienst zu jedem Chat die Konto-Kennung der Anwendung sehen. Wer beide Datenbanken stiehlt, kann Konto und Chat über diese Kennung zusammenführen, auch wenn die Inhalte verschlüsselt sind. Dann steht fest, wer welchen Chat geführt hat, siehe [Bedrohungsbild](threat-model.md).

Ein [Deckname](../glossary/pseudonym.md) löst das: Die Anwendung schickt dem KI-Dienst nicht die Konto-Kennung, sondern einen Ersatzwert, den nur sie berechnen kann.

## Wie es funktioniert

- **Bildung.** Der Deckname ist ein HMAC (ein Prüfwert, der mit einem geheimen Schlüssel gebildet wird) über die Konto-Kennung. Der Schlüssel soll im [Schlüsseldienst](../glossary/key-service.md) liegen, also außerhalb beider Datenbanken, und nie in einer Umgebungsvariable oder auf der Platte. Er ist ein eigener Schlüssel nur für den Deckname und nicht abgeleitet, weil die HMAC-Schnittstelle des Dienstes keinen `context` kennt;[^openbao-transit-api] die Eingabe ist die Konto-Kennung.
- **Je Dienst und Instanz verschieden.** Jede Instanz hat einen eigenen Schlüssel. Zwei Dienste, die denselben Nutzer kennen, bekommen so nicht denselben Deckname.
- **Keine Zuordnung, die ohne Schlüssel lesbar ist.** Es gibt keine Tabelle Konto zu Deckname im Klartext. Die Zuordnung lässt sich mit dem Schlüssel jederzeit neu berechnen; gespeichert sind nur der Suchwert des Decknamens und die verschlüsselte Kennung. Ohne den Schlüssel lässt sich aus dem Deckname die Konto-Kennung nicht ableiten.
- **Rückweg bei [Rückrufen](../glossary/callback.md).** Meldet der KI-Dienst etwas zurück, kommt der Deckname an. Die Anwendung findet das Konto über einen [Suchwert](../glossary/blind-index.md) des Decknamens in der Nutzertabelle, siehe [Suchwert mit geheimem Schlüssel](blind-index.md). Nach dem Treffer vergleicht sie die entschlüsselte Kennung, bevor sie das Konto nimmt (Falschtreffer-Regel). Der Vergleich im Rückruf muss gegen das so gefundene Konto laufen, nicht gegen die Kennung im Zugangstoken zwischen den Diensten, sonst bräche jeder Rückruf.
- **Die Kennung des Chats** liegt in der Anwendung verschlüsselt, mit Suchwert für die Suche.
- **Reihenfolge.** Der Deckname gehört an den Anfang, vor die verschlüsselten Inhalte. Die Kennung steckt typischerweise in Schlüsseln, Zählern und Zwischenspeichern, und die Verschlüsselung bindet jede Zeile an ihre Kennung (siehe [Schlüssel je Nutzer und Umschläge](per-user-keys.md)). So wird der Bestand nur einmal umgeschrieben.
- **Umschalten eines Bestands im Wartungsfenster.** Wer einen bestehenden Bestand umstellt, nimmt vorab beide Formen an, damit schon ausgegebene Zugangstoken gültig bleiben. Im Fenster (kurz, nach Größe des Bestands bemessen) nehmen beide Dienste keine Chat-Anfragen an, beide Datenbanken werden gesichert, und ein Befehl benennt alle Stellen um, je Datenbank in einer Transaktion und mit Rückweg. Solange das Fenster offen ist, gibt es denselben Befehl in Gegenrichtung.

## Warum das nur eine Trennung ist

Datenschutzrechtlich bleibt der Deckname personenbezogen. Die Leitlinien des Europäischen Datenschutzausschusses (Konsultationsfassung; eine Endfassung konnte nicht bestätigt werden) sagen, dass pseudonymisierte Daten personenbezogen bleiben, auch wenn die Zusatzinformation nicht beim selben Akteur liegt. Als Verfahren werden Einwegfunktionen mit Schlüssel (MACs) grundsätzlich bevorzugt; Verschlüsselung kommt in Betracht, wenn die Umkehrung im berechtigten Fall nötig ist.[^edpb-pseudo] Für den Betreiber, der den Schlüssel hält, bleiben die Daten personenbezogen. Weitere rechtliche Einordnung ist hier nicht belegt und braucht Fachleute.

Zwei Datenbanken desselben Betreibers trennen außerdem nur gegen Abzüge, nicht gegen den Betreiber selbst oder einen Angreifer, der beide Server samt Schlüsseln übernimmt. Das ist eine Übertragung aus der Architektur von Privacy Pass, wo Stellen unter demselben Betreiber kollidieren können (eigene Folgerung, nicht aus der Quelle).[^rfc9576]

## Was es nicht leistet

- **Inhalt macht wiedererkennbar.** Ein Chat verrät oft, wer schreibt: Ort, Namen, Gewohnheiten. Unter dem [Tresor](../glossary/vault.md) sind Inhalte verschlüsselt, aber nicht überall.
- **Zeitstempel und Nutzungsmuster.** Wer beide Datenbanken hat, kann Ereignisse über gleiche Zeitpunkte verknüpfen.
- **Betreiber mit beiden Servern und dem Schlüssel** rechnet jede Zuordnung nach.
- **Kein Löschen per Schlüsselvernichtung.** Der Deckname stammt aus einem Schlüssel für alle Konten. Wird ein Konto gelöscht, bleiben der Deckname und alles, was im KI-Dienst an ihm hängt, stehen, bis die Zeilen gelöscht sind (siehe [Schlüssel je Nutzer und Umschläge](per-user-keys.md)).
- **Der Schlüssel ist nicht ersetzbar.** Geht er verloren, lässt sich die Zuordnung nicht wiederherstellen. Er ist wie jeder [Zweck-Schlüssel](../glossary/purpose-key.md) eine Totalverlust-Stelle und braucht die Wiederherstellung aus der verschlüsselten Sicherung des Schlüsseldienstes (nie durch einen Export aus dem laufenden Dienst) und eine Übung (siehe [Getrennter Schlüsseldienst](key-service.md)).
- **Hoher Aufwand bei einem Bestand.** Alle Stellen im KI-Dienst müssen umbenannt werden, je Datenbank in einer Transaktion; eine gemeinsame Transaktion über beide Datenbanken gibt es nicht.

Grenzen allgemein: [Grenzen je Schutzstufe](../reference/limits.md).

## Stand

**Empfohlen:**

- HMAC über die Konto-Kennung mit einem eigenen, nicht abgeleiteten Schlüssel im Schlüsseldienst, je Instanz eigen, keine Zuordnung, die ohne Schlüssel lesbar ist.
- Rückweg über einen Suchwert; Umschalten im Wartungsfenster mit Rückweg; Deckname vor den Inhalten.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Kennungen, die Dienste verbinden“.

**Ungeprüft oder offen:**

- Der Wortlaut der Datenschutz-Empfehlungen zu Schlüsselverwaltung und Zuordnungstabellen in einer Endfassung ist nicht bestätigt.
- Ob die HMAC-Funktion des Schlüsseldienstes wie beschrieben arbeitet, ist an der eingesetzten Version zu belegen.
- Wie viele Nutzer mindestens nötig sind, damit der Inhalt nicht wiedererkennbar macht, ist nicht untersucht.

Weiter mit [Suchwert mit geheimem Schlüssel](blind-index.md).

[^edpb-pseudo]: EDPB Guidelines 01/2025 on Pseudonymisation (Konsultationsfassung), https://www.edpb.europa.eu/system/files/2025-01/edpb_guidelines_202501_pseudonymisation_en.pdf
[^rfc9576]: RFC 9576, The Privacy Pass Architecture, https://www.rfc-editor.org/rfc/rfc9576.html
[^openbao-transit-api]: OpenBao, Transit API, https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/secret/transit.mdx
