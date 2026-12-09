---
id: decision:brake-choice
type: decision
title: "Wie Massenabrufe bremsen?"
description: "Was einen Eindringling auf dem Anwendungsserver beim Abrufen vieler Nutzerschlüssel aufhält: nur die Ratenbegrenzung des Dienstes, eine automatische Sperre, eine Bremse nach Konten, ein Vermittler mit eigenem Zugang oder zwei unabhängige Nachweise."
tags: [entscheidung, schluesseldienst, bremse]
relations:
  - predicate: constrains
    target: concept:account-brake
  - predicate: constrains
    target: concept:key-service
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-09T13:33:19+01:00 }
sources:
  - id: openbao-quotas-concept
    resource: https://openbao.org/docs/concepts/resource-quotas/
    title: "OpenBao, Resource quotas"
  - id: openbao-policies-concept
    resource: https://openbao.org/docs/concepts/policies/
    title: "OpenBao, Policies"
  - id: google-cse-reference
    resource: https://developers.google.com/workspace/cse/reference
    title: "Google Workspace, Client-side encryption, Referenz der Schlüsseldienst-Schnittstelle"
---

# Wie Massenabrufe bremsen?

## Kontext

Im [Grundschutz](../glossary/baseline-protection.md) kann ein Eindringling auf dem Anwendungsserver den [Schlüsseldienst](../glossary/key-service.md) aufrufen wie die Anwendung (siehe [Getrennter Schlüsseldienst](../concepts/key-service.md)). Verhindern lässt sich das dort nicht. Offen ist nur, wie schnell er an wie viele [Nutzerschlüssel](../glossary/user-key.md) kommt, ob es auffällt und was geschieht, wenn auf die Meldung niemand sofort reagiert. Die Mechanik der empfohlenen Bremse steht in [Bremse nach Konten vor dem Schlüsseldienst](../concepts/account-brake.md).

## Optionen

### Option 1: Nur Ratenbegrenzung des Dienstes und Alarm

Der Dienst begrenzt die Anfragen je Pfad und Quell-Adresse.[^openbao-quotas-concept] Ein Alarm zählt die verschiedenen Konten je Rolle und meldet.

- **Bringt:** kein eigener Code; der Bestand fließt nicht in einem Zug ab.
- **Kostet:** Die Grenze zählt Anfragen, nicht Konten, und muss über der Spitze des echten Betriebs liegen. Reagiert auf den Alarm niemand, läuft der Abruf in diesem Tempo weiter.

### Option 2: Automatische Sperre

Zusätzlich zu Option 1 sperrt der Zähler des Alarms bei einer zweiten, höheren Schwelle den betroffenen Zugang von selbst. Bei OpenBao ginge das über die Regel des Zugangs, deren geänderter Inhalt beim nächsten Aufruf gilt.[^openbao-policies-concept]

- **Bringt:** Der Abruf endet auch, wenn niemand reagiert; es braucht nichts im Weg der Anfragen.
- **Kostet:** ein harter Schnitt. Die Anwendung kann für kein Konto mehr einen Schlüssel holen, bis ein Mensch die Sperre aufhebt; ein Fehlalarm ist ein Ausfall. Der Zähler reagiert mit Verzögerung und braucht ein Recht, Regeln zu ändern.

### Option 3: Bremse nach Konten

Eine durchreichende Schicht vor dem Dienst zählt je Zugang verschiedene Konten, verzögert neue Konten über einem [Konten-Budget](../glossary/account-budget.md) und lässt bekannte durch.

- **Bringt:** Die Grenze sitzt an der richtigen Größe (Konten). Konten, die der Zugang schon kennt, gehen ungebremst durch; für neue Konten gibt es statt eines harten Schnitts eine Wartezeit. Sie deckelt das Tempo sofort, auch wenn niemand reagiert; beenden kann den Abruf nur ein Mensch.
- **Kostet:** eigener Code im Weg jeder Anfrage, der gebaut, geprüft und beim Wiederaufbau mit aufgestellt werden muss. Er sieht, was der Dienst sieht. Die Bremse ist nie enger als der größte geplante [Hintergrundlauf](../glossary/background-run.md). Ist das Budget leer, warten auch neue echte Nutzer, und nach einer Wartefrist folgt eine Ablehnung; ob die Verzögerung die Anwendung in eigene Zeitüberschreitungen treibt, ist ungeprüft. Sie verhindert den Abfluss nicht: Unter dem Budget bleibt der Abruf möglich, aktive Konten liest ein Eindringling weiter mit, und kann die Bremse wegen eines inneren Fehlers nicht zählen, reicht sie im Entwurf durch. „Bekannt“ gilt nur im laufenden Zählfenster; nach einem Neustart ohne gesicherten Stand zählen alle Konten als neu. Die äußere Ratenbegrenzung zählt weiter Anfragen: Leert ein Eindringling ihr Kontingent mit Anfragen für bekannte Konten, treffen die Ablehnungen des Dienstes auch bekannte Konten.

### Option 4: Vermittler mit eigenem Zugang

Die Anwendung bekommt keinen Zugang zum Dienst mehr. Ein eigener Dienst nimmt ihre Anfragen an, prüft sie nach eigenen Regeln und ruft den Schlüsseldienst mit seinem eigenen Zugang auf.

- **Bringt:** beliebige eigene Regeln, etwa die Prüfung eines Anmelde-Nachweises des Nutzers.
- **Kostet:** Der Vermittler hält die Rechte aller Rollen und wird das wertvollste Ziel. Rollen, Bindung an den Aufrufer und Protokoll des Dienstes müssen in ihm nachgebaut werden. Hintergrundarbeit ohne anwesenden Nutzer braucht eine Ausnahme, die ein Eindringling ebenso nutzt.

### Option 5: Zwei Nachweise

Der Schlüsseldienst gibt nur heraus, wenn zwei unabhängige Stellen den Abruf bestätigen: die Anmeldestelle (wer ist der Nutzer) und die Anwendung (darf er das). Google beschreibt das für seine clientseitige Verschlüsselung: Die Referenz nennt zwei Tokens: eines des Identitätsdienstes, das die Identität des Nutzers bestätigt, und eines von Google, das bestätigt, dass der Aufrufer eine Ressource ver- oder entschlüsseln darf.[^google-cse-reference] Das ist ein bekannter weiterer Weg; für diesen Entwurf nicht ausgearbeitet und nicht erprobt.

- **Bringt:** Ein Eindringling auf dem Anwendungsserver kann den Nachweis der Anmeldestelle nicht selbst ausstellen und kommt nur an Konten, deren Nutzer sich gerade über die Anmeldestelle ausweist.
- **Kostet:** Bedingung ist, dass die Anmeldestelle von der Anwendung getrennt ist: Meldet die Anwendung selbst an, stellt ein Eindringling dort den Nachweis mit aus. Der Schlüsseldienst muss beide Nachweise prüfen können (ob ein Dienst wie OpenBao das ohne Zusatz kann, ist nicht belegt). Hintergrundarbeit ohne anwesenden Nutzer hat keinen Nachweis der Anmeldestelle und braucht eine Ausnahme, die ein Eindringling ebenso nutzt.

## Worauf es ankommt

- **Wer reagiert wie schnell?** Je länger eine Reaktion dauern kann, desto mehr zählt, was ohne Menschen geschieht.
- **Was wiegt schwerer, Abfluss oder Ausfall?** Eine Sperre tauscht das eine gegen das andere; eine Verzögerung liegt dazwischen.
- **Wie groß ist der größte geplante Hintergrundlauf?** Fasst er planmäßig den ganzen Bestand an, ist jede Grenze auf Konten so weit wie der Bestand.
- **Wer pflegt eigenen Code auf dem Schlüsselserver?**

## Empfehlung

**Empfehlung:** Option 3, mit der Ratenbegrenzung aus Option 1 als äußerer Grenze und dem Alarm dazu.

**Begründung:** Unter den Optionen ohne eigenen Zugang begrenzt nur Option 3 die Größe, um die es geht. An der Bremse selbst gehen schon bekannte Konten durch, neue warten bei leerem Budget; die äußere Ratenbegrenzung kann weiterhin alle treffen. Sie wirkt, bevor ein Mensch reagiert, und bleibt klein, weil sie durchreicht und keinen eigenen Zugang hält. Sie streckt den Abfluss nur und verhindert ihn nicht; ein geduldiger Angreifer unter dem Budget kommt mit der Zeit an viele Konten. Das ist eine eigene Einordnung; erprobt ist die Bremse nicht.

**Wähle stattdessen Option 1, wenn** der Bestand klein ist oder jemand zu jeder Zeit auf einen Alarm reagiert und du keinen eigenen Code vor dem Dienst betreiben willst.

**Wähle stattdessen Option 2, wenn** ein Abfluss deutlich schwerer wiegt als ein Ausfall und ein Stillstand bis zur Freigabe durch einen Menschen vertretbar ist.

**Wähle stattdessen Option 4 nur, wenn** ein Team den Vermittler dauerhaft prüft und betreibt und du Regeln brauchst, die eine durchreichende Bremse nicht abbilden kann.

**Wähle stattdessen Option 5, wenn** du eine Anmeldestelle hast, die unabhängig von der Anwendung läuft, dein Schlüsseldienst beide Nachweise prüfen kann und es kaum Hintergrundarbeit ohne Nutzer gibt.

## Stand

**Empfohlen:**

- Bremse nach Konten vor dem Dienst, Ratenbegrenzung des Dienstes dahinter, Alarm dazu.

**Typische übersehene Stellen:**

- Ein Alarm ohne Folge für den Fall, dass niemand reagiert.
- Eine automatische Sperre, deren Fehlalarm niemand eingeplant hat.
- Ein Vermittler, der mehr Rechte bündelt, als die Anwendung je hatte.
- Zwei Nachweise, deren Anmeldestelle in derselben Anwendung läuft: Ein Eindringling stellt beide aus.

**Ungeprüft oder offen:**

- Keine der Optionen ist erprobt; die Kosten sind eigene Einschätzungen. Für Option 5 stammen die Angaben von der Seite des Herstellers und sind nicht ausprobiert.
- Wie die Verzögerung auf die Anwendung wirkt (wartende Anfragen, Zeitüberschreitungen, neue echte Nutzer bei leerem Budget), ist nicht gemessen.
- Was andere Betreiber an dieser Stelle tun, ist nicht gesichtet.
- Ob eine automatische Sperre über die Regel eines Zugangs in jedem Fall sofort wirkt, ist am eigenen Dienst zu prüfen.

[^openbao-quotas-concept]: OpenBao, Resource quotas, https://openbao.org/docs/concepts/resource-quotas/
[^openbao-policies-concept]: OpenBao, Policies, https://openbao.org/docs/concepts/policies/
[^google-cse-reference]: Google Workspace, Client-side encryption, Referenz, https://developers.google.com/workspace/cse/reference
