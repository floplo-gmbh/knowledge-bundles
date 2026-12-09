---
id: decision:D-022-single-invocation-runs
type: decision
title: Single-Invocation-Runs ohne Step-Maschinerie
description: Single-Invocation-Runs ohne Step-Maschinerie
tags: [entscheidung]
relations:
- predicate: constrains
  target: concept:audit-chain
- predicate: specified_in
  target: blueprint:kap-05
- predicate: taught_in
  target: guide:schritt-02
status: stable
generated: { by: claude/sonnet-5.5, at: 2026-12-08T12:00:00+01:00 }
---

# D-022 — Single-Invocation-Runs ohne Step-Maschinerie

## Kontext

Das Prinzip „Alles ist ein [Run](../glossary/run.md)" plus die Step-Kette als Rückgrat — muss dann ein 1-Call-Klassifikator die Step-Maschinerie durchlaufen?

## Alternativen

1. **Loop-Zwang für alles** — Zeremonie ohne Nutzen; jeder Task-Runner schleppt Runtime-Gewicht.
2. **Definierte Ausnahme:** die Step-Kette ist Pflicht für Runtime-Runs; Single-Invocation-Runs führen `LlmCall` direkt am Run (`stepId` NULL).

## Entscheidung

Variante 2. Merksatz: „Alles ist ein Run" heißt nicht „alles ist eine Loop" — die Step-Kette ist das Rückgrat der Loop, nicht des Audits.

## Konsequenzen

- Positiv: Klassifikatoren, Embeddings und Titel-Jobs bleiben leichtgewichtig bei vollem Audit.
- Negativ: zwei Lesepfade im Datenmodell ([Call](../glossary/call.md) via [Step](../glossary/step.md) vs. direkt) — durch `stepId?` sauber unterscheidbar.
