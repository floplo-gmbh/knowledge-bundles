---
id: concept:per-user-keys
type: concept
title: "Schlüssel je Nutzer und Umschläge"
description: "Jeder Nutzer soll einen eigenen Schlüssel haben, der verpackt neben den Daten liegt; das macht Wechsel, Löschen und das Erkennen von Massenabrufen möglich."
tags: [grundsatz, schluessel]
relations:
  - predicate: uses
    target: concept:key-service
  - predicate: uses
    target: concept:protection-levels
  - predicate: decided_in
    target: decision:search-strategy
status: draft
generated: { by: claude/fable-5.2, at: 2026-12-09T14:58:41+01:00 }
sources:
  - id: owasp-cryptostorage
    resource: https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
    title: "OWASP Cryptographic Storage Cheat Sheet"
  - id: ciphersweet-security
    resource: https://ciphersweet.paragonie.com/security
    title: "CipherSweet, Security Properties"
  - id: libsodium-xchacha
    resource: https://doc.libsodium.org/secret-key_cryptography/aead/chacha20-poly1305/xchacha20-poly1305_construction
    title: "libsodium, XChaCha20-Poly1305 construction"
  - id: openbao-transit
    resource: https://openbao.org/docs/secrets/transit/
    title: "OpenBao, Transit Secrets Engine"
  - id: openbao-transit-api
    resource: https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/secret/transit.mdx
    title: "OpenBao, Transit API"
---

# Schlüssel je Nutzer und Umschläge

## Worum es geht

Jedes Konto soll einen eigenen [Nutzerschlüssel](../glossary/user-key.md) bekommen. Er verschlüsselt die Inhalte dieses einen Nutzers. Der Nutzerschlüssel selbst soll nie offen liegen, sondern verpackt in einem [Umschlag](../glossary/envelope.md) in der Datenbank, direkt neben den Daten. Wer den Umschlag öffnen kann, entscheidet die [Schutzstufe](../glossary/protection-level.md): im [Grundschutz](../glossary/baseline-protection.md) der [Schlüsseldienst](../glossary/key-service.md) (siehe [Getrennter Schlüsseldienst](key-service.md)), im [Tresor](../glossary/vault.md) das Gerät des Nutzers.

Ein gemeinsamer Schlüssel für alle wäre einfacher. Er hätte aber drei Nachteile: Ein einziger Diebstahl öffnet alles, das Löschen eines Nutzers ginge nicht per Schlüssel, und ein Massenabruf von Schlüsseln wäre nicht von normalem Betrieb zu unterscheiden.

## Wie es funktioniert

**Envelope-Verfahren.** Der Fachbegriff „Envelope“ meint zwei Schichten: Ein Datenschlüssel verschlüsselt die Daten, ein übergeordneter Schlüssel verschlüsselt den Datenschlüssel. OWASP beschreibt das als Muster mit einem Data Encryption Key (DEK) und einem Key Encryption Key (KEK), der getrennt vom DEK liegt und mindestens so stark sein soll.[^owasp-cryptostorage] Die empfohlene Kette sieht so aus: Entsiegelungsschlüssel des Dienstes, darunter der [Zweck-Schlüssel](../glossary/purpose-key.md) „Nutzerschlüssel verpacken“ im Schlüsseldienst (er verlässt den Dienst nie), darunter der Nutzerschlüssel (in der Anwendung erzeugt, vom Schlüsseldienst verpackt), darunter das einzelne Feld.

**Verpackung an Konto und Zweck gebunden.** Der Zweck-Schlüssel ist abgeleitet (`derived=true`): Der Schlüsseldienst verlangt bei jedem Verpacken und Entpacken einen `context` aus Umgebung, Anwendung, Zweck und Konto.[^openbao-transit-api] Ein verpackter Nutzerschlüssel aus einem anderen Konto, einer anderen Umgebung oder einem anderen Zweck lässt sich so nicht entpacken. Ohne diese Bindung könnte jemand, der nur in die Datenbank schreiben kann, den Umschlag eines fremden Kontos in die Spalte des eigenen Kontos kopieren und von der Anwendung entpacken lassen. Rechte je Rolle und Pfad stehen in [Getrennter Schlüsseldienst](key-service.md).

**Art-Angabe an der Verpackung.** Jeder Umschlag trägt, woher sein äußerer Schlüssel kommt (im Grundschutz „Schlüsseldienst“, im Tresor „Tresor“). Die Stelle, die einen Nutzerschlüssel öffnet, wählt die Quelle nach dieser Art. So bleibt der Rest der Anwendung beim Einführen des Tresors unverändert.

**Bindung der Zeile an Konto und Spalte.** Bei der Verschlüsselung lässt sich zusätzlich eine Angabe mitgeben, die nicht verschlüsselt, aber mit geprüft wird, im Fachwort Associated Data. Wird die verschlüsselte Zeile später an eine andere Stelle kopiert, schlägt die Prüfung fehl. CipherSweet empfiehlt, den Primärschlüssel als Associated Data jedes Feldes zu nutzen, damit ein böswilliger Administrator keine Werte zwischen Zeilen vertauschen kann.[^ciphersweet-security] Empfohlen: Tabelle, Spalte, Primärschlüssel, Anwendung, Umgebung, Formatversion und Schlüsselversion fließen ein, längenpräfixiert kodiert (jedes Feld mit seiner Länge davor), damit zwei verschiedene Kombinationen nie dieselben Bytes ergeben. Eine Zeile aus der Testumgebung soll so nicht mit einem anderen Schlüssel als gültig durchgehen, und eine Zeile lässt sich nicht auf eine ältere Format- oder Schlüsselversion zurücksetzen. Als Verfahren sind XChaCha20-Poly1305 (libsodium) oder AES-256-GCM vorgesehen; bei XChaCha20-Poly1305 sind zufällige Nonces sicher, solange eine Nonce je Schlüssel nie doppelt vorkommt.[^libsodium-xchacha] AES-GCM hat eine kürzere Nonce und damit eine Obergrenze: Für die AES-GCM-Schlüssel des Schlüsseldienstes nennt dessen Doku etwa 2^32 Verschlüsselungen je Schlüsselversion und beruft sich auf die NIST-Veröffentlichung 800-38D.[^openbao-transit] Dieselbe Grenze gilt für einen Nutzerschlüssel, mit dem die Anwendung selbst per AES-GCM und zufälliger Nonce verschlüsselt (eigene Übertragung). Ein Schlüssel je Nutzer hält die Zahl klein; wer AES-GCM wählt, schätzt sie trotzdem und wechselt den Nutzerschlüssel vorher. Empfohlen ist deshalb XChaCha20-Poly1305, wo es die Bibliothek anbietet.

**Formatversion je Zeile.** Jeder Wert trägt eine Formatversion und eine Schlüsselversion. Alt und neu liegen so nebeneinander lesbar, und das Nachverschlüsseln des Bestands läuft bei laufendem Betrieb. OWASP rät bei der Rotation zu Entschlüsseln und Neuverschlüsseln oder zu einer Schlüssel-ID je Datensatz mit mehreren aktiven Schlüsseln.[^owasp-cryptostorage]

**Das Byte-Format legst du selbst fest.** Der Entwurf gibt kein Byte-Format vor, weil es an der gewählten Bibliothek hängt. Schreibe es auf, bevor der erste Datensatz verschlüsselt wird: Reihenfolge und Länge von Formatversion, Schlüsselversion, Nonce, Chiffretext und Prüfwert, dazu die Kodierung der Associated Data (Breite und Byte-Reihenfolge des Längenpräfixes, Zeichenkodierung der Felder). Ein Beispiel, keine Vorgabe: ein Byte Formatversion, vier Byte Schlüsselversion, die Nonce, dann der Chiffretext mit angehängtem Prüfwert. Gemeinsame Testwerte (gleiche Eingabe, gleiche Bytes) laufen in jeder Umgebung, die liest oder schreibt, also in der Anwendung und im KI-Dienst.

**Schlüsselwechsel, wiederaufnehmbar.** Der Wechsel eines Nutzerschlüssels ist ein Ablauf mit Stand-Abfrage, der nach einem Abbruch weiterläuft und sich auf ein Konto begrenzen lässt. Das Umpacken des Zweck-Schlüssels geht ohne Neuverschlüsseln der Inhalte: Die Transit-Funktion von OpenBao fügt bei einer Rotation eine neue Schlüsselversion hinzu, alter Chiffretext bleibt lesbar, und „Rewrap“ verschlüsselt ihn ohne Klartext unter der neuesten Version neu.[^openbao-transit] Der Zweck-Schlüssel dreht sich automatisch nach einem festen Abstand (`auto_rotate_period`), damit kein Schlüssel ewig gilt.[^openbao-transit-api] Wichtig: Schlüsselversionen im Dienst werden nicht unter den Stand gekürzt, den die ältesten Sicherungen noch brauchen.

**Nutzerschlüssel erneuern nach Verdacht.** Der Schlüsselwechsel oben packt nur um. Ist ein Nutzerschlüssel oder R samt Datenbank vielleicht abgeflossen, hilft nur ein neuer Nutzerschlüssel, mit dem der Bestand neu verschlüsselt wird. Das ist eine eigene Folgerung aus den Bausteinen dieses Entwurfs (wiederaufnehmbarer Schlüsselwechsel und das Einschalten des Tresors, siehe [Ein Tresorschlüssel, drei Umschläge](vault-key.md)), nicht erprobt.

- **Grundschutz:** ein angekündigter Betreiberlauf für ein Konto, eine Liste von Konten oder alle. Er erzeugt einen neuen Nutzerschlüssel in der Anwendung und im KI-Dienst, verschlüsselt den Bestand wiederaufnehmbar neu (Stand-Abfrage, Neues sofort unter dem neuen Schlüssel, Altes Stück für Stück) und vernichtet die alte Verpackung erst, wenn keine Zeile mehr darunter liegt. Die Neuverschlüsselung ist eine Sammelarbeit der Rolle „Neuverschlüsselung“ ([Getrennter Schlüsseldienst](key-service.md)) und braucht in der [Bremse nach Konten](account-brake.md) ein angekündigtes, größeres Budget.
- **Tresor:** geht nur mit dem Nutzer, weil nur sein Gerät den [Tresorschlüssel](../glossary/vault-key.md) hat. Ein fünfter [Steuer-Ablauf](../glossary/control-flow.md), „Schlüssel erneuern“, bekommt den Tresorschlüssel und läuft wie das Einschalten: ein neuer Tresorschlüssel (neues R ab [Wechselnummer](../glossary/rotation-number.md) 0 und neuer Prüfschlüssel der [Zustandsmarke](../glossary/state-mark.md)), ein neuer Nutzerschlüssel in beiden Diensten, neue Umschläge der Wege und neue Wörter. Der Bestand wird neu verschlüsselt, solange der Nutzer aktiv ist; der alte Nutzerschlüssel bleibt unter dem neuen Schlüssel mitverpackt, bis keine Zeile mehr darunter liegt. Der Betreiber kann den Ablauf nicht erzwingen; er kann nur eine [Marke](../glossary/mark.md) „Erneuern empfohlen“ setzen, die die Anwendung beim nächsten Entsperren zeigt. Wer in die Datenbank schreiben kann, kann diese Marke auch löschen.
- **Anlässe:** nach einem Notfall für die Konten, deren Schlüssel abgerufen wurden (Liste aus Prüfprotokoll und Bremse, ohne solche Liste alle Konten, siehe „Notfall: Zugang der Anwendung sperren“ in [Getrennter Schlüsseldienst](key-service.md)); bei Verdacht, dass R oder Tresorschlüssel samt Datenbank abgeflossen sind; auf Wunsch des Nutzers. Meldepflichten sind je Fall zu prüfen ([E-Mail verschlüsseln oder auslagern?](../decisions/email-handling.md), Abschnitt zu Art. 33 und 34, und die offenen Rechtsfragen in [Grenzen je Schutzstufe](../reference/limits.md)).
- **Grenzen:** Was schon kopiert ist, bleibt lesbar. In alten Sicherungen liegt die alte Verpackung bis zu deren Ablauf; wer den alten Schlüssel hat und eine alte Sicherung stiehlt, liest deren Stand, aber nichts später Geschriebenes mehr. Im Tresor dauert die Neuverschlüsselung so lange, wie der Nutzer wegbleibt; bis dahin liegt der alte Stand unter dem alten Schlüssel, der in der neuen Verpackung noch steckt.

**Löschen per Schlüsselvernichtung.** Wird ein Konto gelöscht, wird der Nutzerschlüssel in der Datenbank sofort vernichtet; die Inhalte dort sind dann nicht mehr lesbar. In Sicherungen liegt der verpackte Nutzerschlüssel bis zu deren Ablauf weiter; dort ist die Löschung nicht stärker als normales Löschen. Das Verfahren heißt auf Englisch Crypto-Shredding und setzt einen eigenen Schlüssel je Löschgegenstand voraus. Empfohlen ist, erst den KI-Dienst zu leeren und danach den Schlüssel zu vernichten. Es gibt Grenzen:

- Die Vernichtung trifft nur, was unter dem Nutzerschlüssel liegt. [Suchwert](../glossary/blind-index.md) und [Deckname](../glossary/pseudonym.md) sind Prüfwerte aus Schlüsseln, die für alle Konten gelten; sie bleiben stehen und bleiben personenbezogen. Wer den Suchwert-Schlüssel benutzen kann, prüft damit weiter, ob eine geratene Adresse ein Konto hatte, und am Deckname hängen im KI-Dienst weiter Zeitpunkte und Zähler. Zum Löschen eines Kontos gehört deshalb das gewöhnliche Löschen dieser Zeilen: Suchwerte, der Deckname mit allem, was an ihm hängt (auch Zähler und Einträge in Zwischenspeichern), Metadaten, der öffentliche Schlüssel des [Briefkastens](../glossary/mailbox.md) und die verschlüsselten Objekte in der Dateiablage. Der Deckname wird aus der Konto-Kennung berechnet; die Zeilen im KI-Dienst werden also gelöscht, solange die Kennung noch da ist.
- In Sicherungen wirkt die Vernichtung erst nach deren Ablauf (Größenordnung: einige Wochen, passend zur Löschsperre der Sicherungen des Schlüsseldienstes), weil dort der verpackte Nutzerschlüssel noch liegt.
- Wird eine Sicherung zurückgespielt, sind gelöschte Konten wieder lesbar. Deshalb führt das System eine Löschliste, die einen Restore übersteht, und arbeitet sie nach jedem Zurückspielen ab, bevor das System wieder Anfragen annimmt.
- Klartextkopien in Zwischenspeichern, Suchindizes, Exporten oder Protokollen machen das Verfahren wirkungslos. Dafür gibt es die [Prüfliste](../reference/key-reach-checklist.md).
- Ob Aufsichtsbehörden die Schlüsselvernichtung als Löschung im Sinn der DSGVO ansehen, ist in den gesichteten Quellen nicht belegt.

**Massenabruf als Erkennungssignal.** Nur bei einem Schlüssel je Nutzer sagt ein Massenabruf etwas aus: Ein Abruf entspricht einem Nutzer. Ein gemeinsamer Schlüssel hätte nur einen Abruf. Wie der Alarm arbeitet, steht in [Getrennter Schlüsseldienst](key-service.md). Er erkennt, er verhindert nichts.

## Was es nicht leistet

- Wer den Schlüsseldienst und die Datenbank zugleich hat, liest im Grundschutz alles. Der Nutzerschlüssel je Nutzer ändert das nicht, er macht es nur erkennbar. Wer die Anwendung ändern kann, liefert auch einen anderen `context`; die Bindung schützt nur vor dem, der in die Datenbank schreibt.
- Verschlüsselte Felder lassen sich nicht per SQL filtern, sortieren oder indexieren, außer über einen [Suchwert](../glossary/blind-index.md) (siehe [Suchwert mit geheimem Schlüssel](blind-index.md)); die Suche läuft deshalb in der Anwendung ([Suche und Vektorvergleich in der Anwendung](search-in-application.md)); die Wahl dazu steht in [Wie suchen, wenn alles verschlüsselt ist?](../decisions/search-strategy.md).[^owasp-cryptostorage]
- Metadaten bleiben lesbar, soweit SQL darauf filtert: Zeitpunkte, Zähler, Größen, Zahl der Chats.
- Mandanten (mehrere Organisationen in einer Anwendung) kennt der Entwurf nicht; die kleinste Einheit ist das Konto. Gibt es Mandanten, gehört ihre Kennung in den `context` und in die Associated Data, und in die Eingabe des Suchwerts, wenn derselbe Wert in zwei Mandanten vorkommen darf. Ein eigener Schlüssel je Mandant zwischen Zweck-Schlüssel und Nutzerschlüssel lohnt nur, wenn ein Mandant als Ganzes per Schlüsselvernichtung gelöscht werden soll; ausgearbeitet ist das nicht.
- Öffentliche Daten (Anzeigename, öffentliche Beiträge) bleiben unverschlüsselt. Ob eine Zeile verschlüsselt wird, entscheidet die Anwendung und gibt dem Baustein nur die Auskunft „ja/nein, mit welchem Nutzer“.
- Das Format und die Schlüsselhierarchie sind nach dem Verschlüsseln des Bestands kaum noch änderbar. Das macht den Entwurf der Bausteine zum riskantesten Teil.

Weiter mit [Getrennter Schlüsseldienst](key-service.md).

## Stand

**Empfohlen:**

- Ein Schlüssel je Nutzer; Art-Angabe an der Verpackung; Verpackung abgeleitet, gebunden an Umgebung, Anwendung, Zweck und Konto; Associated Data aus Tabelle, Spalte, Primärschlüssel, Anwendung, Umgebung, Formatversion und Schlüsselversion, längenpräfixiert; Formatversion und Schlüsselversion je Wert; Schlüsselwechsel wiederaufnehmbar; Erneuern des Nutzerschlüssels nach Verdacht (Betreiberlauf im Grundschutz, Steuer-Ablauf im Tresor).
- Löschen per Schlüsselvernichtung, mit Wirkung in Sicherungen erst nach deren Ablauf (Größenordnung: einige Wochen) und einer Löschliste nach jedem Zurückspielen; dazu das gewöhnliche Löschen von Suchwerten, Deckname, Metadaten und Dateiobjekten.
- Byte-Format vor dem ersten verschlüsselten Datensatz festlegen und mit gemeinsamen Testwerten in jeder beteiligten Umgebung prüfen.
- XChaCha20-Poly1305 vor AES-GCM, wo die Bibliothek es anbietet.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Sicherungen, Abzüge und Entwicklungskopien“ und „Schlüssel in Konfiguration und Umgebung“.
- Werte, die nicht unter dem Nutzerschlüssel liegen, überleben die Schlüsselvernichtung: Suchwerte, Decknamen, Metadaten.

**Ungeprüft oder offen:**

- Die Wahl der Bibliothek für Feldverschlüsselung und Suchwert ist offen; nutzen Anwendung und KI-Dienst nicht dieselbe Bibliothek, müssen ihre Chiffrat-Formate übereinstimmen; erprobt ist das nicht.
- Rotation des Entsiegelungsschlüssels des Dienstes ist nicht beschrieben.
- „Schlüssel erneuern“ ist nicht erprobt: Ob der alte Nutzerschlüssel unter dem neuen mitverpackt bleiben kann, ohne den Zustandsbeweis zu stören, wie lange die Neuverschlüsselung im Tresor bei einem seltenen Nutzer dauert und wie viele Nutzer die Marke „Erneuern empfohlen“ befolgen, ist nicht gemessen.
- Welche Aufbewahrungsdauer der Sicherungen zu einem System passt, hängt vom Betrieb ab und ist nicht gemessen; „einige Wochen“ ist eine Größenordnung, kein Wert.
- Welche Spalten verschlüsselt werden, hängt vom jeweiligen System ab und ist nicht festgelegt.
- Das Byte-Format ist nicht festgelegt; das Beispiel im Text ist nicht erprobt.
- Mandanten sind nicht ausgearbeitet.
- Die Übertragung der Grenze von etwa 2^32 Verschlüsselungen auf den Nutzerschlüssel ist eine eigene Folgerung; die NIST-Veröffentlichung selbst wurde hier nicht gelesen.
- Dass die Ableitung mit `context` bei der eingesetzten Version den Nutzerschlüssel-Umschlag an Konto und Zweck bindet, ist an der Doku und mit einem Test zu belegen; ohne Bindung gilt die Aussage zum Tausch von Umschlägen nicht.

[^owasp-cryptostorage]: OWASP Cryptographic Storage Cheat Sheet, https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
[^ciphersweet-security]: CipherSweet, Security Properties, https://ciphersweet.paragonie.com/security
[^libsodium-xchacha]: libsodium, XChaCha20-Poly1305 construction, https://doc.libsodium.org/secret-key_cryptography/aead/chacha20-poly1305/xchacha20-poly1305_construction
[^openbao-transit]: OpenBao, Transit Secrets Engine, https://openbao.org/docs/secrets/transit/
[^openbao-transit-api]: OpenBao, Transit API, https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/secret/transit.mdx
