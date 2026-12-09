---
id: concept:vault-key
type: concept
title: "Ein Tresorschlüssel, drei Umschläge"
description: "Der Browser erzeugt einen zufälligen Tresorschlüssel und verpackt ihn je Weg einmal: mit Passwort, mit Passkey und mit Wiederherstellungswörtern."
tags: [grundsatz, tresor, schluessel]
relations:
  - predicate: uses
    target: concept:protection-levels
  - predicate: uses
    target: concept:key-service
  - predicate: decided_in
    target: decision:unlock-secret
  - predicate: decided_in
    target: decision:recovery-word-count
  - predicate: decided_in
    target: decision:forgotten-secret
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-09T13:33:19+01:00 }
sources:
  - id: nist-800-63b
    resource: https://pages.nist.gov/800-63-4/sp800-63b.html
    title: "NIST SP 800-63B-4, Authentication and Authenticator Management"
  - id: bitwarden-whitepaper
    resource: https://bitwarden.com/help/bitwarden-security-white-paper/
    title: "Bitwarden Security White Paper"
  - id: bitwarden-passkeys
    resource: https://bitwarden.com/help/login-with-passkeys/
    title: "Bitwarden, Log in and unlock with passkeys"
  - id: proton-recovery
    resource: https://proton.me/blog/data-recovery-end-to-end-encryption
    title: "Proton, Data recovery and end-to-end encryption"
  - id: owasp-password
    resource: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
    title: "OWASP Password Storage Cheat Sheet"
  - id: rfc9106
    resource: https://www.rfc-editor.org/rfc/rfc9106.html
    title: "RFC 9106, Argon2"
  - id: mdn-prf
    resource: https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API/WebAuthn_extensions
    title: "MDN, WebAuthn extensions (prf)"
  - id: corbado-prf
    resource: https://www.corbado.com/blog/passkeys-prf-webauthn
    title: "Corbado, Passkeys PRF WebAuthn"
  - id: corbado-l3
    resource: https://www.corbado.com/blog/webauthn-l3-credential-manager-support
    title: "Corbado, WebAuthn L3 credential manager support"
  - id: chromium-prf
    resource: https://chromium.googlesource.com/chromium/src/+/7fe5155fed538b1d2317c516ddc633ee7fa206ef
    title: "Chromium Commit, iCloud Keychain PRF (21.09.2024)"
  - id: caniuse-prf
    resource: https://caniuse.com/mdn-api_credentialscontainer_get_publickey_option_extensions_prf
    title: "Can I use, WebAuthn get() prf extension"
  - id: openbao-transit-api
    resource: https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/secret/transit.mdx
    title: "OpenBao, Transit API (derived, context)"
  - id: apple-escrow
    resource: https://support.apple.com/guide/security/escrow-security-for-icloud-keychain-sec3e341e75d/web
    title: "Apple Platform Security, Escrow security for iCloud Keychain"
  - id: whatsapp-backups
    resource: https://engineering.fb.com/2021/09/10/security/whatsapp-e2ee-backups/
    title: "Meta Engineering, Security of WhatsApp end-to-end encrypted backups"
  - id: whatsapp-whitepaper
    resource: https://www.whatsapp.com/security/WhatsApp_Security_Encrypted_Backups_Whitepaper.pdf
    title: "WhatsApp, Security of End-To-End Encrypted Backups (Whitepaper)"
  - id: rfc9807
    resource: https://www.rfc-editor.org/rfc/rfc9807
    title: "RFC 9807, The OPAQUE Augmented Password-Authenticated Key Exchange (aPAKE) Protocol"
---

# Ein Tresorschlüssel, drei Umschläge

## Worum es geht

Im [Tresor](../glossary/vault.md) öffnet den [Nutzerschlüssel](../glossary/user-key.md) nur, wer den [Anfrage-Schlüssel](../glossary/request-key.md) R vom Gerät des Nutzers hat (Grenzen: [Grenzen je Schutzstufe](../reference/limits.md)). Dafür erzeugt der Browser einen zufälligen [Tresorschlüssel](../glossary/vault-key.md) (im Entwurf 32 Byte). Er liegt je Weg einmal verpackt beim Konto, in einem [Umschlag](../glossary/envelope.md): einer mit dem Passwort, einer mit dem [Passkey](../glossary/passkey.md), einer mit den [Wiederherstellungswörtern](../glossary/recovery-words.md). Ein weiterer Weg ist nur ein weiterer Umschlag.

Das Muster ist das der Passwortmanager: Aus einem Geheimnis des Nutzers wird ein Schlüssel abgeleitet, der einen zufälligen Konto-Schlüssel verpackt, und der Betreiber speichert nur verpackte Schlüssel.[^bitwarden-whitepaper] Der Vorteil des zufälligen Schlüssels: Wege lassen sich ändern, ohne die Inhalte anzufassen. Bitwarden zum Beispiel braucht bei einem Passwortwechsel nur das neue Verpacken des Konto-Schlüssels.[^bitwarden-whitepaper]

Aus dem Tresorschlüssel leitet der Browser beim Entsperren einmal den [Anfrage-Schlüssel](../glossary/request-key.md) R ab; R und die daraus abgeleiteten Teilschlüssel öffnen auf dem Server die Verpackungen: den Nutzerschlüssel in der Anwendung, den privaten Teil des [Briefkastens](../glossary/mailbox.md) (siehe [Briefkasten für spätere Ergebnisse](mailbox.md)) und, als [Teilschlüssel](../glossary/sub-key.md), den Nutzerschlüssel des KI-Dienstes (siehe [Schlüssel nur während einer Anfrage oder eines Laufs](key-per-request.md)). Den Tresorschlüssel selbst bekommen nur die [Steuer-Abläufe](../glossary/control-flow.md). Das Geheimnis selbst (Passwort, Passkey-Wert, Wörter) verlässt den Browser nie. Der Server soll die Umschläge nur als Bytes sehen.

## Wie es funktioniert

**Passwort.** Im Browser wird das Passwort per [Schlüsselableitung](../glossary/key-derivation.md) (Argon2id) zum Schlüssel des Umschlags. Jeder Umschlag trägt ein eigenes Zufallssalz (Salz je Umschlag), das im Umschlag gespeichert ist; RFC 9106 sieht ein Salz je Wert vor.[^rfc9106] OWASP nennt als Mindestwerte für Argon2id gleichwertige Kombinationen, zum Beispiel 19 MiB Speicher mit 2 Durchläufen oder 46 MiB mit 1 Durchlauf, jeweils Parallelität 1.[^owasp-password] RFC 9106 empfiehlt als Standardwahl 2 GiB Speicher, die speicherarme Variante 64 MiB mit 3 Durchläufen; die Standardwahl mit 2 GiB ist für Browser vermutlich zu groß (eigene Einschätzung); ob 64 MiB auf Handys tragbar ist, ist nicht gemessen.[^rfc9106] Der Entwurf legt fest: nie unter 19 MiB und 2 Durchläufen. Beim Anlegen misst der Browser und nimmt bis zu 64 MiB und so viele Durchläufe, dass sich das Öffnen auf diesem Gerät kurz anfühlt (Startwert für den Speicher; die Dauer ist eine Regel, keine Zahl). Die Werte stehen im Umschlag. Weil der Umschlag vom Server kommt, prüft der Browser die Werte vor dem Rechnen gegen eine Untergrenze und eine Obergrenze; ein manipulierter Umschlag soll weder das Raten billiger machen noch den Browser mit riesigen Werten lahmlegen. Regeln für das Passwort: Pflicht sind mindestens 8 Zeichen, empfohlen sind 15; die 15 nennt NIST für ein Passwort als alleinigen Faktor, die 8 bei Mehrfaktor-Nutzung.[^nist-800-63b] Eigene Folgerung: Gegen jemanden, der Umschläge hat, ist das Passwort der alleinige Faktor; verlangt wird aber nur, was man von jedem Nutzer verlangen kann. Eigene Lesart: Die NIST-Werte gelten für einen Prüfer mit Ratenbegrenzung; für Offline-Raten nennt NIST kein Längenmaß,[^nist-800-63b] dort trägt die Ableitung mit Argon2id den Schutz.[^rfc9106] Keine Zeichenregeln, die Oberfläche rät zu einem Satz; ist das Passwort kürzer als 15 Zeichen oder steht es auf einer Liste bekannter oder einfacher Passwörter (Liste im Paket, ohne fremden Dienst), weist die Anwendung deutlich darauf hin, dass es leichter zu erraten ist, und der Nutzer kann es trotzdem behalten. Das ist eine eigene Abwägung und weicht von NIST ab: NIST verlangt bei einem Treffer auf der Sperrliste ein anderes Passwort, und 8 Zeichen nennt NIST nur bei Mehrfaktor-Nutzung.[^nist-800-63b] Zum Vergleich: Bitwarden nennt für neue Konten ab November 2026 Argon2id mit 6 Iterationen und 32 MiB.[^bitwarden-whitepaper]

**Eingabe normalisieren.** Vor der Ableitung wird die Eingabe vereinheitlicht, damit dasselbe Geheimnis auf jedem Gerät denselben Schlüssel ergibt: Unicode-Normalform NFC; bei den Wörtern zusätzlich Leerraum am Rand entfernen und alles klein schreiben. Das Benutzen eines Geheimnisses dreht den Tresorschlüssel nicht; nach einem Verdacht gegen ein Geheimnis folgt „Alle anderen Geräte sperren“ ([Sperren nur auf dem Gerät](device-lock.md)), das einen neuen Tresorschlüssel erzeugt.

**Passkey.** Die WebAuthn-Erweiterung PRF liefert je Passkey und Eingabewert („Salz“) einen stabilen Zufallswert, der als Schlüsselmaterial dient.[^mdn-prf] Der Entwurf verlangt dabei `userVerification: "required"`, also Freigabe per Fingerabdruck, Gesicht oder PIN: Ohne diese Pflicht kann ein Passkey je nach Prüfung verschiedene Werte liefern, und ein wechselnder Wert hieße Datenverlust (eigene Folgerung aus der Funktionsweise von PRF, nicht gesondert belegt). Der Wert geht nicht unmittelbar als Schlüssel in den Umschlag, sondern durch HKDF mit einer festen Zweckangabe. Der Wert gehört zu genau einem Passkey, jeder weitere Passkey braucht eine eigene Verpackung (eigene Folgerung aus der Funktionsweise, nicht zitiert). Der Passkey ist deshalb nie der einzige Weg. Nach dem Anlegen folgt immer eine Anmeldung zur Probe. Der Gerätestand ist uneinheitlich: Nach Angaben eines Drittanbieters (ein Anbieter-Blog mit Eigeninteresse) liefern Apple Passwords und der Google Passwortmanager PRF-Werte, ebenso Windows 11 mit dem Update vom Februar 2026; beim Microsoft Password Manager scheitert die Anmeldung, Dashlane und NordPass liefern Drittseiten keinen Wert.[^corbado-l3] Ein Chromium-Commit hält fest, dass iCloud Keychain PRF ab macOS 15 und iOS 18 unterstützt.[^chromium-prf] Derselbe Drittanbieter nennt für iOS 18.0 bis 18.3 einen Fehler, bei dem die geräteübergreifende Anmeldung zu Datenverlust führen konnte (behoben ab 18.4).[^corbado-prf] Die Kompatibilitätstabelle von caniuse führt dagegen Safari weiter als nicht unterstützt; das widerspricht den Berichten und ist nicht aufgeklärt.[^caniuse-prf] Die Angaben der Drittanbieter sind Berichte, keine Herstellerdokumentation von Apple. Ob der PRF-Wert eines synchronisierten Passkeys zwischen Geräten stabil bleibt, ist in keiner gesichteten Quelle belegt. Auch Bitwarden nutzt PRF nur in Chromium-Erweiterungen und in der Web-App; Passkeys ohne PRF melden dort nur an.[^bitwarden-passkeys]

**Wiederherstellungswörter.** Sie sind der dritte Umschlag und die Rückfallebene bei vergessenem Geheimnis. Sie werden beim Anlegen erzeugt, ein Pflicht-Häkchen und eine Probe bestätigen, dass der Nutzer sie gesichert hat, und sie werden beim Benutzen verbraucht und durch neue ersetzt. Ihre Ableitung nutzt feste Argon2id-Werte (Startwerte 64 MiB, 3 Durchläufe), nicht je Gerät gemessene, damit jedes Gerät den Umschlag öffnen kann; die 3 Durchläufe gelten nur hierfür, das Passwort misst je Gerät. Der Server liefert den Umschlag der Wörter nur im Wiederherstellungsweg aus, nicht bei jedem Entsperren. Der Grund: Wäre er jederzeit abrufbar, könnte jemand mit einer Sitzung des Kontos gerade diesen schwächsten Umschlag beiläufig holen und offline angreifen. Wer eine Sitzung hat, bekommt den Umschlag auch über den Wiederherstellungsweg nur gegen einen Nachweis und probiert deshalb nicht offline, sondern gegen den Zähler des Servers (siehe „Umschlag nur gegen Nachweis“); die Beschränkung auf den Wiederherstellungsweg verhindert das beiläufige Abrufen. Wie viele Wörter es sind, steht in [Wie viele Wiederherstellungswörter?](../decisions/recovery-word-count.md), was bei vergessenem Geheimnis passiert, in [Was passiert bei vergessenem Geheimnis?](../decisions/forgotten-secret.md), die Wahl der Wege in [Passwort, Passkey oder beides?](../decisions/unlock-secret.md).

**Wege ändern, nur mit gültigem Schlüssel.** Mit entsperrtem Gerät lassen sich Passwort ändern, Passkey hinzufügen oder entfernen und ein neuer Code erzeugen. Das ist ein Steuer-Ablauf („Umschläge ändern“) und bekommt den Tresorschlüssel selbst. Der Server nimmt neue Umschläge im eingeschalteten Zustand nur an, wenn der Tresorschlüssel mitkommt; sonst könnte jemand mit einer gestohlenen Sitzung den Nutzer aussperren. Wer das entsperrte Gerät hat, kann diese Wege trotzdem ändern und den Besitzer so aussperren; das ist eine ehrliche Grenze ([Sperren nur auf dem Gerät](device-lock.md)). Mindestens ein Weg neben dem Code bleibt immer bestehen. Jeder Umschlag trägt eine Versionsnummer, damit zwei Tabs oder Geräte sich nicht überschreiben. Nach dem Anlegen eines neuen Weges folgt ein Probe-Entsperren, bevor der Weg gilt.

**Umschläge ruhend über den Schlüsseldienst verschlüsselt.** Die Umschläge liegen auf dem Server zusätzlich vom [Schlüsseldienst](../glossary/key-service.md) verschlüsselt. Dafür hat der Dienst einen eigenen Schlüssel nur für Tresor-Umschläge, abgeleitet mit einem `context` aus Umgebung, Anwendung, Zweck und Konto.[^openbao-transit-api] Der Dienst erzwingt diese Bindung: Ein Umschlag lässt sich nicht in ein anderes Konto und nicht an eine andere Stelle des Entwurfs verschieben, etwa als Nutzerschlüssel-Verpackung oder als [Rückruf-Umschlag](../glossary/callback-envelope.md). Ein Abzug der Datenbank allein erlaubt damit kein Durchprobieren von Passwort oder Wörtern. Das Durchprobieren bleibt möglich für jemanden mit Datenbank und Schlüsseldienst zusammen; eine Sitzung des Kontos allein genügt nicht, weil der Server den Umschlag nur gegen einen Nachweis herausgibt (nächster Absatz). Kosten: Jedes Entsperren braucht einen Aufruf des Schlüsseldienstes.

**Umschlag nur gegen Nachweis.** Apple und WhatsApp geben einen verpackten Schlüssel erst nach einem Passwortnachweis heraus und zählen die Versuche, in Hardware: Bei Apple erlaubt der Escrow-Dienst nach eigenen Angaben nur eine begrenzte Zahl von Versuchen, danach vernichtet das Hardware-Sicherheitsmodul den Datensatz, und der Code selbst wird nicht an Apple gesendet;[^apple-escrow] bei WhatsApp erzwingt ein Tresor aus Hardware-Sicherheitsmodulen nach Angaben von Meta die Versuchsgrenze und gibt den Schlüssel erst nach geprüftem Passwort frei.[^whatsapp-backups] Der Entwurf nimmt das Muster ohne Spezialhardware auf. Das ist eine eigene Folgerung, nicht erprobt.

- **Zwei Werte statt einem:** Beim Setzen eines Weges leitet der Browser aus dem Ergebnis der [Schlüsselableitung](../glossary/key-derivation.md) per HKDF zwei getrennte Werte ab: den Schlüssel des Umschlags, der im Browser bleibt, und den [Nachweiswert](../glossary/proof-value.md), der an den Server geht. Aus dem Nachweiswert lässt sich der Schlüssel des Umschlags nicht berechnen.
- **Was der Server speichert:** einen Hash des Nachweiswerts zusammen mit dem Umschlag, also ebenfalls ruhend über den Schlüsseldienst verschlüsselt. Ein Abzug der Datenbank allein erlaubt damit weiter kein Durchprobieren.
- **Entsperren auf einem Gerät ohne Schlüssel:** Der Browser holt erst Salz und Parameter (nicht geheim; er prüft sie wie bisher gegen Unter- und Obergrenze), rechnet die Ableitung, schickt den Nachweiswert und bekommt den Umschlag nur bei einem Treffer.
- **Zähler:** Der Server zählt Fehlversuche je Konto und Weg und verzögert zunehmend bis zu einer Obergrenze. Er sperrt nie endgültig, denn eine endgültige Sperre wäre ein Weg, fremde Konten unbrauchbar zu machen. Ein Treffer setzt den Zähler zurück. Viele Fehlversuche lösen eine Meldung ([Sicherheitsereignis](../glossary/security-event.md)) aus. Schwellen und Zeiten stehen hier ohne Zahl, weil ihre Kenntnis dem Angreifer beim Ausweichen hilft.
- **Geräte mit Schlüssel:** Geräte, die den Tresorschlüssel schon haben, brauchen den Umschlag nicht und sind von der Verzögerung nicht betroffen.
- **Welche Wege:** Passwort und Wiederherstellungswörter. Beim Passkey ist der Wert aus der PRF-Erweiterung ohnehin nicht zu raten; der Nachweis läuft der Einheitlichkeit halber gleich.
- **Meldung an den Nutzer:** Gelingt der Nachweis von einem Gerät ohne Schlüssel, bekommen die anderen Geräte eine inhaltsfreie Mitteilung ([Sperren nur auf dem Gerät](device-lock.md)).
- **Grenzen:** Wer Datenbank und Schlüsseldienst zusammen hat, entpackt Umschlag und Hash und probiert offline; dagegen hilft nur Hardware (der Versuchszähler in Spezialhardware steht in [Was passiert bei vergessenem Geheimnis?](../decisions/forgotten-secret.md)) oder ein starkes Geheimnis. Eine geänderte Anwendung kann den Nachweiswert mitschneiden, gewinnt damit aber nur den Umschlag, den sie ohnehin hat. Der Zähler liegt in der Datenbank; wer dort schreiben kann, setzt ihn zurück.
- **Stärkerer Weg:** Ein Verfahren wie OPAQUE, bei dem der Server auch den Nachweiswert nie sieht, ist der stärkere bekannte Weg; es ist als Protokoll standardisiert und verbirgt das Passwort nach seiner Beschreibung vor dem Server.[^rfc9807] WhatsApp nutzt es nach eigenen Angaben im Whitepaper (hier nicht nachgeprüft, die PDF ließ sich nicht auslesen).[^whatsapp-whitepaper]

**Einschalten erzeugt einen neuen Nutzerschlüssel.** Wer den Tresor einschaltet, bekommt einen neuen Tresorschlüssel (und damit ein neues R und einen neuen Prüfschlüssel der [Zustandsmarke](../glossary/state-mark.md)) und in beiden Diensten einen neuen Nutzerschlüssel, und der Bestand wird neu verschlüsselt (wiederaufnehmbar, Neues sofort unter dem neuen Schlüssel, Altes Stück für Stück; Dateien mit neuen Dateischlüsseln, siehe [Briefkasten für spätere Ergebnisse](mailbox.md)). Das Einschalten schreibt die Verpackung im selben Schritt wie den Zustand „wird eingeschaltet“, damit die Verpackung den Zustand beweist. Ob noch etwas offen ist, ergibt sich aus den Zeilen selbst (Art und Schlüsselversion je Wert), nicht aus einem Merker, den jemand in der Datenbank setzen könnte. Der alte Schlüssel wird erst gelöscht, wenn keine Zeile mehr damit verschlüsselt ist. Grund: Nur umzupacken reicht nicht, weil Sicherungen den alten Nutzerschlüssel in der Verpackung des Schlüsseldienstes enthalten und alles Neue öffnen würden. Wie lange das gilt, hängt an der Aufbewahrung der Sicherungen; empfohlen wird eine Dauer von einigen Wochen, weil das reicht, um einen spät bemerkten Fehler zurückzurollen, ohne gelöschte Daten lange zu halten (eigene Einschätzung). Was vor dem Einschalten geschrieben wurde, bleibt in diesen Sicherungen in alter Form; die Oberfläche sagt das. „Schlüssel erneuern“ läuft wie das Einschalten, mit dem Nutzer als Voraussetzung ([Schlüssel je Nutzer und Umschläge](per-user-keys.md)). Ausschalten geht nur mit Schlüssel, in umgekehrter Reihenfolge, und lässt sich nach dem Beginn nur zu Ende führen; noch nicht übernommene versiegelte Dateien laufen dabei zuerst durch die Prüfung des Briefkastens.

## Was es nicht leistet

- Ein verlorenes Geheimnis ohne Wörter bedeutet verlorene Daten: Das Konto bleibt nutzbar, der Verlauf ist leer. Das ist das größte Risiko für Nutzer. Proton beschreibt dasselbe Verhalten: Ein Zurücksetzen des Passworts ohne Wiederherstellungsweg erzeugt neue Schlüssel und macht alte Daten unlesbar.[^proton-recovery]
- Ein schwaches Passwort bleibt schwach; der Schutz ist so stark wie das Geheimnis. Pflicht sind nur 8 Zeichen.
- Ein Tresor schützt gespeicherte Daten, nicht vor einer geänderten Anwendung, nicht vor dem [Rückruf-Umschlag](../glossary/callback-envelope.md) beim Betreiber mit Schlüsseldienst und Datenbank und nicht vor Schadcode in der Seite, der den Schlüssel benutzen kann (siehe [Grenzen je Schutzstufe](../reference/limits.md)).
- Wer Datenbank und Schlüsseldienst zusammen hat, kann die Umschläge offline durchprobieren, auch mit dem Hash des Nachweiswerts; dagegen hilft nur die Stärke der Geheimnisse und der Ableitung oder Hardware.

Weiter mit [Schlüssel nur während einer Anfrage oder eines Laufs](key-per-request.md).

## Stand

**Empfohlen:**

- Zufälliger Tresorschlüssel mit drei Umschlägen; Passwort-Mindestwerte, Passwortregeln und feste Parameter für die Wörter; Zufallssalz je Umschlag, geprüfte Obergrenzen der Parameter, normalisierte Eingabe; Passkey nur mit Pflicht zur Freigabe und HKDF; Wörter-Umschlag nur im Wiederherstellungsweg; Wege nur mit gültigem Schlüssel änderbar; Umschläge ruhend über den Schlüsseldienst verschlüsselt und an Konto und Zweck gebunden; Umschlag nur gegen Nachweis mit Zähler je Konto und Weg; Probe nach jedem neuen Weg; Einschalten mit neuem Nutzerschlüssel.
- Die Zahlen oben (64 MiB, 3 Durchläufe, 15 Zeichen empfohlen) sind begründete Empfehlungen; die Dauer des Öffnens ist eine Regel („soll sich kurz anfühlen“).

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Speicher auf dem Gerät“ (dazu [Sperren nur auf dem Gerät](device-lock.md)).

**Ungeprüft oder offen:**

- Argon2id im Browser auf Mittelklasse-Handys ist nicht gemessen (Ziel für die Wörter: etwas länger als beim Passwort, aber noch erträglich); welche Bibliothek, ist offen.
- Passkey mit PRF auf echten Geräten (iPhone mit Safari und iCloud, Android mit Chrome, Windows 11) ist ungetestet, ebenso das Anlegen auf einem und Öffnen auf einem zweiten Gerät.
- Miss vor dem Einsatz, ob der Bestand nach dem Einschalten des Tresors in wenigen Anfragen neu verschlüsselt ist; das ist eine Annahme und nicht gemessen.
- Aus der Doku des Schlüsseldienstes übernommen, nicht ausprobiert: abgeleitete Schlüssel mit `context`.
- Die Annahmen über die Rate eines Angreifers beim Durchprobieren stehen in der Entscheidung zu den Wörtern.
- Der Nachweis mit Zähler ist nicht erprobt: Wie die Verzögerung zwischen schnellem Tippfehler und Dauerbeschuss unterscheidet, wie die Meldung bei vielen Fehlversuchen eingestellt wird und ob Nutzer die Mitteilung auf anderen Geräten beachten, ist nicht gemessen. Der Hash des Nachweiswerts und die Parameter vorab sind Skizzen.

[^nist-800-63b]: NIST SP 800-63B-4, Authentication and Authenticator Management, https://pages.nist.gov/800-63-4/sp800-63b.html
[^bitwarden-whitepaper]: Bitwarden Security White Paper, https://bitwarden.com/help/bitwarden-security-white-paper/
[^bitwarden-passkeys]: Bitwarden, Log in and unlock with passkeys, https://bitwarden.com/help/login-with-passkeys/
[^proton-recovery]: Proton, Data recovery and end-to-end encryption, https://proton.me/blog/data-recovery-end-to-end-encryption
[^owasp-password]: OWASP Password Storage Cheat Sheet, https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
[^rfc9106]: RFC 9106, Argon2, https://www.rfc-editor.org/rfc/rfc9106.html
[^mdn-prf]: MDN, WebAuthn extensions (prf), https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API/WebAuthn_extensions
[^corbado-prf]: Corbado, Passkeys PRF WebAuthn, https://www.corbado.com/blog/passkeys-prf-webauthn
[^corbado-l3]: Corbado, WebAuthn L3 credential manager support, https://www.corbado.com/blog/webauthn-l3-credential-manager-support
[^chromium-prf]: Chromium Commit, iCloud Keychain PRF (21.09.2024), https://chromium.googlesource.com/chromium/src/+/7fe5155fed538b1d2317c516ddc633ee7fa206ef
[^caniuse-prf]: Can I use, WebAuthn get() prf extension, https://caniuse.com/mdn-api_credentialscontainer_get_publickey_option_extensions_prf
[^openbao-transit-api]: OpenBao, Transit API, https://raw.githubusercontent.com/openbao/openbao/main/website/content/docs/api/secret/transit.mdx
[^apple-escrow]: Apple Platform Security, Escrow security for iCloud Keychain, https://support.apple.com/guide/security/escrow-security-for-icloud-keychain-sec3e341e75d/web
[^whatsapp-backups]: Meta Engineering, Security of WhatsApp end-to-end encrypted backups, https://engineering.fb.com/2021/09/10/security/whatsapp-e2ee-backups/
[^whatsapp-whitepaper]: WhatsApp, Security of End-To-End Encrypted Backups (Whitepaper), https://www.whatsapp.com/security/WhatsApp_Security_Encrypted_Backups_Whitepaper.pdf
[^rfc9807]: RFC 9807, The OPAQUE Augmented Password-Authenticated Key Exchange (aPAKE) Protocol, https://www.rfc-editor.org/rfc/rfc9807
