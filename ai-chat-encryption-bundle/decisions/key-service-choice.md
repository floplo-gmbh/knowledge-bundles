---
id: decision:key-service-choice
type: decision
title: "Welcher Schlüsseldienst?"
description: "Wer die Hülle um die Nutzerschlüssel öffnet: ein selbst betriebener Dienst, ein Cloud-Dienst, ein Schlüssel in der Umgebung der Anwendung oder die Datenbank selbst."
tags: [entscheidung, schluesseldienst]
relations:
  - predicate: constrains
    target: concept:key-service
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T14:18:51+01:00 }
sources:
  - id: owasp-crypto-storage
    resource: https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
    title: OWASP Cryptographic Storage Cheat Sheet
  - id: owasp-key-mgmt
    resource: https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html
    title: OWASP Key Management Cheat Sheet
  - id: pg-pgcrypto
    resource: https://www.postgresql.org/docs/current/pgcrypto.html
    title: PostgreSQL, pgcrypto
  - id: pg-encryption
    resource: https://www.postgresql.org/docs/current/encryption-options.html
    title: PostgreSQL, Encryption Options
  - id: pg-logging
    resource: https://www.postgresql.org/docs/current/runtime-config-logging.html
    title: PostgreSQL, Error Reporting and Logging
  - id: openbao-transit
    resource: https://openbao.org/docs/secrets/transit/
    title: OpenBao Transit Secrets Engine
  - id: openbao-seal
    resource: https://openbao.org/docs/concepts/seal/
    title: OpenBao Seal/Unseal
  - id: openbao-static-seal
    resource: https://openbao.org/docs/configuration/seal/static/
    title: OpenBao, Static Key Seal
  - id: openbao-raft
    resource: https://openbao.org/docs/internals/integrated-storage/
    title: OpenBao, Integrated Storage (Raft)
  - id: openbao-license
    resource: https://github.com/openbao/openbao/blob/main/LICENSE
    title: OpenBao Lizenz (MPL 2.0)
  - id: vault-quota
    resource: https://developer.hashicorp.com/vault/docs/configuration/create-rate-limit-quota
    title: Vault, Create a rate limit quota
  - id: ovh-okms
    resource: https://docs.ovhcloud.com/de/guides/manage-and-operate/kms/architecture-overview.md
    title: OVHcloud OKMS Architektur-Überblick
  - id: scaleway-km
    resource: https://www.scaleway.com/en/docs/key-manager/reference-content/understanding-key-manager/
    title: Understanding Scaleway Key Manager
  - id: systemd-creds
    resource: https://man7.org/linux/man-pages/man1/systemd-creds.1.html
    title: systemd-creds(1)
---

# Welcher Schlüsseldienst?

## Kontext

Im [Grundschutz](../glossary/baseline-protection.md) liegt der [Nutzerschlüssel](../glossary/user-key.md) verpackt neben den Daten, und die Hülle öffnet der [Schlüsseldienst](../glossary/key-service.md). Wie ein solcher Dienst aufgebaut ist, steht im Konzept [Getrennter Schlüsseldienst](../concepts/key-service.md). Hier geht es um die Frage, wer den Dienst betreibt und wo der Schlüssel zur Hülle liegt.

Die Wahl bestimmt, wer bei einem Diebstahl der Datenbank, bei einem Einbruch auf dem Anwendungsserver und beim Ausfall noch etwas ausrichten kann. Sie ist die Stelle, an der der Grundschutz steht oder fällt.

## Optionen

1. **Selbst betriebener Dienst (zum Beispiel OpenBao mit Transit-Modul).** Ein eigener Server nur für Schlüssel; die Anwendung schickt Daten zum Ver- und Entpacken und bekommt das Ergebnis zurück.
   - **Vorteile:** volle Kontrolle, freie Lizenz, eigenes Prüfprotokoll, ein Schlüssel je Zweck, getrennte Zugänge und Regeln je Rolle, ein späterer Wechsel bleibt möglich.
   - **Nachteile:** eigener Betrieb mit Sicherung, Alarmen und Übungen; der Entsiegelungsschlüssel ist eine Stelle, deren Verlust alles unlesbar macht.
   - **Kostet an Funktion:** nichts an der Anwendung; der Aufwand liegt im Betrieb.
2. **Dienst eines Cloud-Anbieters (Schlüsselverwaltung, KMS, oder Hardware-Modul, HSM).** Der Anbieter betreibt den Dienst, die Anwendung ruft ihn über eine Schnittstelle.
   - **Vorteile:** kein eigener Betrieb; Schlüssel in gehärteter Hardware möglich.
   - **Nachteile:** Der Anbieter ist ein Dritter; ob er vertrauenswürdig ist, hängt von deiner Einschätzung ab. Die Anwendung braucht weiter Zugangsdaten, und wer den Server übernimmt, nutzt sie mit.
   - **Kostet an Funktion:** nichts an der Anwendung; es entsteht eine Abhängigkeit vom Anbieter, und ob sich Schlüssel exportieren lassen, ist je Anbieter nicht belegt.
3. **Schlüssel in der Umgebung der Anwendung.** Der Schlüssel liegt als Umgebungsvariable oder Datei auf dem Anwendungsserver.
   - **Vorteile:** nichts zu betreiben, kein Ausfall eines zweiten Dienstes.
   - **Nachteile:** schützt nur, wenn die Datenbank allein gestohlen wird; wer den Server liest, hat den Schlüssel.
   - **Kostet an Funktion:** nichts; der Gewinn an Sicherheit ist klein.
4. **Entschlüsselung im Datenbankserver (etwa pgcrypto in PostgreSQL, Schlüssel je Abfrage).** Die Datenbank ver- und entschlüsselt, die Anwendung reicht den Schlüssel mit.
   - **Vorteile:** ein Baustein weniger, kein eigener Dienst.
   - **Nachteile:** Der Datenbankserver sieht jeden Schlüssel und jeden Klartext; der Schlüssel kann in Protokollen landen, wenn man es nicht abschaltet.
   - **Kostet an Funktion:** Indizes auf verschlüsselten Spalten helfen nicht, also bringt es keinen Zeitgewinn (eigene Einschätzung); ein [Tresor](../glossary/vault.md) ließe sich so nicht erreichen, weil der Datenbankserver den Schlüssel sieht.

### Teilfrage: Entsiegeln nach einem Neustart

Ein Dienst, der Schlüssel schützt, startet versiegelt und muss nach einem Neustart entsiegelt werden. (Gemeint ist der Dienst, nicht der Tresor auf dem Gerät des Nutzers.)

1. **Von Hand.** Ein Mensch gibt den Entsiegelungsschlüssel oder Anteile davon ein. *Vorteile:* Der Schlüssel liegt nie dauerhaft auf dem Server. *Nachteile:* Alles steht still, bis jemand da ist. *Kostet an Funktion:* Verfügbarkeit.
2. **Schlüsseldatei auf dem Dienstserver.** Der Dienst liest die Datei beim Start. *Vorteile:* Neustart ohne Zutun. *Nachteile:* Wer den Dienstserver liest, hat Dienst und Entsiegelungsschlüssel. *Kostet an Funktion:* Der Entsiegelungsschlüssel wird zur einen Stelle, deren Verlust alles unlesbar macht; er darf nie in dieselbe Sicherung.
3. **Gemieteter Dienst zum Entsiegeln (Auto-Unseal über Cloud-KMS oder HSM).** *Vorteile:* kein Entsiegeln von Hand, der Entsiegelungsschlüssel liegt nicht auf dem Dienstserver, der Anbieter betreibt ihn. *Nachteile:* Der Schlüssel dort lässt sich nicht selbst sichern; geht er dauerhaft verloren, ist der Dienst auch aus Sicherungen nicht wiederherstellbar. *Kostet an Funktion:* Abhängigkeit vom Anbieter.

### Teilfrage: Ein Server oder mehrere

1. **Ein Server mit Sicherung und geübtem Neuaufbau.** *Nachteile:* Bis zum Neuaufbau fällt der Dienst aus; die Anwendungen zeigen eine Meldung, Hintergrundarbeit pausiert. *Kostet an Funktion:* Ausfallzeit.
2. **Verbund aus drei Servern.** *Vorteile:* übersteht den Ausfall eines Knotens. *Nachteile:* mehr Betrieb. *Kostet an Funktion:* Aufwand und Geld; der Ausbau ist später ohne Umbau der Anwendungen möglich.

## Was andere tun

OWASP empfiehlt für Schlüssel ein Hardware-Modul, einen Cloud-KMS oder einen Secrets-Manager und rät ausdrücklich von Umgebungsvariablen ab; Platten- oder Hardware-Verschlüsselung helfe nicht gegen Fernangriffe auf das laufende System.[^owasp-crypto-storage] Ein gesichertes Schlüssel-Backup verlangt OWASP ebenfalls.[^owasp-key-mgmt]

Als Beispiel für eine Datenbank-Erweiterung: Die Dokumentation von PostgreSQL schreibt zu pgcrypto, dass alle Funktionen im Datenbankserver laufen und Daten wie Passwörter im Klartext zwischen pgcrypto und Anwendung wandern; wer dem Administrator nicht traut, soll in der Anwendung verschlüsseln.[^pg-pgcrypto] Für einen nicht vertrauenswürdigen Datenbankserver nennt die Übersicht der Verschlüsselungsoptionen die clientseitige Verschlüsselung.[^pg-encryption] Bind-Parameter können im Protokoll stehen; mit `log_parameter_max_length = 0` schaltet man das ab.[^pg-logging]

OpenBao-Transit verschlüsselt und entschlüsselt, ohne Daten zu speichern; eine Rotation fügt eine Schlüsselversion hinzu, alter Chiffretext bleibt lesbar.[^openbao-transit] OpenBao steht unter MPL 2.0.[^openbao-license] Der Server startet versiegelt; bei Auto-Unseal gibt es Wiederherstellungsschlüssel, die nicht entsiegeln können, und wird der Seal-Schlüssel dauerhaft gelöscht, ist der Dienst auch aus Sicherungen nicht wiederherstellbar.[^openbao-seal] Die Doku zum Static-Key-Seal warnt, das Verfahren sei sorgfältig zu prüfen.[^openbao-static-seal] Einen einzelnen Raft-Server rät die Doku dringend ab; drei Knoten sind die kleinste Aufstellung, die einen Ausfall übersteht.[^openbao-raft]

OVHcloud nennt für Schlüssel mit HSM-Schutzstufe eine dreifache Ablage auf Hardware, ohne Klartext außerhalb.[^ovh-okms] Scaleway beschreibt eine Kette aus Wurzelschlüssel, KEK und DEK mit Rotation ohne Neuverschlüsseln.[^scaleway-km] Eine Ratenbegrenzung auf einem Transit-Pfad gruppiert in der Vault-Doku standardmäßig nach Quell-Adresse.[^vault-quota] systemd-creds mit TPM schützt gegen das Kopieren der Platte, nicht gegen Administratorrechte auf der laufenden Maschine.[^systemd-creds]

## Worauf es ankommt

- Wer soll bei einem Einbruch auf dem Anwendungsserver noch aufgehalten werden? Kein Verfahren verhindert dort den Aufruf des Dienstes; es bleiben Ratenbegrenzung, Alarm und kurze Zugangsfristen (eigene Einordnung, siehe [Bedrohungsbild](../concepts/threat-model.md)).
- Wer betreibt den Dienst, und was passiert, wenn er ausfällt?
- Wo liegt der Entsiegelungsschlüssel, und gibt es eine Kopie, die nie in einer Sicherung des Dienstes steckt?
- Reicht ein Server, oder braucht ihr den Verbund?
- Ist ein späterer Wechsel des Anbieters gewollt? Dann ist ein Dienst mit Umpacken der Schlüssel leichter zu verlassen.

## Empfehlung

**Empfehlung:** ein selbst betriebener Dienst (OpenBao) auf einem eigenen Server, getrennt von den Anwendungsservern, mit einem Schlüssel je Zweck und Rechten je Rolle (siehe [Getrennter Schlüsseldienst](../concepts/key-service.md)). Entsiegelt wird über eine Schlüsseldatei auf dem Dienstserver mit einer Kopie außer Haus, die in keine Sicherung gehört. Ein Server mit täglicher Sicherung, Notfallübung und einem Neuaufbau, der ein Befehl sein soll.

**Begründung:** Ein Schlüssel in der Umgebung schützt nicht gegen das Lesen des Servers, die Entschlüsselung im Datenbankserver zeigt der Datenbank jeden Schlüssel, und ein gemieteter Dienst zum Entsiegeln macht dessen Schlüssel zur Totalverlust-Stelle ohne eigene Sicherung. Beim Entsiegeln spricht für einen gemieteten Dienst, dass der Entsiegelungsschlüssel nicht auf dem Dienstserver liegt; für die Schlüsseldatei spricht, dass sich ihr Schlüssel selbst sichern lässt (Kopie außer Haus). Die Empfehlung fällt auf die Datei, weil der Verlust des Schlüssels beim Anbieter nicht abzusichern wäre. Die Datei schwächt die Trennung: Wer den Dienstserver liest, hat Dienst und Entsiegelungsschlüssel. Ein späterer Wechsel zum gemieteten Dienst bleibt mit kurzer Auszeit möglich.

Wähle stattdessen Option 2, wenn dir die Kapazität für eigenen Betrieb mit Sicherung, Alarmen und Übungen fehlt und du dem Anbieter vertraust. Wähle stattdessen beim Entsiegeln den gemieteten Dienst, wenn der Entsiegelungsschlüssel nicht auf dem Dienstserver liegen soll, nach einem Neustart nie jemand von Hand eingreifen kann und der Anbieter akzeptabel ist; wähle stattdessen das Entsiegeln von Hand, wenn der Schlüssel nie dauerhaft auf einem Server liegen darf und nach einem Neustart immer jemand erreichbar ist. Wähle stattdessen den Verbund aus drei Servern, wenn Ausfallzeit bis zum Neuaufbau nicht tragbar ist.

## Stand

**Empfohlen:**

- Selbst betriebener Dienst auf eigenem Server, Entsiegeln per Schlüsseldatei, ein Server mit Sicherung und geübtem Neuaufbau.
- Die Wahl der Software (OpenBao statt Vault, Infisical oder Eigenbau) ist ein Beispiel des Entwurfs; ein anderer Dienst mit denselben Fähigkeiten (Schlüssel je Zweck, Rechte je Pfad, Prüfprotokoll) tut es auch.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Schlüssel in Konfiguration und Umgebung“ und „Sicherungen, Abzüge und Entwicklungskopien“.

**Ungeprüft oder offen:**

- Betriebsaufwand, Ressourcen und Ausfallverhalten des Dienstes sind nicht gemessen; die Dauer des Neuaufbaus ist nicht gemessen.
- Konfigurationsdetails des Dienstes (Einrichtung beim ersten Start, Rechte der Schlüsseldatei, Ratenbegrenzung je Absenderadresse statt je Zugang) sind Skizzen und an der Doku nachzuprüfen.
- Ob ein Einspielen der Sicherung in eine frische Instanz ohne Erzwingen geht, ist ungeprüft.
- Die Rotation des Entsiegelungsschlüssels ist nicht beschrieben.

[^owasp-crypto-storage]: OWASP Cryptographic Storage Cheat Sheet, https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
[^owasp-key-mgmt]: OWASP Key Management Cheat Sheet, https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html
[^pg-pgcrypto]: PostgreSQL, pgcrypto, https://www.postgresql.org/docs/current/pgcrypto.html
[^pg-encryption]: PostgreSQL, Encryption Options, https://www.postgresql.org/docs/current/encryption-options.html
[^pg-logging]: PostgreSQL, Error Reporting and Logging, https://www.postgresql.org/docs/current/runtime-config-logging.html
[^openbao-transit]: OpenBao Transit Secrets Engine, https://openbao.org/docs/secrets/transit/
[^openbao-seal]: OpenBao Seal/Unseal, https://openbao.org/docs/concepts/seal/
[^openbao-static-seal]: OpenBao, Static Key Seal, https://openbao.org/docs/configuration/seal/static/
[^openbao-raft]: OpenBao, Integrated Storage (Raft), https://openbao.org/docs/internals/integrated-storage/
[^openbao-license]: OpenBao Lizenz (MPL 2.0), https://github.com/openbao/openbao/blob/main/LICENSE
[^vault-quota]: Vault, Create a rate limit quota, https://developer.hashicorp.com/vault/docs/configuration/create-rate-limit-quota
[^ovh-okms]: OVHcloud OKMS Architektur-Überblick, https://docs.ovhcloud.com/de/guides/manage-and-operate/kms/architecture-overview.md
[^scaleway-km]: Understanding Scaleway Key Manager, https://www.scaleway.com/en/docs/key-manager/reference-content/understanding-key-manager/
[^systemd-creds]: systemd-creds(1), https://man7.org/linux/man-pages/man1/systemd-creds.1.html
