---
id: term:control-flow
type: term
title: "Steuer-Ablauf"
term_de: "Steuer-Ablauf"
description: "Einer der fünf Abläufe, die den Tresorschlüssel selbst brauchen: Tresor ein, Tresor aus, Alle anderen Geräte sperren, Umschläge ändern, Schlüssel erneuern."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:key-per-request
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-09T13:33:19+01:00 }
---

# Steuer-Ablauf

Einer der fünf Abläufe, die den [Tresorschlüssel](vault-key.md) selbst brauchen: Tresor einschalten, Tresor ausschalten, „Alle anderen Geräte sperren“, Umschläge ändern und Schlüssel erneuern. Der regelmäßige Wechsel des [Anfrage-Schlüssels](request-key.md) gehört nicht dazu. Alle anderen Abläufe kommen mit dem [Anfrage-Schlüssel](request-key.md) aus, damit ein Leck auf einer Inhaltsroute nicht reicht, um den [Tresor](vault.md) auszuschalten oder neu zu verpacken. Siehe [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md).
