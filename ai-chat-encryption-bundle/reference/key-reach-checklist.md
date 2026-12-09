---
id: reference:key-reach-checklist
type: reference
title: "Prüfliste: jeden Leser gegen den Schlüssel prüfen"
description: "Arbeitsblatt, 13 allgemeine Prüfpunkte und typische Arten von Fundstellen, um jede Stelle im eigenen System zu finden, die Nutzerinhalte liest, ohne den Schlüssel zu haben."
tags: [prüfliste, methode, fundstellen]
relations:
  - predicate: uses
    target: concept:key-per-request
  - predicate: uses
    target: concept:background-without-key
  - predicate: uses
    target: reference:limits
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-09T13:33:19+01:00 }
---

# Prüfliste: jeden Leser gegen den Schlüssel prüfen

Diese Liste ist die wichtigste Methode des Bundles, und du kannst sie ohne Kenntnis eines bestimmten Systems nutzen. Ein Verschlüsselungsplan bricht selten am Kernverfahren, sondern an der Stelle, die der Plan vergessen hat (Erfahrungsregel, nicht belegt): ein Hintergrundlauf, eine Verwaltungsansicht, ein Werkzeug der KI, ein Zwischenspeicher. Jede dieser Stellen ist ein „Leser“, der Nutzerinhalte liest oder schreibt. Hat ein Leser keinen Schlüsselweg, passiert eines von zwei Dingen: Die Funktion bricht still, oder sie arbeitet mit Klartext weiter und das Ziel der Verschlüsselung gilt nicht mehr.

Die Liste richtet sich an Entwickler und Prüfer, die ein eigenes System planen oder prüfen. Der Aufwand wächst mit der Zahl der Werkzeuge, [Läufe](../glossary/run.md) und Ansichten.

Das Bundle ist ein Referenzentwurf, nicht erprobt und kein Sicherheitsversprechen. Die Liste ist ein Werkzeug zum Suchen, kein Beweis: Sie hilft, Lücken zu finden, aber sie kann nicht zeigen, dass keine mehr übrig ist (siehe [Grenzen je Schutzstufe](limits.md)).

## Begriffe in dieser Liste

- **Figur:** siehe [Figur](../glossary/figure.md), der KI-Gesprächspartner im Chat.
- **Lauf:** siehe [Lauf](../glossary/run.md), ein Arbeitsgang des KI-Dienstes.
- **Rückruf:** siehe [Rückruf](../glossary/callback.md), eine Anfrage des KI-Dienstes an die Anwendung.
- **Leser:** jede Stelle, die Nutzerinhalte liest, schreibt oder filtert.

## So führst du die Prüfung durch

1. **Lege ein Arbeitsblatt an.** Eine Tabelle mit den Spalten: Leser, Art (Werkzeug der KI, Hintergrundlauf, Verwaltungsansicht, Betriebsweg, Hilfsdienst), liest welche Daten, [Schutzstufe](../glossary/protection-level.md), Schlüssel da (ja, nein, teils), wer sieht Klartext (auch Dritte), Plan bei „nein“, wer holt nach, Beleg (Datei und Zeile). Ein durchgerechnetes Beispiel steht unten.
2. **Fülle sie aus den Quellen deines Systems:** Routen- und Befehlsliste, Zeitpläne, Warteschlangen und Worker, Werkzeugliste der KI, Verwaltungsansichten, Skripte für Sicherung, Export, Löschen und Auskunft, Spaltenliste der Datenbank und die Abfragen, die darauf filtern.
3. **Gehe die 13 Prüfpunkte unten je Leser durch** und trage das Ergebnis ein. Die Arten von Fundstellen helfen, Leser zu finden, an die man beim Sammeln nicht denkt.
4. **Ein Leser ist erledigt,** wenn der Schlüsselweg belegt ist, oder wenn bei „nein“ steht, was bei „gesperrt“ geschieht und wer nachholt. Ein Punkt ohne Beleg bleibt offen.
5. **Wiederhole die Prüfung bei jeder Änderung.** Jedes neue Werkzeug, jeder neue Hintergrundlauf und jede neue Ansicht ist ein neuer Leser.

## Methode

1. **Alle Leser sammeln.** Gehe jedes eingebaute Werkzeug der KI durch, jeden [Hintergrundlauf](../glossary/background-run.md), jede Verwaltungsansicht (auch Schreibwege und Randfelder) und jeden Betriebsweg wie Sicherung, Export, Löschen, Auskunft und Konten-Zusammenführung.
2. **Dieselbe Frage je Stelle stellen:** Hat sie in der Anfrage oder im Lauf den Schlüssel? Wenn nein: Was passiert bei „gesperrt“? Steht die Stelle im Plan?
3. **Zwei unabhängige Prüfläufe.** Zwei Prüfende (oder Modelle) lesen getrennt, einmal von den Werkzeugen und Läufen her, einmal von allen Stellen her, die Nutzerinhalte ohne Anfrage des Nutzers anfassen. Dasselbe Ergebnis aus zwei Richtungen gibt mehr Vertrauen als eines aus einer.
4. **Befunde gegenprüfen.** Wer die Prüfung auswertet, liest jede gemeldete Stelle selbst im Code nach. Einige Funde sind falsch oder schon gedeckt. Was die Auswertung selbst gelesen hat, gilt als **gegengeprüft**, sonst als **gemeldet**.
5. **Status je Befund trennen** und im Plan festhalten.

## Die 13 Prüfpunkte

Jeder Punkt ist eine Frage an dein eigenes System. Daneben steht, was gut aussieht.

1. **Wo hält dein System Stellen, die ohne Schlüssel arbeiten?** Gut: Für jede Stelle steht, was bei „gesperrt“ geschieht (überspringen, ohne einen Versuch zu verbrauchen, merken, nachholen) und wer wann nachholt.
2. **Mit welchem Schlüssel ist jede Spalte und Datei verschlüsselt, und wer kann ihn öffnen?** Gut: Zu jeder „verschlüsselten“ Stelle steht der Schlüsselbesitzer, passend zum Ziel der jeweiligen [Schutzstufe](../glossary/protection-level.md).
3. **Wo liegen Kopien desselben Inhalts, und wo Kopien des Schlüssels selbst?** Mitschriften, Zwischenspeicher, Puffer für Antwortteile, Ausgangsfach, Protokolle, Fehlertexte, Nebenspalten, Dateinamen, lokale Spiegel, Browser-Speicher, Aufträge in Warteschlangen; ebenso jede Stelle, an der ein Schlüssel, der [Anfrage-Schlüssel](../glossary/request-key.md) R, ein [Teilschlüssel](../glossary/sub-key.md) oder ein [Umschlag](../glossary/envelope.md) landen kann (Proxy-Protokoll, Überwachung, Fehlerseite, Kopfzeilen, die eine Zwischenstelle mitschreibt). Gut: Jede Kopie hat eine Löschregel oder ist verschlüsselt, und ein bekannter Testschlüssel, der durch einen vollen Durchlauf geschickt wird, taucht bei der Suche in allen Protokollen und Ablagen nirgends auf.
4. **Wo filtern, suchen oder verknüpfen Abfragen auf Klartextspalten?** Und umgekehrt: Welche Spalten müssen lesbar bleiben, weil eine Abfrage darauf filtert? Gut: Beide Listen sind vollständig und aus Abfragen abgeleitet, nicht nur aus Spalten.
5. **Wo lebt eine Funktion von einem verzögerten Index oder Hintergrundaufbau?** Gut: Es gibt einen Rückfall auf die rohen Daten im Lauf.
6. **Wer alles startet Läufe?** Nicht nur der Haupteinstieg, auch Folgeläufe, Wiederaufnahme, Moduswechsel, Delegation an andere Läufe, Wiederholung und Reparatur. Gut: Alle Erzeuger sind aufgezählt und bekommen den Schlüssel.
7. **Wo gibt es „kein zweiter Versuch“?** Gut: Kein Ereignis mit Einmal-Semantik läuft ohne Schlüssel und verpufft dabei.
8. **Was passiert bei Konten-Zusammenführung, Import, Migration, Löschen, Aufbewahrung und Auskunft im Zustand „Schlüssel nicht da“?** Gut: Jeder dieser Wege ist durchgespielt.
9. **Welche Verwaltungswege zeigen oder ändern Nutzerinhalt?** Auch Schreibwege und Randfelder. Gut: Die Liste kommt aus der Routenliste, nicht aus dem Gedächtnis.
10. **Welche menschlichen Prozesse setzen Lesen voraus?** Missbrauchsprüfung, Support, Meldungen, Anfragen von Behörden. Gut: Jeder Prozess ist als „ein Mensch liest“ inventarisiert, mit Antwort für den Fall „nicht lesbar“.
11. **Hat jeder Satz des Zielbilds eine Entsprechung im Umsetzungsplan?** Gut: Jeder Satz verweist auf eine Aufgabe.
12. **Hat eine zweite, unabhängige Sicht (andere Person oder anderes Modell) den Code gegen den Plan gelesen?** Gut: Ja, und die Befunde sind gegengeprüft, nicht blind übernommen.
13. **Ist jeder Befund als gegengeprüft oder gemeldet gekennzeichnet?** Gut: Der Status steht beim Befund und im Plan.

## Arten von Fundstellen

Diese Arten von Stellen werden bei Verschlüsselungsplänen erfahrungsgemäß übersehen (Erfahrungsregel, nicht belegt, kein Zähler für Funde). Zu jeder Art stehen zwei Sätze: warum man sie übersieht und wie man sie schließt.

- **Sicherungen, Abzüge und Entwicklungskopien.** Sie entstehen außerhalb der Anwendung, stehen in keiner Spaltenliste und enthalten doch den ganzen Bestand. Für jede Kopie werden Schlüsselweg und Aufbewahrungsdauer aufgeschrieben, und Entwicklungskopien enthalten nur verfremdete Daten.
- **Protokolle, Spuren und Fehlerberichte.** Bibliotheken und vorgeschaltete Dienste schreiben sie, nicht der eigene Code, und manche Standardwerte erfassen Inhalte. Die Erfassung von Inhalten wird je Werkzeug ausdrücklich abgeschaltet oder maskiert und mit einem Test auf bekannten Klartext geprüft (siehe [Mitschriften der Modellaufrufe löschen](../concepts/delete-model-traces.md)). Das gilt auch für das neue R beim Wechsel von R und für den [Nachweiswert](../glossary/proof-value.md) beim Entsperren: Beide gehen im Rumpf mit und stehen in keinem Protokoll.
- **Zwischenspeicher und Puffer.** Sie gelten als flüchtig und stehen deshalb in keiner Bestandsliste; ihre Frist wählt selten jemand bewusst. Jeder Puffer bekommt eine Frist, die nicht länger ist als der Vorgang, der ihn braucht, und Antworten mit Inhalt sind nicht zwischenspeicherbar.
- **Warteschlangen und Ausgangsfächer.** Aufträge tragen Daten mit, und viele Warteschlangen schreiben auf Platte. Ein Schlüssel kommt nie in einen Auftrag; er liegt in einem flüchtigen Fach, und der Auftrag trägt höchstens einen verpackten Verweis (siehe [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md)).
- **Suchindizes und abgeleitete Daten.** Wer Texte indiziert oder Stichwörter und [Embeddings](../glossary/embedding.md) ablegt, erzeugt eine zweite Kopie, die niemand mehr als Inhalt ansieht. Der Index wird mit verschlüsselt oder in der Anwendung berechnet (siehe [Suche und Vektorvergleich in der Anwendung](../concepts/search-in-application.md)).
- **Wartungs- und Reparaturroutinen.** Sie laufen nachts und ohne Nutzer, und beim Planen einer Funktion denkt niemand an sie. Jede Routine wird im Zustand „gesperrt“ durchgespielt: überspringen, ohne Versuche zu verbrauchen, und festlegen, wer nachholt (siehe [Hintergrundarbeit ohne Schlüssel](../concepts/background-without-key.md)).
- **Folge- und Wiederholungsläufe.** Ein Vorgang kann weitere Läufe an Stellen starten, die man beim Planen nicht als Start zählt, etwa bei Wiederholung, Fortsetzung oder Aufteilung. Alle Erzeuger werden im Code aufgezählt, und jeder Folgelauf bekommt den Schlüssel eigens.
- **Rückruf-Wege.** Sie liegen zwischen zwei Diensten, keiner fühlt sich zuständig, und Kennungen oder Umschläge reisen in Metadaten mit, die in Protokolle gelangen können. Jeder [Rückruf](../glossary/callback.md) wird als eigener Leser geführt, und Umschläge stehen nie in Metadaten.
- **Dateien und Medien.** Ablage, Vorschaubilder, Dateinamen, lokale Zwischenspeicher und Kopien beim Dienstleister gelten als bloßer Anhang. Die [Dateischlüssel](../glossary/file-key.md) werden getrennt geführt, Dateinamen als Inhalt behandelt, ein lokaler Zwischenspeicher hält nur verschlüsselte Bytes (entschlüsselt wird je Anfrage im Arbeitsspeicher; eine Löschfrist allein reicht nicht, weil der Speicher bis dahin genau die zuletzt genutzten Dateien ohne Umweg über den Schlüsseldienst lesbar hält), und Kopien beim Dienstleister werden nach dem Abholen gelöscht (siehe [Briefkasten für spätere Ergebnisse](../concepts/mailbox.md)).
- **Verwaltungs- und Support-Zugriffe.** Sie entstehen für Ausnahmefälle und stehen in keiner Liste der Nutzerwege. Sie werden aus der Routenliste abgeleitet, nicht aus der Menüführung, und enthalten auch alle Schreibwege.
- **Benachrichtigungen.** Der Text läuft über Dienste Dritter und wird aus Bequemlichkeit mit Inhalt gefüllt. Texte sind fest und inhaltsfrei (siehe [Mitteilungen ohne Inhalt](../concepts/content-free-notifications.md)).
- **Export, Import und Auskunft.** Diese Wege laufen selten und entstehen getrennt vom Alltag, deshalb fehlt ihnen oft der Fall „Schlüssel nicht da“. Jeder dieser Wege wird in diesem Zustand durchgespielt und bei Bedarf auf den Moment gelegt, in dem der Nutzer anwesend ist.
- **Schlüssel in Konfiguration und Umgebung.** Hauptschlüssel und Zugangsdaten stehen aus Bequemlichkeit in Umgebungsvariablen oder Konfigurationsdateien, wo sie jeder liest, der den Server liest, und sich schwer wechseln lassen. Schlüssel kommen aus einem Dienst, den die Datenbank nicht erreicht, und ein Wechsel ist vorgesehen (siehe [Getrennter Schlüsseldienst](../concepts/key-service.md)). Der Zugang für den Notfall, mit dem sich der Zugang der Anwendung sperren lässt, liegt nicht auf dem Anwendungsserver.
- **Vorhandene Verschlüsselung mit falschem Schlüssel.** Ein Feld gilt als „schon verschlüsselt“, obwohl der Schlüssel ein gemeinsamer ist oder der Betreiber ihn öffnen kann, und dann hakt niemand es mehr nach. Zu jeder verschlüsselten Stelle steht, wer den Schlüssel öffnen kann, passend zum Ziel der Schutzstufe.
- **Speicher auf dem Gerät.** Sitzungsspeicher, lokaler Speicher und Objekt-Adressen im Browser gelten als Sache des Nutzers und stehen in keiner Serverliste. Inhalte werden dort nicht dauerhaft abgelegt, und Sperren und Abmelden leeren alles (siehe [Sperren nur auf dem Gerät](../concepts/device-lock.md)).
- **Kennungen, die Dienste verbinden.** Eine Konto-Kennung dient praktisch als Schlüssel in Tabellen, Zählern und Zwischenspeichern beider Dienste und wird deshalb nicht als Personenbezug gesehen. Alle Stellen werden gesucht und auf einen Ersatzwert umgestellt (siehe [Deckname zwischen zwei Systemen](../concepts/pseudonym.md)).
- **Dienste von Dritten.** Zahlungs-, Mail- und Bilddienste bekommen Kennungen und Texte als Nebenfelder, die niemand als Inhalt ansieht. Für jede Schnittstelle nach außen gibt es eine Liste der übergebenen Felder, und alles, was nicht nötig ist, bleibt weg.
- **Daten in einem zweiten Dienst.** Löschen, Neuanfang und Schlüsselwechsel laufen im einen Dienst und lassen im anderen Daten liegen, der den Vorgang nicht sieht. Jeder dieser Vorgänge wird für beide Dienste durchgespielt, einschließlich der Sicherungen.
- **Werte neben dem Nutzerschlüssel.** Suchwerte, Ersatzkennungen und Metadaten gelten als „schon geschützt“ und fehlen deshalb in der Löschroutine, obwohl die Vernichtung des [Nutzerschlüssels](../glossary/user-key.md) sie nicht erreicht. Für jede Spalte steht, unter welchem Schlüssel sie liegt, und alles außerhalb des Nutzerschlüssels wird beim Löschen eines Kontos gewöhnlich gelöscht (siehe [Schlüssel je Nutzer und Umschläge](../concepts/per-user-keys.md)).
- **Abbilder des Schlüsselservers.** Abbilder der ganzen Maschine und Snapshots beim Hoster entstehen per Voreinstellung oder Klick und zählen nicht als Sicherung des Schlüsseldienstes. Für den Schlüsselserver sind sie abgeschaltet, sobald der Entsiegelungsschlüssel auf ihm liegt (siehe [Getrennter Schlüsseldienst](../concepts/key-service.md)).

## Arbeitsblatt: ein durchgerechnetes Beispiel

Das Beispiel ist erfunden und zeigt nur, wie man das Arbeitsblatt füllt. Das System ist eine Notiz-App mit Sprachassistent. Im [Tresor](../glossary/vault.md) hat sie nur dann Schlüssel, wenn der Nutzer gerade etwas tut; im [Grundschutz](../glossary/baseline-protection.md) öffnet der [Schlüsseldienst](../glossary/key-service.md) die Verpackung.

| Leser | Art | liest welche Daten | Schutzstufe | Schlüssel da | wer sieht Klartext | Plan bei „nein“ | wer holt nach | Beleg |
|---|---|---|---|---|---|---|---|---|
| Vorlesen einer Notiz | Werkzeug der KI | Notiztext | Tresor | ja, in der Anfrage | die Anwendung und der Modellanbieter, nur während der Anfrage | nicht nötig | nicht nötig | Werkzeugliste, Eintrag 4 |
| Wochenrückblick per Zeitplan | Hintergrundlauf | alle Notizen der Woche | Tresor | nein | niemand | überspringen, ohne Versuch zu verbrauchen, Vermerk „offen“ | Nachhol-Aufruf beim nächsten Öffnen | Zeitplan, Zeile 12 |
| Wochenrückblick per Zeitplan | Hintergrundlauf | alle Notizen der Woche | Grundschutz | ja, über den Schlüsseldienst | die Anwendung und der Modellanbieter | nicht nötig | nicht nötig | Zeitplan, Zeile 12 |
| Export als PDF | Betriebsweg | gewählte Notizen | Tresor | teils: nur, wenn der Nutzer ihn selbst auslöst | die Anwendung während des Exports | Export startet nur aus der geöffneten App | der Nutzer | Befehlsliste, Eintrag „export“ |
| Spracherkennung beim Hochladen | Hilfsdienst eines Dritten | Aufnahme des Nutzers | Tresor | ja, in der Anfrage | der Dritte sieht die Aufnahme, bewusst und mit Hinweis in der Oberfläche | Aufnahme wird nach der Erkennung gelöscht | nicht nötig | Hilfsdienst-Liste, Zeile 2 |
| Kalender-Abgleich | Hilfsdienst eines Dritten | Titel von Terminen | Tresor | nein | niemand, weil keine Titel gesendet werden | nur Zeitpunkte abgleichen, Titel nicht senden | niemand; Funktion für Tresor-Konten eingeschränkt, in der Oberfläche genannt | Abgleich-Modul, Zeile 40 |
| Erinnerungs-Mitteilung | Hintergrundlauf mit Push | Fälligkeitsdatum, kein Text | Tresor | nicht nötig | der Push-Dienst sieht Zeit und Empfänger, keinen Text | fester Text ohne Inhalt | nicht nötig | Mitteilungsvorlage, Zeile 7 |
| Teilen-Link für eine Notiz | Betriebsweg | eine Notiz, auf Wunsch des Nutzers im Klartext für Dritte | Tresor | ja, in der Anfrage | jeder mit dem Link, bewusst | bewusste Ausnahme, Hinweis vor dem Teilen | nicht nötig | Routenliste, Eintrag „share“ |
| Notizen eines Kontos in der Verwaltung | Verwaltungsansicht | Notiztexte | Grundschutz | ja, über den Schlüsseldienst (Rolle Verwaltung) | die Verwaltung, nur mit Freigabe und Protokoll | nicht nötig | nicht nötig | Routenliste, Eintrag „admin/notes“ |
| Fehlerbericht an die Überwachung | Betriebsweg | Fehlertexte, die Notizausschnitte enthalten können | Tresor | nein (der Fehler entsteht in einer Anfrage, die Meldung geht später hinaus) | der Überwachungsdienst eines Dritten | Texte vor dem Senden kürzen und von Inhalten befreien | niemand | Fehlerbehandlung, Zeile 18 |

So liest man die Tabelle: „Ja“ und „nicht nötig“ brauchen nur den Beleg. Jede Zeile mit „nein“ braucht eine Antwort in „Plan bei nein“ und „wer holt nach“. Die Spalte „wer sieht Klartext“ gilt auch bei „ja“: Im Grundschutz ist der Schlüssel fast immer da, deshalb zählt dort, wo außerhalb der verschlüsselten Spalten Klartext entsteht und wer ihn sieht, auch ein Dritter. Die letzte Zeile zeigt, dass ein Leser auch ein Betriebsweg sein kann, der Inhalte nur nebenbei mitträgt.

## Die Lehre

- Lücken liegen erfahrungsgemäß an Nebenwegen: Hintergrundarbeit, Zwischenablagen, Verwaltungsansichten, Spaltenlisten, menschliche Prozesse (Erfahrungsregel, nicht belegt).
- „Verschlüsselt“ ist erst eine Antwort, wenn dabei steht, mit welchem Schlüssel.
- „Überspringen“ ist erst eine Lösung, wenn dabei steht, wer nachholt.
- Ein Inventar aus Spalten findet keine Abfragen, und ein Inventar aus Hauptansichten findet keine Randfelder. Beide Sichten sind nötig.
- Eine zweite, unabhängige Sicht findet Stellen, die dem Planer entgehen; ihre Funde brauchen trotzdem eine Gegenprüfung im Code.

## Stand

**Empfohlen:**

- Die Methode, die 13 Prüfpunkte und die Arten von Fundstellen sind im Entwurf als Teil des Vorgehens empfohlen.

**Typische übersehene Stellen:**

- Siehe den Abschnitt „Arten von Fundstellen“. Er ist als allgemeine Lehre gemeint.

**Ungeprüft oder offen:**

- Die Liste ist nicht vollständig; es gibt sehr wahrscheinlich weitere Arten von Fundstellen.
- Wie lange die Prüfung für ein anderes System dauert, ist nicht gemessen.
