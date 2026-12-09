---
id: concept:account-brake
type: concept
title: "Bremse nach Konten vor dem Schlüsseldienst"
description: "Eine kleine Schicht vor dem Schlüsseldienst zählt je Zugang verschiedene Konten statt Anfragen, verzögert neue Konten über einem Budget und lässt aktive Konten durch; dazu Köder-Konten und eine Tabelle, was ein Angreifer je Stufe und Wissen erreicht."
tags: [schluesseldienst, grundschutz, bremse]
relations:
  - predicate: uses
    target: concept:key-service
  - predicate: uses
    target: concept:per-user-keys
  - predicate: decided_in
    target: decision:brake-choice
status: draft
generated: { by: claude/fable-5.2, at: 2026-12-09T15:02:01+01:00 }
sources:
  - id: openbao-quotas-concept
    resource: https://openbao.org/docs/concepts/resource-quotas/
    title: "OpenBao, Resource quotas"
  - id: openbao-quotas-api
    resource: https://openbao.org/docs/api/system/rate-limit-quotas/
    title: "OpenBao, /sys/quotas/rate-limit"
  - id: openbao-policies-concept
    resource: https://openbao.org/docs/concepts/policies/
    title: "OpenBao, Policies"
---

# Bremse nach Konten vor dem Schlüsseldienst

## Worum es geht

Im [Grundschutz](../glossary/baseline-protection.md) ruft die Anwendung den [Schlüsseldienst](../glossary/key-service.md) für jedes Konto auf, dessen [Nutzerschlüssel](../glossary/user-key.md) sie braucht (siehe [Schlüssel je Nutzer und Umschläge](per-user-keys.md)). Wer den Anwendungsserver übernimmt, kann dasselbe tun. Der Schlüsseldienst ist dann die letzte Grenze: An ihm entscheidet sich, wie schnell ein Eindringling von einem Konto zum ganzen Bestand kommt.

Diese Seite beschreibt, was die eingebaute Ratenbegrenzung eines Schlüsseldienstes dafür leistet, wie eine eigene Bremse davor arbeitet, die Konten statt Anfragen zählt, und was ein Angreifer je nach erreichter Stufe und Wissen noch erreicht. Alles hier setzt voraus, dass der Angreifer den Schlüsselserver nicht hat. Hat er ihn, hilft keine Bremse (siehe [Getrennter Schlüsseldienst](key-service.md)).

## Was die eingebaute Ratenbegrenzung leistet

Am Beispiel OpenBao: Eine Ratenbegrenzung lässt sich für den ganzen Dienst, einen Bereich oder einen einzelnen Pfad anlegen, die genaueste Regel gilt. Gezählt wird je Quell-Adresse des Aufrufers; neuere Fassungen gruppieren auch nach Entität, das ist nicht geprüft. Je Rolle lässt sich nur die Anmeldung begrenzen.[^openbao-quotas-concept] Eine Regel hat eine Rate je Zeitspanne und wahlweise eine Sperrzeit: Wer die Rate erreicht, ist dann für diese Zeit von allen weiteren Anfragen ausgeschlossen.[^openbao-quotas-api]

Daraus folgt (eigene Folgerung aus der Dokumentation, nicht erprobt):

- **Sie zählt Anfragen, nicht Konten.** Hundertmal dasselbe Konto und hundert verschiedene Konten sind für sie gleich.
- **Sie sieht den Server, nicht die Rolle,** solange sie je Quell-Adresse zählt. Rollen der Anwendung, die von derselben Adresse kommen, teilen sich dann ein Kontingent. Ein Eindringling und der echte Betrieb teilen es ebenso.
- **Sie muss über der Spitze des echten Betriebs liegen.** Genau dieses Tempo hat dann auch der Angreifer. Rechenbeispiel mit erfundenen Zahlen: Sind 100 Anfragen je Minute erlaubt, sind das 144 000 Schlüssel am Tag.
- **Sie schneidet hart.** Eine Anfrage über der Rate wird abgelehnt, nicht verzögert. Verbraucht ein Angreifer das Kontingent, treffen die Ablehnungen auch echte Nutzer; mit Sperrzeit steht die Anwendung für diese Zeit ganz.

Die Ratenbegrenzung verhindert also, dass der Bestand in einem Zug abfließt. Als einzige Bremse ist sie grob. Sie bleibt als äußere Grenze stehen, auch wenn davor eine feinere Bremse arbeitet.

## Wie die Bremse nach Konten funktioniert

**Wo sie steht.** Die Bremse steht zwischen Anwendung und Schlüsseldienst, auf dem Schlüsselserver. Der Dienst ist nur noch über sie erreichbar. Sie reicht jede Anfrage unverändert durch, samt dem Zugang, mit dem die Anwendung sich ausweist. Sie hält selbst keinen Zugang mit Rechten an Schlüsseln. Rollen, Regeln und Prüfprotokoll bleiben Sache des Dienstes.

**Was sie zählt.** Sie zählt je Zugang die verschiedenen Konten, nicht die Anfragen. Das Konto steht in jeder Anfrage: bei verpackenden Schlüsseln im `context`, bei Prüfwerten in der Eingabe (siehe [Getrennter Schlüsseldienst](key-service.md)). Die Bremse merkt sich davon nur einen Prüfwert, gebildet mit einem Schlüssel, der nur in ihrem Arbeitsspeicher liegt. Welche Rolle anfragt, erfährt sie vom Dienst und nicht aus einer Angabe der Anwendung; sonst gäbe sich ein Eindringling als die Rolle mit dem größten Budget aus.

**Konten-Budget.** Jeder Zugang hat ein [Konten-Budget](../glossary/account-budget.md): eine Zahl neuer Konten, die sofort durchgehen, und eine Rate, mit der es sich wieder füllt. Ein Konto, das dieser Zugang im laufenden Zeitfenster schon abgerufen hat, kostet nichts. Aktive Nutzer, deren Schlüssel die Anwendung nach Ablauf der Merkdauer erneut holt, verbrauchen deshalb kein Budget und warten nicht.

**Grenzen lernen.** Feste Werte von Hand veralten, sobald die Nutzung wächst: Dann bremst die Bremse echte Nutzer, bis jemand nachstellt. Die Bremse kann ihre Grenzen deshalb selbst aus dem Betrieb lernen (eigene Folgerung, nicht erprobt):

- **Lernphase:** Eine feste Zeit lang misst sie nur. Sie zählt und meldet, verzögert aber nie. Köder-Konten melden von Anfang an.
- **Grenzen setzen:** Danach setzt sie Budget, Füllrate und eine Mengengrenze für ein längeres Zählfenster aus den höchsten gemessenen Werten, mit Abstand nach oben. Die Füllrate folgt der gemessenen Spitze, nicht dem Durchschnitt; sonst bremste jede Spitze echte Nutzer (Annahme: Die Nutzung verteilt sich nicht gleichmäßig über die Zeit).
- **Weiterlernen:** Sie rechnet laufend über ein gleitendes Fenster neu. Zeiträume, in denen sie gebremst hat oder ein Köder abgerufen wurde, zählen nicht; sonst lernte sie den Angriff als üblich.
- **Leine:** Kein Wert ändert sich in einem festen Zeitraum um mehr als einen festen Anteil, und keiner steigt über eine feste Obergrenze, die nur der Betreiber in der Konfiguration ändert. Jede Änderung wird gemeldet. Vor einem erwarteten Ansturm hebt der Betreiber die Werte einmalig von Hand an, höchstens bis zur Obergrenze.
- **Sicherung:** Die gelernten Werte gehören in die Sicherung der Bremse; sonst begänne nach einem Wiederaufbau eine neue Lernphase ohne Bremse.

Zahlen stehen hier absichtlich nicht: Lernphase, Fenster, Anteil und Obergrenze hängen am eigenen Betrieb. Verworfen wurde, nur einmal zu lernen und die Werte dann festzuhalten, und jedes Anheben von einem Menschen bestätigen zu lassen (die Bremse hinge dann an dessen Erreichbarkeit).

**Verzögern statt sperren.** Ist das Budget leer, wartet eine Anfrage für ein neues Konto kurz auf einen freien Platz; kurze Spitzen sollen so nicht auffallen (Annahme, nicht gemessen). Würde das Warten länger dauern als eine feste kurze Frist, oder warten schon zu viele, bekommt sie sofort eine Ablehnung mit dem Hinweis, wann sie es erneut versuchen kann. Die Zahl gleichzeitig wartender Anfragen ist begrenzt, damit ein Angreifer die Bremse nicht mit Wartenden füllt. Die Füllrate bleibt dabei normal. Erst wenn ein Zugang über ein längeres Zählfenster deutlich mehr neue Konten abgerufen hat als im höchsten gemessenen Fenster dieser Länge (die Mengengrenze), gilt nur noch eine Untergrenze über null. Verworfen wurde, die Füllrate bei anhaltender Überschreitung schrittweise zu senken: Das macht aus der Bremse nach kurzer Zeit fast eine Sperre und trifft echte Rückkehrer. Bei wenigen freien Plätzen je Minute überbrückt das Warten nur kurze Lücken; die meisten gebremsten Anfragen bekommen dann die Ablehnung. Ganz sperren kann nur der Betreiber von Hand (der Ablauf steht in „Notfall: Zugang der Anwendung sperren“ in [Getrennter Schlüsseldienst](key-service.md)), etwa indem er die Regel des Zugangs ändert: Bei OpenBao gilt der geänderte Inhalt einer Regel beim nächsten Aufruf, auch für schon ausgestellte Tokens.[^openbao-policies-concept]

**Melden.** Liegt der Zulauf neuer Konten über der gelernten Spitze, ohne dass das Budget leer ist, gibt die Bremse einen Hinweis; niemand wartet. Sobald ein Budget zum ersten Mal leer ist oder die Mengengrenze überschritten wird, meldet sie das mit hoher Dringlichkeit: Zugang, Zählart und Stand, ohne Konto. Die Verzögerung kauft Zeit; reagieren muss ein Mensch.

**Geplante große Läufe.** Ein [Hintergrundlauf](../glossary/background-run.md), der planmäßig viele Konten anfasst, braucht in seinem Zeitfenster ein größeres Budget; eine Neuverschlüsselung des Bestands wird angekündigt. Die Bremse ist deshalb nie enger als der größte erlaubte Hintergrundlauf. Wer sie eng halten will, begrenzt zuerst diese Läufe: Ein Hintergrundlauf fasst nur Konten an, für die es Arbeit gibt, nicht den ganzen Bestand.

**Zählen an einer Stelle.** Die Bremse sieht dieselben Angaben, auf die der Alarm „Massenabruf“ setzt. Zwei Zähler mit verschiedenen Ergebnissen sind schlechter als einer. Entweder liefert die Bremse die Anzahlen für den Alarm mit, oder der Alarm zählt weiter aus dem Prüfprotokoll und die Bremse nur für sich; welche Form trägt, ist offen.

**Ausfall und Fehler.** Die Bremse liegt im Weg jeder Anfrage. Fällt sie aus, verhält sich die Anwendung wie beim Ausfall des Dienstes; das gilt auch bei Überlast: Jeder Aufruf hat eine kurze Zeitgrenze, eine Überschreitung zählt wie ein Ausfall, und die Zahl gleichzeitiger Verbindungen ist begrenzt. Sie bleibt deshalb klein und ohne eigene Datenbank. Ihren Stand hält sie im Arbeitsspeicher und sichert ihn nur lokal, damit nach einem Neustart nicht alle aktiven Konten als neu zählen. Kann sie eine Anfrage wegen eines inneren Fehlers nicht zählen, reicht sie durch und meldet das (Startwert; ablehnen wäre strenger und kostet Verfügbarkeit).

## Köder-Konten

Wer die Grenzen kennt, bleibt darunter. Dagegen hilft ein Signal ohne Schwelle. [Köder-Konten](../glossary/decoy-account.md) sind Konten, die niemand benutzt und die kein planmäßiger Hintergrundlauf anfasst. Die Liste kennt nur die Bremse, als Prüfwerte. Jeder Abruf eines Köders meldet sofort.

Eigene Rechnung mit erfundenen Zahlen: Wählt ein Angreifer Konten zufällig und ist ein Anteil p des Bestands Köder, trifft er nach n Konten mit der Wahrscheinlichkeit 1 − (1 − p)^n mindestens einen. Bei p = 1 % und n = 300 sind das rund 95 %.

Die Rechnung gilt nur, solange der Angreifer Köder nicht von echten ruhenden Konten unterscheiden kann. Ein Köder ohne Inhalt fällt dem auf, der die Datenbank liest und nur Konten mit Inhalt abruft; ein Köder muss also aussehen wie ein ruhendes Konto mit Verlauf. Das ist ein Vorschlag, nicht erprobt, und keine gesichtete Quelle belegt ihn für diesen Zweck.

## Was ein Angreifer je Stufe und Wissen erreicht

Die Tabelle gilt für den Grundschutz mit Bremse und unter der Annahme, dass der Schlüsselserver nicht übernommen ist. Sie ist eine eigene Folgerung aus dem Entwurf, nicht erprobt. Was der [Tresor](../glossary/vault.md) daran ändert, steht im [Bedrohungsbild](threat-model.md).

| Was der Angreifer hat | Was er weiß | Was er erreicht | Fällt es auf? |
|---|---|---|---|
| Abzug der Datenbank oder einer Sicherung | gleichgültig | keine Inhalte; Metadaten und die Prüfwerte neben den Daten bleiben lesbar | nein |
| dazu erbeutete Zugangsdaten der Anwendung, aber keinen Platz in einem Netz, aus dem der Dienst erreichbar ist | gleichgültig | nichts; erreicht er den Dienst doch, etwa über ein Wartungsnetz, ruft er mit dem erbeuteten Zugang ab, bis dieser gesperrt wird: fremde Konten in den Grenzen der Zeilen darunter, je nach Rolle des Zugangs, aber ohne das Mitlesen aktiver Konten | ohne Verbindung nur, wenn abgelehnte Verbindungen gemeldet werden; mit Verbindung wie in den Zeilen darunter |
| Laufender Anwendungsserver mit dem Zugang der Anfrage-Rolle | kennt die Grenzen nicht | liest mit, was aktive Konten gerade tun; von fremden Konten das Konten-Budget und danach nur die Füllrate | ja, sobald das Budget leer ist oder er einen Köder trifft |
| dasselbe | kennt Budget und Schwellen | bleibt darunter: je Zeitfenster höchstens das Budget abzüglich dessen, was der echte Betrieb verbraucht | nur über Köder-Konten oder ein langes Zählfenster |
| dazu den Zugang der Hintergrund-Rolle | gleichgültig | je Zeitfenster bis zur Menge des größten geplanten Hintergrundlaufs | nur, wenn die Menge doppelt oder außerhalb des Fensters anfällt, oder über Köder-Konten |
| Schlüsselserver | gleichgültig | mit einem Abzug der Datenbank alles | die Voraussetzung dieser Seite ist verletzt |

Zum Wissen: Budget und Schwellen gehören nur auf den Schlüsselserver, nicht in die Anwendung und nicht in eine öffentliche Beschreibung. Verlassen darf man sich darauf nicht. Die Bremse wirkt auch bei bekannter Grenze, weil sie die Menge je Zeit deckelt. Am Wissen hängt nur, ob der Angreifer unbemerkt bleibt. Wer die Grenze durch Probieren sucht, findet sie erst, indem er sie reißt.

## Was es nicht leistet

- Die Bremse verhindert keinen Abruf unter dem Budget. Ein geduldiger Angreifer kommt mit der Zeit an viele Konten; sie macht daraus Tage oder Wochen statt Minuten, mehr nicht.
- Was aktive Konten gerade tun, liest ein Eindringling auf dem Anwendungsserver ohnehin mit.
- Angreifer und echter Betrieb teilen sich das Budget eines Zugangs. Verbraucht es der Angreifer, warten neue echte Nutzer.
- In der Lernphase bremst sie nicht, sie meldet nur. Ein Abruf in dieser Zeit, der keinen Köder trifft, geht in die gelernten Werte ein, höchstens bis zur Obergrenze; der Betreiber sieht die Werte am Ende der Lernphase einmal an.
- Wer den Zulauf sehr langsam steigert und dabei nie gebremst wird, gewinnt mit der Zeit Spielraum bis zur Obergrenze. Wächst die echte Nutzung schneller, als die Leine erlaubt, warten echte Nutzer, bis der Betreiber anhebt.
- Sie ist nie enger als der größte erlaubte Hintergrundlauf.
- Reicht sie bei einem inneren Fehler durch, zählt sie in dieser Zeit nicht. Wer Fehler oder Neustarts der Bremse auslösen kann, kommt am Zählen vorbei; die Meldung des Fehlers ist dann das einzige Signal.
- Sie ist eigener Code im Weg jeder Anfrage. Ein Fehler darin heißt Ausfall oder Lücke. Sie sieht dieselben Anfragen und Antworten wie der Dienst, auch ausgepackte Schlüssel, und gehört deshalb in dieselbe Schutzzone wie er.
- Gegen den, der den Schlüsselserver übernimmt, und gegen den Betreiber hilft sie nicht.
- Was ein Zugang zum Dienst wert ist, ändert erst der Tresor: Dort öffnet der Dienst allein den Nutzerschlüssel nicht.

Welche Wege es außer dieser Bremse gibt und was sie kosten, steht in [Wie Massenabrufe bremsen?](../decisions/brake-choice.md).

## Stand

**Empfohlen:**

- Vor dem Schlüsseldienst eine durchreichende Bremse ohne eigenen Zugang, die je Zugang verschiedene Konten zählt, neue Konten über dem Budget verzögert und bekannte durchlässt.
- Die Ratenbegrenzung des Dienstes bleibt als äußere Grenze.
- Meldung beim ersten leeren Budget; ganz sperren nur von Hand.
- Hintergrundläufe so schneiden, dass sie nur Konten mit Arbeit anfassen.
- Köder-Konten als Signal ohne Schwelle.

**Typische übersehene Stellen:**

- Eine Grenze auf Anfragen sagt nichts über die Zahl der Konten.
- Ein Hintergrundlauf, der planmäßig alle Konten anfasst, macht jede Bremse so weit wie den ganzen Bestand.
- Eine Rollenangabe, die die Anwendung selbst mitschickt, ist für die Bremse wertlos.
- Nach einem Neustart ohne gesicherten Stand zählt jeder aktive Nutzer als neu.
- Ein Köder, der anders aussieht als ein echtes ruhendes Konto, wird ausgelassen.

**Ungeprüft oder offen:**

- Die Bremse ist ein Entwurf und nicht erprobt: Es gibt keine Messung, und ein fertiges Verfahren dafür belegt keine gesichtete Quelle.
- Wie die Bremse die Rolle zu einem Token erfährt, ohne selbst Rechte zu halten, ist am eingesetzten Dienst zu prüfen.
- Budget, Füllrate, Untergrenze, Wartefrist und Zählfenster sind Regeln ohne Zahl; die Werte folgen aus dem gemessenen Normalbetrieb je Zugang.
- Ob die Verzögerung die Anwendung in eigene Zeitüberschreitungen treibt, hängt von deren Fristen ab.
- Wie ein Köder-Konto aussehen muss und welcher Anteil sinnvoll ist, ist nicht untersucht.
- Wie die eingebaute Ratenbegrenzung im Einzelnen antwortet, ist am eigenen Dienst zu prüfen.

[^openbao-quotas-concept]: OpenBao, Resource quotas, https://openbao.org/docs/concepts/resource-quotas/
[^openbao-quotas-api]: OpenBao, /sys/quotas/rate-limit, https://openbao.org/docs/api/system/rate-limit-quotas/
[^openbao-policies-concept]: OpenBao, Policies, https://openbao.org/docs/concepts/policies/
