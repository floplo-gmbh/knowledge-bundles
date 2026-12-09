---
id: concept:key-per-request
type: concept
title: "Schlüssel nur während einer Anfrage oder eines Laufs"
description: "Im Tresor soll es auf dem Server keinen entsperrten Zustand geben: Ein Anfrage-Schlüssel kommt mit jeder Anfrage und wechselt regelmäßig, ein Zustandsbeweis schützt vor stillem Wechsel, und für einen Lauf bleiben nur Teilschlüssel in einem befristeten Fach."
tags: [grundsatz, tresor, laeufe]
relations:
  - predicate: uses
    target: concept:vault-key
  - predicate: uses
    target: concept:protection-levels
  - predicate: decided_in
    target: decision:e2e-vs-server-ai
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-09T13:33:19+01:00 }
sources:
  - id: proton-lumo
    resource: https://proton.me/blog/lumo-security-model
    title: "Proton, Lumo security model"
  - id: ciphersweet-security
    resource: https://ciphersweet.paragonie.com/security
    title: "CipherSweet, Security Properties"
  - id: openbao-transit-api
    resource: https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/secret/transit.mdx
    title: "OpenBao, Transit API (derived, context, auto_rotate_period, min_decryption_version)"
  - id: openbao-policies
    resource: https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/concepts/policies.mdx
    title: "OpenBao, Policies (Regeln je Pfad)"
  - id: rfc7541
    resource: https://www.rfc-editor.org/rfc/rfc7541
    title: "RFC 7541, HPACK (Header-Kompression für HTTP/2)"
---

# Schlüssel nur während einer Anfrage oder eines Laufs

## Worum es geht

Im [Tresor](../glossary/vault.md) gilt ein Grundsatz: Der Server hat den Schlüssel nur, während er eine Anfrage dieses Nutzers bearbeitet. Das Gerät merkt sich den [Tresorschlüssel](../glossary/vault-key.md), leitet beim Entsperren einmal einen [Anfrage-Schlüssel](../glossary/request-key.md) R daraus ab und schickt R mit jeder Anfrage mit; R wechselt in Abständen (siehe „R wechselt“ unten). Einen Zustand „entsperrt“ auf dem Server soll es nicht geben. Das heißt nicht, dass im Speicher des Servers keine Reste bleiben können (siehe „Reste von R“ unten). Ohne Schlüssel scheitert eine Anfrage mit dem Fehler „Konto gesperrt“.

Das ist kein Ende-zu-Ende-Schutz. Die KI rechnet auf dem Server, also muss der Server Inhalte beim Bearbeiten einer Nachricht lesen. Die genaue Formel lautet: lesbar nur, während der Nutzer gerade etwas tut. Ähnlich geht der Anbieter Proton bei seinem KI-Chat vor: Jede Anfrage wird mit einem Einmal-Schlüssel verschlüsselt, der mit dem öffentlichen Schlüssel des Modell-Servers verpackt ist; der Modell-Server sieht den Klartext nur während der Verarbeitung, ist zustandslos, und die App sendet bei jeder Nachricht den ganzen Verlauf erneut.[^proton-lumo] Das sind Angaben des Anbieters; eine unabhängige Prüfung ist nicht belegt. Im Entwurf reist statt eines Einmal-Schlüssels der Anfrage-Schlüssel mit, geschützt durch die Verbindung zur eigenen Anwendung.

## Wie es funktioniert

**Der Anfrage-Schlüssel R.** Der Browser leitet R beim Entsperren und nach jedem Wechsel ab: R_n = HKDF(Tresorschlüssel, „request“ und n), wobei n die [Wechselnummer](../glossary/rotation-number.md) ist (HKDF ist ein Standardverfahren, das aus einem Schlüssel je Zweck weitere Schlüssel ableitet). Wo diese Seite „R“ schreibt, meint sie das R der geltenden Wechselnummer. R steht in einer eigenen Kopfzeile jeder Anfrage. Er geht nur an die eigene Herkunft der Anwendung (gleiche Adresse, TLS), nie an eine fremde. Der Server liest ihn nur in Routen, die als Inhaltsrouten markiert sind; eine Liste solcher Routen im Browser würde veralten und fehlt deshalb. Er soll R nie in ein Protokoll schreiben. R genügt für alles, was Inhalte liest und schreibt. Den Tresorschlüssel selbst bekommen nur fünf [Steuer-Abläufe](../glossary/control-flow.md): Tresor einschalten, Tresor ausschalten, „Alle anderen Geräte sperren“, Umschläge ändern und Schlüssel erneuern (siehe [Schlüssel je Nutzer und Umschläge](per-user-keys.md)). Der Wechsel von R ist kein Steuer-Ablauf: Der Tresorschlüssel geht dabei nicht mit. Grund: Ein Leck von R auf einer Inhaltsroute soll nicht reichen, um den Tresor auszuschalten oder neu zu verpacken. Der Tresorschlüssel geht dabei nur im Rumpf einer nicht zwischenspeicherbaren Anfrage mit, nie als Kopfzeile. Wer das entsperrte Gerät hat, kann diese Abläufe trotzdem auslösen; das ist eine ehrliche Grenze ([Sperren nur auf dem Gerät](device-lock.md)). Antworten mit Inhalten von Tresor-Konten sind nicht zwischenspeicherbar.

Aus R leitet der Server alle weiteren Schlüssel ab: HKDF(R, „app“), HKDF(R, „ai“), HKDF(R, „mailbox“) und HKDF(R, „state“). Die Teilschlüssel für Anwendung, KI-Dienst und [Briefkasten](../glossary/mailbox.md) leitet allein der Server ab; der Browser kennt R und den Prüfschlüssel der [Zustandsmarke](../glossary/state-mark.md). HKDF zur Ableitung je Zweck ist ein bekanntes Muster; CipherSweet leitet zum Beispiel je Feld und je [Suchwert](../glossary/blind-index.md) einen eigenen Schlüssel per HKDF aus einem Hauptschlüssel ab.[^ciphersweet-security]

**Fehler „Konto gesperrt“.** Fehlt R oder passt er nicht, antwortet der Server mit einem eigenen Fehlertyp (HTTP 423), in beiden Diensten gleich. Er bedeutet: nichts ausgeführt. Deshalb darf der Client nach dem Entsperren jede Anfrage wiederholen, auch das Senden einer Nachricht. Über beide Dienste gilt das nur, wenn die Anwendung erst nach der Antwort des KI-Dienstes schreibt oder bei 423 und 409 zurückrollt; schriebe sie vorher, entstünden beim Wiederholen Doppel.

**Zustandsbeweis je Zustand.** Ein Tresor-Konto ist in einem von vier Zuständen: aus, wird eingeschaltet, an, wird ausgeschaltet. Schreibt jemand in der Datenbank den Zustand eines Kontos um, würde der Server sonst still unter dem [Grundschutz](../glossary/baseline-protection.md) weiterschreiben, obwohl der Nutzer R schickt. Deshalb muss jeder Zustand bewiesen sein:

- **an** und **wird eingeschaltet:** Die Verpackung beweist den Zustand. R öffnet den Nutzerschlüssel, sonst kommt 423. Das Einschalten schreibt die Verpackung darum im selben Schritt wie den Zustand „wird eingeschaltet“. Jedes Einschalten erzeugt einen neuen Tresorschlüssel, also ein neues R (ab Wechselnummer 0) und einen neuen Prüfschlüssel. Der Übergang zu „an“ folgt daraus, dass keine Zeile mehr unter dem alten Schlüssel steht (Art und Schlüsselversion je Wert), nicht aus einem Merker, den jemand in der Datenbank setzen könnte.
- **wird ausgeschaltet:** Die gültige Zustandsmarke beweist den Zustand. Ein begonnenes Ausschalten lässt sich nur zu Ende führen, nicht abbrechen; sonst bliebe ein Gerät mit dem alten Tresorschlüssel im Spiel, und eine alte Marke ließe sich zurückspielen.
- **aus:** Eine Anfrage mit R endet immer mit 409 („Zustand unstimmig“). Das Gerät liest den Zustand neu. Ist dabei eine [Marke](../glossary/mark.md) „aus“ vorhanden, aber ungültig, meldet der Server ein [Sicherheitsereignis](../glossary/security-event.md). „Aus“ ohne Marke ist dagegen der rechtmäßige Neuanfang („Mit leerem Verlauf weitermachen“) und löst kein Sicherheitsereignis aus; ein Gerät, das den Tresor kannte, zeigt dann die Warnseite.

Die **Zustandsmarke** ist ein HMAC aus HKDF(R, „state“) über Konto, Zustand und Wechselnummer; alle drei sind längenpräfixiert kodiert (jedes Feld mit vorangestellter Länge), der Zustand als feste Kennung. Die Marke gehört zu der Wechselnummer, die beim Ausschalten galt, und der Server speichert diese Nummer neben ihr. Während „wird ausgeschaltet“ gibt es keinen Wechsel von R, die Nummer bleibt also bis „aus“ dieselbe; der Server prüft die Marke mit dem R dieser Nummer. Sie ist kein Schlüssel im [Schlüsseldienst](../glossary/key-service.md); die Anwendung bildet sie selbst. Nur das Ausschalten schreibt sie: zu Beginn für „wird ausgeschaltet“, am Ende für „aus“. Ist die Marke unstimmig, antwortet der Server mit 409, schreibt nichts und der Client warnt, ohne anzubieten, den Schlüssel zu verwerfen. Der Client behält den Prüfschlüssel HKDF(R, „state“) der letzten ihm bekannten Wechselnummer bis zum Abmelden, auch über Sperren hinweg. Solange er den Tresorschlüssel hat, leitet er den Prüfschlüssel jeder Wechselnummer selbst daraus ab; ein gesperrtes Gerät, das einen Wechsel verpasst hat, kann eine Marke mit anderer Nummer nicht prüfen (siehe die Grenzen unten). Weil jedes Einschalten einen neuen Tresorschlüssel erzeugt, lässt sich keine Marke aus einem früheren Durchgang zurückspielen; ein Zähler ist nicht nötig. Der Prüfschlüssel ist ein HMAC-Schlüssel: Wer ihn hat, kann damit auch gültige Marken bilden, nicht nur prüfen. Wie er auf dem Gerät liegt, steht in [Sperren nur auf dem Gerät](device-lock.md). Für den KI-Dienst genügt eine Regel aus Teilschlüssel und Zustand: Teilschlüssel da und Zustand „aus“ → 409, kein Teilschlüssel und Zustand nicht „aus“ → 423. Meldet der KI-Dienst 409, während die Anwendung „an“ führt, ist das ein Sicherheitsereignis.

Das ist eine eigene Folgerung aus dem Entwurf, kein Verfahren mit Prüfbericht. Grenzen: Ein Gerät ohne Kenntnis des Tresors (neu, abgemeldet, Speicher vom Browser geleert) erfährt den Zustand vom Server und kann ihn nicht prüfen. „Mit leerem Verlauf weitermachen“ ([Was passiert bei vergessenem Geheimnis?](../decisions/forgotten-secret.md)) setzt „aus“ ohne Marke; Geräte mit altem Prüfschlüssel zeigen dann die Warnseite. Die Warnseite sagt, dass nach dem Abmelden Neues im Grundschutz liegt, und bietet „Tresor wieder einschalten“ an. Der Server kann diesen Fall nicht von einem Angriff unterscheiden: Wer in die Datenbank schreiben kann oder Betreiber ist, kann den Zustand auf „aus“ setzen und die Marke löschen; das löst kein Sicherheitsereignis aus, Code und Wartezeit des Neuanfangs entfallen, und ein Gerät, das sich danach abmeldet und neu anmeldet, schreibt im Grundschutz. Ein rechtmäßiges Ausschalten nach „Alle anderen Geräte sperren“, nach einem Aus- und Wiedereinschalten oder, auf einem gesperrten Gerät, das einen Wechsel von R verpasst hat, sieht auf Geräten mit altem Prüfschlüssel wie eine unstimmige Marke aus: 409, eine Warnung ohne Angebot, den Schlüssel zu verwerfen, und ein Sicherheitsereignis, das in diesem Fall ein Fehlalarm ist; der Ausweg ist Abmelden und neu anmelden. Versprochen wird ein Sicherheitsereignis nur für eine vorhandene, falsche Marke; aus Sicht des Servers gehört auch das rechtmäßige Ausschalten nach „Alle anderen Geräte sperren“, nach Aus- und Wiedereinschalten oder nach einem verpassten Wechsel von R dazu. Ein Ausschalten mit einem R, dessen Nummer nicht zur gespeicherten Marke passt, kann der Server nicht prüfen und beantwortet es mit 409. Wer die Datenbank auf einen alten Stand zurücksetzt, wird von der Marke nicht erkannt.

**R wechselt.** Ohne Wechsel gälte ein abgegriffenes R praktisch unbegrenzt, nämlich bis zu „Alle anderen Geräte sperren“. Deshalb trägt R die [Wechselnummer](../glossary/rotation-number.md) n, und der Browser wechselt auf n + 1, ohne den Tresorschlüssel zu schicken. Das ist eine eigene Folgerung aus dem Entwurf, kein Verfahren mit Prüfbericht.

- **Was der Server hält:** die Nummer n (nicht geheim) neben der Verpackung, den Zeitpunkt des letzten Wechsels und einen Prüfwert des nächsten R, also den Hash von R_(n+1). Den Prüfwert hinterlegt der Browser.
- **Wie gewechselt wird:** Der Browser schickt im Rumpf einer nicht zwischenspeicherbaren Anfrage (nie als Kopfzeile) das alte R, das neue R und den Prüfwert des übernächsten R. Der Server prüft, dass das alte R die Verpackung öffnet und dass das neue R zum hinterlegten Prüfwert passt. Dann verpackt er alles neu, was unter Teilschlüsseln von R liegt (den Nutzerschlüssel der Anwendung, den privaten Teil des [Briefkastens](../glossary/mailbox.md), den Nutzerschlüssel im KI-Dienst über dessen neuen [Teilschlüssel](../glossary/sub-key.md)), in denselben zwei Phasen mit Gegenprobe und Rücklauf wie bei „Alle anderen Geräte sperren“ ([Sperren nur auf dem Gerät](device-lock.md)), löscht die alte Verpackung und speichert die neue Nummer und den neuen Prüfwert. Anders als dort entstehen kein neuer Tresorschlüssel, keine neuen Umschläge der Wege und keine neuen Wörter, es gibt keine Passwortabfrage, und andere Sitzungen enden nicht.
- **Warum der Prüfwert:** Ohne ihn könnte jemand mit einem abgegriffenen R selbst einen Wechsel auf einen erfundenen Schlüssel auslösen, den Besitzer aussperren und weiterlesen. Das neue R kann nur ausrechnen, wer den Tresorschlüssel hat.
- **Frist:** Ist seit dem letzten Wechsel eine Frist um (Größenordnung Tage; Startwert eines Entwurfs, nicht gemessen; kürzer heißt kleineres Fenster und mehr Umpacken), beantwortet der Server Inhaltsrouten mit dem alten R nur noch mit dem eigenen Fehlertyp „Wechsel fällig“ und liefert nichts, bis der Wechsel gemacht ist. Wie bei „Konto gesperrt“ wurde nichts ausgeführt, der Client darf die Anfrage nach dem Wechsel wiederholen. Der Browser wechselt bei der nächsten Nutzung von selbst. So verfällt ein abgegriffenes R auch, wenn der Nutzer lange weg ist.
- **Andere Geräte:** Sie haben den Tresorschlüssel, erfahren die aktuelle Nummer vom Server und leiten R selbst ab; niemand gibt sein Geheimnis neu ein. Wechseln zwei Geräte zugleich, öffnet das alte R beim zweiten nichts mehr; es liest die neue Nummer und leitet ab.
- **Bedingungen:** wie bei „Alle anderen Geräte sperren“: nur im Zustand „an“ (sonst 409) und ohne offene Neuverschlüsselung des Bestands. Der Wechsel wartet, solange ein [Lauf](../glossary/run.md) des Kontos offen ist (längstens die Lauf-Frist), weil Läufe Teilschlüssel des alten R halten; danach sind alte Teilschlüssel und alte Rückruf-Umschläge in der Anwendung wertlos (im KI-Dienst nach dem Aufräumen).
- **Anfang:** Einschalten, „Alle anderen Geräte sperren“ und „Schlüssel erneuern“ erzeugen einen neuen Tresorschlüssel, beginnen bei Wechselnummer 0 und hinterlegen den ersten Prüfwert.
- **Zurückgespielte Sicherung:** Sie bringt die alte Nummer und die alte Verpackung zurück. Dafür gilt dieselbe Betriebsregel wie bei Sperrvorgängen: Die höchste Wechselnummer je Konto steht in der Liste, die einen Restore übersteht; nach dem Zurückspielen steht jedes Konto, dessen Nummer niedriger ist, auf „Wechsel fällig“.

Was der Wechsel bringt, je nach Lage des Angreifers (eigene Folgerung, nicht erprobt):

| Der Angreifer hat | Was der Wechsel bringt |
|---|---|
| nur R | höchstens bis zum nächsten Wechsel statt bis zum Sperrknopf; nach der Frist verweigert der Server das alte R |
| R, und die Datenbank wird später kopiert | nichts, wenn die Kopie nach dem Wechsel entstand: Sie enthält nur die neue Verpackung |
| R und die Datenbank zur selben Zeit | nichts: Er hat den Nutzerschlüssel dauerhaft |
| R und eine alte Sicherung aus derselben Zeit | nichts bis zum Ablauf der Sicherung |
| eine geänderte Anwendung oder Schadcode auf dem entsperrten Gerät | nichts: Sie lesen auch das neue R |

**Teilschlüssel für den zweiten Dienst.** Die Anwendung gibt dem KI-Dienst nie R und nie den Tresorschlüssel, sondern nur den [Teilschlüssel](../glossary/sub-key.md) HKDF(R, „ai“). Er gilt für denselben Schlüssel immer gleich, für einen anderen Zweck anders. Mit ihm öffnet der KI-Dienst seinen eigenen [Nutzerschlüssel](../glossary/user-key.md) (unter dem [Deckname](../glossary/pseudonym.md) des Nutzers, siehe [Deckname zwischen zwei Systemen](pseudonym.md)). Er gilt in jedem Zustand außer „aus“, damit auch ein Chat während des Ein- oder Ausschaltens funktioniert. Die Anwendung öffnet ihren Nutzerschlüssel mit HKDF(R, „app“).

**Befristetes Lauf-Fach.** Löst die Anfrage einen [Lauf](../glossary/run.md) aus, legt der KI-Dienst den Teilschlüssel in einem [Lauf-Fach](../glossary/run-slot.md) ab: einem Eintrag im flüchtigen Speicher (zum Beispiel ein Schlüssel-Wert-Speicher ohne Persistenz). In die Warteschlange kommt er nie, weil sie auf Platte schreibt. Die Frist hat zwei Teile, beide als Regel und ohne feste Zahl:

- Beim Anlegen läuft die **Wartefrist**: kurz und so bemessen, dass ein Arbeitsprozess den Lauf unter normaler Last sicher greift. Gemessen wird die Zeit vom Anlegen bis zum Greifen unter üblicher und unter hoher Last; die Frist liegt deutlich über einem hohen Perzentil dieser Zeit.
- Greift ein Arbeitsprozess den Lauf, wird die Frist neu auf die **Lauf-Frist** gesetzt, die längste erlaubte Laufzeit eines Laufs.
- Am Ende des Laufs wird das Fach gelöscht, nach den Aufgaben zum Laufende.

Greift ein Arbeitsprozess erst nach der Wartefrist, endet der Lauf mit „Konto gesperrt“, ohne Inhalte zu lesen; der Client zeigt dann „Noch einmal senden“. Der Antworttext, der als Puffer für gestreamte Antworten im flüchtigen Speicher liegt, wird kurz nach dem Ende des Laufs gelöscht, also etwas später als das Lauf-Fach; der Client muss danach auf den gespeicherten Verlauf zurückfallen können.

**[Rückruf-Umschlag](../glossary/callback-envelope.md) mit Teilschlüsseln.** Während eines Laufs ruft der KI-Dienst die Anwendung zurück (ein [Rückruf](../glossary/callback.md)), zum Beispiel für Profil, Beiträge oder die Erzeugung eines Bildes. Die Anwendung hat keinen eigenen Speicher dafür. Darum gibt sie beim Start des Laufs einen [Umschlag](../glossary/envelope.md) mit. Der Schlüsseldienst verpackt ihn mit einem eigenen Schlüssel nur für diesen Zweck. Der Umschlag trägt die zwei Teilschlüssel HKDF(R, „app“) und HKDF(R, „ai“), dazu Konto und Ablaufzeit, nicht den Nutzerschlüssel. Im Rückruf öffnet die Anwendung den Nutzerschlüssel selbst aus ihrer Verpackung.

- **Eng gebunden:** Der Schlüssel des Umschlags ist abgeleitet; sein `context` besteht nur aus Zweck und Konto, damit der Dienst die Bindung erzwingt und ein Umschlag nicht in ein anderes Konto passt.[^openbao-transit-api] Er rotiert automatisch (`auto_rotate_period`); alte Versionen sperrt eine eigene Wartungsrolle frühestens eine Wartefrist plus eine Lauf-Frist nach der Drehung (`min_decryption_version`, Verhalten ungeprüft).
- **Nur die Anwendung entpackt:** Der KI-Dienst hat einen eigenen Bereich im Schlüsseldienst ohne Recht auf diesen Schlüssel und kann den Umschlag nicht öffnen. Er hält ihn nur im Lauf-Fach und reicht ihn bei Rückrufen zurück. Rechte je Pfad regeln die Zugriffsregeln des Dienstes.[^openbao-policies]
- **Kein Tresorschlüssel:** Der Umschlag enthält weder den Tresorschlüssel noch R. Er steht weder im Zugangstoken zwischen den Diensten noch in den Metadaten eines Aufrufs, weil beides in Protokolle gelangen kann.
- **Nach dem Sperren und nach einem Wechsel von R wertlos:** Nach „Alle anderen Geräte sperren“ und nach jedem Wechsel von R ist die alte Verpackung gelöscht, ein alter Teilschlüssel öffnet in der Anwendung nichts mehr (im KI-Dienst erst nach dem Aufräumen, siehe [Sperren nur auf dem Gerät](device-lock.md)), und laufende Läufe enden mit „Konto gesperrt“.
- **Grenze:** Über die Rückruf-Schnittstelle wirkt ein abgegriffener Umschlag bis zu seiner Frist, längstens bis zum nächsten Wechsel von R oder zum nächsten „Alle anderen Geräte sperren“. Wer ihn beim Schlüsseldienst selbst entpacken kann und die Datenbank liest, hat die Teilschlüssel und damit den Nutzerschlüssel dauerhaft, wie bei einem Leck von R. Snapshots des Schlüsseldienstes enthalten außerdem alte Schlüsselversionen.

Der Schlüsseldienst öffnet den Umschlag, ohne Lauf oder Frist zu prüfen; die Anwendung prüft nach dem Öffnen Konto und Frist. Die Bindung an den Lauf leistet das Lauf-Fach.

**Folgeläufe bekommen ein eigenes Fach.** Startet ein Lauf weitere Läufe (etwa nach einer Unterbrechung, bei einer Delegation oder zur Wiederaufnahme), bekommt jeder Folgelauf sein eigenes Fach aus demselben Schlüssel, aber nur bis zur festen Ablaufzeit des Umschlags: Folgeläufe übernehmen den Umschlag mit dieser Ablaufzeit, und jedes Fach endet spätestens dann. Das Lesefenster einer Kette von Folgeläufen zählt deshalb ab dem ersten Start. Verworfen wurde, das Fach an Folgeläufe zu vererben, weil Inhalte dann eine weitere Lauf-Frist lang lesbar blieben. Läufe ohne Fach (Titel, Zusammenfassung, Gedächtnis-Extraktion) startet der KI-Dienst für Tresor-Konten nach der Antwort gar nicht, sondern merkt sie als offen; sie werden mit der nächsten Anfrage nachgeholt, siehe [Hintergrundarbeit ohne Schlüssel](background-without-key.md).

**Bilder und Dateien per fetch, Streams nur per fetch.** Ein `<img>`-Element kann keine Kopfzeile senden. Der Baustein holt die Datei deshalb per `fetch` mit der Kopfzeile und zeigt sie als Objekt-URL. Aus demselben Grund laufen gestreamte Antworten nur per `fetch` und `ReadableStream`: `EventSource` und der WebSocket des Browsers setzen keine eigenen Kopfzeilen (Eigenschaft der Browser-Schnittstellen, hier nicht aus einer Quelle belegt). Öffentliche Bilder von Figuren bleiben normale Bilder. Verworfen wurde ein Link mit Einmal-Kennung, weil der Server den Schlüssel zwischen zwei Anfragen halten müsste.

**Die Lesefenster, die bewusst bleiben.** Ein [Lesefenster](../glossary/read-window.md) ist ein Zeitraum, in dem der Server Klartext lesen kann. Im Tresor bleiben vier: die Anfrage selbst; der Lauf (bis zur Lauf-Frist); davor die Wartefrist, in der Teilschlüssel und Umschlag im Arbeitsspeicher des KI-Dienstes liegen; und das Abholen eines fertigen Hintergrundbildes, bei dem das Bild selbst (kein Schlüssel) kurz im Klartext auf dem Server liegt, bevor es versiegelt wird. Das Lesefenster eines Laufs ist also Wartefrist plus Lauf-Frist, bei einer Kette von Folgeläufen gerechnet ab dem ersten Start, dazu der kurze Nachlauf des Puffers für gestreamte Antworten. Wer den laufenden Server in einem dieser Fenster übernimmt, liest mit.

## Was es nicht leistet

- Wer die Anwendung ändern darf (der Betreiber), kann eine Fassung ausliefern, die R bei der nächsten Anfrage mitschneidet. Auch ohne geänderte Anwendung schützt der Tresor nicht gegen einen Betreiber, der es darauf anlegt: Wer Schlüsseldienst und Datenbank hat, entpackt während eines Laufs (oder solange ein Umschlag aus einem früheren Lauf noch gilt) den Rückruf-Umschlag und hat damit dauerhaft den Nutzerschlüssel. „Auch wir können es nicht öffnen“ lässt sich deshalb nicht allgemein sagen; der Tresor schützt gespeicherten Bestand nur, solange niemand während eines Laufs so zugreift, auch nicht mit einem noch geltenden Umschlag aus einem früheren Lauf, und die Anwendung nicht geändert ist, etwa gegen nachträglichen Zugriff auf den gespeicherten Bestand.
- Der Modellanbieter und der Bilddienst sehen Inhalte beim Verarbeiten.
- R steht je Anfrage kurz im Speicher der Seite; Schadcode in der Seite kann ihn benutzen ([Sperren nur auf dem Gerät](device-lock.md)).
- **Leck von R:** Wer R abgreift, liest über die Anwendung höchstens bis zum nächsten Wechsel von R oder zum nächsten „Alle anderen Geräte sperren“ alles, auch Dateien (ohne Wechsel bis zum Sperrknopf, mit Wechsel nur bis zum Ablauf der Frist); normales Sperren ändert R nicht. Wer R abgreift und zugleich die Datenbank liest, hat den Nutzerschlüssel dauerhaft: Der Wechsel von R und „Alle anderen Geräte sperren“ verpacken nur neu und schützen dagegen nicht. Dagegen hilft nur „Schlüssel erneuern“ ([Schlüssel je Nutzer und Umschläge](per-user-keys.md)), und auch das holt nichts zurück, was schon kopiert ist.
- **Reste von R:** Dasselbe gilt für den Tresorschlüssel in den Steuer-Abläufen; er geht nur im Rumpf mit, nie als Kopfzeile, kann aber im Prozess-Speicher bleiben. Beim Weg über einen Proxy kann R in dessen Kopfzeilen-Tabelle und im Prozess-Speicher bleiben; HTTP/2 erlaubt, eine Kopfzeile als „nie indexieren“ zu markieren, verlangt es aber nicht.[^rfc7541] Betriebsregeln: Core-Dumps aus, Swap aus oder verschlüsselt, Verbindungsdauer am Proxy begrenzen. Mitlesen kann nur, wer am Proxy ohnehin mitschneidet. Auch auf dem Server (Anwendung, KI-Dienst, flüchtiger Speicher des Lauf-Fachs) können Kopien von R und von Teilschlüsseln im Prozess-Speicher bleiben, bis er überschrieben wird, etwa bei unveränderlichen Zeichenketten in Skriptsprachen; Überschreiben erreicht solche Kopien nicht. „Nur während einer Anfrage“ heißt, der Server hält den Schlüssel nicht absichtlich, nicht, dass keine Reste bleiben; dafür gelten die Betriebsregeln.
- **Schreiber in der Datenbank:** Wer nur in die Datenbank schreiben kann, kann den Zustand umschreiben, aber nicht über die Umschläge mitlesen; der Zustandsbeweis macht daraus 409 statt eines stillen Wechsels. Er kann aber eigene Anmeldedaten (Passwort-Hash, Sitzung, Suchwert) in die Zeile eines Kontos kopieren und sich als dieses Konto anmelden: Im Tresor bekommt er so nur eine Sitzung ohne Tresorschlüssel, im Grundschutz liest er über die Anwendung mit. Verpackungen sind an Konto und Zweck gebunden (siehe [Ein Tresorschlüssel, drei Umschläge](vault-key.md)).
- Jeder Weg, auf dem R, ein Teilschlüssel oder ein Umschlag in ein Protokoll, einen Zwischenspeicher oder eine Warteschlange gerät, bricht das Versprechen. Das ist der Kern der [Prüfliste](../reference/key-reach-checklist.md).

Weiter mit [Briefkasten für spätere Ergebnisse](mailbox.md).

## Stand

**Empfohlen:**

- Grundsatz „kein entsperrter Zustand auf dem Server“, Anfrage-Schlüssel R statt Tresorschlüssel auf Inhaltsrouten, R mit Wechselnummer und Wechsel nach einer Frist (mit hinterlegtem Prüfwert des nächsten R), Fehler „Konto gesperrt“, Zustandsbeweis je Zustand mit Zustandsmarke nur beim Ausschalten, Teilschlüssel per HKDF, Lauf-Fach im flüchtigen Speicher, Rückruf-Umschlag mit Teilschlüsseln, eigenes Fach für Folgeläufe, Bilder und Streams per `fetch`.
- Wartefrist, Lauf-Frist und Puffer sind Regeln, keine Zahlen: Die Wartefrist wird an der gemessenen Wartezeit unter Last eingestellt, die Lauf-Frist ist die längste erlaubte Laufzeit, der Puffer wird kurz nach dem Lauf gelöscht.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Zwischenspeicher und Puffer“ und „Rückruf-Wege“.

**Ungeprüft oder offen:**

- Ob irgendwo ein Zugriffsprotokoll oder ein vorgeschalteter Dienst die Kopfzeilen mitschreibt, ist je System zu prüfen, in Test- und Betriebsumgebung; das gilt auch für Profiler, Fehlerseiten, Event-Logs und Ablagen des KI-Dienstes.
- Ob ein späterer Lauf nie die gespeicherten Rohdaten früherer Läufe liest, ist mit einem Test zu belegen.
- Ob der Teilschlüssel und der Rückruf-Umschlag in jedem Fall nur das Konto und den Lauf erreichen, für die sie bestimmt sind, ist nicht gemessen.
- Aus der Doku des Schlüsseldienstes übernommen, nicht ausprobiert: abgeleitete Schlüssel mit `context`, automatische Rotation, Anheben der kleinsten erlaubten Schlüsselversion. Dass sich die Wartungsrolle per `allowed_parameters` auf diese zwei Einstellungen beschränken lässt, ist ungeprüft.
- Der Wechsel von R ist eine eigene Folgerung, nicht erprobt: Dass sich die zwei Phasen bei jedem Abbruch zurückrollen lassen, die Länge der Frist, die Last des Umpackens je aktives Konto und wie sich „Wechsel fällig“ bei einem lange offenen Lauf anfühlt, sind nicht gemessen.
- Die Zustandsmarke mit Wechselnummer ist nicht durchgespielt: Ein gesperrtes Gerät, das einen Wechsel verpasst hat, kann die Marke einer anderen Nummer nicht prüfen und zeigt dann in einem rechtmäßigen Fall eine Warnung; wie oft das vorkommt, ist nicht gemessen.
- Wie viele solcher Stellen es insgesamt gibt, lässt sich nicht beweisen; die [Prüfliste](../reference/key-reach-checklist.md) sammelt Arten von Stellen, ist aber nicht vollständig.

[^proton-lumo]: Proton, Lumo security model, https://proton.me/blog/lumo-security-model
[^ciphersweet-security]: CipherSweet, Security Properties, https://ciphersweet.paragonie.com/security
[^openbao-transit-api]: OpenBao, Transit API, https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/secret/transit.mdx
[^openbao-policies]: OpenBao, Policies, https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/concepts/policies.mdx
[^rfc7541]: RFC 7541, HPACK, https://www.rfc-editor.org/rfc/rfc7541
