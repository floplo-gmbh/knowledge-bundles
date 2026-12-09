---
id: concept:threat-model
type: concept
title: "Bedrohungsbild"
description: "Wer an die Chats will, was ein Dieb, ein Eindringling oder der Betreiber sehen soll und warum Verschlüsselung in der Datenbank allein nicht reicht."
tags: [bedrohungsbild]
relations:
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
  - id: wiz-deepseek
    resource: https://www.wiz.io/blog/wiz-research-uncovers-exposed-deepseek-database-leak
    title: "Wiz Research, Exposed DeepSeek database"
  - id: malwarebytes-chattee
    resource: https://www.malwarebytes.com/blog/news/2025/10/millions-of-very-private-chats-exposed-by-two-ai-companion-apps
    title: "Malwarebytes, Millions of very private chats exposed by two AI companion apps"
  - id: malwarebytes-chatask
    resource: https://www.malwarebytes.com/blog/news/2026/02/ai-chat-app-leak-exposes-300-million-messages-tied-to-25-million-users
    title: "Malwarebytes, AI chat app leak exposes 300 million messages tied to 25 million users"
  - id: pg-encryption
    resource: https://www.postgresql.org/docs/current/encryption-options.html
    title: "PostgreSQL, Encryption Options"
  - id: pg-pgcrypto
    resource: https://www.postgresql.org/docs/current/pgcrypto.html
    title: "PostgreSQL, pgcrypto"
  - id: owasp-cryptostorage
    resource: https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
    title: "OWASP Cryptographic Storage Cheat Sheet"
---

# Bedrohungsbild

## Worum es geht

Der Entwurf geht von einer KI-Chat-Anwendung aus; KI-[Figuren](../glossary/figure.md) sind ein Beispiel dafür. Ein häufiger Aufbau trennt dabei zwei Dienste: die **Anwendung** (Konten, Profile, Beiträge, Oberfläche) und einen **KI-Dienst**, der die Modellaufrufe als [Läufe](../glossary/run.md) ausführt und Chatverlauf und Gedächtnis hält. Die Chats können sehr persönlich sein, zum Beispiel zu Gesundheit oder Beziehungen. Die Frage dieses Bundles ist: Wer will an diese Chats, und was muss ein Abzug der Datenbank zeigen, wenn er in falsche Hände gerät?

Eine Besonderheit prägt alles Weitere: Die KI rechnet auf dem Server. Der Server muss einen Text also lesen, während er ihn beantwortet. Damit ist [Ende-zu-Ende-Verschlüsselung](../glossary/e2e.md) im strengen Sinn nicht möglich. Ein Beispiel aus der Praxis: Ein Anbieter eines privatsphärefreundlichen KI-Chats nennt sein Verfahren bewusst nicht klassische Ende-zu-Ende-Verschlüsselung, sondern „User-to-Lumo“-Verschlüsselung, weil das Modell den Klartext lesen muss.[^proton-lumo] Welche Wege es gibt, damit umzugehen, steht in [Echtes Ende-zu-Ende oder KI auf dem Server?](../decisions/e2e-vs-server-ai.md).

## Warum Lecks meist kein Kunststück sind

In drei bekannt gewordenen Fällen von KI-Chat-Apps war die Ursache eine offene Konfiguration, kein ausgefeilter Angriff. Laut Bericht war eine Datenbank ohne Anmeldung erreichbar, und darin lagen über eine Million Protokollzeilen mit Chatverlauf im Klartext.[^wiz-deepseek] Ein Nachrichtenbroker ohne Anmeldung gab über 43 Millionen Nachrichten preis.[^malwarebytes-chattee] Zu offene Zugriffsregeln einer Datenbank machten laut Bericht etwa 300 Millionen Nachrichten lesbar (die Angaben schwanken).[^malwarebytes-chatask] Das ist eine Auswahl von drei Fällen, keine Statistik. Gegen den Dieb eines Abzugs wirkt Verschlüsselung der Inhalte; ob er der häufigste Angreifer ist, ist nicht belegt.

## Die Angreifer und was jede Stufe leistet

Das Bundle kennt drei [Schutzstufen](../glossary/protection-level.md): Klartext (die übliche Lage ohne eigene Verschlüsselung, hier die Vergleichsstufe), [Grundschutz](../glossary/baseline-protection.md) und [Tresor](../glossary/vault.md). Wie sie aufgebaut sind, steht in [Drei Schutzstufen](protection-levels.md). Die Tabelle zeigt, was jeder Angreifer je Stufe sehen soll. Die Spalte „Klartext“ ist eine eigene Folgerung aus dieser Lage, die beiden anderen sind das Ziel des Entwurfs, kein geprüftes Ergebnis. Der Entwurf ist ein Referenzentwurf: nicht erprobt und nicht unabhängig begutachtet. Die Zellen beschreiben gespeicherte Daten; Ausnahmen stehen in den [Grenzen](../reference/limits.md).

| Angreifer | Klartext | Grundschutz (Ziel des Entwurfs) | Tresor (Ziel des Entwurfs) |
|---|---|---|---|
| Dieb der Datenbank oder einer Sicherung | liest alles | soll keine Inhalte lesen können: Inhalte sind verschlüsselt, der Nutzerschlüssel liegt nur verpackt daneben, die Verpackung soll nur der [Schlüsseldienst](../glossary/key-service.md) öffnen; Metadaten bleiben lesbar | soll keine Inhalte lesen können; ein Abzug allein soll auch kein Durchprobieren des Passworts erlauben; Metadaten bleiben lesbar |
| Dieb der Datenbank und der Zugangsdaten der Anwendung | liest alles | kann Schlüssel abrufen, bis der Zugang gesperrt wird; gebremst durch Ratenbegrenzung, gemeldet durch Alarm (Erkennung, kein Verhindern) | soll keine gespeicherten Inhalte lesen; kann aber ein schwaches Passwort oder schwache Wörter durchprobieren, wenn er auch den Schlüsseldienst erreicht (siehe Grenzen) |
| Eindringling auf dem laufenden Anwendungsserver | liest alles | kann den Schlüsseldienst aufrufen wie die Anwendung; soll begrenzt und gemeldet, nicht verhindert werden (wie weit, je nach Zugang und Wissen, steht in [Bremse nach Konten vor dem Schlüsseldienst](account-brake.md#was-ein-angreifer-je-stufe-und-wissen-erreicht)) | soll nur Konten lesen können, die gerade eine Anfrage schicken oder deren Lauf läuft, dazu das Bild, das gerade aus einem Hintergrundauftrag abgeholt wird; mit dem Zugang der Anfrage-Rolle kann er einen eigenen öffentlichen Schlüssel samt gültiger [Marke](../glossary/mark.md) bei beliebigen Konten setzen, sodass Lieferungen bis zum nächsten Nachholen an ihn gehen; kann schwache Geheimnisse über den Schlüsseldienst durchprobieren, wenn er diesen wie die Anwendung erreicht (siehe Grenzen); ein dabei mitgeschnittener Schlüssel bleibt gültig |
| Wer nur in die Datenbank schreiben kann (kein Lesen, kein Zugang zum Schlüsseldienst) | kann Inhalte über die Anwendung lesen, indem er sie dem eigenen Konto zuordnet, und kann sie ändern und löschen | soll keine Umschläge zwischen Konten tauschen können, weil die Verpackung an Konto und Zweck gebunden ist; kann Daten verändern oder löschen und Zustände umschreiben; kann eigene Anmeldedaten (Passwort-Hash, Sitzung, Suchwert) in die Zeile eines Kontos kopieren, sich als dieses Konto anmelden und über die Anwendung alles lesen, was es liest; kann keinen offenen Bildauftrag an ein anderes Konto hängen, weil eine Marke den Auftrag an das Konto bindet | soll weder Briefkasten-Schlüssel noch [Dateischlüssel](../glossary/file-key.md) tauschen oder einschleusen können, weil Marken des Schlüsseldienstes das prüfen; auf Geräten, die den Tresor kennen, führt ein umgeschriebener Zustand zu einer Fehlermeldung statt zu stillem Schreiben ohne Tresor (ein neues oder abgemeldetes Gerät oder eines mit vom Browser geleertem Speicher erfährt den Zustand vom Server); setzt er den Zustand auf „aus“ und löscht die Marke, ist das vom Neuanfang nicht zu unterscheiden (kein [Sicherheitsereignis](../glossary/security-event.md); meldet sich ein Gerät danach ab und neu an, schreibt es im Grundschutz); kann keinen offenen Bildauftrag an ein anderes Konto hängen, weil eine Marke den Auftrag an das Konto bindet; über kopierte Anmeldedaten bekommt er nur eine Sitzung ohne [Tresorschlüssel](../glossary/vault-key.md); kann Daten verändern oder löschen |
| Betreiber (hat Zugang zu Datenbank, Schlüsseldienst und Verwaltung) | liest alles | liest alles; die Verwaltung nur mit Freigabe und Protokoll | kann auch ohne geänderte Anwendung einen [Rückruf](../glossary/callback.md)-[Umschlag](../glossary/envelope.md) aus dem KI-Dienst beim Schlüsseldienst entpacken und hat mit der Datenbank die [Teilschlüssel](../glossary/sub-key.md) und damit den Nutzerschlüssel dauerhaft, wie bei einem Leck des [Anfrage-Schlüssels](../glossary/request-key.md), sobald ein Lauf läuft oder ein Umschlag aus einem früheren Lauf noch entpackbar ist (über die Rückruf-Schnittstelle wirkt ein abgegriffener Umschlag bis zu seiner Frist, längstens bis zum nächsten Wechsel von R oder zum nächsten „Alle anderen Geräte sperren“); kann außerdem eine geänderte Anwendung ausliefern, die den Schlüssel bei der nächsten Anfrage mitschneidet (ein mitgeschnittener Schlüssel bleibt gültig), und ein schwaches Geheimnis durchprobieren; gespeicherten Bestand liest er ohne geänderte Anwendung nicht, solange niemand während eines Laufs den Umschlag entpackt, auch nicht einen noch geltenden aus einem früheren Lauf (die Kopie an einer Meldung liest die Verwaltung mit Freigabe und Protokoll) |
| Wer den Schlüsselserver oder ein Abbild von ihm liest (Platte, Abbild der Maschine, Snapshot beim Hoster) | entfällt, es gibt keinen Schlüsseldienst | liegt die Schlüsseldatei auf dem Server, hat er alle [Zweck-Schlüssel](../glossary/purpose-key.md); allein liest er damit keine Inhalte, mit einem Abzug der Datenbank alles; liegt der Entsiegelungsschlüssel nicht auf dem Server, soll ihm das Abbild nichts nützen | soll gespeicherten Bestand auch mit einem Abzug der Datenbank nicht lesen; kann aber ein schwaches Passwort oder schwache Wörter durchprobieren und einen abgegriffenen Rückruf-Umschlag öffnen (siehe Grenzen) |
| Text, der das Modell steuert (eingeschleuste Anweisungen in Nachrichten, Dokumenten oder Webseiten) | kann das Modell zu Aufrufen und Ausgaben bewegen | wie Klartext | kann im Lesefenster Inhalte nach außen tragen: über Werkzeugaufrufe, Bild-Beschreibungen oder Markdown-Bilder, deren Adresse Inhalt enthält |
| Jemand mit dem entsperrten Handy | liest alles in der App | liest alles in der App | liest alles in der App, bis gesperrt wird; kann über die Steuer-Abläufe Passwort und Wörter ändern, [Passkeys](../glossary/passkey.md) entfernen und andere Geräte sperren und so den Besitzer dauerhaft aussperren (ihm bleibt ein leerer Verlauf) |
| Modellanbieter und Bilddienst | sieht den Inhalt beim Verarbeiten | sieht den Inhalt beim Verarbeiten | sieht den Inhalt beim Verarbeiten |
| Schadcode in der eigenen Seite | kann alles, was die Seite kann | kann alles, was die Seite kann | kann alles, was die Seite kann |

Die Kernaussage: Der Grundschutz schützt vor dem, der Datenbank oder Sicherung erbeutet. Er begrenzt und meldet den, der den Anwendungsserver übernimmt. Er schützt nicht vor dem Betreiber selbst, und er hängt daran, dass niemand Schlüsselserver und Datenbank zugleich liest (siehe [Getrennter Schlüsseldienst](key-service.md)). Wer nur in die Datenbank schreiben kann, soll über die Umschläge nichts lesen und keine Schlüssel tauschen, aber Daten zerstören kann er weiter; kopiert er eigene Anmeldedaten in die Zeile eines Kontos, meldet er sich als dieses Konto an und liest im Grundschutz über die Anwendung mit, im Tresor bekommt er so nur eine Sitzung ohne Tresorschlüssel. Der Tresor schließt den Betreiber nicht aus: Wer den [Rückruf-Umschlag](../glossary/callback-envelope.md) beim Schlüsseldienst entpacken kann und die Datenbank liest, hat die Teilschlüssel und damit den Nutzerschlüssel dauerhaft, auch ohne geänderte Anwendung, sobald ein Lauf läuft (oder ein Umschlag aus einem früheren Lauf noch entpackbar ist), wie bei einem Leck des Anfrage-Schlüssels. Gegen einen Betreiber, der es darauf anlegt, schützt der Tresor also nicht; er erschwert das Lesen gespeicherten Bestands nur, solange niemand während eines Laufs den Umschlag entpackt, auch nicht einen noch geltenden aus einem früheren Lauf, und die Anwendung nicht geändert ist (siehe [Grenzen je Schutzstufe](../reference/limits.md)). Auch der Tresor ist kein Ende-zu-Ende-Schutz: Gelesen wird nur, solange der Nutzer gerade etwas tut. Wie lange diese [Lesefenster](../glossary/read-window.md) offen sind, steht in [Schlüssel nur während einer Anfrage oder eines Laufs](key-per-request.md). Das Fenster ist begrenzt, eine Abschrift darin nicht: Wer in einem Lesefenster den Nutzerschlüssel mitschneidet, behält ihn und liest damit auch später mit, sobald er einen Abzug hat; „Alle anderen Geräte sperren“ verpackt den Schlüssel nur neu und hilft dagegen nicht, und auch der Wechsel von R nicht; dagegen hilft nur „Schlüssel erneuern“ (siehe [Schlüssel je Nutzer und Umschläge](per-user-keys.md)). Wer nur den Anfrage-Schlüssel abgreift, liest über die Anwendung höchstens bis zum nächsten Wechsel von R oder zum nächsten „Alle anderen Geräte sperren“ alles, auch Dateien (siehe [Gerät sperren](device-lock.md) und [Schlüssel nur während einer Anfrage oder eines Laufs](key-per-request.md)).

## Warum die Identität dazugehört

Verschlüsselte Inhalte helfen wenig, wenn Konto, E-Mail-Adresse, Zahlung und Chat leicht zusammenführbar sind. Ohne Trennung verrät ein Diebstahl, wer welchen Chat geführt hat und wer bezahlt. Darum gehört die Identität als Rand zum Schutz der Chats.

- Der KI-Dienst kennt statt der Konto-Kennung nur einen [Deckname](../glossary/pseudonym.md). Wer beide Datenbanken stiehlt, kann Konto und Chat nicht ohne den Schlüssel dahinter zusammenführen: [Deckname zwischen zwei Systemen](pseudonym.md).
- Die E-Mail-Adresse liegt nicht im Klartext, sondern verschlüsselt mit einem [Suchwert](../glossary/blind-index.md), oder Konten kommen ganz ohne E-Mail aus: [E-Mail verschlüsseln oder auslagern?](../decisions/email-handling.md) und [Suchwert mit geheimem Schlüssel](blind-index.md).
- Zahldaten liegen getrennt vom Konto: [Zahldaten in einen eigenen Dienst?](../decisions/payment-separation.md).

Die Trennung ist Schadensbegrenzung, keine Anonymität. Der Betreiber darf und will die Identität im Ernstfall kennen können, zum Beispiel für Wiederherstellung und Support. Auch der Chattext selbst kann einen Menschen verraten (Namen, Orte, Geschichten); dagegen hilft die Trennung allein nicht, sondern erst die Verschlüsselung der Inhalte. Pseudonymisierte Daten bleiben außerdem personenbezogen, solange sie sich zuordnen lassen.

## Was Verschlüsselung in der Datenbank allein nicht leistet

Naheliegend wäre, die Datenbank oder die Platte zu verschlüsseln. Das schützt aber nur einen Teil der Angriffe.

- Die Verschlüsselung der Platte oder Partition (zum Beispiel mit dm-crypt/LUKS) schützt vor dem Lesen gestohlener Datenträger, nicht, solange das Dateisystem eingehängt ist.[^pg-encryption] Die Dokumentation von PostgreSQL etwa nennt in ihrer Übersicht kein eingebautes Verschlüsseln der Datenbankdateien; verschlüsselt wird auf Partitionsebene, je Spalte mit pgcrypto oder auf der Clientseite.[^pg-encryption]
- Bei Erweiterungen wie pgcrypto in PostgreSQL laufen alle Funktionen im Datenbankserver, und Daten und Passwörter wandern im Klartext zwischen pgcrypto und der Anwendung. Wer dem Administrator nicht traut, soll laut Dokumentation in der Anwendung verschlüsseln.[^pg-pgcrypto]
- OWASP hält fest, dass Platten- und Hardwareverschlüsselung nicht gegen Fernangriffe auf das laufende System hilft.[^owasp-cryptostorage]

Der Entwurf will deshalb in der Anwendung verschlüsseln, mit einem [Nutzerschlüssel](../glossary/user-key.md) je Konto: [Schlüssel je Nutzer und Umschläge](per-user-keys.md). Die Datenbank soll nie einen Schlüssel oder Klartext sehen. Die Grenzen aller Stufen sammelt [Grenzen je Schutzstufe](../reference/limits.md).

## Was es nicht leistet

Das Bedrohungsbild ist keine vollständige Liste. Es nennt die Angreifer, gegen die der Entwurf gedacht ist, und die, gegen die er ausdrücklich nicht hilft (Betreiber im Grundschutz, Modellanbieter, entsperrtes Gerät, Schadcode in der Seite). Gegen eingeschleuste Anweisungen schützt Verschlüsselung nicht: Das Modell liest im Lesefenster Klartext. Hilfreich sind Werkzeuge mit wenig Ausgang, Bilder nur von eigenen Adressen und Ausgaben des Modells, die nie als Anweisung gelten; geprüft ist das nicht. Ob der Entwurf alle Wege erfasst, auf denen Klartext entsteht, lässt sich nicht beweisen; dazu dient die [Prüfliste](../reference/key-reach-checklist.md).

Weiter mit [Drei Schutzstufen](protection-levels.md).

## Stand

**Empfohlen:**

- Zwei Stufen über der Vergleichsstufe Klartext: Grundschutz für alle Konten, Tresor wählbar je Konto.
- Der Entwurf verspricht keine Ende-zu-Ende-Verschlüsselung, weil die KI auf dem Server rechnet.
- Identität (Konto, E-Mail, Zahlung) wird als Rand des Chat-Schutzes getrennt; Ziel ist Schadensbegrenzung, nicht Anonymität.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen): Klartext entsteht bei diesem Thema an vielen Nebenstellen, nicht nur in den Spalten der Chats; jede Art ist ein Ausgangspunkt der Inventur.

**Ungeprüft oder offen:**

- Die Zeilen der Tabelle sind Entwurf. Ob ein Angreifer wirklich nur das sieht, was dort steht, ist nicht gemessen und nicht erprobt.
- Rechtliche Einordnung (Herausgabepflichten, Auskunft): Rechtsprüfung durch eine Fachperson steht aus; dieses Bundle ist keine Rechtsberatung.
- Der Wechsel des Nutzerschlüssels nach Verdacht auf einen mitgeschnittenen Schlüssel („Schlüssel erneuern“, Neuverschlüsseln des Bestands wie beim Einschalten des Tresors) ist als Ablauf beschrieben ([Schlüssel je Nutzer und Umschläge](per-user-keys.md)), aber nicht erprobt; was schon kopiert ist, bleibt lesbar.
- Wie weit sich der Abfluss über eingeschleuste Anweisungen begrenzen lässt, ist nicht untersucht.
- Welche Spalten genau Personenbezug tragen, ist nicht endgültig festgelegt.

[^proton-lumo]: Proton, Lumo security model, https://proton.me/blog/lumo-security-model
[^wiz-deepseek]: Wiz Research, Exposed DeepSeek database, https://www.wiz.io/blog/wiz-research-uncovers-exposed-deepseek-database-leak
[^malwarebytes-chattee]: Malwarebytes, Millions of very private chats exposed by two AI companion apps, https://www.malwarebytes.com/blog/news/2025/10/millions-of-very-private-chats-exposed-by-two-ai-companion-apps
[^malwarebytes-chatask]: Malwarebytes, AI chat app leak exposes 300 million messages tied to 25 million users, https://www.malwarebytes.com/blog/news/2026/02/ai-chat-app-leak-exposes-300-million-messages-tied-to-25-million-users
[^pg-encryption]: PostgreSQL, Encryption Options, https://www.postgresql.org/docs/current/encryption-options.html
[^pg-pgcrypto]: PostgreSQL, pgcrypto, https://www.postgresql.org/docs/current/pgcrypto.html
[^owasp-cryptostorage]: OWASP Cryptographic Storage Cheat Sheet, https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
