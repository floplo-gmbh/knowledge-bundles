---
id: term:key-service
type: term
title: "Schlüsseldienst"
term_de: "Schlüsseldienst"
description: "Ein eigener Server, der Schlüssel verpackt und entpackt, ohne sie herauszugeben."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:key-service
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T12:35:07+01:00 }
---

# Schlüsseldienst

Ein eigener, vom Anwendungsserver getrennter Server, der Schlüssel verpackt und entpackt, ohne sie herauszugeben. Er hat je Zweck einen eigenen Schlüssel und getrennte Zugänge je Rolle. Nur die Anwendung und der KI-Dienst dürfen ihn aufrufen, jeder mit eigenem Bereich und eigenen Schlüsseln (Umschläge der Anwendung entpackt nur die Anwendung); ein [Lauf](run.md) löst dabei mehrere Aufrufe aus, denn bei jedem [Rückruf](callback.md) entpackt die Anwendung einen [Umschlag](envelope.md). Er gehört zum [Grundschutz](baseline-protection.md). Siehe [Getrennter Schlüsseldienst](../concepts/key-service.md).
