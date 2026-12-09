---
id: reference:costs
type: reference
title: "Was es kostet"
description: "Was jede Schutzstufe an Funktion, Betrieb und Aufwand kostet, als Tabelle mit Spalten Grundschutz und Tresor."
tags: [kosten, funktion, betrieb]
relations:
  - predicate: uses
    target: concept:protection-levels
  - predicate: uses
    target: concept:background-without-key
  - predicate: uses
    target: concept:search-in-application
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-09T13:33:19+01:00 }
---

# Was es kostet

Verschlüsselung ist nicht umsonst. Diese Seite sammelt, was jede [Schutzstufe](../glossary/protection-level.md) an Funktion, Betrieb und Aufwand kostet. Das Bundle ist ein Referenzentwurf, nicht erprobt und nicht unabhängig begutachtet: Alle Zahlen sind begründete Startwerte, nichts ist gemessen. Die Begriffe [Figur](../glossary/figure.md) und [Lauf](../glossary/run.md) stehen im Glossar; die Grenzen sammelt [Grenzen je Schutzstufe](limits.md).

Die Tabelle nennt je Funktion, was sich im [Grundschutz](../glossary/baseline-protection.md) und im [Tresor](../glossary/vault.md) ändert. „Unverändert“ heißt: Die Funktion arbeitet wie ohne Verschlüsselung, nur ein Stück langsamer.

## Kosten an Funktion

| Funktion | Grundschutz | Tresor |
|---|---|---|
| Gedächtnis, Titel, Zusammenfassung | unverändert | Verzögert: Sie entstehen, wenn der Nutzer die App öffnet, über einen Nachhol-Aufruf (bei sichtbarer App in Abständen, als Regel beschrieben), sonst beim nächsten Besuch. Die erste Antwort nach langer Abwesenheit kann ohne die neueste Zusammenfassung entstehen (siehe [Hintergrundarbeit ohne Schlüssel](../concepts/background-without-key.md)) |
| Nachricht der Figur, wenn der Nutzer weg war | unverändert | Erst nach dem Öffnen: Sie erscheint wenige Sekunden später (Startwert: wenige Sekunden bis zur ersten Textnachricht). Bis dahin zeigt der Chat einen Hinweis, dass eine Nachricht wartet, und das Eingabefeld ist gesperrt. |
| Suche in früheren Nachrichten | Mit Obergrenze: Die Suche lädt auch mit Zeitraum nur bis zu einer Grenze (Zeilen und Bytes, durch eine Messung festzulegen). Sehr alte Stellen in sehr langen Chats werden dann nicht gefunden. Der Wortstamm (zum Beispiel „Katzen“ findet „Katze“) muss in der Anwendung nachgebaut werden | Wie Grundschutz (auch der Rückfall: Nachrichten des laufenden Chats, die noch nicht im Suchindex stehen, werden direkt aus den rohen Nachrichten durchsucht) |
| Suche in eigenen Beiträgen | Rechnet in der Anwendung auf den entschlüsselten Beiträgen des einen Nutzers in der Anwendung. Die Rechenzeit ist nicht gemessen | wie Grundschutz |
| Verwaltung und Missbrauchsprüfung | Chat-Einsicht nur mit Freigabe, Protokoll und Alarm. Verwaltungsansichten, die Inhalte aus Spalten lesen, müssen über die Speicherschicht gehen | Die Verwaltung soll keine gespeicherten Inhalte sehen (Ausnahme: die Kopie an einer Meldung): Ansichten zeigen „Konto im Tresor“, Schreiben des Profils durch die Verwaltung wird abgelehnt. Menschliche Prüfprozesse, die Inhalte lesen müssen, können bei unlesbaren Daten nicht stattfinden; wie das rechtlich gelöst wird, ist offen |
| Fehlersuche | Die [Mitschriften](../glossary/model-trace.md) der Modellaufrufe werden nach dem Lauf gelöscht; wer sie behalten will, braucht einen Merker je Konto, den nur eine Freigabe mit Protokoll setzt und der nach einer Frist abläuft. Kosten und Schritte bleiben | Mitschriften werden immer gelöscht. Im Betrieb kann niemand nachlesen, was genau an das Modell ging (siehe [Mitschriften der Modellaufrufe löschen](../concepts/delete-model-traces.md)) |
| [Hintergrundläufe](../glossary/background-run.md) | Bei Ausfall des Schlüsseldienstes pausieren sie mit wachsendem Abstand und holen nach; nichts wird still verworfen | Laufen nur noch bei Anfragen des Nutzers. Wer nie wiederkommt, bei dem wird nichts nachgeholt und geplante Nachrichten verfallen |
| Bilder und Dateien | Kein lesbarer lokaler Spiegel: Ein Zwischenspeicher hält nur verschlüsselte Bytes, jede Anzeige entschlüsselt im Arbeitsspeicher und wird mit `no-store` ausgeliefert. Die Auslieferzeit ist nicht gemessen (siehe [Grenzen je Schutzstufe](limits.md)) | Wie Grundschutz, dazu je Anzeige das Öffnen des Nutzerschlüssels mit R; Verkleinerungen und Zwischenspeicher sind eingeschränkt (siehe [Briefkasten für spätere Ergebnisse](../concepts/mailbox.md)) |
| Ausfall des [Schlüsseldienstes](../glossary/key-service.md) | Überlast von Dienst oder Bremse wirkt wie ein Ausfall (kurze Zeitgrenze je Aufruf, begrenzte Verbindungen). Es soll nie Klartext geschrieben werden. Der Chat zeigt eine kurze Meldung statt einer Fehlerseite. Konten mit gemerktem Schlüssel laufen eine Weile weiter | Jedes Entsperren braucht den Schlüsseldienst, weil die Umschläge ruhend zusätzlich über ihn verschlüsselt liegen. Bei Ausfall steht „gesperrt“, nie eine leere Liste der Wege |
| Verlorenes Geheimnis | nicht betroffen | Ohne Passwort, [Passkey](../glossary/passkey.md) und [Wiederherstellungswörter](../glossary/recovery-words.md) bleibt das Konto nutzbar, der Verlauf ist leer. Das halten wir für das größte Risiko für Nutzer (eigene Einschätzung) |
| Sicherungen | Löschen per Schlüsselvernichtung wirkt in Sicherungen erst nach deren Ablauf (Größenordnung: einige Wochen, Begründung in [Schlüssel je Nutzer](../concepts/per-user-keys.md)) | Sicherungen aus der Zeit vor dem Einschalten enthalten den alten [Nutzerschlüssel](../glossary/user-key.md) und damit die alten Inhalte in alter Form, bis zu deren Ablauf (Größenordnung: einige Wochen, Begründung in [Schlüssel je Nutzer](../concepts/per-user-keys.md)). Neues ist so entworfen, dass es geschützt ist |
| Leistung | Entschlüsseln und Vergleichen in der Anwendung statt in SQL. Budgets (Startwerte): Gedächtnis-Abruf höchstens 50 ms zusätzlich, Verlaufssuche auf Abruf 500 ms | zusätzlich mindestens ein Aufruf an den Schlüsseldienst je Anfrage und, solange ein [Lauf](../glossary/run.md) läuft, ein weiterer bei jedem [Rückruf](../glossary/callback.md) (die Anwendung entpackt dann den [Umschlag](../glossary/envelope.md)); der Entsperrweg läuft auf dem Gerät (Argon2id); dazu je aktives Konto ein Umpacken bei jedem Wechsel von R (Größenordnung: je Frist in Tagen) und ein Nachweis mit Zähler beim Entsperren auf einem neuen Gerät |

Die Leistungsbudgets sind Startwerte, keine Ergebnisse; sie beruhen auf der Annahme, dass Nutzer eine kurze Wartezeit noch als sofort erleben. Der Sicherheitsfaktor für den Betrieb ist ebenfalls eine Annahme.

## Kosten an Betrieb

Diese Kosten entstehen durch den getrennten Schlüsseldienst und gelten ab dem [Grundschutz](../glossary/baseline-protection.md):

- **Ein zusätzlicher Server** mit eigenem Namen, Firewall, Grundeinrichtung und Überwachung. Ein Server heißt auch ein einzelner Ausfallpunkt, bis er neu aufgebaut ist.
- **Start-Reihenfolge:** erst der Schlüsseldienst, dann die Anwendungen. Die Anwendung prüft beim Start den Schlüsseldienst und meldet „nicht bereit“, wenn die Probe scheitert; sie startet trotzdem und zeigt dann die Meldung des Ausfallverhaltens, denn eine Startsperre machte den Ausfall des Dienstes zum Ausfall der ganzen Anwendung.
- **Sicherung und Wiederaufbau:** Sicherung in einem festen Takt und nach jeder neuen Schlüsselversion (auch nach einer automatischen Drehung), Rücklese-Probe, Objektsperre im Speicher. Der Neuaufbau ist skriptbar. Dazu eine Übung vor dem Start im Betrieb und danach regelmäßig (Regel ohne Zahl, Begründung in [Getrennter Schlüsseldienst](../concepts/key-service.md)); die Dauer ist nicht gemessen.
- **Alarme:** Schlüsseldienst nicht erreichbar, Massenabruf je Rolle, unbekannter Zugang, Einsicht ohne Freigabe, ablaufendes Zertifikat, ablaufender Zugang, Platte voll und eine fehlende Sicherung. Jeder Alarm wird einmal absichtlich ausgelöst. Die Schwellen sind Regeln: ein Vielfaches des gemessenen Normalbetriebs je Rolle, nach der Eingewöhnung nachzustellen. „Massenabruf löst Alarm aus“ ist Erkennung, kein Verhindern.
- **Nachverschlüsseln des Bestands:** in Schritten, wiederaufnehmbar, bei laufendem Betrieb. Sammelanfragen darf nur die Rolle Neuverschlüsselung stellen, und sie läuft nur in angekündigten Betreiberläufen, nie in einer Anfrage eines Nutzers und nie als Werkzeug der KI, weil ein Werkzeug mit Massen-Entschlüsselung eine neue Angriffsfläche wäre.
- **Wartungsfenster** von kurzer Dauer, wenn ein bestehender Bestand umgestellt wird, beim Umschalten auf den [Decknamen](../glossary/pseudonym.md), mit einer Sicherung vorher.
- **Eine klare Betriebsverantwortung:** Wer hält den Entsiegelungsschlüssel des Schlüsseldienstes, die Einrichtung, den Server und die Zugangsdaten? Eine einzelne Person ist ein Totalverlust-Risiko, wenn sie ausfällt; besser sind mindestens zwei Personen oder ein hinterlegter Notfallweg (siehe [Grenzen je Schutzstufe](limits.md)).
- **Stellen mit Totalverlust:** Der Entsiegelungsschlüssel und alle [Zweck-Schlüssel](../glossary/purpose-key.md) des Schlüsseldienstes sind nicht ersetzbar, besonders die Schlüssel für [Suchwert](../glossary/blind-index.md) und Deckname. Es braucht eine Wiederherstellung aus der verschlüsselten Sicherung des Schlüsseldienstes (nie durch einen Export aus dem laufenden Dienst), die geübt wird, dazu eine Kopie des Entsiegelungsschlüssels außerhalb des Servers.

Zusätzlich im [Tresor](../glossary/vault.md): Das Neuverschlüsseln des Bestands beim Einschalten (Datei für Datei, mit der Anfrage-Rolle) kostet Zeit (nicht gemessen). Prüfe, wie sich ein Neustart des KI-Dienstes auf laufende Läufe und die Fristen ihrer Fächer auswirkt.

## Kosten an Aufwand

Der Aufwand ist groß und nicht belegt geschätzt. Er fällt als Betriebs- und Entwicklungsaufwand an:

- Der [Grundschutz](../glossary/baseline-protection.md) greift in alle Stellen ein, die Inhalte lesen oder schreiben: in der Anwendung wie im KI-Dienst.
- Der [Tresor](../glossary/vault.md) kommt obendrauf. Er verlangt außerdem Eigenschaften des Grundschutzes: einen eigenen Fehlertyp „Konto gesperrt“ (siehe [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md)), eine austauschbare Schlüsselquelle, die Bindung des geöffneten Schlüssels je Art, wiederaufnehmbaren Schlüsselwechsel je Nutzer, „überspringen und nachholen“ je Konto (siehe [Hintergrundarbeit ohne Schlüssel](../concepts/background-without-key.md)), eine Art-Angabe am [Dateischlüssel](../glossary/file-key.md) und Speicherpfade und Adressen ohne Konto-Kennung, damit Protokolle und Zwischenspeicher kein Konto verraten.
- Jede Liste, die eine neue Tabelle kennen muss (Löschen, Aufbewahrung, Auskunft, Kopien für die Entwicklung, Prüfungen), ist eine Fehlerquelle.
- Format und Schlüsselhierarchie lassen sich nach dem Verschlüsseln des Bestands kaum noch ändern.

## Stand

- **Empfohlen:** Wäge diese Kosten vor der Einführung bewusst ab; der Entwurf hält sie für tragbar (eigene Einschätzung, nicht erprobt).
- **Typische übersehene Stellen:** Siehe [Arten von Fundstellen](key-reach-checklist.md#arten-von-fundstellen).
- **Ungeprüft oder offen:** Alle Obergrenzen und Budgets sind Startwerte, Alarm-Schwellen und Fristen eines Laufs sind Regeln. Dass Nutzer die Verzögerung hinnehmen, ist eine Annahme. Wie menschliche Prüfprozesse bei unlesbaren Daten rechtlich zu behandeln sind, ist offen.
