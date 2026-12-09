---
id: concept:background-without-key
type: concept
title: "Hintergrundarbeit ohne Schlüssel"
description: "Was ein Server tut, wenn der Nutzer weg ist und kein Schlüssel da ist: überspringen, merken, beim Zurückkommen nachholen."
tags: [hintergrund, tresor]
relations:
  - predicate: uses
    target: concept:key-per-request
  - predicate: uses
    target: concept:content-free-notifications
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T14:18:51+01:00 }
---

# Hintergrundarbeit ohne Schlüssel

## Worum es geht

Eine Chat-Anwendung mit [Figuren](../glossary/figure.md) tut vieles, wenn niemand zuschaut: Sie fasst Gespräche zusammen, baut ein Gedächtnis auf und lässt eine Figur von sich aus schreiben. Solche [Hintergrundläufe](../glossary/background-run.md) starten nicht durch eine Anfrage des Nutzers. Ein Konto mit [Tresor](../glossary/vault.md) darf aber nur dann gelesen werden, wenn der [Anfrage-Schlüssel](../glossary/request-key.md) R in einer Anfrage mitkommt, siehe [Schlüssel nur während einer Anfrage oder eines Laufs](key-per-request.md). Ein Hintergrundlauf (ein [Lauf](../glossary/run.md), den nicht der Nutzer auslöst) hat deshalb für ein solches Konto nie einen Schlüssel.

Im [Grundschutz](../glossary/baseline-protection.md) soll sich das Problem nicht stellen: Dort soll der [Schlüsseldienst](../glossary/key-service.md) die Verpackung öffnen, auch nachts. Ob Hintergrundläufe das ohne anwesenden Nutzer dürfen, ist eine Annahme zur rechtlichen und vertraglichen Zulässigkeit, nicht zur Technik (siehe [Grenzen je Schutzstufe](../reference/limits.md)). Dieser Knoten gilt nur für die Stufe Tresor.

## Wie es funktioniert

Der Entwurf folgt vier Regeln.

1. **Überspringen, ohne zu zählen.** Was Inhalte braucht, überspringt das Konto mit dem Zustand „Konto gesperrt“. Dieser Zustand verbraucht keinen Wiederholungsversuch. Sonst würde eine Aufgabe nach ein paar Nächten als endgültig gescheitert gelten, nur weil der Nutzer im Urlaub war.
2. **Merken.** Der Lauf legt nur ab, dass etwas offen ist, nicht was. Ein Vermerk wie „Zusammenfassung für Chat X offen“ ist kein Inhalt.
3. **Nachholen beim Zurückkommen.** Öffnet der Nutzer die App, schickt sie einen Nachhol-Aufruf mit R. Danach wiederholt sie ihn in Abständen, aber nur, solange die App sichtbar ist und etwas offen ist; meldet der Aufruf „nichts offen“, hört das Wiederholen auf. Der Abstand ist eine Regel: länger als die Dauer eines Aufrufs, kurz genug, dass der Nutzer Ergebnisse bald sieht; eingestellt wird er an der gemessenen Dauer der Aufrufe. Der Aufruf ist gedeckelt: je Konto höchstens ein Aufruf zugleich, eine begrenzte Arbeitszeit je Aufruf, deutlich kürzer als ein Lauf, und eine Obergrenze für gleichzeitige Aufrufe über alle Konten. Er meldet zurück, was fertig ist und was offen bleibt; der nächste Aufruf macht weiter.
4. **Reihenfolge.** Zuerst eine offene Neuverschlüsselung des Bestands (nach dem Einschalten des Tresors; ob sie offen ist, ergibt sich aus den Zeilen selbst und nicht aus einem Merker; geschrieben wird mit der Schlüsselversion, die beim Öffnen galt), dann die Prüfung und Reparatur des [Briefkastens](../glossary/mailbox.md): Reparatur, falls die [Marke](../glossary/mark.md) ungültig ist oder der gespeicherte öffentliche Schlüssel nicht zum privaten passt ([Briefkasten für spätere Ergebnisse](mailbox.md)), dann der Chat, zu dem eine Mitteilung hinausging, dann übrige Chats mit wartender Nachricht (höchstens drei zugleich, Startwert; die ältesten zuerst), dann Gedächtnis und Suchindex über den Verlauf, zuletzt übrige Arbeit, auf die der Nutzer nicht wartet. Der Nutzer sieht so zuerst das, worauf er wartet.

Der Nachhol-Aufruf ersetzt bewusst Arbeit, die der Server nach dem Senden der Antwort weiterlaufen ließe. Das hätte einen Arbeitsprozess lange belegt und den Schlüssel länger im Speicher gehalten, als die Anfrage dauert.

### Die Figur meldet sich ohne Inhalt

Eine Figur soll sich auch melden, wenn der Nutzer weg ist. Dafür wird getrennt, was der Server darf und was nicht:

- **Zeitpunkt nur nach Regeln.** Wann sich die Figur meldet, bestimmen Abstände, Obergrenzen, Pausen und Stoppmerker. Das braucht keinen Modellaufruf und keinen Gesprächsinhalt.
- **Mitteilung ohne Text.** Der Nutzer erhält nur einen festen Hinweis, siehe [Mitteilungen ohne Inhalt](content-free-notifications.md). Der geplante Beitrag der Figur gilt danach als „gemeldet“.
- **Nachricht entsteht beim Öffnen.** Erst wenn der Nutzer mit Schlüssel zurückkommt, ruft die Anwendung das Modell auf. Ein Aufruf je Chat liefert so viele Nachrichten, wie Mitteilungen hinausgingen, höchstens drei in einem Aufruf (Startwert, weil ein Aufruf kurz bleiben muss). Sie tragen die Zeitpunkte der Mitteilungen, damit der Verlauf stimmig bleibt.
- **Anzeige des Wartens.** Die Chatliste zeigt „neue Nachricht, wartet“, im Chat steht „schreibt …“. Das Eingabefeld bleibt gesperrt, bis die Nachrichten da sind, damit nichts rückdatiert vor eine neue Nutzernachricht rutscht.
- **Kein Zustand bleibt hängen.** Scheitert das Nachliefern (kurze Zeitgrenze, Startwert ohne Zahl), versucht der Client es einmal neu. Danach verfällt der Wartezustand, die Pläne gelten als verfallen, und der Chat ist normal nutzbar. Öffnet der Nutzer nie, verfallen Pläne nach einem Horizont (Empfehlung: eine Woche, weil eine Wiederansprache nach längerer Abwesenheit nicht mehr zur Lage passt).
- **Prüfungen vor dem Nachliefern.** Die Regeln der Anwendung (Sperren, Begrenzungen, Schutzprüfung der Nachricht) werden erneut geprüft, bevor eine Nachricht ausgeliefert wird. Eine gelöschte oder blockierte Figur lässt den Plan verfallen.

Eine Folge für das Verhalten der Figur: Das Urteil des Modells „an diesem Tag lieber nicht melden“ entfällt, weil der Server es ohne Inhalt nicht fällen kann. Die Figur meldet sich im Tresor etwas regelmäßiger, auch wenn der Nutzer Abwesenheit angekündigt hat.

## Was es nicht leistet

- Es schützt nichts, was der Nutzer selbst freigibt: Während des Nachholens und der Läufe, die er anstößt, ist R im Speicher, siehe [Lesefenster](../glossary/read-window.md).
- Das Gedächtnis, Titel und Zusammenfassungen werden später fertig. Wer die App lange nicht öffnet, hat lange keine neuen Zusammenfassungen.
- Die Nachricht der Figur erscheint erst Sekunden nach dem Öffnen, nicht schon bei der Mitteilung. Wie lange das dauert, ist nicht gemessen.
- Zeitpunkt und Häufigkeit der Mitteilungen bleiben Metadaten und sind für Betreiber und Push-Dienst sichtbar.

Kosten und Vergleich mit dem Grundschutz: [Was es kostet](../reference/costs.md).

## Stand

**Empfohlen:**

- Hintergrundläufe haben für Tresor-Konten nie einen Schlüssel und überspringen sie, ohne Versuche zu verbrauchen; die Hintergrund-Rolle des Schlüsseldienstes hat auf die Umschläge des Tresors kein Recht.
- Nachholen über einen gedeckelten Aufruf mit R beim Öffnen und in Abständen, solange etwas offen ist, mit fester Reihenfolge.
- Die Figur bestimmt den Zeitpunkt nach Regeln, weil sich der Zeitpunkt einer Wiederansprache oft ohne Gesprächsinhalt bestimmen lässt und nur der Anlass den Verlauf liest; die Nachricht entsteht erst beim Öffnen, bis zu drei je Aufruf.
- Das Modellurteil „nicht melden“ entfällt für Tresor-Konten.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Wartungs- und Reparaturroutinen“ und „Folge- und Wiederholungsläufe“.

**Ungeprüft oder offen:**

- Alle Werte (Abstände zwischen Nachhol-Aufrufen, Arbeitszeit je Aufruf, drei Nachrichten, Zeitgrenze beim Nachliefern) sind Startwerte oder Regeln; gemessen ist nichts.
- Arbeit, auf die der Nutzer nicht wartet, darf verzögert erscheinen; die Verzögerung ist eine Regel des Entwurfs, nicht gemessen.
- Ob Hintergrundläufe im Grundschutz [Nutzerschlüssel](../glossary/user-key.md) ohne anwesenden Nutzer abrufen dürfen, ist nicht belegt.
- Miss vor dem Einsatz, wie lange es von der Mitteilung bis zur fertigen Nachricht dauert; das ist nicht gemessen.
- Die Obergrenze gleichzeitiger Nachhol-Aufrufe über alle Konten ist offen.
- Gesamtstand: [Grenzen je Schutzstufe](../reference/limits.md).

Weiter mit [Deckname zwischen zwei Systemen](pseudonym.md).
