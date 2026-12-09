---
id: decision:D-023-payload-blob-empfehlung
type: decision
title: Payload-Blob-Entity als Empfehlung, nicht als Vorgabe
description: Payload-Blob-Entity als Empfehlung, nicht als Vorgabe
tags: [entscheidung]
relations:
- predicate: constrains
  target: concept:audit-chain
- predicate: specified_in
  target: blueprint:kap-05
status: stable
generated: { by: claude/sonnet-5.5, at: 2026-12-08T12:00:00+01:00 }
---

# D-023 — Payload-Blob-Entity als Empfehlung, nicht als Vorgabe

## Kontext

Der Blueprint fordert Speicherneutralität — und schrieb zugleich ein konkretes LlmPayloadBlob-Entity vor. Eine Umsetzung mit Inline-Referenzen und Ablage in einem Objektspeicher erfüllt den Zweck ebenso, ohne das Entity.

## Alternativen

1. **Entity als Pflicht** — verletzt das eigene Prinzip; erzwingt Schema ohne Mehrwert.
2. **Anforderung statt Schema:** [Payloads](../glossary/payload.md) als austauschbare, verschlüsselte Storage-Referenz, entkoppelt von [Call](../glossary/call.md)/ToolExecution; das Blob-Entity als Empfehlung bei Payload-Sharing/Dedup, Inline-Refs zulässig.

## Entscheidung

Variante 2.

## Konsequenzen

- Positiv: der Blueprint ist konsistent mit sich selbst; solche Umsetzungen sind konform und keine Abweichung vom Blueprint.
- Negativ: keine — die Anforderung (Entkopplung, Verschlüsselung, Austauschbarkeit) bleibt voll bestehen.
