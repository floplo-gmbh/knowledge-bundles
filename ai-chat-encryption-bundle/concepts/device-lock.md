---
id: concept:device-lock
type: concept
title: "Sperren nur auf dem Gerät"
description: "Das Gerät merkt sich den Tresorschlüssel; Sperren und automatisches Sperren wirken bewusst nur dort, wo sie ausgelöst werden, und „Alle anderen Geräte sperren“ läuft in zwei Phasen mit Gegenprobe und Rücklauf vor der Übernahme."
tags: [gerät, tresor, entsperren]
relations:
  - predicate: uses
    target: concept:vault-key
  - predicate: uses
    target: concept:key-per-request
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-09T13:33:19+01:00 }
sources:
  - id: apple-adp-web
    resource: https://support.apple.com/guide/security/advanced-data-protection-for-icloud-sec973254c5f/web
    title: "Apple Platform Security, Advanced Data Protection for iCloud (Web-Zugang)"
---

# Sperren nur auf dem Gerät

## Worum es geht

Im [Tresor](../glossary/vault.md) liegt der [Tresorschlüssel](../glossary/vault-key.md) nicht auf dem Server, sondern auf dem Gerät des Nutzers; der daraus abgeleitete [Anfrage-Schlüssel](../glossary/request-key.md) R kommt mit jeder Anfrage mit, siehe [Schlüssel nur während einer Anfrage oder eines Laufs](key-per-request.md). Würde man bei jedem Öffnen das Geheimnis verlangen, tippte es niemand mehr sorgfältig oder schaltete den Schutz ab. Deshalb merkt sich das Gerät den Schlüssel. Wer Sperren und Entsperren so baut, muss klar sagen, was das schützt und was nicht.

## Wie es funktioniert

Dieser Abschnitt beschreibt den empfohlenen Entwurf.

- **Das Gerät merkt sich den Schlüssel.** Entsperrt wird beim Öffnen von selbst. Das Geheimnis braucht es nur auf einem neuen Gerät, nach dem Abmelden und nach „Jetzt sperren“. Der Tresorschlüssel liegt im Browser-Speicher verpackt unter einem nicht exportierbaren WebCrypto-Schlüssel (Hüllschlüssel) und ist an das Konto gebunden: Wechselt jemand im selben Browser das Konto, öffnet sich der Schlüssel des anderen Kontos nicht. Der Tresorschlüssel selbst muss exportierbar bleiben, weil ihn die [Steuer-Abläufe](../glossary/control-flow.md) mitschicken; R steht je Anfrage kurz im Speicher der Seite. Das schützt nur den ruhenden Schlüssel (kopierter Browser-Speicher): Wer das entsperrte Gerät in der Hand hat, liest mit. Der Prüfschlüssel der [Zustandsmarke](../glossary/state-mark.md) liegt ebenso unter dem Hüllschlüssel; er bleibt bei „Jetzt sperren“ erhalten und fällt erst beim Abmelden. Weil er auch gültige [Marken](../glossary/mark.md) bilden kann, gilt für ihn dieselbe Grenze: Wer auf dem Gerät den Hüllschlüssel benutzen kann und zugleich in die Datenbank schreiben kann, kann eine gültige Marke „aus“ bilden.
- **Jetzt sperren.** Ein Schloss-Knopf in der Chatliste. Ein Tipp soll auf diesem Gerät den Tresorschlüssel, die geladenen Inhalte, Objekt-Adressen und den Sitzungsspeicher des Browsers löschen, die Sperre an alle geöffneten Tabs dieses Browsers senden, die Seite neu laden und die Entsperr-Seite zeigen. Andere Geräte behalten ihren Schlüssel.
- **Automatisch sperren.** Vier Stufen: nie (Voreinstellung), nach kurzer Inaktivität, nach längerer Inaktivität, bei jedem Öffnen. Die Wahl gilt je Gerät, steht nur im Browser, und der Server erfährt sie nicht. Die Frist zählt ab der letzten Nutzung. Weil Zeitgeber bei geschlossener App nicht laufen, merkt sich das Gerät die Ablaufzeit und prüft sie beim Öffnen und Zurückkehren.
- **Abmelden räumt auf.** Es löscht den Schlüssel wie „Jetzt sperren“. Auch eine abgelaufene Sitzung räumt den Schlüssel nicht von selbst weg, nur Abmelden löscht ihn.
- **Meldung bei neuem Gerät.** Gelingt der Nachweis für einen Umschlag von einem Gerät ohne Schlüssel ([Ein Tresorschlüssel, drei Umschläge](vault-key.md)), bekommen die anderen Geräte des Kontos eine inhaltsfreie Mitteilung, dass der Tresor auf einem neuen Gerät entsperrt wurde ([Mitteilungen ohne Inhalt](content-free-notifications.md)). Apple zeigt nach eigenen Angaben eine Benachrichtigung auf dem Gerät, wenn Schlüssel für eine Web-Sitzung freigegeben werden;[^apple-adp-web] das ist ein Beleg für das Muster, nicht für diese Umsetzung. Wer in die Datenbank schreiben oder den Versand stören kann, unterdrückt die Mitteilung. Eigene Folgerung, nicht erprobt.
- **Nichts Dauerhaftes.** Inhalte werden auf dem Gerät nicht dauerhaft abgelegt. Ein Chat soll im Tresor nicht im Sitzungsspeicher liegen.
- **Wahl der Entsperrung.** Eine Einstellung legt fest, welcher Weg beim Entsperren groß steht (Passwort oder [Passkey](../glossary/passkey.md)). Das Häkchen „Auf diesem Gerät entsperrt bleiben“ ist vorausgewählt; ohne Häkchen liegt der Schlüssel nur im Arbeitsspeicher der Seite. Wege selbst: [Ein Tresorschlüssel, drei Umschläge](vault-key.md).

### Alle anderen Geräte sperren

Für verlorene oder gestohlene Geräte gibt es einen Knopf auf der Seite „Tresor“, nur von einem angemeldeten, entsperrten Gerät. Das ist ein Steuer-Ablauf: Er bekommt den Tresorschlüssel selbst. Das Passwort bleibt gleich und wird einmal abgefragt, weil sein [Umschlag](../glossary/envelope.md) neu verpackt wird. Der Ablauf beginnt erst, wenn keine Neuverschlüsselung des Bestands mehr offen ist (siehe [Hintergrundarbeit ohne Schlüssel](background-without-key.md)); geschrieben wird immer mit der Schlüsselversion, die beim Öffnen galt, bei einem Versionskonflikt beginnt der Ablauf neu. Der Server lehnt den Ablauf mit 409 ab, wenn der Zustand nicht „an“ ist; sonst wechselte R mitten in einem Ein- oder Ausschalten, und die Zustandsmarke passte nicht mehr.

Der Ablauf hat zwei Phasen, damit kein Abbruch zwischen den Diensten einen halb umgestellten Zustand hinterlässt:

1. Der Browser erzeugt einen **neuen** Tresorschlüssel und daraus ein neues R (bei [Wechselnummer](../glossary/rotation-number.md) 0; der Server hinterlegt den ersten Prüfwert des nächsten R).
2. **Phase 1, vormerken:** Die Anwendung schreibt alle neuen Verpackungen neben die alten: den [Nutzerschlüssel](../glossary/user-key.md) der Anwendung unter dem neuen Teilschlüssel, den privaten Teil des [Briefkastens](../glossary/mailbox.md) und die Umschläge der Wege (Passkeys nur nach Bestätigung, ein neuer Satz [Wiederherstellungswörter](../glossary/recovery-words.md) entsteht, gilt aber erst nach der Übernahme). Der KI-Dienst bekommt seinen neuen [Teilschlüssel](../glossary/sub-key.md), nimmt die neue Verpackung seines Nutzerschlüssels an und behält die alte.
3. **Gegenprobe:** Bevor die Anwendung übernimmt, fragt sie den KI-Dienst noch einmal, ob die vorgemerkte Verpackung bei ihm liegt und sich mit dem neuen Teilschlüssel öffnet. Nur bei „ja“ geht es weiter.
4. **Phase 2, Übernahme:** Die Anwendung übernimmt die neuen Verpackungen und löscht die alten. Der neue Satz Wörter gilt jetzt, alle anderen Sitzungen enden. Das ist der einzige Punkt ohne Rückweg.
5. **Aufräumen:** Nach der Übernahme meldet die Anwendung dem KI-Dienst, dass die vorgemerkte Verpackung gilt. Er nimmt die alte nicht mehr an und räumt nur die Verpackung weg, die er selbst als abgelöst markiert hat. Das Aufräumen wird wiederholt, bis der KI-Dienst es bestätigt; bis dahin wirkt der alte KI-Teilschlüssel dort noch.

Davor gibt es einen Rückweg: Ein Neustart der Anwendung oder ein Versionskonflikt vor der Übernahme rollt zurück, und die Anwendung sagt dem KI-Dienst ausdrücklich ab; dann beginnt der Ablauf neu. Der KI-Dienst verwirft seine vorgemerkte Verpackung nur auf diese Absage. Nach einem eigenen Neustart oder bei Zeitablauf verwirft er nichts von selbst, sondern fragt die Anwendung; deren Eintrag der Übernahme ist die einzige Quelle dafür, ob die vorgemerkte Verpackung gilt oder fällt. Aufräumen und Absage sind wiederholbar. Die Übernahme in der Anwendung ist der einzige Punkt ohne Rückweg. So kann niemand, der den Ablauf nach der Bestätigung des KI-Dienstes abbricht, dem Nutzer einen vorgemerkten Schlüssel unterschieben.

Die Inhalte werden **nicht** neu verschlüsselt; das spart Zeit und Fehlerquellen. Mit dem alten Tresorschlüssel lassen sich die neuen Verpackungen nicht mehr öffnen. Weil die alte Verpackung in der Anwendung gelöscht ist, öffnet auch ein alter Teilschlüssel dort nichts mehr (im KI-Dienst erst nach dem Aufräumen), und laufende Läufe enden mit „Konto gesperrt“.

**Der regelmäßige Wechsel von R** läuft in denselben zwei Phasen mit Gegenprobe und Rücklauf, aber ohne neuen Tresorschlüssel, ohne neue Umschläge der Wege und Wörter und ohne Passwortabfrage; er steht in [Schlüssel nur während einer Anfrage oder eines Laufs](key-per-request.md).

**Grenze des [Rückruf-Umschlags](../glossary/callback-envelope.md).** Ein abgegriffener Umschlag für [Rückrufe](../glossary/callback.md) wirkt über die Rückruf-Schnittstelle bis zu seiner Frist, längstens bis zum nächsten Wechsel von R oder zum nächsten „Alle anderen Geräte sperren“. Wer ihn beim [Schlüsseldienst](../glossary/key-service.md) selbst entpacken kann und die Datenbank liest, hat die Teilschlüssel und damit den Nutzerschlüssel dauerhaft, wie bei einem Leck von R ([Schlüssel nur während einer Anfrage oder eines Laufs](key-per-request.md)).

## Was es nicht leistet

- **Entsperrtes Gerät:** Wer es hat, liest mit, auch wenn der Tresor ein Passwort hat. Dagegen helfen nur „Jetzt sperren“ und Abmelden. Die Oberfläche muss das sagen. Außerdem kann, wer es hat, über die Steuer-Abläufe Passwort und Wörter ändern, Passkeys entfernen und „Alle anderen Geräte sperren“ auslösen und so den Besitzer dauerhaft aussperren; ihm bleibt dann nur ein leerer Verlauf. Das Passwort wird nur beim Knopf „Alle anderen Geräte sperren“ abgefragt, weil sein Umschlag neu verpackt wird; ein Schutz gegen den Dieb ist das nicht. Wer das Passwort vergessen hat, nutzt Option 5 über „Umschläge ändern“ (siehe [Was passiert bei vergessenem Geheimnis?](../decisions/forgotten-secret.md)).
- **Kopiertes:** Was ein Angreifer vor dem Wechsel schon kopiert hat (Inhalte oder der alte Schlüssel samt Daten), holt „Alle anderen Geräte sperren“ nicht zurück. Der Nutzerschlüssel und die Inhalte bleiben dabei unverändert: Wer den Nutzerschlüssel schon hat, behält ihn; ein Wechsel des Nutzerschlüssels nach Verdacht gehört nicht zu diesem Ablauf; dafür gibt es „Schlüssel erneuern“ ([Schlüssel je Nutzer und Umschläge](per-user-keys.md)). Wer R abgreift und zugleich die Datenbank liest, hat den Nutzerschlüssel dauerhaft; der Ablauf verpackt nur neu und schützt dagegen nicht. Auch alte Sicherungen bleiben mit dem alten Schlüssel lesbar, siehe [Schlüssel je Nutzer und Umschläge](per-user-keys.md). Wer vor dem Sperren den Tresorschlüssel kopiert hat und eine alte Sicherung stiehlt, öffnet damit auch später Geschriebenes, denn der Nutzerschlüssel bleibt derselbe; dagegen hilft nur ein Wechsel des Nutzerschlüssels, also „Schlüssel erneuern“.
- **Zurückgespielte Sicherung:** Spielt der Betrieb eine Sicherung zurück, die vor „Alle anderen Geräte sperren“ entstand, sind die alten Verpackungen und Wörter wieder gültig, und die Sperre ist unbemerkt rückgängig gemacht. Betriebsregel: Sperrvorgänge seit dem Stand der Sicherung stehen in einer Liste, die einen Restore übersteht (wie die Löschliste); betroffene Konten erhalten danach den Hinweis, erneut zu sperren und die Wörter neu zu sichern.
- **Leck von R:** Wer R abgreift, liest über die Anwendung höchstens bis zum nächsten Wechsel von R oder zum nächsten „Alle anderen Geräte sperren“ alles; normales Sperren ändert R nicht.
- **Kein Schutz im Browser:** Schadcode in der Seite kann R lesen, sobald er je Anfrage im Speicher der Seite steht, und den Hüllschlüssel zum Entpacken benutzen. Ein Beispiel dafür sind Browser-Erweiterungen mit Zugriff auf die Seite. Der nicht exportierbare Hüllschlüssel schützt nur den ruhenden Schlüssel.
- **Automatisches Sperren ist Komfort,** kein Schutz gegen Gewalt oder gezielte Angreifer. Es gilt nur im Browser.

Mehr: [Grenzen je Schutzstufe](../reference/limits.md).

## Stand

**Empfohlen:**

- Gerät merkt sich den Schlüssel, gebunden an das Konto; Sperren und Abmelden räumen nur dieses Gerät auf (Sperre an alle Tabs); automatisches Sperren in vier Stufen, nie als Voreinstellung.
- „Alle anderen Geräte sperren“ erzeugt einen neuen Tresorschlüssel ohne Neuverschlüsseln der Inhalte, in zwei Phasen mit Gegenprobe und Rücklauf vor der Übernahme.
- Eine inhaltsfreie Mitteilung an die anderen Geräte, wenn der Tresor auf einem neuen Gerät entsperrt wird.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Speicher auf dem Gerät“.
- Der Abbruch zwischen den beiden Diensten: Jeder Schritt vor der Übernahme muss zurückrollbar sein, der KI-Dienst darf nur selbst Markiertes löschen und nur auf ausdrückliche Absage der Anwendung verwerfen.

**Ungeprüft oder offen:**

- Das Verhalten von Safari und iPhone beim Speichern des nicht exportierbaren Hüllschlüssels ist nicht getestet.
- Alle Fristen und die Stufen sind Empfehlungen ohne Messung; die Entscheidung „nie“ als Voreinstellung ist eine Abwägung zwischen Schutz und Bequemlichkeit und kann sich ändern.
- Dass sich die beiden Phasen bei jedem denkbaren Abbruch sauber zurückrollen lassen, ist eine Folgerung aus dem Entwurf und nicht erprobt.
- Ob die Mitteilung bei einem neuen Gerät Nutzer erreicht, ohne zu viele Fehlalarme zu erzeugen, ist nicht erprobt.
- Gesamtstand: [Grenzen je Schutzstufe](../reference/limits.md).

Weiter mit [Mitschriften der Modellaufrufe löschen](delete-model-traces.md).

[^apple-adp-web]: Apple Platform Security, Advanced Data Protection for iCloud, https://support.apple.com/guide/security/advanced-data-protection-for-icloud-sec973254c5f/web
