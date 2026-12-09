---
id: term:vault
type: term
title: "Tresor"
term_de: "Tresor"
description: "Die Schutzstufe, bei der der Tresorschlüssel nur beim Nutzer liegt und der Server den Anfrage-Schlüssel nur während einer Anfrage und im Lauf nur Teilschlüssel kennt."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:protection-levels
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T13:59:07+01:00 }
---

# Tresor

Die [Schutzstufe](protection-level.md), bei der der [Tresorschlüssel](vault-key.md) beim Nutzer liegt und der Server nur für die Dauer einer Anfrage den [Anfrage-Schlüssel](request-key.md) und während eines [Laufs](run.md) nur daraus abgeleitete [Teilschlüssel](sub-key.md) kennt; den Tresorschlüssel selbst bekommen nur die [Steuer-Abläufe](control-flow.md). Das ist keine [Ende-zu-Ende-Verschlüsselung](e2e.md), weil die KI auf dem Server rechnet. Siehe [Drei Schutzstufen](../concepts/protection-levels.md).
