---
id: blueprint:kap-17
type: blueprint
title: Gap-Analyse & Migrations-Roadmap
description: 'Anleitung, ein bestehendes System gegen den Blueprint abzugleichen: was bleibt, was wird refaktoriert, was fehlt — und in welcher Reihenfolge.'
tags: [norm]
relations:
- predicate: part_of
  target: bundle:llm-system
- predicate: decided_in
  target: decision:D-028-action-paritaet
- predicate: decided_in
  target: decision:D-030-audit-aufrufer-dimension
- predicate: decided_in
  target: decision:D-031-progressive-offenlegung
- predicate: decided_in
  target: decision:D-033-resource-scope-kaskade
- predicate: decided_in
  target: decision:D-039-mcp-server-und-a2a
- predicate: decided_in
  target: decision:D-015-deltas-nicht-persistieren
- predicate: decided_in
  target: decision:D-016-returns-untrusted-content
- predicate: decided_in
  target: decision:D-022-single-invocation-runs
- predicate: decided_in
  target: decision:D-023-payload-blob-empfehlung
- predicate: decided_in
  target: decision:D-014-loop-ownership
status: stable
generated: { by: claude/sonnet-5.5, at: 2026-12-08T12:00:00+01:00 }
source: Erstkonsolidierung des Blueprints
---

## 17. Gap-Analyse & Migrations-Roadmap

### Zweck
Wer schon ein System mit LLM-Funktionen betreibt, baut den Blueprint nicht auf der grünen Wiese, sondern gleicht ihn mit dem Bestand ab. Die Gap-Analyse macht diesen Abgleich nachvollziehbar: Sie hält fest, was bleiben kann, was umgebaut werden muss und was fehlt, und ordnet die Arbeit in eine Reihenfolge. Dieses Kapitel beschreibt das Vorgehen; es enthält bewusst keine Ergebnisse eines konkreten Systems, damit es für jedes System gilt.

### Vorgehen
1. **Bestand aus dem Code erheben, nicht aus der Dokumentation.** Zu jedem Kapitel des Blueprints (Kap. 1–15) wird geprüft, was das System tatsächlich tut. Dokumentation und Erinnerung sind Hinweise, der Code ist der Beleg. Gesucht wird auch negativ: Wer behauptet, es gebe keine Wiederholungslogik, sucht gezielt danach und notiert, wo er gesucht hat.
2. **Jeden Befund einer von vier Klassen zuordnen.**
   - *Bleibt:* erfüllt die Norm, auch wenn es anders heißt oder gebaut ist.
   - *Refaktorieren:* die Fähigkeit ist da, aber an der falschen Stelle oder in der falschen Form (zum Beispiel eine Tool-Schleife, die ein Fremd-SDK besitzt).
   - *Fehlt:* die Fähigkeit existiert nicht und muss neu gebaut werden.
   - *Bewusste Abweichung:* das System weicht ab und soll es auch. Jede Abweichung wird mit Grund festgehalten (siehe Kap. 1, Migrationsfreundlichkeit), damit sie später keine Überraschung ist.
3. **Die Umsetzungs-Checkliste ausfüllen.** Die Technikfragen aus Kap. 16 werden für das System beantwortet. Offene Fragen sind Lücken, die vor dem Bauen geklärt werden müssen.
4. **Abhängigkeiten zwischen den Lücken benennen.** Manche Korrekturen funktionieren nur gemeinsam; einzeln ausgeliefert verschlechtern sie das Verhalten (zum Beispiel eine neue Zeitbasis für Run-Timeouts ohne die zugehörige Suspend-Frist, [D-065](../decisions/D-065-zeitbasis-und-suspend-frist.md)). Solche Gruppen bilden ein gemeinsames Arbeitspaket.
5. **Priorisieren.** Die Reihenfolge ergibt sich aus drei Fragen: Was blockiert alles andere (Fundament wie Audit-Datenmodell und Runtime)? Was ist später teuer nachzurüsten (Eigentümerschaft der Schleife, Trennung von Daten und Anweisungen)? Was bringt früh sichtbaren Nutzen? Das Ergebnis sind Stufen, etwa P0 für Fundament und Sicherheit bis P4 für Komfort, jede mit einem überprüfbaren Abschlusskriterium.
6. **Als Roadmap festhalten.** Je Stufe: Umfang, Abhängigkeiten, Abschlusskriterium und welche Prüfungen des Bundles danach grün sein sollen. Die Roadmap ist ein lebendes Dokument des Projekts und gehört nicht in den Blueprint.

### Typische Funde
Bei Migrationen tauchen häufig dieselben Stellen auf: eine Tool-Schleife, die von einem Fremd-SDK besessen wird und sich nicht dekorieren lässt ([D-014](../decisions/D-014-loop-ownership.md)); Deltas, die persistiert werden, obwohl nur der Endzustand zählt ([D-015](../decisions/D-015-deltas-nicht-persistieren.md)); Tool-Ergebnisse ohne Kennzeichnung fremder Inhalte ([D-016](../decisions/D-016-returns-untrusted-content.md)); Einzelaufrufe, die unnötig durch die volle Step-Maschinerie laufen ([D-022](../decisions/D-022-single-invocation-runs.md)); ein fest vorgeschriebenes Speicherschema statt der Anforderung dahinter ([D-023](../decisions/D-023-payload-blob-empfehlung.md)). Andere Fragen entscheiden sich an den Kanälen: Eine Operation, die nur über die Oberfläche erreichbar ist, verletzt die Action-Parität ([D-028](../decisions/D-028-action-paritaet.md)), und fehlt die Aufrufer-Dimension im Audit, ist unklar, wer gehandelt hat ([D-030](../decisions/D-030-audit-aufrufer-dimension.md)).

### Vorlage
Eine Gliederung zum Ausfüllen steht in der [Gap-Analyse-Vorlage](../examples/gap-analyse-vorlage.md); der Einstieg für bestehende Systeme steht am Ende von [Schritt 10](../guide/schritt-10-autonomer-agent.md).

### Verknüpfte Knoten

**Entscheidungen (Warum so?):** [D-014](../decisions/D-014-loop-ownership.md) · [D-015](../decisions/D-015-deltas-nicht-persistieren.md) · [D-016](../decisions/D-016-returns-untrusted-content.md) · [D-022](../decisions/D-022-single-invocation-runs.md) · [D-023](../decisions/D-023-payload-blob-empfehlung.md) · [D-028](../decisions/D-028-action-paritaet.md) · [D-030](../decisions/D-030-audit-aufrufer-dimension.md) · [D-031](../decisions/D-031-progressive-offenlegung.md) · [D-033](../decisions/D-033-resource-scope-kaskade.md) · [D-039](../decisions/D-039-mcp-server-und-a2a.md)
