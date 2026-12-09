---
id: decision:recovery-word-count
type: decision
title: "Wie viele Wiederherstellungswörter?"
description: "Wie lang der Code für den Notfall-Umschlag ist: eine lange Zeichenfolge mit 128 Bit oder vier bis sechs Wörter aus einer Liste mit 7776 Wörtern, mit offener Rechnung."
tags: [entscheidung, wiederherstellung, entropie]
relations:
  - predicate: constrains
    target: concept:vault-key
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-09T13:33:19+01:00 }
sources:
  - id: bip39
    resource: https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki
    title: BIP-39, Mnemonic code for generating deterministic keys
  - id: bip39-wordlists
    resource: https://github.com/bitcoin/bips/blob/master/bip-0039/bip-0039-wordlists.md
    title: BIP-39 Wordlists
  - id: eff-wordlists
    resource: https://www.eff.org/deeplinks/2016/07/new-wordlists-random-passphrases
    title: EFF, Deep Dive, New Wordlists for Random Passphrases
  - id: nist-800-63b
    resource: https://pages.nist.gov/800-63-4/sp800-63b.html
    title: NIST SP 800-63B-4, Authentication and Authenticator Management
  - id: onepassword-secret-key
    resource: https://support.1password.com/secret-key-security/
    title: 1Password Support, About your Secret Key
  - id: proton-recovery-phrase
    resource: https://proton.me/support/recovery-phrase
    title: Proton, Recovery phrase
  - id: apple-recovery-key
    resource: https://support.apple.com/109345
    title: Apple Support, Set up a recovery key for your Apple Account
  - id: signal-backups
    resource: https://signal.org/blog/introducing-secure-backups/
    title: Signal, Introducing Signal Secure Backups
  - id: whatsapp-backups
    resource: https://engineering.fb.com/2021/09/10/security/whatsapp-e2ee-backups/
    title: Meta Engineering, Security of WhatsApp end-to-end encrypted backups
---

# Wie viele Wiederherstellungswörter?

## Kontext

Der [Tresorschlüssel](../glossary/vault-key.md) liegt in mehreren [Umschlägen](../glossary/envelope.md). Einer davon öffnet sich mit den [Wiederherstellungswörtern](../glossary/recovery-words.md), die der Nutzer beim Einschalten notiert; sie sind die Rückfallebene, wenn Passwort und [Passkey](../glossary/passkey.md) weg sind (siehe [Ein Tresorschlüssel, drei Umschläge](../concepts/vault-key.md)). Wie lang der Code ist, entscheidet, wie schwer er zu erraten ist, falls jemand den Umschlag in die Hand bekommt.

Wörter sind nach Annahme des Entwurfs leichter abzuschreiben und vorzulesen als eine Zeichenfolge (nicht erprobt). Dafür tragen sie weniger Zufall je Zeichen. Diese Entscheidung ist die, bei der der Entwurf von vergleichbaren Diensten **bewusst abweicht**; der Abstand und seine Begründung stehen unten offen.

## Optionen

Die Bit-Werte sind eigene Rechnung aus der Listengröße: Bit je Wort = Zweierlogarithmus der Listengröße. Eine Liste mit 7776 Wörtern gibt etwa 12,9 Bit je Wort, eine mit 2048 Wörtern 11 Bit.

1. **Zufällige Zeichenfolge mit 128 Bit.**
   - **Vorteile:** Schutz auch ohne starke Streckung; das Maß, das 1Password beim Secret Key und BIP-39 bei zwölf Wörtern wählen.
   - **Nachteile:** schwer abzuschreiben, zu verwechseln und zu diktieren.
   - **Kostet an Funktion:** Bedienbarkeit und damit die Quote derer, die den Code sorgfältig sichern.
2. **Vier Wörter aus der 7776er-Liste (51,7 Bit).**
   - **Vorteile:** am kürzesten; leicht zu merken und abzuschreiben.
   - **Nachteile:** dünne Reserve gegen schnelle Angreifer; nur zu vertreten, wenn der Umschlag erst nach einem Code per E-Mail herausgegeben wird (das ist hier nicht vorgesehen; zum Nachweis mit Zähler siehe „Was der Nachweis ändert“ unter „Empfehlung“). Dieser Code hilft gegen den Dieb einer Sitzung, nicht gegen jemanden mit Datenbank und Schlüsseldienst.
   - **Kostet an Funktion:** zusätzlichen Schritt per E-Mail, falls gewählt.
3. **Fünf Wörter aus der 7776er-Liste (64,6 Bit).**
   - **Vorteile:** noch gut abzuschreiben; deutlich mehr Reserve als bei vier.
   - **Nachteile:** nur halb so viele Bit wie 128; der Schutz hängt an der Streckung und an einer nicht gemessenen Angreiferrate.
   - **Kostet an Funktion:** Rechenzeit der Ableitung, Messung auf Handys.
4. **Sechs Wörter aus der 7776er-Liste (77,5 Bit).**
   - **Vorteile:** mehr Reserve; die EFF empfiehlt sechs Wörter für die meisten Zwecke.
   - **Nachteile:** Immer noch weit unter 128 Bit; eine Zeile länger zum Abschreiben.
   - **Kostet an Funktion:** Bedienbarkeit.
5. **Zwölf Wörter aus einer 2048er-Liste (128 Bit Zufall, plus Prüfsumme).** Das ist das Muster von BIP-39 (Bitcoin-Standard für Wörter-Backups).
   - **Vorteile:** 128 Bit; ein etablierter Standard (BIP-39), wenn auch mit englischer Liste.
   - **Nachteile:** zwölf Wörter sind viel für Nutzer, und BIP-39 hat keine deutsche Liste.
   - **Kostet an Funktion:** Bedienbarkeit; eigene deutsche Liste mit 2048 Wörtern wäre zu pflegen.

### Was ein Angreifer rechnen kann (Annahme)

Die Rechnung nimmt für die Versuche gegen die [Schlüsselableitung](../glossary/key-derivation.md) 10.000 Versuche je Sekunde und Grafikkarte an. Das ist eine **Annahme**, nicht gemessen. Im Mittel muss man die Hälfte aller Möglichkeiten durchprobieren; die Werte folgen aus dieser Annahme und sind eigene Rechnung:

| Code | Bit | GPU-Jahre (Mittel) |
|---|---|---|
| 4 aus 2048 | 44 | etwa 28 |
| 4 aus 7776 | 51,7 | etwa 5.800 |
| 5 aus 7776 | 64,6 | etwa 45 Millionen |
| 6 aus 7776 | 77,5 | etwa 350 Milliarden |
| 128 Bit | 128 | etwa 5 × 10^26 |

Ist die Annahme um Faktor 1000 zu günstig, bleiben bei fünf Wörtern etwa 45.000 GPU-Jahre; bei vier Wörtern wenig. Wer viele Karten parallel einsetzt, teilt die Zahl entsprechend (eigene Bemerkung: 10.000 Karten brächten die 45.000 GPU-Jahre auf rund 4,5 Jahre).

## Was andere tun

Die verglichenen Dienste nutzen mehr Zufall als fünf Wörter. 1Password nutzt einen Secret Key mit 128 Bit, der nie an 1Password gesendet wird; das Passwort hat im Schnitt etwa 40 Bit, beides zusammen bildet den Schlüssel.[^onepassword-secret-key] Proton nennt eine Wiederherstellungsphrase mit 12 Wörtern;[^proton-recovery-phrase] Apple einen Recovery Key mit 28 Zeichen;[^apple-recovery-key] Signal einen Schlüssel mit 64 Zeichen, auf dem Gerät erzeugt;[^signal-backups] WhatsApp einen 64-stelligen Schlüssel, alternativ ein Passwort, dann liegt der Schlüssel in einem HSM-Tresor.[^whatsapp-backups] Ob diese Dienste den Code zusätzlich strecken, ist nicht belegt.

BIP-39 erzeugt 128 bis 256 Bit Zufall plus Prüfsumme und daraus 12 bis 24 Wörter aus einer Liste mit 2048 Wörtern; die Prüfsumme erhöht den Zufall nicht (eigene Folgerung). Der Standard rät stark von nicht-englischen Listen ab; Deutsch fehlt. Die Streckung ist mit 2048 Runden PBKDF2 schwach, die Sicherheit kommt vom Zufall (Runden belegt, Bewertung eigene Folgerung).[^bip39] Die Listen sollen Wörter schon an den ersten vier Buchstaben unterscheidbar machen.[^bip39-wordlists] Die EFF-Liste hat 7776 Wörter, 12,9 Bit je Wort, sechs Wörter (77 Bit) sind dort für die meisten Zwecke empfohlen; für 128 Bit bräuchte man rechnerisch zehn Wörter (eigene Rechnung).[^eff-wordlists]

NIST verlangt für gespeicherte Wiederherstellungscodes mindestens 64 Bit aus einem zugelassenen Zufallsgenerator, gehasht gespeichert, mit Ratenbegrenzung. Die allgemeine Vorgabe für Zufallswerte liegt bei mindestens 112 Bit Sicherheitsstärke; die 64 Bit sind eine Sonderregel.[^nist-800-63b] Die Regel setzt einen zählenden Prüfer voraus, der Versuche begrenzt. Wer den Code nur als Datenschlüssel nutzt, hat keinen; gegen Raten ohne Zähler (offline) wären 128 Bit angemessen. Das ist eine Folgerung, keine belegte Vorgabe.

## Worauf es ankommt

- Wer kann den Umschlag in die Hand bekommen: nur ein Dieb der Datenbank, oder auch jemand mit einer Sitzung des Kontos oder mit Datenbank und Schlüsseldienst?
- Wie teuer macht die Ableitung jeden Versuch, und auf welchem Gerät misst du das?
- Wie schnell ist der stärkste Angreifer, den du dir vorstellen willst, und wie viele Karten setzt er ein?
- Schreiben Nutzer Wörter eher richtig ab als eine Zeichenfolge, und halten sie den Zettel dann sicherer?
- Gibt es eine gepflegte Wortliste in der Sprache deiner Nutzer, mit freier Lizenz und ohne anstößige Wörter?

## Empfehlung

**Empfohlen:** fünf zufällige deutsche Wörter aus einer Liste mit genau 7776 Wörtern, gezogen gleichverteilt mit Wiederholung, geschrieben klein ohne Umlaute. Die Eingabe wird vor der Ableitung vereinheitlicht (Leerraum am Rand entfernen, klein schreiben, Unicode NFC). Die Ableitung nutzt Argon2id mit festen Werten (Startwert 64 MiB, 3 Durchläufe) und einem Zufallssalz im Umschlag; sie sind nicht je Gerät gemessen, damit jedes Gerät den Umschlag öffnen kann. Ziel auf einem Mittelklasse-Handy: etwas länger als beim Passwort, aber noch erträglich, und nicht unter 64 MiB.

Begründung: Wörter sind nach Annahme des Entwurfs leichter abzuschreiben (nicht erprobt), und die Umschläge liegen zusätzlich über den [Schlüsseldienst](../glossary/key-service.md) verschlüsselt in der Datenbank, gebunden an Konto und Zweck. Ein Abzug der Datenbank allein erlaubt daher kein Durchprobieren. Der Umschlag der Wörter wird nur im Wiederherstellungsweg ausgeliefert; wer eine Sitzung des Kontos hat, bekommt ihn auch über den Wiederherstellungsweg nur gegen einen Nachweis (siehe unten); die Beschränkung auf den Wiederherstellungsweg verhindert das beiläufige Abrufen. Wer dagegen Datenbank und Schlüsseldienst zusammen hat, kann raten; dann hängt der Schutz an Argon2id und an der angenommenen Rate. **Die Empfehlung liegt bei 64,6 Bit gegenüber 128 Bit bei den verglichenen Diensten, und das ist ein bewusster Abstand.** Der Grund: Wörter sollen für Nutzer besser zu handhaben sein als eine Zeichenfolge. Dafür nimmt der Entwurf weniger Zufall in Kauf und gleicht es mit einer teuren Ableitung (Argon2id) und der zweiten Hülle über den Schlüsseldienst aus. Die Rechnung dazu ruht auf einer angenommenen, nicht gemessenen Angreiferrate; die NIST-Untergrenze von 64 Bit setzt einen zählenden Prüfer voraus, den es für einen offline durchprobierbaren Umschlag nicht gibt. Verworfen wurden die Zeichenfolge (schwerer abzuschreiben), vier Wörter (dünne Reserve) und zwölf Wörter (nach Einschätzung des Entwurfs zu viel für Nutzer).

**Was der Nachweis ändert:** Der Server gibt den Umschlag der Wörter nur gegen einen [Nachweiswert](../glossary/proof-value.md) heraus und zählt Fehlversuche je Konto und Weg ([Ein Tresorschlüssel, drei Umschläge](../concepts/vault-key.md)). Der Dieb einer Sitzung kann den Wörter-Umschlag deshalb nicht mehr offline durchprobieren, sondern nur gegen den Zähler des Servers (eigene Folgerung, nicht erprobt). Die Bedingung für vier Wörter, ein Code per E-Mail vor der Herausgabe, zielt genau auf diesen Dieb. Der Nachweis ersetzt den Code nicht, nimmt dem Dieb aber das schnelle Raten, auf das die Bedingung zielt. **Was der Nachweis nicht ändert:** Wer Datenbank und Schlüsseldienst zusammen hat, entpackt Umschlag und Hash und probiert offline; für ihn zählen weiter die Bit der Wörter, die Ableitung und die angenommene Rate. Die Empfehlung bleibt bei fünf Wörtern.

Wähle stattdessen Option 1 oder 5, wenn ein Angreifer mit Datenbank und Schlüsseldienst für dich ein realistischer Gegner ist (er kann den Umschlag offline durchprobieren) und du das Maß der Vergleichsdienste (128 Bit) willst, oder wenn dein Umschlag gar nicht über einen Schlüsseldienst verschlüsselt liegt. Wähle stattdessen Option 4 (sechs Wörter), wenn du Wörter willst und mehr Reserve brauchst, ohne ganz auf Bedienbarkeit zu verzichten; die Zahl fünf lässt sich ohne Umbau auf sechs oder vier ändern. Wähle stattdessen Option 2 nur, wenn der Umschlag erst nach einem Code per E-Mail herausgegeben wird.

Zur Wortliste: Die Liste hat eine Kennung im Umschlag, damit später eine andere dazukommen kann; eine veröffentlichte Liste wird nie geändert. Eine deutsche Diceware-Liste ist der Kandidat; ihre Lizenz und ihren Inhalt muss man vor der Übernahme prüfen, anstößige Wörter werden ersetzt. Eine anerkannte, gepflegte deutsche Liste mit eindeutigen Vierbuchstaben-Anfängen ist nicht belegt. Der Code wird beim Benutzen verbraucht und ein neuer erzeugt; der Tresorschlüssel dreht sich dabei nicht ([Ein Tresorschlüssel, drei Umschläge](../concepts/vault-key.md)).

## Stand

**Empfohlen:**

- Fünf deutsche Wörter aus einer 7776er-Liste, Argon2id mit festen Werten statt einer einfachen Schlüsselableitung; die Zahl fünf lässt sich auf vier oder sechs ändern.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Protokolle, Spuren und Fehlerberichte“ und „Speicher auf dem Gerät“.

**Ungeprüft oder offen:**

- Die Rate des Angreifers (10.000 Versuche je Sekunde und Grafikkarte) ist eine Annahme, nicht gemessen; die Tabelle ist eigene Rechnung darauf.
- Die Dauer von Argon2id mit 64 MiB und 3 Durchläufen auf Mittelklasse-Handys ist nicht gemessen; die Werte sind Startwerte.
- Quelle, Lizenz und Inhalt der deutschen Wortliste sind ungeprüft.
- Ob ein Code per E-Mail vor der Herausgabe des Umschlags nötig wäre (Bedingung für vier Wörter), ist je System zu klären; ob der Nachweis mit Zähler gegen den Dieb einer Sitzung genügt, ist nicht untersucht.
- Dass Nutzer Wörter eher richtig abschreiben als eine Zeichenfolge, ist eine Annahme, nicht erprobt.
- Der Abstand zu 128 Bit ist eine bewusste Eigenschaft des Entwurfs, kein belegtes Maß.

[^bip39]: BIP-39, Mnemonic code for generating deterministic keys, https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki
[^bip39-wordlists]: BIP-39 Wordlists, https://github.com/bitcoin/bips/blob/master/bip-0039/bip-0039-wordlists.md
[^eff-wordlists]: EFF, Deep Dive, New Wordlists for Random Passphrases, https://www.eff.org/deeplinks/2016/07/new-wordlists-random-passphrases
[^nist-800-63b]: NIST SP 800-63B-4, Authentication and Authenticator Management, https://pages.nist.gov/800-63-4/sp800-63b.html
[^onepassword-secret-key]: 1Password Support, About your Secret Key, https://support.1password.com/secret-key-security/
[^proton-recovery-phrase]: Proton, Recovery phrase, https://proton.me/support/recovery-phrase
[^apple-recovery-key]: Apple Support, Set up a recovery key for your Apple Account, https://support.apple.com/109345
[^signal-backups]: Signal, Introducing Signal Secure Backups, https://signal.org/blog/introducing-secure-backups/
[^whatsapp-backups]: Meta Engineering, Security of WhatsApp end-to-end encrypted backups, https://engineering.fb.com/2021/09/10/security/whatsapp-e2ee-backups/
