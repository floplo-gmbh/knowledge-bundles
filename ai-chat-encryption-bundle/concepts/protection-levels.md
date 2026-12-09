---
id: concept:protection-levels
type: concept
title: "Drei Schutzstufen"
description: "Klartext, Grundschutz und Tresor: drei Schichten, die sich nur darin unterscheiden, wer die äußere Schicht öffnet."
tags: [grundsatz, schutzstufen]
relations:
  - predicate: uses
    target: concept:per-user-keys
  - predicate: uses
    target: concept:key-service
  - predicate: uses
    target: concept:vault-key
  - predicate: decided_in
    target: decision:vault-optional-or-all
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T14:18:51+01:00 }
sources:
  - id: bitwarden-whitepaper
    resource: https://bitwarden.com/help/bitwarden-security-white-paper/
    title: "Bitwarden Security White Paper"
  - id: proton-lumo
    resource: https://proton.me/blog/lumo-security-model
    title: "Proton, Lumo security model"
---

# Drei Schutzstufen

## Worum es geht

Der Entwurf kennt drei [Schutzstufen](../glossary/protection-level.md) für Chat-Inhalte:

- **Klartext:** Die Vergleichsstufe, die übliche Lage ohne eigene Verschlüsselung. Inhalte liegen lesbar in den Datenbanken.
- **[Grundschutz](../glossary/baseline-protection.md):** Gilt für alle Konten. Inhalte sind mit einem Schlüssel je Nutzer verschlüsselt. Den Schlüssel öffnet ein getrennter [Schlüsseldienst](../glossary/key-service.md).
- **[Tresor](../glossary/vault.md):** Wählbar je Konto. Den Schlüssel öffnet nur, wer den [Anfrage-Schlüssel](../glossary/request-key.md) R vom Gerät des Nutzers hat; der Server hat ihn während einer Anfrage und eines Laufs (Grenzen: [Grenzen je Schutzstufe](../reference/limits.md)).

Im Grundschutz soll keine Funktion wegfallen (Ziel des Entwurfs): Hintergrundläufe, Suche und Verwaltung arbeiten weiter, die Verwaltung nur mit Freigabe und Protokoll. Ausnahmen sind absehbar: Eine Suche über viele Beiträge und eine Verlaufssuche arbeiten nur mit Obergrenze (siehe [Prüfliste](../reference/key-reach-checklist.md)); eine Volltextsuche der Verwaltung über alle Nutzer, die Sortierung nach verschlüsselten Feldern in der Datenbank und die Fehlersuche an Klartext-Spalten entfallen oder gehen nur in der Anwendung (siehe [Suche und Vektorvergleich in der Anwendung](search-in-application.md)). Im Tresor fallen Funktionen weg oder verzögern sich, das zeigt [Was es kostet](../reference/costs.md).

## Aufbau auf einen Blick

Ein häufiger Aufbau trennt zwei Dienste: die Anwendung (Konten, Oberfläche) und den KI-Dienst (führt [Läufe](../glossary/run.md) aus, hält Chatverlauf und Gedächtnis). Jeder Dienst hat einen eigenen [Nutzerschlüssel](../glossary/user-key.md) je Konto. Der Weg des Schlüssels je Stufe:

- **Klartext:** Es gibt keinen Schlüssel.
- **Grundschutz:** Jeder Dienst lässt seinen Nutzerschlüssel vom [Schlüsseldienst](../glossary/key-service.md) öffnen, wenn er ihn braucht. Vom Gerät kommt nichts.
- **Tresor:** Das Gerät hält den [Tresorschlüssel](../glossary/vault-key.md), leitet daraus den [Anfrage-Schlüssel](../glossary/request-key.md) R ab und schickt R mit jeder Anfrage an die Anwendung. Die Anwendung öffnet damit ihren Nutzerschlüssel und leitet einen [Teilschlüssel](../glossary/sub-key.md) für den KI-Dienst ab. Der KI-Dienst öffnet damit seinen Nutzerschlüssel, solange der Lauf läuft. Für [Rückrufe](../glossary/callback.md) gibt die Anwendung einen vom Schlüsseldienst verpackten [Rückruf-Umschlag](../glossary/callback-envelope.md) mit, der nur die Teilschlüssel trägt.

**Wenn du nur einen Dienst hast:** Dann entfallen die Teile, die nur der Weg zwischen zwei Diensten braucht: der [Deckname](../glossary/pseudonym.md), der Teilschlüssel für den zweiten Dienst und der Rückruf-Umschlag. Alles andere gilt unverändert: Nutzerschlüssel, Schlüsseldienst, Tresorschlüssel mit [Umschlägen](../glossary/envelope.md), Anfrage-Schlüssel je Anfrage und die Regel für Hintergrundläufe. Läuft die Arbeit asynchron in einem Arbeitsprozess, braucht dieser weiter ein [Lauf-Fach](../glossary/run-slot.md) für den Schlüssel.

## Wie es funktioniert

Beide Stufen teilen sich drei Schichten:

1. Der Inhalt ist mit dem [Nutzerschlüssel](../glossary/user-key.md) verschlüsselt.
2. Der Nutzerschlüssel liegt verpackt neben den Daten, in einem [Umschlag](../glossary/envelope.md).
3. Die Verpackung öffnet im Grundschutz der Schlüsseldienst, im Tresor ein Schlüssel, der nur auf dem Gerät des Nutzers liegt (der [Tresorschlüssel](../glossary/vault-key.md)).

Der Unterschied zwischen den Stufen ist allein, wer Schicht 3 öffnen kann. Das ist die Grundidee: Im Entwurf soll der Inhalt in beiden Stufen gleich verpackt werden, nur die Quelle des äußeren Schlüssels wechselt. Dieses Muster ist nicht neu. Ein Passwortmanager wie Bitwarden speichert zum Beispiel nur verpackte Schlüssel und Chiffretext; ein aus dem Master-Passwort abgeleiteter Schlüssel verpackt den Konto-Schlüssel, der die Daten schützt.[^bitwarden-whitepaper] Auch bei einem KI-Chat gibt es das: Beim Anbieter Proton liegt der Verlauf mit je einem Schlüssel je Eintrag, geschützt durch einen Hauptschlüssel des Nutzers, der vom Konto-Passwort entsperrt wird.[^proton-lumo]

Ein Beispiel aus dem Alltag: Nutzerin A schreibt abends mit einer [Figur](../glossary/figure.md). Im Grundschutz speichert die Anwendung den Chat verschlüsselt mit A's Nutzerschlüssel. Will sie ihn später lesen, bittet die Anwendung den Schlüsseldienst, den Schlüssel zu entpacken. Im Tresor schickt A's Gerät den Anfrage-Schlüssel mit jeder Anfrage mit. Den Inhalt dieser Daten öffnet der Schlüsseldienst nicht mehr; er bleibt aber im Spiel: Er verschlüsselt die Umschläge ruhend, verpackt den Rückruf-Umschlag, setzt die Marken des [Briefkastens](../glossary/mailbox.md) und bildet die Suchwerte (siehe [Ein Tresorschlüssel, drei Umschläge](vault-key.md)).

## Leitplanken, damit der Tresor später ohne Umbau draufpasst

Der Entwurf empfiehlt, den Grundschutz so zu bauen, dass der Tresor später ohne Umbau der Inhalte hinzukommt. Diese Anforderungen gelten im Entwurf als bindend:

- Immer ein Schlüssel je Nutzer, nie ein gemeinsamer.
- Die Verpackung trägt eine Art-Angabe (im Grundschutz nur „Schlüsseldienst“). Die Stelle, die einen Nutzerschlüssel öffnet, wählt die Quelle nach der Art, ohne dass Aufrufer sich ändern.
- Geöffnete Schlüssel einer Art dürfen festlegen, nur für die laufende Anfrage oder den laufenden [Lauf](../glossary/run.md) zu gelten und nie in den gemeinsamen Zwischenspeicher zu kommen.
- Eine Anfrage mit Anfrage-Schlüssel an ein Konto, das nicht von der Art Tresor ist, endet mit einem Fehler (409), statt still unter dem Grundschutz weiterzuschreiben ([Schlüssel nur während einer Anfrage oder eines Laufs](key-per-request.md)).
- Ein eigener Fehlertyp „Konto gesperrt“ trennt den Fall „Schlüssel dieses Kontos nicht öffenbar“ vom Fall „Schlüsseldienst nicht erreichbar“.
- Kein Code liest Inhalte am Baustein vorbei (kein SQL auf Klartext). Das prüft ein Test oder eine Abhängigkeitsregel.
- Der Schlüsselwechsel je Nutzer ist ein wiederaufnehmbarer Ablauf mit Stand-Abfrage; Nachverschlüsseln lässt sich auf ein Konto begrenzen.
- Beim späteren Einschalten des Tresors entsteht ein neuer Nutzerschlüssel, und der Bestand wird neu verschlüsselt. Nur den alten Schlüssel neu zu verpacken, genügt nicht, weil Sicherungen den alten Nutzerschlüssel noch in der Verpackung des Schlüsseldienstes enthalten. Mehr dazu in [Ein Tresorschlüssel, drei Umschläge](vault-key.md).

Ob der Tresor wahlweise oder für alle gilt, ist eine eigene Wahl: [Tresor wahlweise oder für alle?](../decisions/vault-optional-or-all.md). Der Entwurf empfiehlt es wahlweise; ob später für alle, ist offen.

## Was es nicht leistet

Die Stufen sagen nichts über Wege, auf denen Klartext außerhalb der verschlüsselten Spalten entsteht (Zwischenspeicher, Protokolle, Hintergrundläufe, Verwaltungsansichten). Jeder solche Weg ist ein eigener Prüfpunkt: [Prüfliste: jeden Leser gegen den Schlüssel prüfen](../reference/key-reach-checklist.md). Beide Stufen sind außerdem kein Ende-zu-Ende-Schutz, weil die KI auf dem Server rechnet (siehe [Bedrohungsbild](threat-model.md)). Und: Öffentliche Daten (zum Beispiel die KI-Figuren selbst, die öffentlich sichtbar sind) bleiben lesbar, damit Suche und Anzeige funktionieren. Die Regel, welche Zeile verschlüsselt wird, liegt in der Anwendung, nicht im Baustein.

Weiter mit [Schlüssel je Nutzer und Umschläge](per-user-keys.md).

## Stand

**Empfohlen:**

- Zwei Stufen über der Vergleichsstufe Klartext, Grundschutz für alle Konten, Tresor wählbar je Konto.
- Die Leitplanken oben gelten als bindend für den Grundschutz.

**Typische übersehene Stellen:**

- Siehe [Arten von Fundstellen](../reference/key-reach-checklist.md#arten-von-fundstellen), besonders „Vorhandene Verschlüsselung mit falschem Schlüssel“.

**Ungeprüft oder offen:**

- Ob der Tresor später für alle gelten soll, ist offen.
- Ob im Grundschutz wirklich keine Funktion wegfällt, ist ungeprüft; Ausnahmen wie die Suche mit Obergrenze, die Volltextsuche der Verwaltung und die Sortierung nach verschlüsselten Feldern sind absehbar.
- Die Aussagen über Bitwarden und Proton sind deren eigene Angaben; unabhängig geprüft ist das hier nicht.

[^bitwarden-whitepaper]: Bitwarden Security White Paper, https://bitwarden.com/help/bitwarden-security-white-paper/
[^proton-lumo]: Proton, Lumo security model, https://proton.me/blog/lumo-security-model
