---
id: term:baseline-protection
type: term
title: "Grundschutz"
term_de: "Grundschutz"
description: "Die Schutzstufe mit einem Schlüssel je Nutzer, den ein getrennter Schlüsseldienst verpackt."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:protection-levels
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T14:18:51+01:00 }
---

# Grundschutz

Die [Schutzstufe](protection-level.md), bei der jedes Konto einen eigenen [Nutzerschlüssel](user-key.md) hat und ein getrennter [Schlüsseldienst](key-service.md) ihn öffnet. Ein Abzug der Datenbank soll keine Chat-Inhalte verraten (Metadaten bleiben lesbar), der Betreiber kann aber alles lesen; seine Verwaltung tut es nur mit Freigabe und Protokoll. Siehe [Drei Schutzstufen](../concepts/protection-levels.md).
