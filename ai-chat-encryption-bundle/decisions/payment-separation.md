---
id: decision:payment-separation
type: decision
title: "Zahldaten in einen eigenen Dienst?"
description: "Wie weit Zahlung und Konto getrennt werden: im Konto, mit Zahlungsanbieter ohne Kontokennung, in einem getrennten Bereich, in einem eigenen Dienst oder über Guthabencodes."
tags: [entscheidung, identitaet, zahlung]
relations:
  - predicate: constrains
    target: concept:pseudonym
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T14:18:51+01:00 }
sources:
  - id: mullvad-cash
    resource: https://mullvad.net/en/blog/cash-still-king
    title: Mullvad, Cash is still king
  - id: mullvad-police
    resource: https://mullvad.net/en/blog/update-the-swedish-authorities-answered-our-protocol-request
    title: Mullvad, Update, the Swedish authorities answered our protocol request
  - id: rfc9576
    resource: https://www.rfc-editor.org/rfc/rfc9576.html
    title: RFC 9576, Privacy Pass Architecture
  - id: opc-ashley-madison
    resource: https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2016/pipeda-2016-005/
    title: OPC/OAIC Joint investigation PIPEDA-2016-005 (Ashley Madison)
  - id: edpb-pseudonymisation
    resource: https://www.edpb.europa.eu/system/files/2025-01/edpb_guidelines_202501_pseudonymisation_en.pdf
    title: EDPB Guidelines 01/2025 on Pseudonymisation (Konsultationsfassung)
---

# Zahldaten in einen eigenen Dienst?

## Kontext

Wer ein Konto bezahlt, hinterlässt eine Spur: Zahlungsdienstleister, Kundennummer, laufende Zahlungen, Belege. Liegt das neben den Chats, verrät ein Diebstahl der Datenbank nicht nur, was jemand geschrieben hat, sondern auch, wer dafür zahlt. Deshalb gehört die Zahlung zum [Bedrohungsbild](../concepts/threat-model.md).

Die Frage ist, wie weit man trennt. Je weiter, desto mehr Betrieb; je näher, desto leichter findet jemand, der eine Datenbank hat, die andere Hälfte. Der [Deckname](../glossary/pseudonym.md) hilft dabei, eine Verbindung zwischen zwei Diensten herzustellen, ohne dass einer von ihnen die Verbindung allein kennt (siehe [Deckname zwischen zwei Systemen](../concepts/pseudonym.md)).

## Optionen

1. **Zahlung im Konto.** Die Kennung des Zahlungsdienstleisters, der Zahlungsstand und die Webhooks liegen in der Anwendungsdatenbank, die Konto-ID geht als Metadatum an den Dienstleister.
   - **Vorteile:** nichts zu bauen.
   - **Nachteile:** Ein Datenbank-Auszug (Dump) verknüpft Zahlung und Konto; auch der Zahlungsdienstleister kann die Zahlung dem Konto zuordnen.
   - **Kostet an Funktion:** nichts; der Gewinn an Schutz ist null.
2. **Zahlungsanbieter ohne Kontokennung.** Die Anwendung schickt dem Anbieter keine Konto-ID und keine Chat-Kennung; der Rückweg findet das Konto über die Kunden- und Zahlungs-ID in der eigenen Datenbank.
   - **Vorteile:** sehr kleiner Aufwand, keine Abhängigkeit vom [Schlüsseldienst](../glossary/key-service.md); der Anbieter kann die Zahlung nicht mit der Konto-ID verknüpfen.
   - **Nachteile:** Die E-Mail-Adresse geht weiter an den Anbieter, für Belege; Kunden- und Zahlungs-ID bleiben in der Anwendungsdatenbank.
   - **Kostet an Funktion:** nichts; bei vorhandenen Kunden gegebenenfalls ein einmaliger Umstellungsschritt.
3. **Getrennter Bereich in der Anwendung.** Eigene Datenbank oder eigener Datenbank-Benutzer für Zahlung; die Anwendung kennt nur „bezahlt bis“ und eine zufällige Abrechnungsreferenz (nicht die Konto-ID). Die Referenz liegt in der Anwendungsdatenbank nur als [Suchwert](../glossary/blind-index.md) (HMAC), nicht im Klartext. Liegt sie im Klartext, verbindet sie Konto und Zahlung für jeden, der beide Datenbanken hat; das ist dann eine Grenze dieser Option.
   - **Vorteile:** Zahldaten sind nicht im Auszug der Anwendungsdatenbank.
   - **Nachteile:** gleicher Betrieb und gleiche Sicherungen; wer den Server übernimmt, sieht beide.
   - **Kostet an Funktion:** mittleren Bau.
4. **Eigener Zahlungsdienst als eigenes Projekt.** Ein Dienst sammelt Zahlungen mehrerer Anwendungen und hat einen öffentlichen Eingang für Webhooks.
   - **Vorteile:** Anbieterwechsel und zweiter Anbieter möglich; einmal richtig bauen; öffentlicher Eingang getrennt vom Rest.
   - **Nachteile:** ein weiterer Dienst mit Betrieb; es lohnt sich nur, wenn mehrere Anwendungen die Zahlung nutzen (Einschätzung, ungeprüft). Konto und Zahlung in einem Dienst hebt die Trennung wieder auf (Einschätzung, ungeprüft).
   - **Kostet an Funktion:** höheren Bau, neues Projekt.
5. **Guthabencodes (Gutscheine), mehrere Zahlarten.** Die Anwendung sieht nur einen Code; wer ihn einlöst, bleibt dem Zahldienst unbekannt.
   - **Vorteile:** die stärkste praktikable Entkopplung.
   - **Nachteile:** Verlängerung ist umständlicher; bei kleiner Nutzerzahl bleibt eine Verbindung über die Zeit.
   - **Kostet an Funktion:** Verlängerungs-Ablauf, mittleren Bau.
6. **Blinde Tokens (zum Beispiel Privacy Pass).** Der Aussteller kann ein Token später nicht mit der Ausstellung verknüpfen.
   - **Vorteile:** theoretisch sehr hoher Schutz.
   - **Nachteile:** Ob eine ausgereifte Bibliothek für deine Sprache vorliegt, ist zu prüfen. Praxistauglichkeit ist nicht belegt.
   - **Kostet an Funktion:** hohen Bau, später.

## Was andere tun

Mullvad vergibt eine zufällige 16-stellige Kontonummer ohne Benutzername, Passwort oder E-Mail; Barzahlung nennt Mullvad die privateste Zahlart, bei Überweisung, PayPal, Swish oder Stripe können personenbezogene Daten anfallen. Der Beitrag ist von 2019 und trägt einen Hinweis „womöglich veraltet“ (Herstellerangabe).[^mullvad-cash] Bei einer Durchsuchung im April 2023 nahm die schwedische Polizei laut Mullvad nichts mit, weil keine Kundendaten vorlagen (Eigenaussage des Betreibers).[^mullvad-police]

Privacy Pass (RFC 9576, informativ) trennt Aussteller, Prüfer, Attestierer und Verbraucher; ein Token lässt sich nicht mit dem Ausstellungsvorgang verknüpfen. Liegen alle Rollen beim selben Betreiber, entsteht Unverknüpfbarkeit nur durch zeitliche oder räumliche Trennung; kleine Anonymitätsmengen erleichtern die Identifizierung, Zeitkorrelation und Metadaten-Bits verkleinern die Menge weiter.[^rfc9576] Übertragen: Zwei Datenbanken desselben Betreibers trennen nur gegen Abzüge, nicht gegen den Betreiber selbst oder einen Angreifer, der beide Server samt Schlüsseln übernimmt (Übertragung eigene Folgerung). Dass die Kundennummer des Dienstleisters Zahlung und Konto verknüpft, sobald sie am Konto hängt, ist ebenfalls eine Folgerung aus dem Muster, nicht aus einer Quelle zu einem bestimmten Anbieter.

Beim Ashley-Madison-Leck vermuten die Behörden, dass die Rechnungsdaten von einem Zahlungsdienstleister stammten und teils verschlüsselt waren; die Prüfer fanden schwache Schlüssel- und Passwortverwaltung; wie Zahlung und Konto verknüpft waren, ist nicht belegt.[^opc-ashley-madison]

Der EDSA schreibt in der Konsultationsfassung seiner Leitlinien zur Pseudonymisierung, dass pseudonymisierte Daten personenbezogen bleiben, auch wenn die Zusatzinformation nicht beim selben Akteur liegt; die Endfassung ist unbestätigt.[^edpb-pseudonymisation]

## Worauf es ankommt

- Was erfährt der Zahlungsdienstleister über Konto und Chat, und was erfährt ihr über den Zahler?
- Wer sieht beide Hälften: der Betreiber ohnehin, ein Angreifer nur bei Übernahme beider Systeme samt Schlüsseln?
- Verbinden Zeitpunkte (Zahlung und Chat kurz nacheinander) die beiden Seiten, auch wenn keine Kennung geteilt wird?
- Gibt es ein Zahlungsmittel ohne Namen, und braucht ihr es? Alternativ: Welche Belege schreibt das Steuerrecht vor?
- Was sagt die Außendarstellung? „Anonym“ ist nicht zu halten, solange eine Verknüpfung existiert; „getrennt gespeichert“ ist zutreffend.

## Empfehlung

**Empfehlung:** Option 2 als kleinster wirksamer Schritt: dem Anbieter keine Konto-Kennung mitgeben. Darüber Option 3: Die Anwendung kennt nur „bezahlt bis“ und eine Abrechnungsreferenz als Suchwert. Der Schnitt wird so gelegt, dass der Bereich später zu einem eigenen Dienst werden kann (Option 4). Guthabencodes und blinde Tokens sind spätere Ausbaustufen.

**Begründung:** Option 2 ist klein und bringt, dass der Anbieter die Zahlung nicht mit der Konto-ID verknüpft. Die weiteren Stufen kosten Betrieb und sind nur sinnvoll, wenn die Chats das verlangen; die Chats können sehr persönliche Inhalte tragen. Ein eigener Dienst (Option 4) lohnt erst, wenn mehrere Anwendungen die Zahlung teilen.

Wähle stattdessen Option 1, wenn deine Anwendung keine persönlichen Inhalte trägt und der Schutz der Zahlung keine Rolle spielt. Wähle stattdessen Option 5, wenn deine Nutzer ihre Zahlung auch vor dem Betreiber trennen wollen und ein umständlicherer Verlängerungs-Ablauf akzeptabel ist. Wähle stattdessen Option 4, wenn mehrere Anwendungen dieselbe Zahlung nutzen und sich der Betrieb eines eigenen Dienstes lohnt. Wähle stattdessen Option 6 nur, wenn eine ausgereifte Bibliothek für deine Sprache vorliegt und du bereit bist, hohen Bau zu tragen.

## Stand

**Empfohlen:**

- Option 2 als kleinster wirksamer Schritt; getrennter Bereich mit Referenz als Suchwert als Richtung (Tiefe offen, siehe unten).

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Dienste von Dritten“.

**Ungeprüft oder offen:**

- Ob ein Zahlungsdienstleister ein mitgegebenes Metadatum später wieder entfernen lässt, ist an seiner Doku zu prüfen.
- Wie tief du trennst (Bereich oder eigener Dienst), bleibt eine Entscheidung je System.
- Welche Auflagen ein Zahlungsdienstleister an die Art der Nutzung stellt (etwa eine Prüfung der Identität), ist bei ihm zu klären; solche Auflagen können mit Pseudonymität in Konflikt stehen. Die Rechtsprüfung liegt außerhalb dieses Bundles.
- Der Zahlungsdienstleister kennt weiter die E-Mail-Adresse und die Zahlungsmittel; „anonym“ ist nicht versprechbar.

[^mullvad-cash]: Mullvad, Cash is still king, https://mullvad.net/en/blog/cash-still-king
[^mullvad-police]: Mullvad, Update, the Swedish authorities answered our protocol request, https://mullvad.net/en/blog/update-the-swedish-authorities-answered-our-protocol-request
[^rfc9576]: RFC 9576, Privacy Pass Architecture, https://www.rfc-editor.org/rfc/rfc9576.html
[^opc-ashley-madison]: OPC/OAIC Joint investigation PIPEDA-2016-005 (Ashley Madison), https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2016/pipeda-2016-005/
[^edpb-pseudonymisation]: EDPB Guidelines 01/2025 on Pseudonymisation (Konsultationsfassung), https://www.edpb.europa.eu/system/files/2025-01/edpb_guidelines_202501_pseudonymisation_en.pdf
