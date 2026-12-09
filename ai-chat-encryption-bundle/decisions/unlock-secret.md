---
id: decision:unlock-secret
type: decision
title: "Passwort, Passkey oder beides?"
description: "Welches Geheimnis den Tresorschlüssel öffnet: ein Passwort, ein Passkey oder beide Wege nebeneinander, mit Regeln für Passwort und Ableitung."
tags: [entscheidung, passwort, passkey]
relations:
  - predicate: constrains
    target: concept:vault-key
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T14:18:51+01:00 }
sources:
  - id: owasp-password
    resource: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
    title: OWASP Password Storage Cheat Sheet
  - id: rfc9106
    resource: https://www.rfc-editor.org/rfc/rfc9106.html
    title: RFC 9106, Argon2
  - id: nist-800-63b
    resource: https://pages.nist.gov/800-63-4/sp800-63b.html
    title: NIST SP 800-63B-4, Authentication and Authenticator Management
  - id: mdn-prf
    resource: https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API/WebAuthn_extensions
    title: MDN, WebAuthn extensions (prf)
  - id: caniuse-prf
    resource: https://caniuse.com/mdn-api_credentialscontainer_get_publickey_option_extensions_prf
    title: Can I use, WebAuthn get() prf extension
  - id: chromium-icloud
    resource: https://chromium.googlesource.com/chromium/src/+/7fe5155fed538b1d2317c516ddc633ee7fa206ef
    title: Chromium Commit, iCloud Keychain PRF (21.09.2024)
  - id: corbado-l3
    resource: https://www.corbado.com/blog/webauthn-l3-credential-manager-support
    title: Corbado, WebAuthn L3 credential manager support
  - id: corbado-prf
    resource: https://www.corbado.com/blog/passkeys-prf-webauthn
    title: Corbado, Passkeys PRF WebAuthn
  - id: apple-forum-prf
    resource: https://developer.apple.com/forums/thread/774112
    title: Apple Developer Forums, PRF Extension Not Supported in Safari's Cross-Device WebAuthn Flow
  - id: bitwarden-passkeys
    resource: https://bitwarden.com/help/login-with-passkeys/
    title: Bitwarden, Log in and unlock with passkeys
---

# Passwort, Passkey oder beides?

## Kontext

Im [Tresor](../glossary/vault.md) öffnet ein Geheimnis des Nutzers den [Tresorschlüssel](../glossary/vault-key.md). Der Schlüssel selbst ist zufällig und liegt in mehreren [Umschlägen](../glossary/envelope.md) beim Konto, je Weg einer; das Konzept steht in [Ein Tresorschlüssel, drei Umschläge](../concepts/vault-key.md). Die Frage hier: Welche Geheimnisse bieten wir an, um einen Umschlag zu öffnen, und welcher Weg steht vorn?

Ein [Passkey](../glossary/passkey.md) ist ein Anmeldeschlüssel auf dem Gerät, der per Fingerabdruck, Gesicht oder PIN freigegeben wird. Über die Erweiterung PRF der Web-Anmeldung (WebAuthn) liefert er außerdem einen stabilen Zufallswert, der als Schlüsselmaterial für einen Umschlag dienen kann. Ein Passwort wird im Browser per [Schlüsselableitung](../glossary/key-derivation.md) zu einem Umschlag-Schlüssel; das Geheimnis selbst verlässt den Browser nie.

## Optionen

1. **Nur Passwort.**
   - **Vorteile:** kleinster Bau; auf einem neuen Gerät und nach Sperren oder Abmelden kann ein gemerktes Passwort nicht jeder benutzen, der das Handy entsperrt.
   - **Nachteile:** Der Schutz ist so stark wie das Passwort; ein Passwort, das selten getippt wird, wird vergessen (Annahme des Entwurfs).
   - **Kostet an Funktion:** Rechenzeit der Ableitung im Browser, auf schwachen Handys spürbar.
2. **Nur Passkey.**
   - **Vorteile:** bequem, nichts zu merken oder zu tippen.
   - **Nachteile:** Der PRF-Wert gehört zu genau einem Passkey, jeder weitere Passkey braucht einen eigenen Umschlag; geht der einzige verloren, ist ohne zweiten Weg der Tresor verloren. Wer das Handy entsperren kann, öffnet den Tresor. Nicht jedes Gerät und jeder Passwortmanager liefert den PRF-Wert.
   - **Kostet an Funktion:** Geräte, die den Wert nicht liefern, sind ausgesperrt.
3. **Beides, Passwort bevorzugt.** Der Dialog zeigt beide Wege, das Passwort steht vorn und ist vorausgewählt.
   - **Vorteile:** Das Passwort deckt Geräte ohne PRF ab, der Passkey bietet Bequemlichkeit; ein weiterer Weg ist nur ein weiterer Umschlag.
   - **Nachteile:** zwei Wege bedeuten mehr Bau und mehr Tests, auch für die Wiederherstellung.
   - **Kostet an Funktion:** den Passkey-Teil als eigenen, abtrennbaren Baustein.

### Regeln für das Passwort

Pflicht ist nur eine Mindestlänge; Zeichenregeln gibt es keine. Steht das Passwort auf einer Liste bekannter oder einfacher Passwörter oder ist es kürzer als empfohlen, gibt es einen Hinweis, keine Ablehnung. Das Passwort ist der schwächste Teil, sobald jemand Umschläge bekommt (siehe [Wie viele Wiederherstellungswörter?](recovery-word-count.md)). Die Parameter der Ableitung bestimmen, wie teuer jedes Raten ist.

## Was andere tun

NIST verlangt für ein Passwort als alleinigen Faktor mindestens 15 Zeichen, bei reiner Mehrfaktor-Nutzung 8, dazu eine Sperrliste, bei deren Treffer ein anderes Passwort verlangt wird, und keine Kompositionsregeln.[^nist-800-63b] Für gespeicherte Passwörter verlangt NIST Salz und ein Passwort-Hashverfahren, setzt aber kein Längenmaß gegen Offline-Raten. Eigene Lesart: Die Werte gelten für einen Prüfer mit Ratenbegrenzung.

OWASP nennt als Mindestwerte für Argon2id gleichwertige Kombinationen, etwa 46 MiB mit einem Durchlauf oder 19 MiB mit zwei, jeweils Parallelität 1.[^owasp-password] RFC 9106 empfiehlt als Standardwahl 2 GiB mit einem Durchlauf und als speicherarme Variante 64 MiB mit drei Durchläufen.[^rfc9106] Ob diese Werte auf Browsern mit WebAssembly auf Mittelklasse-Handys tragbar sind, ist nicht belegt.

Bitwarden nutzt PRF nur in Chromium-basierten Erweiterungen und der Web-App; Passkeys ohne PRF melden nur an, das Master-Passwort entschlüsselt weiter.[^bitwarden-passkeys]

Der Stand der PRF-Unterstützung ist widersprüchlich. MDN beschreibt die Erweiterung und ihre Pflichten für Clients.[^mdn-prf] Can I use führt Chrome und Edge ab 116 und Firefox ab 139, aber Safari als nicht unterstützt;[^caniuse-prf] ein Chromium-Commit hält fest, dass iCloud-Schlüsselbund PRF ab macOS 15 und iOS 18 unterstützt;[^chromium-icloud] Corbado führt Apple Passwords und den Passwortmanager von Google mit PRF, nennt Lücken bei Microsoft Password Manager, Dashlane und NordPass und sieht Windows Hello erst ab einem Update vom Februar 2026 als geeignet (Angabe eines Drittanbieters mit Eigeninteresse, keine Apple-Doku).[^corbado-l3] Ein Beitrag im Entwicklerforum von Apple (Einzelfall, nicht belegt) schildert, dass der PRF-Wert im geräteübergreifenden Ablauf von Safari vom Wert auf dem Gerät abwich; ob das noch gilt, ist offen.[^apple-forum-prf] Corbado (Anbieter-Blog) prüft nur denselben Passkey auf demselben Gerät und rät, Registrierung und Anmeldung auf zwei Geräten selbst zu testen und PRF nicht zur harten Voraussetzung zu machen; ob der Wert eines synchronisierten Passkeys zwischen Geräten stabil bleibt, belegt keine gelesene Quelle.[^corbado-prf]

## Worauf es ankommt

- Auf welchen Geräten und Passwortmanagern eurer Nutzer liefert PRF wirklich denselben Wert? Das müsst ihr selbst testen.
- Was passiert, wenn der einzige Passkey verloren geht: Gibt es mindestens einen zweiten Weg?
- Wer darf den Tresor öffnen, wenn ihm jemand das entsperrte Handy abnimmt?
- Wie lang und wie schwer zu raten muss das Passwort sein, wenn jemand die Umschläge hat, und was ist davon Pflicht, was nur Hinweis?
- Wie schnell ist die Ableitung auf dem schwächsten Gerät, das ihr unterstützen wollt?

## Empfehlung

**Empfohlen:** beide Wege zur Wahl, Passwort bevorzugt. Der Passkey-Teil ist ein eigener, abtrennbarer Baustein, der sich weglassen lässt. Mindestens ein Weg neben den [Wiederherstellungswörtern](../glossary/recovery-words.md) bleibt immer bestehen, und nach jedem neuen Weg gibt es eine Probe-Entsperrung.

Das Passwort braucht mindestens 8 Zeichen, ohne Zeichenregeln. Empfohlen sind mindestens 15 Zeichen. Ist es kürzer als 15 Zeichen oder steht es auf einer Liste bekannter oder einfacher Passwörter (Liste im Paket, ohne fremden Dienst), weist die Anwendung deutlich darauf hin, dass es leichter zu erraten ist; der Nutzer kann es trotzdem behalten. Die 15 sind der NIST-Wert für ein Passwort als alleinigen Faktor, die 8 der NIST-Wert bei Mehrfaktor-Nutzung.[^nist-800-63b] Der Entwurf weicht damit bewusst von NIST ab: Gegen jemanden mit den Umschlägen ist das Passwort der alleinige Faktor, die Pflicht von 8 Zeichen liegt also unter dem NIST-Wert, und NIST verlangt bei einem Treffer auf der Sperrliste ein anderes Passwort statt eines Hinweises. Eigene Folgerung: Pflicht ist nur, was man von jedem Nutzer verlangen kann; gegen Offline-Raten trägt die Ableitung mit Argon2id den Schutz, nicht die Länge allein, und ein kurzes Passwort schwächt ihn (siehe [Grenzen](../reference/limits.md)). Die Eingabe wird vor der Ableitung vereinheitlicht (Unicode NFC). Die beiden Längen sind ein Ausgangspunkt: Welche gelten, entscheidet, wer den Entwurf übernimmt.

Die Ableitung nutzt Argon2id im Browser mit einem Zufallssalz im Umschlag. Sie misst beim Anlegen auf dem Gerät und wählt bis zu 64 MiB. Untergrenze sind 19 MiB und 2 Durchläufe; der Browser prüft die Werte im Umschlag gegen Unter- und Obergrenze, bevor er rechnet. Das Öffnen soll sich kurz anfühlen. Die Speicherwerte sind Startwerte, die Dauer ist eine Regel; die gemessenen Werte stehen im Umschlag. Beim Passkey verlangt der Entwurf `userVerification: "required"` und leitet aus dem PRF-Wert mit HKDF und fester Zweckangabe den Umschlag-Schlüssel ab.

Begründung: Auf einem neuen Gerät und nach Sperren oder Abmelden lässt sich ein Passkey von jedem benutzen, der das Handy entsperren kann; ein gemerktes Passwort nicht. Solange das Gerät mit der Voreinstellung „entsperrt bleiben“ den Schlüssel hält, liest jemand mit entsperrtem Handy ohnehin mit (siehe [Sperren nur auf dem Gerät](../concepts/device-lock.md)); der Vorteil des Passworts gilt also nur außerhalb dieses Zustands. Nur Passkey sperrt Geräte aus; nur Passwort wird selten getippt und deshalb vergessen. Das Passwort wählt der Nutzer selbst und trägt dafür die Verantwortung; eine harte Pflicht von 15 Zeichen verlangt mehr, als man jedem abverlangen kann, und der Hinweis macht das Risiko sichtbar.

Wähle stattdessen Option 2, wenn alle Nutzer nachweislich ein Gerät mit stabilem PRF-Wert haben und neben dem Passkey die Wiederherstellungswörter als zweiten Weg genügen. Wähle stattdessen Option 1, wenn du den Passkey-Teil nicht bauen und testen willst. Wähle stattdessen 15 Zeichen als Pflicht und lehne bekannte und einfache Passwörter hart ab, wenn die Anwendung einen höheren Schutzbedarf hat (zum Beispiel besonders heikle Inhalte) und ihr den Nutzern diese Hürde zumuten könnt.

## Stand

**Empfohlen:**

- Beide Wege, Passwort vorn; Passkey als abtrennbarer Teil mit Pflicht zur Freigabe am Gerät; Passwort mit mindestens 8 Zeichen als Pflicht, 15 empfohlen, Hinweis bei kürzeren oder bekannten Passwörtern, Argon2id.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Protokolle, Spuren und Fehlerberichte“ und „Speicher auf dem Gerät“.

**Ungeprüft oder offen:**

- Alle Argon2id-Werte sind Startwerte; ihre Dauer auf Mittelklasse-Handys ist nicht gemessen.
- Vor dem Einsatz sind Gerätetests für den Passkey-Weg nötig: Stabilität des PRF-Werts bei synchronisierten Passkeys, Entsperren über das Handy per QR-Code auf einem fremden Rechner, Safari auf iPhone und Mac.
- Ob Safari auf dem iPhone den lokalen Speicher von selbst leert (häufiges Neu-Entsperren), ist ungeprüft.
- Windows 10 und die Pflege der Passwortmanager sind nicht belegt.
- Die Angaben zur PRF-Unterstützung stammen zum Teil von einem Drittanbieter und einem Forenbeitrag; sie sind selbst zu testen.

[^nist-800-63b]: NIST SP 800-63B-4, Authentication and Authenticator Management, https://pages.nist.gov/800-63-4/sp800-63b.html
[^owasp-password]: OWASP Password Storage Cheat Sheet, https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
[^rfc9106]: RFC 9106, Argon2, https://www.rfc-editor.org/rfc/rfc9106.html
[^mdn-prf]: MDN, WebAuthn extensions (prf), https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API/WebAuthn_extensions
[^caniuse-prf]: Can I use, WebAuthn get() prf extension, https://caniuse.com/mdn-api_credentialscontainer_get_publickey_option_extensions_prf
[^chromium-icloud]: Chromium Commit, iCloud Keychain PRF (21.09.2024), https://chromium.googlesource.com/chromium/src/+/7fe5155fed538b1d2317c516ddc633ee7fa206ef
[^corbado-l3]: Corbado, WebAuthn L3 credential manager support, https://www.corbado.com/blog/webauthn-l3-credential-manager-support
[^corbado-prf]: Corbado, Passkeys PRF WebAuthn, https://www.corbado.com/blog/passkeys-prf-webauthn
[^apple-forum-prf]: Apple Developer Forums, PRF Extension Not Supported in Safari's Cross-Device WebAuthn Flow, https://developer.apple.com/forums/thread/774112
[^bitwarden-passkeys]: Bitwarden, Log in and unlock with passkeys, https://bitwarden.com/help/login-with-passkeys/

