---
id: decision:D-016-returns-untrusted-content
type: decision
title: returnsUntrustedContent ist eine Tool-Eigenschaft, keine MCP-Eigenschaft
description: returnsUntrustedContent ist eine Tool-Eigenschaft, keine MCP-Eigenschaft
tags: [entscheidung]
relations:
- predicate: constrains
  target: concept:untrusted-content-envelope
- predicate: specified_in
  target: blueprint:kap-06
- predicate: taught_in
  target: guide:schritt-07
status: stable
generated: { by: claude/sonnet-5.5, at: 2026-12-08T12:00:00+01:00 }
---

# D-016 — returnsUntrustedContent ist eine Tool-Eigenschaft, keine MCP-Eigenschaft

## Kontext

Der Daten-Envelope gegen Prompt-Injection war ursprünglich an MCP-Vertrauensstufen geknüpft. Aber ein *internes* web_fetch liefert genauso fremden Inhalt — und selbst das Referenzszenario (E-Mail-Agent) liest externe Mails.

## Alternativen

1. **Envelope nur für untrusted MCP-Server** — falsche Achse: schützt den Transportweg, nicht die Datenquelle.
2. **Flag am Tool-Deskriptor:** `returnsUntrustedContent`; der Envelope greift flag-basiert; untrusted MCP-Server setzen es als Default, interne [Tools](../glossary/tool.md) (web_fetch, web_search, email_read) explizit.

## Entscheidung

Variante 2. Vertrauen ist eine Eigenschaft der Datenquelle, nicht des Transportwegs.

## Konsequenzen

- Positiv: Web-Tools sind ab Tag 1 geschützt — lange bevor MCP existiert; ein Mechanismus für alle Quellen.
- Negativ: keine perfekte Injection-Abwehr (die existiert nicht) — die etablierte Baseline.
