---
id: bundle:approach
type: reference
title: Haltung
description: 'Wie dieses Bundle gemeint ist: Vorschlag mit sicheren Lücken, Stand der Seiten, Umgang für Agenten.'
status: stable
generated: { by: claude/sonnet-5.5, at: 2026-12-09T06:23:35+01:00 }
---

# Wie diese Bundles gemeint sind

## Wozu

Die Bundles erklären Wissen zu technischen Abläufen, vor allem das Warum dahinter. Erfahrung steht als allgemeine Lehre da, ohne Projekte, Kunden oder Ist-Zustände. Sie führen dich zu deiner eigenen Entscheidung: Wo es mehrere Wege gibt, stehen Optionen mit ihren Kosten, eine Empfehlung mit Begründung und der Hinweis „Wähle stattdessen …, wenn …“. Zugleich sind sie ein Leitfaden, um Bausteine in dein eigenes Projekt zu übernehmen.

## Wie ehrlich

Ein Bundle ist ein Vorschlag, kein Rezept und kein Versprechen. Es sind mit Sicherheit Lücken drin, auch solche, die wir noch nicht gefunden haben. Der `status` einer Seite sagt, wie weit sie ist:

- `draft`: noch Entwurf: unvollständig, Platzhalter oder bewusst als ungeprüft markiert; was genau, sagt das Bundle.
- `stable`: ausgearbeitet; nicht erprobt und nicht Datei für Datei abgenommen.
- `deprecated`: abgelöst; der Nachfolger ist verlinkt.

Was belegt ist, trägt eine Quelle. Eigene Folgerungen stehen als solche da. Grenzen und ungeprüfte Annahmen stehen offen im Text.

## Woher das Wissen kommt

Das Wissen stammt aus eigener Praxis und aus Quellen. Die Praxis ist verallgemeinert; Namen nennen wir nicht.

## Wie du ein Bundle nutzt

Starte mit der [README](README.md) und dem Inhaltsverzeichnis in [index.md](index.md). Prüfe jede Entscheidung auf deine eigene Lage, denn unsere Empfehlung passt nicht überall. Was sich seit deiner letzten Lektüre geändert hat, steht in [log.md](log.md).

## Für Agenten

Lies ein Bundle über seine README und `index.md`. Lege Entscheidungen dem Menschen als Optionen vor, statt sie als Vorgabe zu übernehmen. Beachte den `status` und die genannten Grenzen und gib sie weiter.

## Woran du erkennst, dass eine Seite dieser Haltung nicht folgt

- Sie klingt nach Produkt oder Versprechen, etwa „löst alle Probleme“ oder „sicher“ ohne Einschränkung.
- Sie ist offensichtlich ein Entwurf, trägt aber nicht `status: draft`.
- Sie stellt eine eigene Folgerung als Tatsache hin, ohne Quelle.
- Sie verschweigt Grenzen oder ungeprüfte Annahmen.

Triffst du so etwas an, trau der Seite nicht blind und melde es.

## Fehler melden

Fehler und bessere Wege sind erwünscht. Melde sie über den Ort, von dem du das Bundle hast.
