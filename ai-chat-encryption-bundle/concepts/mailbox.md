---
id: concept:mailbox
type: concept
title: "Briefkasten für spätere Ergebnisse"
description: "Der Server soll jederzeit etwas für einen Tresor-Nutzer ablegen, aber nur mit dem Schlüssel des Nutzers wieder öffnen können: ein Schlüsselpaar je Konto mit einer Sealed Box, nur als Eingang, mit Marken gegen Tausch und Einschleusen."
tags: [grundsatz, tresor, dateien]
relations:
  - predicate: uses
    target: concept:vault-key
  - predicate: uses
    target: concept:key-per-request
status: draft
generated: { by: claude/opus-5.5, at: 2026-12-09T08:10:00+01:00 }
sources:
  - id: libsodium-sealed
    resource: https://libsodium.gitbook.io/doc/public-key_cryptography/sealed_boxes
    title: "libsodium, Sealed boxes"
  - id: proton-zero-access
    resource: https://proton.me/security/zero-access-encryption
    title: "Proton, Zero-access encryption"
  - id: openbao-transit-api
    resource: https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/secret/transit.mdx
    title: "OpenBao, Transit API (hmac, verify, abgeleitete Schlüssel, context)"
  - id: openbao-policies
    resource: https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/concepts/policies.mdx
    title: "OpenBao, Policies (Regeln je Pfad, denied_parameters)"
---

# Briefkasten für spätere Ergebnisse

## Worum es geht

Im [Tresor](../glossary/vault.md) hat der Server den Schlüssel nur während einer Anfrage oder eines Laufs ([Schlüssel nur während einer Anfrage oder eines Laufs](key-per-request.md)). Manche Ergebnisse entstehen aber erst danach, zum Beispiel ein Bild, das nach dem Ende der Anfrage fertig wird. Der Server soll es ablegen können, ohne den Schlüssel zu haben und ohne es später lesen zu können.

Dafür dient der [Briefkasten](../glossary/mailbox.md): Jedes Tresor-Konto hat ein Schlüsselpaar. Der öffentliche Teil liegt offen beim Konto. Der private Teil liegt mit einem Teilschlüssel des [Anfrage-Schlüssels](../glossary/request-key.md) R verpackt (R wird aus dem [Tresorschlüssel](../glossary/vault-key.md) abgeleitet), HKDF(R, „mailbox“). Wie ein Briefkasten mit Einwurfschlitz: Der Server kann jederzeit etwas einwerfen, öffnen kann es nur, wer R hat, also der Nutzer bei seiner nächsten Anfrage. Der Briefkasten ist nur ein Eingang: Er nimmt ausschließlich Lieferungen aus dem Hintergrund an, die ohne Schlüssel entstehen.

## Wie es funktioniert

**Schreiben jederzeit, lesen nur mit Schlüssel.** Als Verfahren dient im Entwurf die „Sealed Box“ von libsodium (eine Bibliothek für Verschlüsselung; sie verschlüsselt an einen öffentlichen Schlüssel). Der Absender erzeugt je Nachricht ein Wegwerf-Schlüsselpaar, verschlüsselt an den öffentlichen Schlüssel des Empfängers und löscht den geheimen Teil sofort. So kann auch der Absender, hier der Server, nicht mehr entschlüsseln. Die Sealed Box bietet keine Authentifizierung des Absenders, und das zugrunde liegende Verfahren (X25519) ist nicht quantensicher.[^libsodium-sealed] Dasselbe Muster nutzt Proton für eingehende E-Mail von Fremdanbietern: Sie wird beim Eintreffen im Klartext gelesen und sofort mit dem öffentlichen Schlüssel des Nutzers verschlüsselt, danach öffnet nur der private Schlüssel sie.[^proton-zero-access]

**Nur Eingang für Lieferungen aus dem Hintergrund.** Jede Datei hat einen eigenen [Dateischlüssel](../glossary/file-key.md), der nie für Neues wiederverwendet wird. Versiegelt, also an den öffentlichen Teil verschlossen, wird nur, was der [Hintergrundlauf](../glossary/background-run.md) ohne Schlüssel abliefert. Bestandsdateien und Dateien, die in einer Anfrage entstehen (etwa hochgeladene Chat-Fotos), kommen direkt unter den [Nutzerschlüssel](../glossary/user-key.md); dort liegt R vor. Im KI-Dienst braucht es keinen Briefkasten, weil dort jede Datei in einer Anfrage oder einem [Lauf](../glossary/run.md) entsteht; dort ist der Dateischlüssel mit dem Nutzerschlüssel des KI-Dienstes verpackt, nicht direkt mit dem [Teilschlüssel](../glossary/sub-key.md). Sonst wären die Dateien nach „Alle anderen Geräte sperren“ ([Sperren nur auf dem Gerät](device-lock.md)) unlesbar.

**Marken des Schlüsseldienstes.** Ohne Schutz könnte jemand, der nur in die Datenbank schreiben kann, den öffentlichen Schlüssel tauschen, versiegelte Dateischlüssel zwischen Dateien oder Konten verschieben, fremde Bilder einschleusen oder einen offenen Bildauftrag an ein anderes Konto hängen. Deshalb setzt der [Schlüsseldienst](../glossary/key-service.md) Marken (HMAC) mit zwei [Zweck-Schlüsseln](../glossary/purpose-key.md), drei Verwendungen:

- **[Marke](../glossary/mark.md) Briefkasten-Schlüssel** über (Konto, öffentlicher Schlüssel). Die Anfrage-Rolle setzt sie beim Einschalten des Tresors und bei der Reparatur; die Hintergrund-Rolle prüft sie vor jedem Versiegeln.
- **Marke Dateischlüssel** über (versiegelter Dateischlüssel, Konto, Datei). Nur die Hintergrund-Rolle setzt sie beim Ablegen; die Anfrage-Rolle prüft sie vor jedem Entsiegeln, also beim ersten Öffnen und beim Ausschalten.
- **Marke Auftrag** über (Zweck „Auftrag“, Konto, Kennung des Auftrags beim Bilddienst), mit dem Schlüssel der Marke Briefkasten-Schlüssel. Die Anfrage-Rolle setzt sie beim Einreichen im Rückruf; die Hintergrund-Rolle prüft sie vor dem Abholen. Das eigene Zweckfeld „Auftrag“ in der Eingabe hält sie von der Marke Briefkasten-Schlüssel auseinander.

Die prüfende Rolle bekommt auf den Schlüssel der Marke nur das Recht zum Prüfen (`verify`), nicht zum Bilden (`hmac`); sonst könnte sie die Marke selbst setzen.[^openbao-transit-api] Sammelanfragen (`batch_input`) sind für diese Rollen gesperrt, auch beim Prüfen: Prüfen erzeugt zwar keine Marke, aber in großen Mengen erlaubt es, erratene Eingaben gegen eine gespeicherte Marke durchzuprobieren (eigene Folgerung); laut Doku geht das über `denied_parameters` einer Zugriffsregel (ungeprüft).[^openbao-policies] Die Schnittstelle für HMAC kennt keinen `context`: Die Schlüssel der Marken sind deshalb nicht abgeleitet, und Konto und Zweck stehen längenpräfixiert in der Eingabe (jedes Feld mit vorangestellter Länge, damit „ab“+„c“ nicht wie „a“+„bc“ aussieht).[^openbao-transit-api] Wer eine gespeicherte Marke nachrechnet, gibt die Schlüsselversion aus der Marke mit, sonst passt sie nach jeder Drehung des Schlüssels nicht mehr. Scheitert eine Prüfung, wird das Bild verworfen, bei der Prüfung vor dem Versiegeln gar nicht versiegelt, bei der Prüfung vor dem Abholen nichts abgeholt, nichts wiederholt und ein [Sicherheitsereignis](../glossary/security-event.md) gemeldet.

**Erstes Öffnen.** Öffnet der Nutzer mit R eine versiegelte Datei zum ersten Mal, prüft die Anwendung zuerst die Marke Dateischlüssel, öffnet dann die Sealed Box, verpackt den Dateischlüssel unter den Nutzerschlüssel und löscht die versiegelte Fassung samt Marke. Danach ist die Datei eine normale Datei des Kontos. Beim Ausschalten des Tresors laufen alle noch nicht übernommenen Dateien zuerst durch diese Prüfung und Übernahme.

**Reparatur der Marke Briefkasten-Schlüssel.** Bei jedem Nachholen mit R leitet die Anwendung aus dem privaten Schlüssel den öffentlichen ab und vergleicht ihn mit dem gespeicherten. Weicht er ab oder ist die Marke Briefkasten-Schlüssel ungültig (zum Beispiel nach einem Tausch des öffentlichen Schlüssels), setzt sie den richtigen öffentlichen Schlüssel samt neuer Marke und meldet ein Sicherheitsereignis. Der Vergleich löst die Reparatur zusätzlich aus und ersetzt die Marke nicht. Der Nutzer bekommt einen Hinweis, dass der Schlüssel erneuert wurde. Das geschieht in einer Anfrage mit R, einmal je Nachholen ([Hintergrundarbeit ohne Schlüssel](background-without-key.md)), nicht bei jedem Öffnen.

**Bilder aus Hintergrundaufträgen.** Im Entwurf wird der Auftrag für ein Bild im [Rückruf](../glossary/callback.md) durch die Anfrage-Rolle eingereicht, im Tresor wie im [Grundschutz](../glossary/baseline-protection.md); bei Tresor-Konten liegt der Schlüssel dann noch vor. Beim Einreichen setzt die Anfrage-Rolle die Marke Auftrag. Der Hintergrundlauf, der später das fertige Bild abholt, soll keinen Prompt und keine Beschreibung lesen oder schreiben. Vor dem Abholen prüft er die Marke Auftrag mit `verify`, im Tresor wie im Grundschutz. Scheitert die Prüfung, holt er nichts ab, löscht den Auftrag beim Bilddienst und meldet ein Sicherheitsereignis; sonst könnte jemand, der nur in die Datenbank schreiben kann, einen offenen Auftrag eines fremden Kontos an sein eigenes hängen, und das Bild würde an ihn versiegelt (im Grundschutz unter seinem Nutzerschlüssel abgelegt). Das fertige Bild soll sofort abgeholt, versiegelt, mit der Marke Dateischlüssel versehen und beim Bilddienst gelöscht werden. Beim Abholen liegt das Bild kurz im Klartext auf dem Server; das ist ein weiteres [Lesefenster](../glossary/read-window.md), und es betrifft nur das Bild selbst. Bis der Nutzer zurückkommt, zeigt der Chat einen Platzhalter, dass das Bild noch entsteht.

**Einschalten des Tresors.** Beim Einschalten werden Bestandsdateien mit neuen Dateischlüsseln neu verschlüsselt, direkt unter dem neuen Nutzerschlüssel. Das läuft in der Anfrage-Rolle, Datei für Datei, als wiederaufnehmbarer Lauf wie bei den Nachrichten; Sammelanfragen werden dafür nicht benutzt. Alte Objekte samt ihren Versionen werden gelöscht.

**Kein lesbarer lokaler Spiegel.** Dateien gelten wie die verschlüsselten Spalten der Datenbank: In der Ablage und in jedem lokalen Zwischenspeicher liegen sie nur verschlüsselt, im Grundschutz wie im Tresor, auch hochgeladene Chat-Fotos und Vorschaubilder. Ein Zwischenspeicher vor der Ablage hält nur die verschlüsselten Bytes; entschlüsselt wird je Anfrage im Arbeitsspeicher, und die Antwort ist nicht zwischenspeicherbar. Ein lesbarer Zwischenspeicher, der nach einer Frist geleert wird, genügt nicht: Bis zur Löschung liegen darin genau die zuletzt genutzten Dateien lesbar, und wer die Platte abzieht oder auf das laufende System kommt, liest sie ohne einen Aufruf des Schlüsseldienstes, also ohne Begrenzung und ohne Meldung. Beim Einschalten des Tresors werden auch die Kopien unter den alten Dateischlüsseln gelöscht, in der Ablage wie im Zwischenspeicher. Die Kosten: Das Entschlüsseln selbst ist im Vergleich zum Abruf aus der Ablage billig (eigene Einschätzung, nicht gemessen); im Tresor kommt je Anzeige das Öffnen des Nutzerschlüssels mit R dazu. Wie lange die Auslieferung so dauert, ist offen; die Messung steht in den [Grenzen je Schutzstufe](../reference/limits.md#ungeprüfte-annahmen) (Auslieferzeit von Bildern ohne lokalen Spiegel). Die Grenze: Im Grundschutz schützt das gegen den Abzug von Platte, Ablage und Sicherung, nicht gegen jemanden, der den laufenden Server übernimmt. Er kann den [Schlüsseldienst](../glossary/key-service.md) aufrufen wie die Anwendung und so auch Dateien öffnen; der Gewinn ist nur, dass er dafür diesen Weg gehen muss, der begrenzt und gemeldet, aber nicht verhindert wird (siehe [Bedrohungsbild](threat-model.md)).

**Warum der Browser die Dateien nicht selbst entschlüsselt.** Möglich wäre es, es bringt hier aber nach eigener Einschätzung wenig. Liest die KI hochgeladene Fotos oder erzeugt sie Bilder, sieht der Server den Klartext ohnehin: beim Lesen und, bei einem erzeugten Bild, kurz beim Abholen (siehe [Lesefenster](../glossary/read-window.md) oben). Gewonnen wäre, soweit wir sehen, nur, dass der Server beim Ausliefern nicht entschlüsselt. Dafür bräuchte es einen zweiten Schlüsselweg in den Browser, denn im Entwurf leitet nur der Server die Teilschlüssel aus R ab (siehe [Ein Tresorschlüssel, drei Umschläge](vault-key.md)); Vorschaubilder müssten im Browser entstehen; und im Grundschutz hält der Server den Schlüssel ohnehin. Anders ist es bei Dateien, die die KI nie lesen muss, etwa Dateien, die Nutzer einander schicken: Dort wäre Verschlüsseln vor dem Hochladen und Entschlüsseln im Browser ein echter Weg mit [Ende-zu-Ende-Verschlüsselung](../glossary/e2e.md) (eigene Einschätzung).

## Was es nicht leistet

- **Gegen den Betreiber hilft es nicht:** Wer den Schlüsseldienst und den Code der Anwendung kontrolliert, kann Marken selbst setzen und den öffentlichen Schlüssel tauschen. Die Marken schützen gegen jemanden, der nur in die Datenbank schreiben kann: Tausch des öffentlichen Schlüssels, Tausch von Dateischlüsseln zwischen Dateien oder Konten und Einschleusen fremder Bilder und Umhängen eines offenen Bildauftrags an ein anderes Konto fallen bei der Prüfung auf. Ausgenommen ist das Wiedereinspielen älterer, einmal gültiger Paare aus Wert und Marke (nächster Punkt). Die Aufteilung auf prüfende und bildende Rollen wirkt gegen einen Eindringling auf dem Anwendungsserver nur, wenn die Zugänge in getrennten Prozessen oder auf getrennten Rechnern liegen.
- **Wer nur in die Datenbank schreiben kann, spielt Altes wieder ein oder löscht:** Die Marken binden weder Zeit noch Version. Ein älteres, einmal gültiges Paar aus öffentlichem Schlüssel und Marke, etwa aus einer Sicherung oder aus der Zeit vor einem erneuten Einschalten, besteht die Prüfung weiter; Lieferungen gehen dann bis zum nächsten Nachholen an einen Schlüssel, den niemand mehr öffnen kann, und sind verloren (eigene Folgerung). Versiegelte Lieferungen kann er außerdem unbemerkt löschen.
- **Eindringling mit dem Zugang der Anfrage-Rolle:** Er kann einen eigenen öffentlichen Schlüssel samt gültiger Marke bei beliebigen Konten setzen; Lieferungen gehen dann bis zum nächsten Nachholen mit R an ihn, auch nach seinem Rauswurf. Erst der Vergleich beim Nachholen findet die Abweichung. Auch die Marke Auftrag kann er bilden. Ergebnisse, die in der Zwischenzeit an einen falschen Schlüssel versiegelt wurden, gehen nach der Reparatur verloren.
- Wer R abgreift, öffnet über die Anwendung auch den Briefkasten, weil der private Teil unter HKDF(R, „mailbox“) liegt ([Schlüssel nur während einer Anfrage oder eines Laufs](key-per-request.md)).
- Der Briefkasten schützt gespeicherte Dateien, nicht vor einer geänderten Anwendung, die R mitschneidet.
- Ein Bilddienst und die Modellanbieter sehen Prompt und Bild beim Verarbeiten; wie lange sie beides aufbewahren, ist nicht geprüft.
- Wird die Datenbank zurückgesetzt oder verliert ein Nutzer das Geheimnis, bleibt der Inhalt des Briefkastens verschlossen.

Weiter mit [Hintergrundarbeit ohne Schlüssel](background-without-key.md).

## Stand

**Empfohlen:**

- Schlüsselpaar je Tresor-Konto mit Sealed Box als reiner Eingang für Lieferungen aus dem Hintergrund; Marken mit zwei Schlüsseln (Briefkasten-Schlüssel, Dateischlüssel) und einer dritten Verwendung als Marke Auftrag, mit Prüfung vor jedem Versiegeln, Entsiegeln und Abholen; Reparatur der Marke einmal je Nachholen; Bestandsdateien und Uploads direkt unter dem Nutzerschlüssel; keine lesbare lokale Kopie in beiden Stufen, ein Zwischenspeicher hält nur verschlüsselte Bytes, entschlüsselt wird je Anfrage im Arbeitsspeicher; Auftrag im Rückruf.
- Die Alternative, den Briefkasten zu streichen und fertige Bilder beim Bilddienst liegen zu lassen, wird verworfen: Das Bild läge dort lesbar, bis der Nutzer zurückkommt. Ebenso verworfen: `crypto_box` mit Server-Identität (der Absender könnte mitentschlüsseln, Serverschlüssel plus Datenbank öffneten den Briefkasten). Verworfen ist auch ein lesbarer Zwischenspeicher mit Löschfrist: Er hält genau die zuletzt genutzten Dateien lesbar, ohne Umweg über den begrenzten und gemeldeten Schlüsseldienst (gegen die Übernahme des laufenden Servers im Grundschutz hilft der Verzicht trotzdem nicht ganz). Für Dateien, die die KI liest, verworfen: das Entschlüsseln im Browser, weil der Server den Klartext ohnehin sieht und es einen zweiten Schlüsselweg und Vorschaubilder im Browser bräuchte.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Dateien und Medien“.

**Ungeprüft oder offen:**

- Wie lange der Bilddienst Prompt und Bild in Protokollen und Sicherungen behält, ist ungeprüft.
- Wie lange die Auslieferung ohne lesbaren Spiegel dauert und was das Entschlüsseln je Anfrage kostet, ist nicht gemessen.
- Dass der Bilddienst nach dem Abholen löscht, ist eine Annahme; sie ist an der Schnittstelle des eingesetzten Bilddienstes zu prüfen.
- Aus der Doku des Schlüsseldienstes übernommen, nicht ausprobiert: `verify` auf einem Schlüssel ohne `hmac`-Recht, Sperre von `batch_input` per `denied_parameters`.
- Nebenstellen der Dateien (Vorschaubilder, Medien-Zwischenablagen, Anhänge) sind nicht vollständig erfasst; die [Prüfliste](../reference/key-reach-checklist.md) nennt die Arten von Fundstellen.

[^libsodium-sealed]: libsodium, Sealed boxes, https://libsodium.gitbook.io/doc/public-key_cryptography/sealed_boxes
[^proton-zero-access]: Proton, Zero-access encryption, https://proton.me/security/zero-access-encryption
[^openbao-transit-api]: OpenBao, Transit API, https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/secret/transit.mdx
[^openbao-policies]: OpenBao, Policies, https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/concepts/policies.mdx
