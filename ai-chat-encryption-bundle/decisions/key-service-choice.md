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
generated: { by: claude/fable-5.2, at: 2026-12-09T09:26:20+01:00 }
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
  - id: openbao-seal-transit
    resource: https://openbao.org/docs/configuration/seal/transit/
    title: OpenBao, Transit Seal
  - id: vault-transit
    resource: https://developer.hashicorp.com/vault/docs/secrets/transit
    title: Vault, Transit Secrets Engine
  - id: vault-license
    resource: https://www.openlogic.com/blog/hashicorp-vault-alternatives-openbao-vs-vault
    title: OpenLogic, HashiCorp Vault alternatives, OpenBao vs Vault (Sekundärquelle zur Lizenz)
  - id: infisical-repo
    resource: https://github.com/Infisical/infisical
    title: Infisical, README (Lizenzhinweis)
  - id: infisical-kms
    resource: https://infisical.com/docs/documentation/platform/kms/overview
    title: Infisical KMS, Überblick
  - id: infisical-encrypt
    resource: https://infisical.com/docs/documentation/platform/kms/encrypt-decrypt
    title: Infisical KMS, Encrypt und Decrypt
  - id: infisical-audit
    resource: https://infisical.com/docs/documentation/platform/audit-logs
    title: Infisical, Audit Logs
  - id: cosmian-license
    resource: https://raw.githubusercontent.com/Cosmian/kms/main/LICENSE
    title: Cosmian KMS, Business Source License 1.1
  - id: cosmian-docs
    resource: https://docs.cosmian.com/key_management_system/
    title: Cosmian KMS, Dokumentation
  - id: conjur
    resource: https://github.com/cyberark/conjur
    title: CyberArk Conjur, README
  - id: barbican
    resource: https://github.com/openstack/barbican
    title: OpenStack Barbican, README
  - id: bitwarden-sm
    resource: https://bitwarden.com/help/secrets-manager-overview/
    title: Bitwarden Secrets Manager, Überblick
  - id: aws-kms-context
    resource: https://docs.aws.amazon.com/kms/latest/developerguide/encrypt_context.html
    title: AWS KMS, Encryption context
  - id: aws-kms-hmac
    resource: https://docs.aws.amazon.com/kms/latest/developerguide/hmac.html
    title: AWS KMS, HMAC keys
  - id: aws-kms-cloudtrail
    resource: https://docs.aws.amazon.com/kms/latest/developerguide/logging-using-cloudtrail.html
    title: AWS KMS, Logging API calls with CloudTrail
  - id: aws-kms-delete
    resource: https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html
    title: AWS KMS, Deleting keys
---

# Welcher Schlüsseldienst?

## Kontext

Im [Grundschutz](../glossary/baseline-protection.md) liegt der [Nutzerschlüssel](../glossary/user-key.md) verpackt neben den Daten, und die Hülle öffnet der [Schlüsseldienst](../glossary/key-service.md). Wie ein solcher Dienst aufgebaut ist, steht im Konzept [Getrennter Schlüsseldienst](../concepts/key-service.md). Hier geht es um die Frage, wer den Dienst betreibt und wo der Schlüssel zur Hülle liegt.

Die Wahl bestimmt, wer bei einem Diebstahl der Datenbank, bei einem Einbruch auf dem Anwendungsserver und beim Ausfall noch etwas ausrichten kann. Sie ist die Stelle, an der der Grundschutz steht oder fällt.

## Was der Dienst können muss

Der Entwurf nennt OpenBao als Beispiel und benutzt dessen Begriffe (`derived`, `context`, `batch_input`, `min_decryption_version`). Gebraucht werden die Fähigkeiten dahinter, nicht das Produkt. Wer einen anderen Dienst nimmt, prüft diese Liste und übersetzt die Begriffe:

1. **Kein Export.** Die Schlüssel verlassen den Dienst nie; die Anwendung bekommt nur Ergebnisse.
2. **Verpacken und Entpacken mit Bindung.** Jeder Aufruf trägt eine Angabe (Umgebung, Anwendung, Zweck, Konto), ohne die das Entpacken scheitert: ein abgeleiteter Schlüssel oder eine mitgeprüfte Zusatzangabe.
3. **Prüfwert mit geheimem Schlüssel (HMAC),** mit getrennten Rechten für Bilden und Prüfen.
4. **Ein Schlüssel je Zweck,** mit Rechten je Rolle und Schlüssel.
5. **Schlüsselversionen.** Drehen, ohne dass alter Chiffretext unlesbar wird, und Umpacken auf die neueste Version ohne Klartext.
6. **Prüfprotokoll** je Aufruf mit der Identität des Aufrufers, auswertbar außerhalb des Dienstes.
7. **Mengengrenze** je Pfad oder Zugang und eine Sperre für Sammelanfragen. Zählt der Dienst nur Anfragen, gehört davor eine Bremse, die Konten zählt (siehe [Wie Massenabrufe bremsen?](brake-choice.md)).
8. **Sicherung und Wiederherstellung,** die sich üben lässt; bei einem gemieteten Dienst die Zusage des Anbieters dazu.

Fehlt eine Fähigkeit, fällt der Teil des Entwurfs weg, der auf ihr ruht: ohne Bindung der Schutz gegen getauschte [Umschläge](../glossary/envelope.md), ohne getrenntes Prüfrecht die Trennung der [Marken](../glossary/mark.md) zwischen zwei Rollen, ohne Prüfprotokoll der Alarm. Die Liste ist eine eigene Zusammenstellung aus dem Entwurf, kein Standard.

## Optionen

1. **Selbst betriebener Dienst (zum Beispiel OpenBao mit Transit-Modul).** Ein eigener Server nur für Schlüssel; die Anwendung schickt Daten zum Ver- und Entpacken und bekommt das Ergebnis zurück.
   - **Vorteile:** volle Kontrolle, freie Lizenz, eigenes Prüfprotokoll, ein Schlüssel je Zweck, getrennte Zugänge und Regeln je Rolle; ein späterer Wechsel des Dienstes ist nicht verbaut (eigene Einschätzung, nicht erprobt).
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
2. **Schlüsseldatei auf dem Dienstserver.** Der Dienst liest die Datei beim Start. *Vorteile:* Neustart ohne Zutun. *Nachteile:* Wer den Dienstserver liest, hat Dienst und Entsiegelungsschlüssel. Die Versiegelung schützt dann nur noch Kopien des Speichers, die ohne die Datei entstehen, etwa die ausgelagerte Sicherung; ein Abbild der ganzen Maschine, auch ein Snapshot beim Hoster, enthält beides (eigene Folgerung). *Kostet an Funktion:* Der Entsiegelungsschlüssel wird zur einen Stelle, deren Verlust alles unlesbar macht; er darf nie in dieselbe Sicherung.
3. **Gemieteter Dienst zum Entsiegeln (Auto-Unseal über Cloud-KMS oder HSM).** *Vorteile:* kein Entsiegeln von Hand, der Entsiegelungsschlüssel liegt nicht auf dem Dienstserver, der Anbieter betreibt ihn. *Nachteile:* Ob sich der Schlüssel dort selbst sichern lässt, hängt vom Anbieter ab und ist hier nicht je Anbieter geprüft; ohne eigene Kopie gilt: Geht er dauerhaft verloren, ist der Dienst auch aus Sicherungen nicht wiederherstellbar.[^openbao-seal] *Kostet an Funktion:* Abhängigkeit vom Anbieter.
4. **Zweite Instanz desselben Dienstes.** Der Entsiegelungsschlüssel liegt in einer zweiten Instanz, die erste hält nur einen Zugang dorthin.[^openbao-seal-transit] *Vorteile:* Neustart ohne Zutun, der Schlüssel liegt nicht auf dem Dienstserver, kein Dritter. *Nachteile:* Die zweite Instanz braucht selbst eine Entsiegelung und muss beim Neustart der ersten erreichbar sein (abgeleitet; die Doku sagt dazu nichts). *Kostet an Funktion:* ein zweiter Server mit eigenem Betrieb.

### Teilfrage: Ein Server oder mehrere

1. **Ein Server mit Sicherung und geübtem Neuaufbau.** *Vorteile:* kleinster Betrieb; nur ein Server ist zu härten, zu sichern und aktuell zu halten. *Nachteile:* Bis zum Neuaufbau fällt der Dienst aus; die Anwendungen zeigen eine Meldung, Hintergrundarbeit pausiert. *Kostet an Funktion:* Ausfallzeit.
2. **Verbund aus drei Servern.** *Vorteile:* übersteht den Ausfall eines Knotens. *Nachteile:* mehr Betrieb. *Kostet an Funktion:* Aufwand und Geld; dass der Ausbau später ohne Umbau der Anwendungen geht, ist eine Annahme und nicht belegt.

## Was andere tun

OWASP empfiehlt für Schlüssel ein Hardware-Modul, einen Cloud-KMS oder einen Secrets-Manager und rät ausdrücklich von Umgebungsvariablen ab; Platten- oder Hardware-Verschlüsselung helfe nicht gegen Fernangriffe auf das laufende System.[^owasp-crypto-storage] Ein gesichertes Schlüssel-Backup verlangt OWASP ebenfalls.[^owasp-key-mgmt]

Als Beispiel für eine Datenbank-Erweiterung: Die Dokumentation von PostgreSQL schreibt zu pgcrypto, dass alle Funktionen im Datenbankserver laufen und Daten wie Passwörter im Klartext zwischen pgcrypto und Anwendung wandern; wer dem Administrator nicht traut, soll in der Anwendung verschlüsseln.[^pg-pgcrypto] Für einen nicht vertrauenswürdigen Datenbankserver nennt die Übersicht der Verschlüsselungsoptionen die clientseitige Verschlüsselung.[^pg-encryption] Bind-Parameter können im Protokoll stehen; mit `log_parameter_max_length = 0` schaltet man das ab.[^pg-logging]

OpenBao-Transit verschlüsselt und entschlüsselt, ohne Daten zu speichern; eine Rotation fügt eine Schlüsselversion hinzu, alter Chiffretext bleibt lesbar.[^openbao-transit] OpenBao steht unter MPL 2.0.[^openbao-license] Der Server startet versiegelt; bei Auto-Unseal gibt es Wiederherstellungsschlüssel, die nicht entsiegeln können, und wird der Seal-Schlüssel dauerhaft gelöscht, ist der Dienst auch aus Sicherungen nicht wiederherstellbar.[^openbao-seal] Die Doku zum Static-Key-Seal warnt, das Verfahren sei sorgfältig zu prüfen.[^openbao-static-seal] Einen einzelnen Raft-Server rät die Doku dringend ab, weil bei einem Ausfall Datenverlust unvermeidbar sei; drei Knoten sind die kleinste Aufstellung, die einen Ausfall übersteht, für den Betrieb empfiehlt sie fünf.[^openbao-raft] Die Schlüsseldatei empfiehlt die Doku nur, wenn es in der Umgebung schon eine andere Vertrauensquelle gibt, an die der Dienst gekettet wird.[^openbao-static-seal]

Neben OpenBao gibt es weitere selbst betriebene Dienste mit einer Schnittstelle zum Verpacken und Entpacken (Stand der Angaben: Dezember 2026, je Dienst dessen eigene Seiten, nicht ausprobiert):

- **Vault (Community-Ausgabe).** OpenBao ist eine Abspaltung von Vault. Die Transit-Funktionen Verschlüsseln, Entschlüsseln, Umpacken, Drehen und HMAC tragen in der Doku keinen Vermerk einer kostenpflichtigen Ausgabe.[^vault-transit] Vault steht laut einer Sekundärquelle seit 2023 unter der Business Source License 1.1, also unter keiner freien Lizenz.[^vault-license]
- **Infisical.** Der Kern steht unter MIT-Lizenz; Teile brauchen eine Lizenz des Herstellers.[^infisical-repo] Das KMS-Modul verschlüsselt und entschlüsselt mit Schlüsseln, die die Anwendung nie sieht, dreht Schlüssel, signiert und bildet Prüfwerte.[^infisical-kms] Die Seite zur Schnittstelle nennt keine Ratenbegrenzung;[^infisical-encrypt] das Prüfprotokoll gehört laut Doku zu den kostenpflichtigen Plänen.[^infisical-audit] Ob sich ein Aufruf an einen Kontext binden lässt, ist hier nicht geprüft.
- **Cosmian KMS.** Business Source License 1.1 mit freier Nutzung im Betrieb nur auf einer kleinen Maschine.[^cosmian-license] Die Schnittstelle folgt dem Standard KMIP, Hardware-Module lassen sich anbinden.[^cosmian-docs] Verpacken als eigener Aufruf, Ratenbegrenzung und Rechte je Anwendung sind nicht belegt.
- **Nicht passend** sind reine Ablagen für Geheimnisse, zum Beispiel Conjur, Barbican und Bitwarden Secrets Manager: Ihre Seiten beschreiben das Speichern und Ausgeben von Geheimnissen, keinen Aufruf zum Verpacken fremder Schlüssel.[^conjur][^barbican][^bitwarden-sm]

Als Beispiel für einen gemieteten Dienst: Bei AWS KMS ist der Verschlüsselungskontext an den Chiffretext gebunden und muss beim Entschlüsseln gleich sein; er steht im Klartext im Protokoll des Anbieters.[^aws-kms-context] HMAC-Schlüssel bilden und prüfen Prüfwerte im Dienst mit zwei getrennten Aufrufen und verlassen ihn nie unverschlüsselt.[^aws-kms-hmac] Aufrufe landen im Protokolldienst des Anbieters; das lässt sich abschalten, ist also zu prüfen.[^aws-kms-cloudtrail] Das Löschen eines Schlüssels hat eine Wartezeit von 7 bis 30 Tagen und ist danach endgültig; für die Nutzung eines Schlüssels in der Wartezeit beschreibt die Doku einen Alarm.[^aws-kms-delete] Für den Entwurf heißt das (eigene Einordnung): Der Kontext übernimmt die Bindung, die im Entwurf der abgeleitete Schlüssel leistet; eine Konto-Kennung im Kontext steht dann aber lesbar im Protokoll des Anbieters.

OVHcloud nennt für Schlüssel mit HSM-Schutzstufe eine dreifache Ablage auf Hardware, ohne Klartext außerhalb.[^ovh-okms] Scaleway beschreibt eine Kette aus Wurzelschlüssel, KEK und DEK mit Rotation ohne Neuverschlüsseln.[^scaleway-km] Eine Ratenbegrenzung auf einem Transit-Pfad gruppiert in der Vault-Doku standardmäßig nach Quell-Adresse.[^vault-quota] systemd-creds mit TPM schützt gegen das Kopieren der Platte, nicht gegen Administratorrechte auf der laufenden Maschine.[^systemd-creds]

## Worauf es ankommt

- Wer soll bei einem Einbruch auf dem Anwendungsserver noch aufgehalten werden? Kein Verfahren verhindert dort den Aufruf des Dienstes; es bleiben Ratenbegrenzung, Alarm und kurze Zugangsfristen (eigene Einordnung, siehe [Bedrohungsbild](../concepts/threat-model.md)).
- Wer betreibt den Dienst, und was passiert, wenn er ausfällt?
- Wo liegt der Entsiegelungsschlüssel, und gibt es eine Kopie, die nie in einer Sicherung des Dienstes steckt?
- Reicht ein Server, oder braucht ihr den Verbund?
- Ist ein späterer Wechsel des Anbieters gewollt? Dann hilft ein Dienst, der Schlüssel umpacken kann (eigene Einschätzung, nicht erprobt).

## Empfehlung

**Empfehlung:** ein selbst betriebener Dienst auf einem eigenen Server, getrennt von den Anwendungsservern, mit einem Schlüssel je Zweck und Rechten je Rolle (siehe [Getrennter Schlüsseldienst](../concepts/key-service.md)). Im Entwurf steht dafür OpenBao als Beispiel; jeder Dienst mit den Fähigkeiten aus „Was der Dienst können muss“ tut es auch. Entsiegelt wird über eine Schlüsseldatei auf dem Dienstserver mit einer Kopie außer Haus, die in keine Sicherung gehört. Ein Server mit Sicherung in einem festen Takt, Notfallübung und einem Neuaufbau, der ein Befehl sein soll.

**Bewusste Abweichung von der Hersteller-Empfehlung:** Die Doku des Beispiel-Dienstes rät von einem einzelnen Server ab und empfiehlt die Schlüsseldatei nur mit einer anderen Vertrauensquelle (siehe „Was andere tun“). Die Empfehlung hier ist auf kleine Vorhaben zugeschnitten: Wo wenige Menschen den Dienst neben anderem betreuen, bringen ein Verbund aus drei oder fünf Servern und ein Entsiegeln von Hand mehr Pflege mit, als das Risiko rechtfertigt, und ein schlecht gepflegter Verbund ist kein Gewinn (eigene Einschätzung, nicht gemessen). Der Preis ist der Ausfall bis zum Neuaufbau, und die Versiegelung schützt nur noch Kopien des Speichers ohne die Datei. Die Abweichung trägt nur unter drei Bedingungen:

- Vom Dienstserver gibt es kein Abbild der ganzen Maschine und keinen Snapshot beim Hoster, und die Schlüsseldatei steckt in keiner Sicherung.
- Die Kopie außer Haus liegt bei mindestens zwei Personen oder hat einen hinterlegten Notfallweg.
- Der Neuaufbau aus der Sicherung ist geübt, und jede neue Schlüsselversion wird sofort gesichert.

Trifft eine Bedingung nicht zu oder ist das Vorhaben größer, gilt „Wähle stattdessen“.

**Begründung:** Ein Schlüssel in der Umgebung schützt nicht gegen das Lesen des Servers, die Entschlüsselung im Datenbankserver zeigt der Datenbank jeden Schlüssel, und ein gemieteter Dienst zum Entsiegeln macht dessen Schlüssel zur Totalverlust-Stelle, wenn der Anbieter keine eigene Kopie erlaubt. Beim Entsiegeln spricht für einen gemieteten Dienst, dass der Entsiegelungsschlüssel nicht auf dem Dienstserver liegt; für die Schlüsseldatei spricht, dass sich ihr Schlüssel selbst sichern lässt (Kopie außer Haus). Die Empfehlung fällt auf die Datei, weil sich ihr Schlüssel in jedem Fall selbst sichern lässt, während das beim gemieteten Dienst vom Anbieter abhängt (eigene Einschätzung). Die Datei schwächt die Trennung: Wer den Dienstserver liest, hat Dienst und Entsiegelungsschlüssel. Die Doku des Beispiel-Dienstes verweist auf einen Wechsel des Entsiegelungsverfahrens;[^openbao-static-seal] erprobt ist er hier nicht, und wie lange der Dienst dabei ausfällt, ist nicht gemessen.

Wähle stattdessen Option 2, wenn dir die Kapazität für eigenen Betrieb mit Sicherung, Alarmen und Übungen fehlt und du dem Anbieter vertraust. Wähle stattdessen beim Entsiegeln den gemieteten Dienst, wenn der Entsiegelungsschlüssel nicht auf dem Dienstserver liegen soll, nach einem Neustart nie jemand von Hand eingreifen kann und der Anbieter akzeptabel ist; wähle stattdessen das Entsiegeln von Hand, wenn der Schlüssel nie dauerhaft auf einem Server liegen darf und nach einem Neustart immer jemand erreichbar ist. Wähle stattdessen die zweite Instanz zum Entsiegeln, wenn der Schlüssel nicht auf dem Dienstserver liegen soll und kein Dritter in Frage kommt. Wähle stattdessen den Verbund aus drei Servern, wenn Ausfallzeit bis zum Neuaufbau nicht tragbar ist. Wähle stattdessen einen anderen Dienst mit denselben Fähigkeiten, wenn ihr ihn schon betreibt oder besser kennt.

## Stand

**Empfohlen:**

- Selbst betriebener Dienst auf eigenem Server, Entsiegeln per Schlüsseldatei, ein Server mit Sicherung und geübtem Neuaufbau: für kleine Vorhaben, als bewusste Abweichung von der Hersteller-Empfehlung und nur unter den drei Bedingungen der Empfehlung.
- Die Wahl der Software (OpenBao statt Vault, Infisical oder Eigenbau) ist ein Beispiel des Entwurfs; ein anderer Dienst mit den Fähigkeiten aus „Was der Dienst können muss“ tut es auch.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Schlüssel in Konfiguration und Umgebung“ und „Sicherungen, Abzüge und Entwicklungskopien“.

**Ungeprüft oder offen:**

- Betriebsaufwand, Ressourcen und Ausfallverhalten des Dienstes sind nicht gemessen; die Dauer des Neuaufbaus ist nicht gemessen.
- Konfigurationsdetails des Dienstes (Einrichtung beim ersten Start, Rechte der Schlüsseldatei, Ratenbegrenzung je Absenderadresse statt je Zugang) sind Skizzen und an der Doku nachzuprüfen.
- Ob ein Einspielen der Sicherung in eine frische Instanz ohne Erzwingen geht, ist ungeprüft.
- Die Rotation des Entsiegelungsschlüssels ist nicht beschrieben.
- Die Angaben zu anderen Diensten (Vault, Infisical, Cosmian KMS, AWS KMS) stammen von deren Seiten und sind nicht ausprobiert; ob ein Dienst alle acht Fähigkeiten hat, prüft, wer ihn wählt.
- Ab welcher Größe eines Vorhabens der Verbund den Aufwand lohnt, ist eine Einschätzung und nicht gemessen.
- Nicht belegt und nicht erprobt: der spätere Ausbau zum Verbund ohne Umbau der Anwendungen, der Wechsel des Entsiegelungsverfahrens samt Dauer der Auszeit, der Wechsel zu einem anderen Dienst und ob sich der Schlüssel eines gemieteten Dienstes zum Entsiegeln selbst sichern lässt.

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
[^openbao-seal-transit]: OpenBao, Transit Seal, https://openbao.org/docs/configuration/seal/transit/
[^vault-transit]: Vault, Transit Secrets Engine, https://developer.hashicorp.com/vault/docs/secrets/transit
[^vault-license]: OpenLogic, HashiCorp Vault alternatives, OpenBao vs Vault, https://www.openlogic.com/blog/hashicorp-vault-alternatives-openbao-vs-vault
[^infisical-repo]: Infisical, README (Lizenzhinweis), https://github.com/Infisical/infisical
[^infisical-kms]: Infisical KMS, Überblick, https://infisical.com/docs/documentation/platform/kms/overview
[^infisical-encrypt]: Infisical KMS, Encrypt und Decrypt, https://infisical.com/docs/documentation/platform/kms/encrypt-decrypt
[^infisical-audit]: Infisical, Audit Logs, https://infisical.com/docs/documentation/platform/audit-logs
[^cosmian-license]: Cosmian KMS, Business Source License 1.1, https://raw.githubusercontent.com/Cosmian/kms/main/LICENSE
[^cosmian-docs]: Cosmian KMS, Dokumentation, https://docs.cosmian.com/key_management_system/
[^conjur]: CyberArk Conjur, README, https://github.com/cyberark/conjur
[^barbican]: OpenStack Barbican, README, https://github.com/openstack/barbican
[^bitwarden-sm]: Bitwarden Secrets Manager, Überblick, https://bitwarden.com/help/secrets-manager-overview/
[^aws-kms-context]: AWS KMS, Encryption context, https://docs.aws.amazon.com/kms/latest/developerguide/encrypt_context.html
[^aws-kms-hmac]: AWS KMS, HMAC keys, https://docs.aws.amazon.com/kms/latest/developerguide/hmac.html
[^aws-kms-cloudtrail]: AWS KMS, Logging API calls with CloudTrail, https://docs.aws.amazon.com/kms/latest/developerguide/logging-using-cloudtrail.html
[^aws-kms-delete]: AWS KMS, Deleting keys, https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html
