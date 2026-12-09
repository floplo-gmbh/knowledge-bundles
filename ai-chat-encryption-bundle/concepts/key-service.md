---
id: concept:key-service
type: concept
title: "Getrennter Schlüsseldienst"
description: "Ein eigener Server hält je Zweck einen Schlüssel mit Rechten je Rolle, verpackt und entpackt Nutzerschlüssel nur für die Anwendung, bremst und meldet Massenabrufe und muss Ausfall und Totalverlust überstehen."
tags: [grundsatz, schluesseldienst, betrieb]
relations:
  - predicate: uses
    target: concept:per-user-keys
  - predicate: decided_in
    target: decision:key-service-choice
  - predicate: decided_in
    target: decision:operator-access
status: draft
generated: { by: claude/fable-5.2, at: 2026-12-09T14:58:41+01:00 }
sources:
  - id: openbao-transit
    resource: https://openbao.org/docs/secrets/transit/
    title: "OpenBao, Transit Secrets Engine"
  - id: openbao-seal
    resource: https://openbao.org/docs/concepts/seal/
    title: "OpenBao, Seal/Unseal"
  - id: openbao-static-seal
    resource: https://openbao.org/docs/configuration/seal/static/
    title: "OpenBao, Static Key Seal"
  - id: openbao-transit-api
    resource: https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/secret/transit.mdx
    title: "OpenBao, Transit API (Schlüssel anlegen, HMAC, Prüfen, Sammelanfragen)"
  - id: openbao-policies
    resource: https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/concepts/policies.mdx
    title: "OpenBao, Regeln je Pfad (Policies)"
  - id: openbao-quotas
    resource: https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/system/rate-limit-quotas.mdx
    title: "OpenBao, Rate-Limit-Quotas"
  - id: openbao-listener
    resource: https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/configuration/listener/tcp.mdx
    title: "OpenBao, TCP-Listener"
  - id: openbao-auth
    resource: https://openbao.org/docs/auth/
    title: "OpenBao, Anmeldeverfahren für Anwendungen (Auth-Methode)"
  - id: openbao-audit
    resource: https://openbao.org/docs/audit/
    title: "OpenBao, Audit Devices"
  - id: vault-ratelimit
    resource: https://developer.hashicorp.com/vault/docs/configuration/create-rate-limit-quota
    title: "Vault, Create a rate limit quota"
  - id: openbao-health
    resource: https://openbao.org/api-docs/system/health/
    title: "OpenBao, /sys/health"
  - id: openbao-raft
    resource: https://openbao.org/docs/internals/integrated-storage/
    title: "OpenBao, Integrated Storage (Raft)"
  - id: openbao-operator-raft
    resource: https://openbao.org/docs/commands/operator/raft/
    title: "OpenBao, operator raft"
  - id: openbao-tokens
    resource: https://openbao.org/docs/concepts/tokens/
    title: "OpenBao, Tokens (Root-Token)"
  - id: owasp-keymgmt
    resource: https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html
    title: "OWASP Key Management Cheat Sheet"
  - id: owasp-cryptostorage
    resource: https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
    title: "OWASP Cryptographic Storage Cheat Sheet"
  - id: openbao-approle-api
    resource: https://openbao.org/docs/api/auth/approle/
    title: "OpenBao, AppRole-API (Secret-ID zerstören)"
  - id: openbao-leases-api
    resource: https://openbao.org/docs/api/system/leases/
    title: "OpenBao, Leases-API (revoke-prefix)"
  - id: openbao-auth-disable
    resource: https://openbao.org/docs/commands/auth/disable/
    title: "OpenBao, auth disable"
  - id: slack-status-2510
    resource: https://slack-status.com/2025-10/5284833cf8e69243
    title: "Slack System Status, 22. Oktober 2025"
---

# Getrennter Schlüsseldienst

## Worum es geht

Im [Grundschutz](../glossary/baseline-protection.md) liegt der [Nutzerschlüssel](../glossary/user-key.md) verpackt neben den Daten. Die Verpackung öffnet ein eigener Server, der [Schlüsseldienst](../glossary/key-service.md). Er verschlüsselt und entschlüsselt, ohne die Daten zu speichern, und gibt seine Schlüssel nie heraus. Als Beispiel für diese Klasse von Software steht hier OpenBao: Die Transit-Funktion verschlüsselt, entschlüsselt, signiert und bildet HMAC, ohne die Daten zu speichern.[^openbao-transit] OWASP rät für Schlüssel zu HSM, Cloud-KMS oder Secrets-Manager und ausdrücklich von Umgebungsvariablen ab.[^owasp-cryptostorage] Welche Art Dienst gewählt wird, welche Fähigkeiten ein anderer Dienst mitbringen muss und welche es neben OpenBao gibt, steht in [Welcher Schlüsseldienst?](../decisions/key-service-choice.md). Die Namen in dieser Seite (`derived`, `context`, `batch_input`) sind die des Beispiels.

Der Zweck der Trennung: Ein Dump der Anwendungsdatenbank und der Schlüsseldienst sollen nie zusammen liegen. Die Sicherungen der Anwendungen sollen keinen Abzug des Schlüsseldienstes enthalten.

Dieses Bundle ist ein Referenzentwurf. Er ist nicht erprobt und nicht unabhängig begutachtet. Prüfe jede Aussage selbst, bevor du sie nachbaust.

## Wie es funktioniert

**Eigener Server, eigene Zugänge.** Der Dienst läuft auf einem eigenen Server. Eine Firewall lässt den Port nur vom Anwendungsserver und aus dem VPN zu, die Verbindung ist durch TLS geschützt, SSH geht nur über das VPN und mit einem eigenen Schlüssel. Je Anwendung gibt es einen eigenen Schlüsselbereich. Der KI-Dienst bekommt einen eigenen Bereich, der keine Rechte auf die Schlüssel der Anwendung hat. Als Anmeldung dient je Rolle eine eigene Maschinen-Anmeldung: Die Geheimnisse haben eine Lebensdauer und eine Nutzungszahl und lassen sich an Netzbereiche binden; OpenBao bietet das als eigene Anmeldemethode an.[^openbao-auth] Die Lebensdauer ist begrenzt: so kurz, dass ein verlorener Zugang nicht lange gilt, und so lang, dass der Wechsel wenig Aufwand macht (Regel ohne Zahl). Ein Alarm meldet das Ablaufen einige Wochen vorher.

**Rollen nach Aufgabe.** Es gibt fünf Rollen, jede mit eigenem Zugang und eigener Regel. Eine Regel gilt je Pfad und kann einzelne Parameter verbieten.[^openbao-policies]

- **Anfrage:** bedient die Anfragen der Nutzer, auch die Rückruf-Schnittstelle der Anwendung.
- **Hintergrund:** führt Arbeit ohne Nutzer aus, zum Beispiel [Hintergrundläufe](../glossary/background-run.md).
- **Verwaltung:** liest nur mit Freigabe und Protokoll.
- **Neuverschlüsselung:** packt Bestände auf die neueste Schlüsselversion um.
- **Wartung:** dreht Schlüssel und stellt Versionen ein, ohne Daten zu verarbeiten.

Keine Rolle darf Schlüssel exportieren; eine Wiederherstellung geht nur aus der verschlüsselten Sicherung des Schlüsseldienstes (siehe „Sicherung“ unten), nie durch einen Export aus dem laufenden Dienst. Anlegen und Drehen darf nur die Wartung. An den Einstellungen eines Schlüssels darf sie nur `auto_rotate_period` und `min_decryption_version` ändern; eine Regel mit `allowed_parameters` soll das erzwingen.[^openbao-policies] Die übrigen Einstellungen, zum Beispiel `exportable`, `allow_plaintext_backup` und `deletion_allowed`, und die Pfade `trim`, `delete` und `backup` sind für alle Rollen verboten (Namen nach der Transit-Schnittstelle).[^openbao-transit-api] Ungeprüft: Ob die Regel so greift, ist an der eingesetzten Version zu testen.

**Ein Schlüssel je Zweck.** Der Dienst hat für jeden Zweck einen eigenen Transit-Schlüssel. Ein Schlüssel für alles wäre ein Orakel: Wer in der Datenbank schreiben kann, tauscht einen fremden [Umschlag](../glossary/envelope.md) in das eigene Konto, und der Dienst entpackt ihn, weil derselbe Schlüssel ihn verpackt hat. Die Zwecke:

| Zweck | Art | Anfrage | Hintergrund | Verwaltung | Neuverschlüsselung |
|---|---|---|---|---|---|
| Nutzerschlüssel verpacken | verpackend, abgeleitet | verpacken, entpacken | verpacken, entpacken | nur entpacken, mit Freigabe | umpacken |
| Umschlag des [Tresors](../glossary/vault.md) | verpackend, abgeleitet | verpacken, entpacken | nichts | nichts | umpacken |
| [Rückruf](../glossary/callback.md)-Umschlag | verpackend, abgeleitet | verpacken beim Start eines [Laufs](../glossary/run.md), entpacken in der Rückruf-Schnittstelle | nichts | nichts | nichts |
| [Marke](../glossary/mark.md) Briefkasten-Schlüssel und Auftrag | Prüfwert | bilden | nur prüfen (`verify`) | nichts | nichts |
| Marke [Dateischlüssel](../glossary/file-key.md) | Prüfwert | nur prüfen (`verify`) | bilden | nichts | nichts |
| [Suchwert](../glossary/blind-index.md) | Prüfwert | bilden | bilden | nichts, außer sie sucht nach dem Wert | nichts |
| [Deckname](../glossary/pseudonym.md) | Prüfwert | bilden | bilden | nichts | nichts |

Die Wartung hat auf keinen dieser Schlüssel ein Daten-Recht. Die Hintergrund-Rolle hat auf den Tresor-Umschlag und den Rückruf-Umschlag kein Recht, denn Hintergrundläufe für Tresor-Konten haben nie einen Schlüssel. Der KI-Dienst hat in seinem eigenen Bereich nur seine eigenen Schlüssel und kein Recht auf den Tresor-Umschlag und den [Rückruf-Umschlag](../glossary/callback-envelope.md).

**Verpackende Schlüssel sind abgeleitet.** Bei einem abgeleiteten Schlüssel (`derived=true`) verlangt der Dienst bei jedem Verpacken und Entpacken einen `context`.[^openbao-transit-api] Der Kontext besteht aus Umgebung, Anwendung, Zweck und Konto; der Rückruf-Umschlag trägt nur Zweck und Konto. Mandanten (mehrere Organisationen in einer Anwendung) kennt der Entwurf nicht; gibt es welche, gehört ihre Kennung in den Kontext (siehe [Schlüssel je Nutzer und Umschläge](per-user-keys.md)). Ein Umschlag, der an eine andere Stelle kopiert wird, scheitert beim Entpacken, weil der Kontext nicht passt. Die Schlüsselversion gehört nicht in den Kontext: Transit führt sie im Chiffrat. Grenze: Den Kontext liefert die Anwendung. Wer die Anwendung ändern kann, liefert auch einen anderen Kontext; die Bindung hilft gegen den, der nur in die Datenbank schreiben kann.

**Prüfwerte sind nicht abgeleitet.** Die HMAC-Schnittstelle des Dienstes (`/hmac`) kennt keinen `context`.[^openbao-transit-api] Marken, Suchwert und Deckname haben deshalb je einen eigenen, nicht abgeleiteten Schlüssel. Bei den Marken stehen Konto und Zweck längenpräfixiert in der Eingabe, damit sich zwei Eingaben nie zu derselben zusammensetzen lassen. Beim Suchwert und beim Deckname bleibt die Eingabe der normalisierte Wert bzw. die Konto-Kennung, denn bei der Anmeldung ist das Konto noch nicht bekannt. Felder mit überlappenden Wertebereichen nehmen eine feste Feldkennung in die Eingabe auf (Domänentrennung), sonst ergeben gleiche Werte in verschiedenen Feldern denselben Suchwert; die Zahl der Schlüssel ändert das nicht. Wer eine gespeicherte Marke nachrechnet, gibt die Schlüsselversion aus der Marke mit (`key_version`); sonst passt sie nach der nächsten Drehung nicht mehr.

**Prüfende Rollen bekommen nur `verify`.** Eine Rolle, die eine Marke nur prüft, hat auf deren Schlüssel nur das Recht `verify`, nicht `hmac`; sonst könnte sie die Marke selbst setzen.[^openbao-transit-api] Die Anfrage-Rolle setzt die Marke Briefkasten-Schlüssel und die Marke Auftrag (beide mit demselben Schlüssel, die Eingabe trägt den Zweck) und prüft die Marke Dateischlüssel, die Hintergrund-Rolle umgekehrt: Sie prüft die Marke Briefkasten-Schlüssel und die Marke Auftrag und setzt die Marke Dateischlüssel. Scheitert eine Prüfung, wird nicht wiederholt, und es gibt ein [Sicherheitsereignis](../glossary/security-event.md). Die Trennung wirkt gegen einen Eindringling auf dem Anwendungsserver nur, wenn die Zugänge der beiden Rollen in getrennten Prozessen oder auf getrennten Rechnern liegen; sonst schützt sie nur gegen jemanden, der nur in die Datenbank schreiben kann.

**Sammelanfragen nur in Betreiberläufen.** Viele Dienst-Aufrufe lassen sich in einer Anfrage bündeln (`batch_input`). Ein Angreifer mit dem Zugang der Anwendung umginge damit jede Ratenbegrenzung je Anfrage. Deshalb ist `batch_input` für Anfrage, Hintergrund und Verwaltung gesperrt, auch auf `verify`, denn `verify` mit erratenen Eingaben ist dasselbe Orakel wie `hmac`. Die Sperre ist eine Regel je Pfad mit `denied_parameters`; dass sie für `batch_input` greift, ist ungeprüft und an der eingesetzten Version zu testen.[^openbao-policies] Nur die Neuverschlüsselung darf Sammelanfragen, und sie läuft nur in angekündigten Betreiberläufen, nie in einer Anfrage eines Nutzers. Ihre Zugangsdaten gelten nur für diesen einen Betreiberlauf und liegen nie dauerhaft bei der Anwendung. Zusätzlich lassen sich Größe und Dauer einer Anfrage am Listener des Dienstes begrenzen.[^openbao-listener] Die Ratenbegrenzung liegt auch auf den Pfaden für HMAC und Prüfung.

**Nur die Anwendung darf entpacken.** Die Datenbank soll nie einen Schlüssel bekommen. Auch der Mensch hat keinen Zugang zum Dienst außer für die Einrichtung. Eine Einsicht der Verwaltung in Chats läuft über die Anwendung mit einer Freigabe-Kennung im Prüfprotokoll; die Freigabe kommt von einer zweiten Stelle außerhalb der Anwendung, sonst könnte die Anwendung sie selbst ausstellen. Einsicht ohne Freigabe löst Alarm aus. Wie weit die Verwaltung sehen darf, ist eine eigene Wahl: [Was darf die Verwaltung sehen?](../decisions/operator-access.md).

**Ratenbegrenzung und Alarm.** Eine Ratenbegrenzung lässt sich auf einen Pfad legen; sie hat eine Rate je Zeitspanne und eine Sperrzeit, und die Gruppierung folgt der Quell-Adresse (neuere Fassungen gruppieren auch nach Entität; nicht geprüft).[^openbao-quotas] [^vault-ratelimit] Das Prüfprotokoll ordnet Aufrufe einer Identität zu und hasht Werte mit HMAC-SHA256.[^openbao-audit] Darauf setzt der Alarm „Massenabruf“. Er zählt je Rolle und Konto:

- Bei abgeleiteten Schlüsseln zählt der `context`.
- Bei `/hmac` und `/verify` zählen die verschiedenen Eingaben, die das Prüfprotokoll als Hash festhält. Die Eingabe enthält Konto oder normalisierten Wert.
- Die Marken-Pfade zählen getrennt von den Nutzerschlüsseln; der Suchwert zählt getrennt als „verschiedene Suchwerte“, weil seine Eingabe kein Konto enthält.
- Rückruf-Umschläge zählen auf ihrem eigenen Pfad, damit sie den Alarm für Nutzerschlüssel nicht verrauschen.

Die Alarm-Schwelle ist ein Vielfaches des gemessenen Normalbetriebs je Rolle und wird nach der Eingewöhnung nachgestellt. Gemessen wird über genug Tage und mit den Spitzen des Betriebs; die Schwelle liegt deutlich über dem höchsten gemessenen Wert. Absichtlich steht hier keine Zahl: Wer die Schwelle kennt, kann ihr ausweichen. Dazu kommt ein zweites, längeres Fenster über mehrere Tage, damit ein langsamer Abfluss auffällt, der unter der kurzen Schwelle bleibt. Der Alarm ist Erkennung, kein Verhindern: Wer den Anwendungsserver übernimmt, ruft den Dienst auf wie die Anwendung. Ein fertiges Verfahren für den Alarm bei Mengen-Entschlüsselung belegt keine gesichtete Quelle.

**Bremse nach Konten.** Die Ratenbegrenzung zählt Anfragen, der Alarm meldet nur. Was geschieht, wenn auf die Meldung niemand sofort reagiert, regelt eine eigene Schicht vor dem Dienst: Sie zählt je Zugang verschiedene Konten, verzögert neue Konten über einem Budget und lässt aktive durch. Wie sie arbeitet und was ein Angreifer je Stufe und Wissen noch erreicht, steht in [Bremse nach Konten vor dem Schlüsseldienst](account-brake.md); die anderen Wege und ihre Kosten in [Wie Massenabrufe bremsen?](../decisions/brake-choice.md).

**Alarm auf Änderungen am Dienst.** Der Alarm „Massenabruf“ meldet das Lesen. Wer Schlüssel löscht, kürzt oder verstellt, liest nichts und fiele dort nicht auf; der Schaden wäre trotzdem ein Totalverlust. Deshalb meldet ein zweiter Alarm jeden Eintrag im Prüfprotokoll, der Schlüssel oder Leitplanken ändert oder es versucht:

- abgelehnte Aufrufe auf die verbotenen Pfade und Einstellungen (Löschen, Kürzen, Sicherung im Klartext, Export);
- jede Änderung an den Einstellungen eines Schlüssels und jede Drehung, die nicht im Plan steht;
- jede Änderung an Regeln, Anmeldeverfahren, Prüfprotokoll-Geräten und eingehängten Bereichen;
- jede Nutzung eines Zugangs mit allen Rechten.

Im Normalbetrieb kommt nichts davon vor; die Schwelle ist also ein einziges Ereignis, und angekündigte Betreiberläufe werden vorher angemeldet. Ausgewertet wird außerhalb des Schlüsselservers, sonst schaltet ein Eindringling dort den Alarm mit ab. Den Zugang mit allen Rechten aus der Einrichtung widerruft man danach; die Doku von OpenBao empfiehlt das und nennt die Wege, auf denen ein neuer entsteht.[^openbao-tokens] Der Alarm ist eine zweite Linie hinter den Verboten, deren Wirkung ungeprüft ist; er erkennt, er verhindert nichts (eigene Folgerung, kein belegtes Verfahren).

**Notfall: Zugang der Anwendung sperren.** Hat jemand den Anwendungsserver übernommen oder sein Zugangsgeheimnis, ist der Ablauf unten festgelegt, damit im Ernstfall niemand erst nachdenken muss. Das ist eine eigene Folgerung, kein belegtes Verfahren; die Bremse begrenzt bis zum Sperren nur die Menge.

1. **Auslöser:** der Alarm „Massenabruf“, der Abruf eines [Köder-Kontos](../glossary/decoy-account.md), ein leeres Budget der [Bremse](account-brake.md) ohne Erklärung oder ein Hinweis auf einen Einbruch in den Anwendungsserver.
2. **Sperren am Schlüsseldienst:** Das Anmelde-Geheimnis der betroffenen Rolle wird ungültig gemacht, und schon ausgestellte Anmeldungen (Tokens) dieser Rolle werden ausdrücklich widerrufen. Die Doku von OpenBao sagt zum Zerstören eines AppRole-Geheimnisses nur, es werde ungültig;[^openbao-approle-api] dass dabei schon ausgestellte Tokens enden, sagt sie nicht. Der Ablauf tut deshalb beides ausdrücklich: Tokens lassen sich einzeln oder nach dem Präfix des Anmeldepfads widerrufen (`revoke-prefix`, braucht das Recht `sudo`; mit `sync` sofort statt in einer Warteschlange),[^openbao-leases-api] und das Abschalten eines ganzen Anmeldeverfahrens beendet alle seine Tokens sofort, trifft aber alle Rollen.[^openbao-auth-disable] Welche Form an der eingesetzten Version trägt und wie sich Tokens einer einzigen Rolle gezielt treffen lassen, ist dort zu prüfen. Der Notfall-Zugang mit diesen Rechten liegt nicht auf dem Anwendungsserver, und sein Gebrauch meldet der Alarm auf Änderungen (angekündigter Betreiberlauf).
3. **Drei Uhren, wie lange noch gelesen wird:** Neue Aufrufe enden sofort mit dem Widerruf. Schon geöffnete Schlüssel, die sich die Anwendung gemerkt hat, wirken bis zur Merkdauer oder bis zum Neustart der Prozesse; ein [Lauf-Fach](../glossary/run-slot.md) endet mit seiner Frist, und Rückrufe scheitern, weil das Entpacken den Dienst braucht. Was schon abgerufen wurde, ist weg. Die Lebensdauer einer Anmeldung begrenzt die Zeit, falls der Widerruf ausbleibt (Regel ohne Zahl, siehe „Eigener Server, eigene Zugänge“).
4. **Folge für Nutzer:** Die Anwendung verhält sich wie beim Ausfall des Dienstes: eine Meldung, der Hintergrund pausiert. Das trifft auch Tresor-Konten, weil Entsperren und Rückruf-Umschlag den Dienst brauchen.
5. **Wieder öffnen:** erst von einem sauber neu aufgebauten Anwendungsserver mit einem neuen Geheimnis, nie vom übernommenen.
6. **Danach:** Aus Prüfprotokoll und Bremse wird die Liste der abgerufenen Konten gezogen. Halten beide keine Konto-Kennungen, sondern nur Prüfwerte, gibt es diese Liste nicht; dann gelten alle Konten als betroffen. Für sie wird „Schlüssel erneuern“ angestoßen ([Schlüssel je Nutzer und Umschläge](per-user-keys.md)), und die Meldepflichten werden geprüft ([E-Mail verschlüsseln oder auslagern?](../decisions/email-handling.md) und die offenen Rechtsfragen in [Grenzen je Schutzstufe](../reference/limits.md)).
7. **Üben:** Das Sperren wird wie der Wiederaufbau vor dem Start im Betrieb und danach regelmäßig geübt, und die Zeit bis zur Wirkung wird gemessen.

**Schlüsselversionen.** Jeder [Zweck-Schlüssel](../glossary/purpose-key.md) dreht sich automatisch nach einem festen Abstand (`auto_rotate_period`). Alter Chiffretext bleibt lesbar, und das Umpacken bringt ihn auf die neueste Version.[^openbao-transit-api] Der Abstand hat eine Obergrenze: Für AES-GCM rät die Doku, eine Schlüsselversion zu drehen, bevor sie etwa 2^32-mal verschlüsselt hat, und beruft sich auf die NIST-Veröffentlichung 800-38D; den Abstand schätzt man aus der Zahl der Verschlüsselungen je Tag.[^openbao-transit] Eine eigene Wartungsrolle kann beim Rückruf-Umschlag `min_decryption_version` anheben, damit abgegriffene alte Umschläge nichts mehr öffnen (bei den Schlüsseln, deren Daten in Sicherungen liegen, tut sie das nicht, sonst würden ältere Sicherungen unlesbar); sie tut das frühestens eine Wartefrist plus eine Lauf-Frist nach der Drehung (ungeprüft: Wirkung auf Marken und auf Sicherungen ist an der eingesetzten Version zu testen). Schlüsselversionen werden nie unter den Stand gekürzt, den die ältesten Sicherungen noch brauchen.

**Kurz merken, nur im Speicher.** Geöffnete Nutzerschlüssel merkt sich die Anwendung nur kurz, deutlich kürzer als eine Sitzung und in begrenzter Anzahl, nur im Arbeitsspeicher, nie in einem Zwischenspeicher-Dienst, einer Datei oder der Datenbank. Der Zwischenspeicher macht kurze Aussetzer des Dienstes unschädlich. Gemessen wird, wie lange Aussetzer im Normalbetrieb dauern; die Merkdauer liegt knapp darüber. Nach oben begrenzt sie eine zweite Regel: Sie ist nie länger als die Zeit, die ein gelöschtes Konto oder ein gewechselter Schlüssel noch lesbar bleiben darf, denn so lange wirkt ein gemerkter Schlüssel weiter. Bei Kontolöschung, Schlüsselwechsel und beim Einschalten des [Tresors](../glossary/vault.md) verwirft die Anwendung den gemerkten Schlüssel sofort; erreicht sie nicht jeden ihrer Prozesse, bleibt allein die Merkdauer als Grenze. Für Tresor-Konten wird nie gemerkt (siehe [Schlüssel nur während einer Anfrage oder eines Laufs](key-per-request.md)). Gar nicht zu merken, würde jeden Aussetzer sofort alle Chats treffen; lange zu merken, hielte viele Schlüssel im Speicher und machte den Alarm weniger aussagekräftig.

**Ausfallverhalten.** Fällt der Dienst aus, schreibt die Anwendung nie Klartext. Sie zeigt eine Meldung, der Hintergrund pausiert und holt später nach. Ein versiegelter Server antwortet mit HTTP 503, ein Standby mit 429, der aktive Knoten mit 200.[^openbao-health] Fällt außerdem das letzte Audit-Gerät aus, beantwortet OpenBao keine Anfragen mehr.[^openbao-audit] Auch Überlast wirkt wie ein Ausfall: Jeder Aufruf hat eine kurze Zeitgrenze, die Anwendung behandelt eine Überschreitung wie einen Ausfall, und alles, was im Weg jeder Anfrage liegt (der Dienst, die [Bremse](account-brake.md)), begrenzt gleichzeitige Verbindungen, damit Wartende nicht die Anwendung füllen. Slack beschreibt für den 22. Oktober 2025, dass ein unerwarteter Anstieg des Datenverkehrs zum Schlüsseldienst für Workspaces mit eigenem Schlüsselmanagement dessen Antwortfähigkeit senkte und Senden, Dateien, Suche, KI-Funktion und Workflows über Stunden störte;[^slack-status-2510] das zeigt, dass eine Überlastung eines Schlüsseldienstes die Anwendung für Stunden lahmlegen kann (ohne Bewertung des Anbieters). Beim Start prüft die Anwendung den Dienst und startet trotzdem und meldet „nicht bereit“, bis die Probe gelingt: Eine Startsperre würde den Ausfall des Dienstes zum Ausfall der ganzen Anwendung machen. Der Entwurf sieht anfangs einen Server vor. Die Doku rät von einem einzelnen Raft-Server dringend ab, weil bei einem Ausfall Datenverlust unvermeidbar sei; drei Knoten sind die kleinste Aufstellung, die einen Ausfall übersteht, für den Betrieb empfiehlt sie fünf.[^openbao-raft] Der Entwurf weicht davon bewusst ab und hält Sicherung und geübten Neuaufbau dagegen, mit der Folge eines Ausfalls bis zum Neuaufbau und eines einzelnen Fehlerpunkts. Das ist auf kleine Vorhaben zugeschnitten; für wen es nicht passt, steht in [Welcher Schlüsseldienst?](../decisions/key-service-choice.md). Tragbar ist es, weil sich der Speicher des Dienstes selten ändert: Die Nutzerschlüssel liegen verpackt in der Datenbank der Anwendung, im Dienst ändern sich nur Schlüsselversionen, Regeln und Zugänge (eigene Folgerung). Ein Ausbau auf mehrere Server ist später ohne Umbau der Anwendungen möglich (nicht belegt).

**Sicherung.** Gesichert wird in einem festen Takt und nach jeder Schlüsseländerung, auch außer Haus. Das Werkzeug dafür ist ein Snapshot des Speichers (`raft snapshot save` und `restore`).[^openbao-operator-raft] OWASP verlangt ein gesichertes Schlüssel-Backup, das mit einem validierten Modul verschlüsselt ist, und einen dokumentierten Plan.[^owasp-keymgmt] Prüfe, ob dein Sicherungswerkzeug Folgendes kann: Alarm bei fehlender oder unlesbarer Sicherung, Löschsperre (Größenordnung: einige Wochen, damit ein Fehler oder ein Angriff noch rückholbar bleibt), automatische Rücklese-Probe und einen eigenen Zugang, auf den nur der Schlüsselserver schreibt. Der Entsiegelungsschlüssel gehört nie in dieselbe Sicherung. Nach dem Hochladen wird das Objekt aus dem Speicher-Bucket geholt und in eine Wegwerf-Instanz eingespielt; dort wird ein Test-Datensatz unter einem Test-Schlüssel entschlüsselt. Die Probe läuft nicht auf dem Schlüsselserver.

**Sicherung nach Drehung.** Eine automatische Drehung erzeugt eine neue Schlüsselversion. Fehlt sie in der Sicherung, sind alle damit neu verpackten Daten nach einem Wiederaufbau unlesbar. Deshalb löst jede neue Schlüsselversion (und jedes Anheben von `min_decryption_version`) sofort eine Sicherung aus; die Sicherung im festen Takt allein reicht nicht. Zwischen Drehung und Sicherung bleibt ein Fenster: Fällt ein einzelner Server darin aus, sind die mit der neuen Version verpackten Schlüssel verloren (eigene Folgerung). Die automatische Drehung braucht deshalb einen Auslöser für die Sicherung, der getestet ist. Wer ihn nicht verlässlich bauen kann, lässt stattdessen die Wartung nach Plan drehen und im selben Lauf sichern und die Sicherung prüfen.

**Wiederaufbau-Übung.** Vor dem Start im Betrieb und danach regelmäßig (Regel ohne Zahl: so oft, dass der Ablauf Routine bleibt, und nach jeder größeren Änderung am Aufbau; ein ungeübter Wiederaufbau dauert im Ernstfall am längsten) spielt ein befristeter eigener Server Schlüsselspeicher und Datenbank aus der Sicherung ein, entschlüsselt einen Test-Datensatz, misst die Dauer und wird gelöscht. Dabei ist eine der Personen anwesend, die den Entsiegelungsschlüssel verwahren. Auf einem Testserver zu üben, wäre falsch, wenn dort Schlüssel und Daten des Betriebs lägen.

**Totalverlust-Stellen.** Nicht ersetzbar sind der Entsiegelungsschlüssel des Dienstes und alle Zweck-Schlüssel, jeder für sich: Ohne den Schlüssel für Nutzerschlüssel bleibt kein Konto lesbar, ohne den Schlüssel für Suchwert oder [Deckname](../glossary/pseudonym.md) (siehe [Deckname zwischen zwei Systemen](pseudonym.md)) lässt sich keine Zuordnung neu berechnen. Wird bei Auto-Unseal der Schlüssel dauerhaft gelöscht, ist der Cluster auch aus Sicherungen nicht wiederherstellbar; Wiederherstellungsschlüssel können dann nicht entsperren.[^openbao-seal] Der Entwurf legt den Entsiegelungsschlüssel als Datei auf den Schlüsselserver (Static-Key-Seal) und hält eine Kopie offline in Verwahrung, bei mindestens zwei Personen oder mit einem hinterlegten Notfallweg. Die Doku des Verfahrens warnt, es sei sorgfältig zu prüfen und vor allem für den Fall gedacht, dass schon eine andere Vertrauensquelle besteht.[^openbao-static-seal] Wer den Server lesen kann, hat damit Dienst und Entsiegelungsschlüssel zugleich. Die Versiegelung schützt dann nur noch Kopien des Speichers, die ohne die Datei entstehen, etwa die ausgelagerte Sicherung. Ein Abbild der ganzen Maschine, auch ein Snapshot beim Hoster, enthält beides; vom Schlüsselserver gibt es deshalb keine solchen Abbilder (eigene Folgerung).

## Was es nicht leistet

- Der Schlüsseldienst schützt nicht vor dem Betreiber: Wer Datenbank und Zugang zum Dienst hat, kann alles lesen, was im Grundschutz liegt. Der [Tresor](../glossary/vault.md) erschwert das, schließt es aber nicht aus (siehe [Bedrohungsbild](threat-model.md)).
- Wer Datenbank und erbeutete Zugangsdaten der Anwendung hat, kann Schlüssel abrufen, bis der Zugang gesperrt wird (Ablauf: „Notfall: Zugang der Anwendung sperren“).
- Wer die Anwendung ändern kann, liefert auch einen anderen `context` und stellt Marken selbst aus. Die Bindung und die Marken helfen gegen den, der nur in die Datenbank schreiben kann.
- Die Ratenbegrenzung gilt im gesichteten Stand je Pfad und Absender, nicht je Zugang; die Unterscheidung der Rollen und Konten liefert nur das Prüfprotokoll oder eine [Bremse nach Konten](account-brake.md) davor. Auch sie deckelt nur die Menge je Zeit.
- Snapshots des Dienstes enthalten alte Schlüsselversionen. Wer einen Snapshot und einen abgegriffenen Umschlag hat, öffnet ihn, solange die Version dort noch liegt.
- Ein einzelner Server ist ein einzelner Fehlerpunkt.
- Mit der Schlüsseldatei auf dem Schlüsselserver schützt die Versiegelung nicht vor dem, der die Maschine oder ein Abbild von ihr liest. Mit einem Abzug der Datenbank liest er dann im Grundschutz alles.
- Die Alarme sind Erkennung. Wer den Schlüsselserver selbst übernimmt, kann Protokoll und Alarm abschalten, wenn sie nur dort ausgewertet werden.

Weiter mit [Ein Tresorschlüssel, drei Umschläge](vault-key.md).

## Stand

**Empfohlen:**

- Selbst betriebener Schlüsseldienst (OpenBao als Beispiel) auf eigenem Server, ein Server zum Start, Entsiegeln per Schlüsseldatei mit Offline-Kopie: für kleine Vorhaben, als bewusste Abweichung von der Hersteller-Empfehlung, ohne Abbilder der Maschine.
- Zwei Alarme: Massenabruf und jede Änderung an Schlüsseln, Regeln, Anmeldung und Prüfprotokoll; Auswertung außerhalb des Schlüsselservers; Zugang mit allen Rechten nach der Einrichtung widerrufen.
- Ein festgelegter Notfall-Ablauf zum Sperren des Zugangs der Anwendung, geübt wie der Wiederaufbau; Zeitgrenze je Aufruf und begrenzte Verbindungen, damit Überlast wie ein Ausfall wirkt.
- Vor dem Dienst eine Bremse, die verschiedene Konten zählt und verzögert, mit der Ratenbegrenzung des Dienstes als äußerer Grenze.
- Gemerkte Schlüssel bei Kontolöschung und Schlüsselwechsel sofort verwerfen.
- Ein Schlüssel je Zweck, fünf Rollen mit Rechten je Pfad, verpackende Schlüssel abgeleitet, prüfende Rollen nur mit `verify`, Sammelanfragen nur in angekündigten Betreiberläufen.
- Eigener Sicherungsspeicher mit Löschsperre, Sicherung nach jeder neuen Schlüsselversion, Wiederaufbau-Übung vor dem Start im Betrieb.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Schlüssel in Konfiguration und Umgebung“ und „Sicherungen, Abzüge und Entwicklungskopien“.
- Ein Schlüssel für mehrere Zwecke macht den Dienst zum Orakel für jeden, der in der Datenbank schreibt.
- Eine prüfende Rolle mit dem Recht `hmac` kann die Marke selbst setzen.
- Eine automatische Drehung ohne eigene Sicherung lässt neue Schlüsselversionen ungesichert.
- Ein Snapshot der ganzen Maschine beim Hoster enthält Speicher und Schlüsseldatei zusammen.
- Ein Alarm nur auf das Lesen übersieht den, der Schlüssel löscht oder verstellt.

**Ungeprüft oder offen:**

- Die genaue Konfiguration (Einrichtung beim ersten Start, Rechte der Schlüsseldatei, Pfade der Regeln, Feldnamen im Prüfprotokoll, HMAC-Funktion der eingesetzten Version) ist eine Skizze, an der Dokumentation und am echten Protokoll zu prüfen.
- Ob `denied_parameters` die Sammelanfrage (`batch_input`) auf allen genannten Pfaden sperrt und ob `allowed_parameters` die Wartung auf `auto_rotate_period` und `min_decryption_version` beschränkt, ist ungeprüft.
- Wie sich das Anheben von `min_decryption_version` auf Marken und Sicherungen auswirkt, ist ungeprüft.
- Ob sich ein Snapshot ohne Erzwingen in eine frisch initialisierte Instanz einspielen lässt, ist nicht belegt.
- Prüfe, ob dein Sicherungswerkzeug Löschsperre, getrennten Zugang und Rücklese-Probe kann; das ist ungeprüft.
- Alarm-Schwellen, Merkdauer und die Zahl gemerkter Schlüssel sind Regeln, deren Werte nach der Eingewöhnung am gemessenen Normalbetrieb einzustellen sind; gemessen ist nichts.
- Welche Einträge des Prüfprotokolls der Alarm auf Änderungen braucht (Pfade, Feldnamen) und ob abgelehnte Aufrufe dort vollständig stehen, ist an der eingesetzten Version zu prüfen.
- Wie der Auslöser für die Sicherung nach einer automatischen Drehung gebaut wird, ist nicht beschrieben.
- Die Dauer einer Wiederaufbau-Übung ist nicht gemessen.
- Der Notfall-Ablauf ist nicht erprobt: Ob das Zerstören eines Geheimnisses ausgestellte Tokens beendet, ob sich Tokens einer einzelnen Rolle gezielt widerrufen lassen und wie lange es bis zur Wirkung dauert, ist an der eingesetzten Version zu prüfen und zu messen.
- Der Wechsel des Entsiegelungsschlüssels ist nicht beschrieben; wie sich OpenBao bei unerreichbarer Schlüsseldatei oder einer anderen Entsperrquelle verhält, ist nicht belegt.
- Ressourcen und Ausfallverhalten eines solchen Dienstes bei knappen Ressourcen sind nicht gemessen.

[^openbao-transit]: OpenBao, Transit Secrets Engine, https://openbao.org/docs/secrets/transit/
[^openbao-transit-api]: OpenBao, Transit API, https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/secret/transit.mdx
[^openbao-policies]: OpenBao, Regeln je Pfad (Policies), https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/concepts/policies.mdx
[^openbao-quotas]: OpenBao, Rate-Limit-Quotas, https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/system/rate-limit-quotas.mdx
[^openbao-listener]: OpenBao, TCP-Listener, https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/configuration/listener/tcp.mdx
[^owasp-cryptostorage]: OWASP Cryptographic Storage Cheat Sheet, https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
[^openbao-auth]: OpenBao, Anmeldeverfahren (Auth-Methoden), https://openbao.org/docs/auth/
[^openbao-tokens]: OpenBao, Tokens (Root-Token), https://openbao.org/docs/concepts/tokens/
[^vault-ratelimit]: Vault, Create a rate limit quota, https://developer.hashicorp.com/vault/docs/configuration/create-rate-limit-quota
[^openbao-audit]: OpenBao, Audit Devices, https://openbao.org/docs/audit/
[^openbao-health]: OpenBao, /sys/health, https://openbao.org/api-docs/system/health/
[^openbao-raft]: OpenBao, Integrated Storage (Raft), https://openbao.org/docs/internals/integrated-storage/
[^openbao-operator-raft]: OpenBao, operator raft, https://openbao.org/docs/commands/operator/raft/
[^owasp-keymgmt]: OWASP Key Management Cheat Sheet, https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html
[^openbao-seal]: OpenBao, Seal/Unseal, https://openbao.org/docs/concepts/seal/
[^openbao-static-seal]: OpenBao, Static Key Seal, https://openbao.org/docs/configuration/seal/static/
[^openbao-approle-api]: OpenBao, AppRole-API, https://openbao.org/docs/api/auth/approle/
[^openbao-leases-api]: OpenBao, Leases-API, https://openbao.org/docs/api/system/leases/
[^openbao-auth-disable]: OpenBao, auth disable, https://openbao.org/docs/commands/auth/disable/
[^slack-status-2510]: Slack System Status, 22. Oktober 2025, https://slack-status.com/2025-10/5284833cf8e69243
