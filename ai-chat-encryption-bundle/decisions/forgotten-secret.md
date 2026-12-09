---
id: decision:forgotten-secret
type: decision
title: "Was passiert bei vergessenem Geheimnis?"
description: "Welche Wege es gibt, wenn der Nutzer sein Geheimnis vergisst und der Betreiber keinen Generalschlüssel hat: zweites Geheimnis, Versuchszähler in Hardware, anderes Gerät oder Neuanfang mit leerem Verlauf."
tags: [entscheidung, wiederherstellung]
relations:
  - predicate: constrains
    target: concept:vault-key
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-09T13:33:19+01:00 }
sources:
  - id: proton-data-recovery
    resource: https://proton.me/blog/data-recovery-end-to-end-encryption
    title: Proton, Data recovery and end-to-end encryption
  - id: apple-adp
    resource: https://support.apple.com/en-us/102651
    title: Apple Support, Advanced Data Protection for iCloud
  - id: whatsapp-backups
    resource: https://engineering.fb.com/2021/09/10/security/whatsapp-e2ee-backups/
    title: Meta Engineering, Security of WhatsApp end-to-end encrypted backups
  - id: signal-svr
    resource: https://signal.org/blog/secure-value-recovery/
    title: Signal, Secure Value Recovery
  - id: onepassword-secret-key
    resource: https://support.1password.com/secret-key-security/
    title: 1Password Support, About your Secret Key
  - id: nextcloud-encryption
    resource: https://docs.nextcloud.com/server/latest/admin_manual/configuration_files/encryption_configuration.html
    title: Nextcloud Admin Manual, Encryption configuration
  - id: bitwarden-whitepaper
    resource: https://bitwarden.com/help/bitwarden-security-white-paper/
    title: Bitwarden Security White Paper
  - id: sok-recovery
    resource: https://www.petsymposium.org/popets/2025/popets-2025-0113.php
    title: SoK, Web Authentication and Recovery in the Age of End-to-End Encryption
  - id: edpb-9-2022
    resource: https://www.edpb.europa.eu/system/files/2023-04/edpb_guidelines_202209_personal_data_breach_notification_v2.0_en.pdf
    title: EDPB Guidelines 9/2022 on personal data breach notification (Version 2.0)
---

# Was passiert bei vergessenem Geheimnis?

## Kontext

Im [Tresor](../glossary/vault.md) kann nur der Nutzer den [Tresorschlüssel](../glossary/vault-key.md) öffnen. Hat der Nutzer sein Passwort vergessen, alle anderen Wege verloren und auch die [Wiederherstellungswörter](../glossary/recovery-words.md) nicht mehr, kann der Betreiber nicht helfen. Das ist keine Nachlässigkeit, sondern der Zweck des Tresors, den der Entwurf so vorsieht. Es ist aber der Punkt, an dem Nutzer am meisten verlieren können.

Die Frage lautet deshalb: Welche Wege gibt es, ohne dass der Betreiber einen Generalschlüssel hält? Das Konzept steht in [Ein Tresorschlüssel, drei Umschläge](../concepts/vault-key.md).

## Optionen

1. **Zweites Geheimnis beim Nutzer (Wiederherstellungswörter).** Beim Einschalten bekommt der Nutzer einen Code, der einen eigenen [Umschlag](../glossary/envelope.md) öffnet.
   - **Vorteile:** Der Betreiber braucht keinen Schlüssel; die Daten bleiben lesbar.
   - **Nachteile:** Der Code ist ein zweites Passwort und muss sicher aufbewahrt werden; wer ihn verliert, ist wie vorher gestellt.
   - **Kostet an Funktion:** Pflicht-Schritt beim Einschalten (gesichert-Häkchen, Probe).
2. **Generalschlüssel beim Betreiber.** Eine Kopie des Schlüssels liegt beim Betreiber oder in einem Notfall-Umschlag für ihn.
   - **Vorteile:** Verlorene Geheimnisse lassen sich immer zurückholen.
   - **Nachteile:** Der Betreiber kann lesen; der Tresor wäre keiner mehr.
   - **Kostet an Funktion:** den Kern der Zusage.
3. **Versuchszähler in Spezialhardware.** Ein Schlüssel liegt in einem HSM oder einer gesicherten Enklave, die nach einer festen Zahl falscher Versuche sperrt; das Geheimnis kann kurz sein.
   - **Vorteile:** Auch eine kurze PIN ist brauchbar; der Betreiber soll in gespeicherte Daten nicht hineinsehen können (mit Grenzen, siehe [Grenzen je Schutzstufe](../reference/limits.md)).
   - **Nachteile:** Es braucht Spezialhardware oder einen Dienst, dem man vertraut; ein Versuchszähler ohne Spezialhardware ist als Schutz gegen jemanden mit Datenbank und [Schlüsseldienst](../glossary/key-service.md) nicht belegt. Ein Zähler in der Datenbank bremst nur den, der den Umschlag nicht schon hat, etwa den Dieb einer Sitzung ([Ein Tresorschlüssel, drei Umschläge](../concepts/vault-key.md), Abschnitt „Umschlag nur gegen Nachweis“).
   - **Kostet an Funktion:** einen Anbieter oder eigene Hardware; Betrieb.
4. **Mit leerem Verlauf weitermachen.** Das Konto bleibt, alles, was mit dem alten Schlüssel verschlüsselt ist, wird gelöscht, neue Schlüssel entstehen.
   - **Vorteile:** Das Konto und die Beziehungen bleiben; der Nutzer ist nicht ausgesperrt.
   - **Nachteile:** Der Verlauf ist weg. Der Weg muss gegen Missbrauch gesichert sein, sonst vernichtet eine gestohlene Sitzung den Verlauf.
   - **Kostet an Funktion:** den Verlauf des Nutzers.
5. **Anderes, noch entsperrtes Gerät.** Ein Gerät, das den Schlüssel noch hat, legt neue Wege an. Dasselbe kann auch jemand mit dem entsperrten Gerät, siehe die Grenze in [Sperren nur auf dem Gerät](../concepts/device-lock.md).
   - **Vorteile:** kein Datenverlust, kein zusätzlicher Code.
   - **Nachteile:** nur wer ein solches Gerät hat; es hilft nicht, wenn alle Geräte weg sind.
   - **Kostet an Funktion:** nichts; die Oberfläche muss den Weg nennen.

### Absicherung des Neuanfangs (Option 4)

Mit E-Mail: Ein Code per E-Mail bestätigt den Neuanfang. Ohne E-Mail: Ein eigener Konto-Wiederherstellungscode (nicht der des Tresors). Hat der Nutzer auch den nicht, stellt er einen Antrag, nach einer Wartezeit von einem Tag ist das Leeren möglich (Empfehlung, weil der Besitzer in dieser Zeit den Hinweis auf einem seiner Geräte sehen kann). In der Wartezeit erscheint auf jedem angemeldeten Gerät ein Hinweis mit „Abbrechen“, dazu eine Mitteilung ohne Einzelheiten; ein zweiter Antrag verlängert nicht; falsche Konto-Codes werden eigens gedrosselt, damit eine gestohlene Sitzung nicht die Anmeldung des Besitzers sperrt; ein Antrag verfällt sieben Tage nach Ablauf der Wartezeit (Empfehlung, weil ein alter Antrag nicht auf Dauer gültig bleiben soll).

Wer das Postfach eines Kontos übernimmt, kann sich per Code anmelden und den Neuanfang bestätigen. Er liest den Verlauf damit nicht, kann ihn aber vernichten; ein übernommenes Postfach ist deshalb eine Grenze dieses Weges. „Mit leerem Verlauf weitermachen“ setzt den Zustand des Tresors auf „aus“ ohne [Zustandsmarke](../glossary/state-mark.md); Geräte mit altem Prüfschlüssel zeigen dann die Warnseite, Abmelden und neu anmelden ist ihr Ausweg ([Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md)).

Verworfen: nur eine Bestätigung im Dialog (eine offene Sitzung vernichtet alles); Code und einen Tag Wartezeit für alle (wer nur das Passwort vergaß, wartet einen Tag); kein Weg überhaupt (das Konto und die [Figuren](../glossary/figure.md) hingen am verlorenen Geheimnis).

## Was andere tun

Proton erzeugt bei der Kontoerstellung eine Wiederherstellungsphrase auf dem Gerät; Zufallsbytes verschlüsseln den Konto-Schlüssel, das verschlüsselte Backup liegt auf dem Server, der Server kennt nur eine Prüfsumme. Beim Zurücksetzen entschlüsselt das Gerät das Backup und verpackt den Schlüssel neu, die Daten bleiben lesbar. Ohne Wiederherstellungsweg sind sie verloren (Herstellerblog).[^proton-data-recovery]

Apple verlangt vor der erweiterten Datenschutz-Stufe mindestens einen Wiederherstellungskontakt oder -schlüssel und sagt, Apple könne bei Verlust nicht helfen.[^apple-adp] 1Password kann bei verlorenem Secret Key nicht helfen; Rettung nur über das Emergency Kit oder angemeldete Geräte.[^onepassword-secret-key] Nextcloud im Nutzerschlüssel-Modus: Ohne Wiederherstellungsschlüssel sind die Dateien bei vergessenem Passwort verloren.[^nextcloud-encryption] Bitwarden bietet Organisationen eine Kontowiederherstellung, bei der der Konto-Schlüssel mit dem öffentlichen Schlüssel der Organisation hinterlegt ist; sonst sperrt ein vergessenes Master-Passwort aus.[^bitwarden-whitepaper]

WhatsApp legt den Backup-Schlüssel in einem HSM-gestützten Tresor ab, das Passwort schaltet ihn frei, nach einer begrenzten Zahl falscher Versuche wird er dauerhaft unzugänglich.[^whatsapp-backups] Signal streckt PIN oder Passphrase und hält ein Zusatzgeheimnis in einer SGX-Enklave, die nach einer festen Zahl Fehlversuche sperrt; der Zähler liegt nur im Enklaven-Speicher und wird per Raft repliziert.[^signal-svr]

Eine Übersichtsarbeit zu 14 Anbietern fand Wiederherstellungs-Codes als häufigste Absicherung (11 von 14).[^sok-recovery] Aussagen zu Anteilen echter Datenverluste sind hier nicht belegt.

Rechtlich stuft der EDSA den Verlust des Entschlüsselungsschlüssels bei sicher verschlüsselten Daten als Verfügbarkeitsverstoß ein, wenn der Zugriff nicht aus einer Sicherung wiederherstellbar ist. Ob das auch gilt, wenn der Nutzer den Schlüssel bewusst allein hält, sagt die Leitlinie nicht.[^edpb-9-2022]

## Worauf es ankommt

- Wie viel Verlauf verliert ein Nutzer im schlimmsten Fall, und wie klar sagt ihm die Oberfläche das vor dem Einschalten?
- Gibt es einen Weg zurück ins Konto, der nicht den Verlauf, aber die Zugehörigkeit rettet?
- Hat das Konto eine E-Mail-Adresse, an die ein Bestätigungscode gehen kann? Wenn nicht: Wie lange wartet der rechtmäßige Nutzer, und wie lange ein Angreifer mit einer gestohlenen Sitzung?
- Wer darf den Neuanfang anstoßen, und sieht der Besitzer es rechtzeitig?
- Gibt es für den Betrieb eine rechtliche Pflicht, bei Schlüsselverlust eine Sicherung bereitzuhalten?

## Empfehlung

**Empfohlen:** Wiederherstellungswörter (Option 1), „mit leerem Verlauf weitermachen“ (Option 4) mit den Absicherungen oben, und der Hinweis auf ein noch entsperrtes Gerät bei „Passwort vergessen?“ (Option 5). Ein Generalschlüssel beim Betreiber ist im Entwurf ausdrücklich nicht vorgesehen. Einen Versuchszähler in Spezialhardware empfiehlt der Entwurf nicht.

Begründung: Der Tresor soll gespeicherte Daten vor dem Betreiber schützen (Grenzen in [Grenzen je Schutzstufe](../reference/limits.md)); jede Hintertür hebt das auf. Die Option mit Hardware-Zähler braucht Dienste oder Geräte, die eigenen Betrieb oder Vertrauen in einen Anbieter verlangen. Ein Konto, das nur mit leerem Verlauf weiterläuft, bleibt nutzbar, und das verlorene Geheimnis kostet den Verlauf, nicht das Konto.

Wähle stattdessen Option 3, wenn du ohnehin ein HSM-gestütztes Verfahren betreibst oder einem Anbieter dafür vertraust und kurze Geheimnisse wie eine PIN zulassen willst. Wähle stattdessen Option 2 nur, wenn du keinen Tresor versprichst, sondern den Betreiber als Helfer bei Verlust ausdrücklich zulässt.

## Stand

**Empfohlen:**

- Option 1, 4 und der Hinweis auf Option 5; kein Generalschlüssel. Die Wortzahl der Wiederherstellung ist gesondert bewertet (siehe [Wie viele Wiederherstellungswörter?](recovery-word-count.md)).

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Daten in einem zweiten Dienst“.

**Ungeprüft oder offen:**

- Die Wartezeit von einem Tag und die Frist von sieben Tagen sind begründete Empfehlungen ohne Messung.
- Konten mit E-Mail, deren Postfach nicht mehr erreichbar ist, haben keinen Weg zum Neuanfang; die Wartezeit gilt bewusst nur für Konten ohne E-Mail.
- Welche rechtlichen Folgen das Löschen des Verlaufs durch den Nutzer hat, ist ungeprüft.
- Wie sich der Zustand „Tresor an oder aus“ zwischen Anwendung und KI-Dienst nach einer Wiederherstellung der Datenbank abgleicht, ist offen; solche Konten bleiben blockiert, ein Weg zum Abgleich ist nicht festgelegt.

[^proton-data-recovery]: Proton, Data recovery and end-to-end encryption, https://proton.me/blog/data-recovery-end-to-end-encryption
[^apple-adp]: Apple Support, Advanced Data Protection for iCloud, https://support.apple.com/en-us/102651
[^whatsapp-backups]: Meta Engineering, Security of WhatsApp end-to-end encrypted backups, https://engineering.fb.com/2021/09/10/security/whatsapp-e2ee-backups/
[^signal-svr]: Signal, Secure Value Recovery, https://signal.org/blog/secure-value-recovery/
[^onepassword-secret-key]: 1Password Support, About your Secret Key, https://support.1password.com/secret-key-security/
[^nextcloud-encryption]: Nextcloud Admin Manual, Encryption configuration, https://docs.nextcloud.com/server/latest/admin_manual/configuration_files/encryption_configuration.html
[^bitwarden-whitepaper]: Bitwarden Security White Paper, https://bitwarden.com/help/bitwarden-security-white-paper/
[^sok-recovery]: SoK, Web Authentication and Recovery in the Age of End-to-End Encryption, https://www.petsymposium.org/popets/2025/popets-2025-0113.php
[^edpb-9-2022]: EDPB Guidelines 9/2022 on personal data breach notification (Version 2.0), https://www.edpb.europa.eu/system/files/2023-04/edpb_guidelines_202209_personal_data_breach_notification_v2.0_en.pdf
