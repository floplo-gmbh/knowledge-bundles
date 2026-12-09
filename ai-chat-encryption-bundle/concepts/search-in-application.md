---
id: concept:search-in-application
type: concept
title: "Suche und Vektorvergleich in der Anwendung"
description: "Wenn alles verschlüsselt ist, filtert die Datenbank nicht mehr: Die Anwendung lädt die Daten eines Nutzers, entschlüsselt sie und vergleicht selbst."
tags: [suche, embeddings]
relations:
  - predicate: uses
    target: concept:per-user-keys
  - predicate: uses
    target: concept:blind-index
  - predicate: decided_in
    target: decision:search-strategy
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T14:18:51+01:00 }
sources:
  - id: vec2text
    resource: https://arxiv.org/abs/2310.06816
    title: Text Embeddings Reveal (Almost) As Much As Text (EMNLP 2023)
  - id: vec2text-repro
    resource: https://arxiv.org/pdf/2507.07700
    title: Reproduktion der Vec2Text-Ergebnisse (arXiv 2507.07700)
  - id: dcpe
    resource: https://eprint.iacr.org/2026/2941
    title: IACR ePrint 2026/2941 (abstandserhaltende Verschlüsselung von Embeddings)
  - id: ciphersweet-sec
    resource: https://ciphersweet.paragonie.com/security
    title: CipherSweet, Security Properties
---

# Suche und Vektorvergleich in der Anwendung

## Worum es geht

Eine Chat-Anwendung mit [Figuren](../glossary/figure.md) sucht ständig: Welche Erinnerungen passen zu dieser Nachricht? Was wurde im Chat früher über ein Thema gesagt? Widerspricht ein neuer Fakt einem alten? Ohne Verschlüsselung erledigt das die Datenbank, mit Ähnlichkeitssuche über [Embeddings](../glossary/embedding.md) und mit Stichwortindizes. Auf verschlüsselten Spalten geht das nicht mehr: Die Datenbank sieht nur Chiffretext.

## Wie es funktioniert

Der Entwurf verschlüsselt alles, auch Embeddings und Stichwörter, und sucht in der Anwendung:

1. Die Anwendung lädt die Daten **eines** Nutzers, die für die Suche in Frage kommen.
2. Sie entschlüsselt sie mit dem [Nutzerschlüssel](../glossary/user-key.md), siehe [Schlüssel je Nutzer und Umschläge](per-user-keys.md).
3. Sie vergleicht selbst: Ähnlichkeit der Vektoren, Stichwörter, Rangfolge. Die Datenbank soll nie entschlüsseln, und Vektoren des Nutzers sollen nie als Parameter in eine Abfrage gehen.

Das funktioniert, weil jede Suche im Entwurf je Nutzer läuft, nie über alle Nutzer. Öffentliche Daten (zum Beispiel die Vektoren der Figuren) bleiben lesbar und dürfen zwischengespeichert werden.

Dazu gehören Anpassungen:

- **Obergrenze und Zeitraum.** Die Verlaufssuche lädt je Aufruf nur den angefragten Zeitraum. Eine Obergrenze an Zeilen gilt immer, auch mit Zeitraum, denn ein langer Zeitraum kann ebenso viele Zeilen enthalten wie gar keiner; die Zahl soll eine Messung festlegen. Sehr lange Verläufe werden dann nicht komplett durchsucht.
- **Datenbank-Eigenheiten nachbilden.** Die Stichwortsuche einer Datenbank kennt oft den Wortstamm der Sprache: „Katzen“ findet „Katze“. Das muss die Anwendung nachbilden. Gleiches gilt für Gleichheitssuchen auf Schlüsselfeldern (dafür ein [Suchwert](../glossary/blind-index.md) oder Vergleich in der Anwendung) und für Teilstring-Suchen in Beiträgen.
- **Rückfall bei verzögertem Index.** Wird der Suchindex über den Verlauf nachträglich aufgebaut, hinkt er kurz hinterher, im [Grundschutz](../glossary/baseline-protection.md) wie im Tresor. Neuere Nachrichten des laufenden Chats nimmt die Suche deshalb in beiden Stufen direkt aus den Nachrichten dazu.
- **Gleiche Ergebnisse.** Wer eine bestehende Suche umstellt, hält vorher je Suche mit einem Test auf festen Daten Rangfolge und Treffer fest; derselbe Test muss danach grün sein.

## Warum nicht die Embeddings lesbar lassen

Es klingt harmlos, nur die Zahlenlisten offen zu lassen. Forschung zeigt das Gegenteil: Mit Vec2Text ließen sich aus Embeddings 92 Prozent von 32-Token-Texten exakt wiederherstellen und 89 Prozent der vollen Namen aus klinischen Notizen; Embeddings sind wie Klartext zu behandeln.[^vec2text] Eine Reproduktion bestätigt die Wirkung über mehrere Datensätze, abhängig von der Textlänge.[^vec2text-repro]

Verfahren, die Embeddings verschlüsseln und trotzdem Abstände erhalten, lecken die Geometrie: In einer Studie reichte ein bekanntes Klartext-Chiffretext-Paar, um Embeddings mit etwa 0,997 Kosinus-Ähnlichkeit zu rekonstruieren. Normale Verschlüsselung (AES) nimmt dafür die Ähnlichkeitssuche.[^dcpe] Sicher ist nach dieser Quelle nur, Embeddings wie Klartext zu schützen oder ohne Suche zu verschlüsseln und in der Anwendung zu vergleichen (eigene Folgerung, nicht belegt).

Stichwortverzeichnisse in der Datenbank sind ein ähnlicher Fall: Sie zeigen Häufigkeiten. Und Suchwerte helfen nur bei exakter Gleichheit, nicht im Freitext: CipherSweet unterstützt weder Volltextsuche noch serverseitige Sortierung.[^ciphersweet-sec]

## Was es nicht leistet

- Es macht die Suche langsamer als in der Datenbank und belastet die Anwendung mit Rechenzeit und Speicher je Nutzer.
- Der Schlüssel muss während der Suche in der Anwendung liegen. Im [Tresor](../glossary/vault.md) heißt das: nur in der Anfrage oder dem [Lauf](../glossary/run.md) des Nutzers, siehe [Schlüssel nur während einer Anfrage oder eines Laufs](key-per-request.md). Eine Suche im Hintergrund ohne Schlüssel soll es dort nicht geben.
- Wer die Anwendung während der Suche kontrolliert, sieht Klartext. Das ist eine Grenze beider Stufen, siehe [Grenzen je Schutzstufe](../reference/limits.md).
- Eine Volltextsuche über alle Nutzer, etwa für die Verwaltung, ist nicht möglich; ebenso entfallen die Sortierung nach verschlüsselten Feldern in der Datenbank und die Fehlersuche per Abfrage an Klartext-Spalten.

## Stand

**Empfohlen:**

- Alles verschlüsseln, auch Embeddings und Stichwörter; in der Anwendung entschlüsseln und vergleichen; Daten nur eines Nutzers laden.
- Wortstamm nachbilden, Verlaufssuche mit Zeitraum und immer mit Obergrenze, Rückfall auf rohe Nachrichten bei verzögertem Index (in beiden Stufen).
- Ein Rückfall auf ein verdecktes Stichwortverzeichnis in der Datenbank ist nur für die Verlaufssuche und nur nach erneuter Entscheidung vorgesehen; er würde Häufigkeiten zeigen und den Tresor umbaupflichtig machen.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Suchindizes und abgeleitete Daten“. Dazu gehören Suchen, die in der Datenbank laufen (Vektorabstand, Volltextindex), und Suchen über alle Nutzer oder ohne Grenze.

**Ungeprüft oder offen:**

- Die Zeitbudgets sind begründete Startwerte, weil eine Suche in fast jeder Anfrage läuft und der Nutzer sie nicht bemerken soll: zusätzlich höchstens etwa 50 ms beim Gedächtnis-Abruf und bei der Konflikt-Abfrage, etwa 100 ms beim Abgleich gegen eine begrenzte Zahl öffentlicher Figuren und etwa 500 ms bei der Verlaufssuche, die der Nutzer selbst anstößt (jeweils am 95. Perzentil). Lokal gemessene Zeiten gelten mit einem Sicherheitsfaktor für den Betrieb; er ist eine Annahme.
- Wie viele Zeilen die Obergrenze zulässt, hängt an einer Messung, die nicht gemacht ist.
- Ob Vergleichsmessungen mit realen Mengen die Budgets einhalten, ist offen. Gesamtstand: [Grenzen je Schutzstufe](../reference/limits.md).

Weiter mit [Mitteilungen ohne Inhalt](content-free-notifications.md).

[^vec2text]: Text Embeddings Reveal (Almost) As Much As Text, EMNLP 2023, https://arxiv.org/abs/2310.06816
[^vec2text-repro]: Reproduktion der Vec2Text-Ergebnisse, arXiv 2507.07700, https://arxiv.org/pdf/2507.07700
[^dcpe]: IACR ePrint 2026/2941, https://eprint.iacr.org/2026/2941
[^ciphersweet-sec]: CipherSweet, Security Properties, https://ciphersweet.paragonie.com/security
