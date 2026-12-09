---
id: term:sub-key
type: term
title: "Teilschlüssel"
term_de: "Teilschlüssel"
description: "Ein aus dem Anfrage-Schlüssel abgeleiteter Schlüssel für genau einen Zweck, den ein Dienst für eine Anfrage bekommt."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:key-per-request
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T13:59:07+01:00 }
---

# Teilschlüssel

Ein aus dem [Anfrage-Schlüssel](request-key.md) R abgeleiteter Schlüssel für genau einen Zweck, etwa HKDF(R, „ai“) für den KI-Dienst. Der Dienst hat ihn nur für die Dauer der Anfrage und des [Laufs](run.md), den sie auslöst, und kennt so weder R noch den [Tresorschlüssel](vault-key.md). Siehe [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md).
