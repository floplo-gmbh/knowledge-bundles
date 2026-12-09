---
id: decision:operator-access
type: decision
title: "Was darf die Verwaltung sehen?"
description: "Ob und wie die Verwaltung eines Betreibers Chats einsehen kann: gar nicht, mit eigenem Schlüssel, über die Anwendung mit Freigabe und Protokoll, und im Tresor nur als Kopie an einer Meldung."
tags: [entscheidung, verwaltung, einsicht]
relations:
  - predicate: constrains
    target: concept:key-service
  - predicate: constrains
    target: concept:protection-levels
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T14:18:51+01:00 }
sources:
  - id: openbao-audit
    resource: https://openbao.org/docs/audit/
    title: OpenBao, Audit Devices
  - id: governance-intimacy
    resource: https://arxiv.org/html/2602.22000v1
    title: The Governance of Intimacy (arXiv 2602.22000)
  - id: signal-subpoena
    resource: https://signal.org/bigbrother/district-of-columbia/
    title: Signal, Grand jury subpoena, District of Columbia
  - id: proton-transparency
    resource: https://proton.me/legal/transparency
    title: Proton, Transparency report
  - id: e-evidence
    resource: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1543
    title: Regulation (EU) 2023/1543 (e-Evidence), EUR-Lex
---

# Was darf die Verwaltung sehen?

## Kontext

Betreiber haben Gründe, Chats ansehen zu können: Missbrauch prüfen, Fehler nachstellen, eine Meldung beurteilen, eine Behörde bedienen. Gleichzeitig ist der Betreiber einer der Angreifer im [Bedrohungsbild](../concepts/threat-model.md): Er kann Daten lesen, und ein Angreifer mit den Zugängen der Verwaltung ebenfalls.

Die Entscheidung legt fest, was die Verwaltung auf jeder [Schutzstufe](../glossary/protection-level.md) sehen kann. Im [Grundschutz](../glossary/baseline-protection.md) liegt die Antwort im [Schlüsseldienst](../glossary/key-service.md): Wer entschlüsseln darf, entscheidet die Rolle des Zugangs (siehe [Getrennter Schlüsseldienst](../concepts/key-service.md)). Im [Tresor](../glossary/vault.md) soll die Verwaltung die gespeicherten Chats nicht mehr entschlüsseln können; lesbar bleibt nur die Kopie, die der Nutzer mit einer Meldung mitschickt.

## Optionen

1. **Keine Einsicht.** Die Verwaltung sieht Inhalte nie.
   - **Vorteile:** Es gibt keine Leseroute, die man missbrauchen oder stehlen könnte.
   - **Nachteile:** Meldungen, Missbrauch und Testchats lassen sich nicht mehr nachvollziehen.
   - **Kostet an Funktion:** die Fähigkeit, ein Melde- und Prüfverfahren überhaupt zu betreiben.
2. **Privater Betreiber-Schlüssel im Browser.** Inhalte sind zusätzlich für einen Schlüssel des Betreibers verpackt; die Verwaltung liest im Browser.
   - **Vorteile:** Der Server selbst soll es nicht lesen können.
   - **Nachteile:** viel Bau für einen kleinen Gewinn, weil der Server für die [Figur](../glossary/figure.md) ohnehin entschlüsseln muss.
   - **Kostet an Funktion:** zusätzlichen Schlüssel und Browser-Ansicht.
3. **Einsicht über die Anwendung, mit Freigabe und Protokoll (Grundschutz).** Die Verwaltung hat einen eigenen Zugang zum Schlüsseldienst, der nur entpacken darf; jede Einsicht trägt eine Freigabe-Kennung im Prüfprotokoll, die von einer zweiten Stelle außerhalb der Anwendung kommt; eine Einsicht ohne Freigabe löst einen Alarm aus.
   - **Vorteile:** Einsicht bleibt möglich und nachvollziehbar; sie braucht keinen neuen Bau.
   - **Nachteile:** Der Betreiber kann lesen; seine Verwaltung tut es nur mit Freigabe und Protokoll, und das ist eine Grenze dieser Option. Wer die Verwaltung übernimmt, kann mit ihren Zugängen lesen, bis der Alarm greift. Stellt die Anwendung die Freigabe selbst aus, ist sie wertlos: Wer die Anwendung ändert, gibt sich dann selbst frei. Darum liegt die Freigabe bei einer zweiten Stelle, die die Anwendung nicht ändern kann (zum Beispiel einem zweiten Menschen mit eigenem Zugang).
   - **Kostet an Funktion:** keine Funktion; die Last liegt bei Freigaben, Alarmen und Protokoll.
4. **Im Tresor: nichts außer einer Kopie, die der Nutzer mit einer Meldung mitschickt.** Der Nutzer entscheidet bei der Meldung, was an den Betreiber geht.
   - **Vorteile:** Die Verwaltung sieht nur, was ihr der Nutzer ausdrücklich gibt (Grenzen des Tresors: [Grenzen je Schutzstufe](../reference/limits.md)); es gibt weiter ein wirksames Melden.
   - **Nachteile:** Die Kopie ist für Menschen der Verwaltung lesbar; ohne Zusammenhang lässt sich eine Meldung oft nicht beurteilen.
   - **Kostet an Funktion:** die Verwaltungsansichten für Chats, Bilder, Profil und Gedächtnis zeigen „Konto im Tresor“; menschliche Prüfprozesse, die Inhalte lesen müssen (zum Beispiel eine Missbrauchsprüfung), können bei Tresor-Konten nicht prüfen.

### Zur Meldung im Tresor

Die Meldung nimmt eine Kopie der gemeldeten Nachricht oder des Bildes mit und einige Nachrichten davor (Startwert: drei, weil der Zusammenhang meist in den letzten Zeilen liegt). Der Zusammenhang ist abwählbar, eine Vorschau zeigt, was mitgeschickt wird. Die Kopie liegt in einem eigenen Speicher an der Meldung, nicht erreichbar über die Chat-Einsicht. Sie wird mit der Bearbeitung gelöscht, spätestens dreißig Tage nach Eingang (Startwert, weil eine Prüfung in dieser Zeit abgeschlossen sein soll). Die Einsicht in diese Kopie läuft wie jede andere Einsicht der Verwaltung mit Freigabe und Protokoll und hat einen eigenen Alarmfall (Einsicht ohne Freigabe). Verworfen: nur die gemeldete Nachricht (bei Belästigung oder Drohungen fehlt die Grundlage) und keine Inhalte (Meldungen wären nicht prüfbar, der Tresor ein Raum ohne wirksames Melden).

### KI-Hilfswerkzeuge

KI-Hilfswerkzeuge für Entwicklung und Betrieb (Programme, die selbständig Befehle ausführen) bekommen den Text einer Meldung nicht: Meldungen sind Personendaten, und die Zugänge dieser Werkzeuge sollen für die Meldungsansicht gesperrt sein. Es gibt nur die Zahl der offenen Meldungen mit Kopie. Verworfen: Die Werkzeuge lesen den Text.

## Was andere tun

OpenBao schreibt Audit-Einträge, die Aufrufe der Identität zuordnen; Werte werden mit HMAC-SHA256 gehasht. Fällt das letzte Audit-Gerät aus, beantwortet OpenBao keine Anfragen mehr.[^openbao-audit] Für den Alarm bei Mengenabrufen ist hier kein fertiges Verfahren belegt.

Eine Politik-Analyse von sechs Begleiter-Plattformen (Preprint, nicht begutachtet) fand, dass sich alle drei westlichen Anbieter den Zugriff oder die Durchsicht durch „befugtes Personal“ vorbehalten.[^governance-intimacy]

Signal lieferte auf eine Vorladung nur zwei Zeitstempel je Rufnummer (Kontoerstellung, letzte Verbindung), weil nichts weiter gespeichert ist (Herstellerveröffentlichung).[^signal-subpoena] Proton gibt nach eigenen Angaben Auskunft nur zu Nutzerdaten, nicht zu Inhalten (Selbstauskunft, nicht unabhängig geprüft).[^proton-transparency]

Rechtlich soll die e-Evidence-Verordnung laut Erwägungsgrund 20 die Nutzung von Verschlüsselung nicht berühren und keine Pflicht begründen, Daten zu entschlüsseln; Daten sind herauszugeben, gleichgültig ob verschlüsselt. Das ist ein Erwägungsgrund, kein Artikel.[^e-evidence] Eine Pflicht des Betreibers, gespeicherte Chats lesen zu können, ist hier nicht belegt; die Annahme beruht überwiegend auf fehlenden Fundstellen (ungeprüft, keine Rechtsberatung).

## Worauf es ankommt

- Wozu braucht die Verwaltung Einsicht, und reicht dafür eine Kopie, die der Nutzer selbst schickt?
- Wer gibt frei, wer protokolliert, wer sieht das Protokoll, und wer wird alarmiert?
- Wie lange darf eine Kopie liegen, und wie wird sie sicher gelöscht, auch aus Sicherungen und Auskünften?
- Was kommt zu KI-Hilfswerkzeugen? Sie sollten keine Personendaten sehen.
- Was sagt ihr den Nutzern: „Wir können nicht lesen“ lässt sich nicht allgemein sagen: Es gilt für gespeicherten Bestand nur, solange niemand während eines [Laufs](../glossary/run.md) den [Rückruf-Umschlag](../glossary/callback-envelope.md) entpackt, auch nicht einen noch geltenden aus einem früheren Lauf, und die Anwendung nicht geändert ist (siehe [Grenzen je Schutzstufe](../reference/limits.md)).

## Empfehlung

**Empfehlung:** im Grundschutz Option 3 mit eigenem Verwaltungs-Zugang, Freigabe-Kennung je Einsicht (von einer zweiten Stelle) und Alarm bei Einsicht ohne Freigabe; im Tresor Option 4. Die Kopie an der Meldung ist eine bewusste Ausnahme vom Grundsatz „die Verwaltung liest nie“. KI-Hilfswerkzeuge bekommen den Text nicht. Menschliche Prüfprozesse, die Inhalte lesen müssen, können bei Tresor-Konten nicht prüfen; wie sie bei unlesbaren Daten rechtlich zu behandeln sind (etwa ob nur Meldungskopien gelten), soll die Rechtsprüfung klären.

**Begründung:** Option 1 würde Meldungen und Missbrauchsprüfung lahmlegen, Option 2 viel bauen, ohne dass der Server sich ändert. Option 3 ist vertretbar, solange die Grenze benannt ist.

Wähle stattdessen Option 1, wenn du kein Melde- und Prüfverfahren betreibst und die Verwaltung keine Inhalte braucht. Wähle stattdessen Option 2, wenn der Server selbst für die Verwaltung nichts lesen soll und du den Mehraufwand eines zusätzlichen Schlüssels und einer Browser-Ansicht tragen willst.

## Stand

**Empfohlen:**

- Option 3 im Grundschutz, Option 4 im Tresor, KI-Hilfswerkzeuge ohne Text; die Verwaltung zeigt „Konto im Tresor“.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Verwaltungs- und Support-Zugriffe“ und „Wartungs- und Reparaturroutinen“.

**Ungeprüft oder offen:**

- Das Verfahren für den Alarm „Massenabruf“ ist ein Entwurf, kein belegtes Verfahren.
- Die Frist von dreißig Tagen für die Kopie ist ein Startwert; die Rechtsprüfung soll sie auch für Fälle bestätigen, die an Behörden gehen.
- Wie menschliche Prüfprozesse bei unlesbaren Daten rechtlich zu behandeln sind, ist offen.
- Ob die Rechtsannahme zur Herausgabe trägt, ist nicht geprüft.

[^openbao-audit]: OpenBao, Audit Devices, https://openbao.org/docs/audit/
[^governance-intimacy]: The Governance of Intimacy (arXiv 2602.22000), https://arxiv.org/html/2602.22000v1
[^signal-subpoena]: Signal, Grand jury subpoena, District of Columbia, https://signal.org/bigbrother/district-of-columbia/
[^proton-transparency]: Proton, Transparency report, https://proton.me/legal/transparency
[^e-evidence]: Regulation (EU) 2023/1543 (e-Evidence), EUR-Lex, https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1543
