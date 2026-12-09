---
id: term:callback-envelope
type: term
title: "Rückruf-Umschlag"
term_de: "Rückruf-Umschlag"
description: "Der verpackte Umschlag, den der KI-Dienst bei Rückrufen zurückreicht; er trägt nur die zwei Teilschlüssel, nicht den Nutzerschlüssel."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:key-per-request
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-08T16:56:27+01:00 }
---

# Rückruf-Umschlag

Der [Umschlag](envelope.md), den die Anwendung beim Start eines [Laufs](run.md) mitgibt und den der KI-Dienst bei [Rückrufen](callback.md) zurückreicht. Er trägt die zwei [Teilschlüssel](sub-key.md) für Anwendung und KI-Dienst, Konto und Ablaufzeit, nicht den [Nutzerschlüssel](user-key.md). Der [Schlüsseldienst](key-service.md) verpackt ihn mit einem eigenen [Zweck-Schlüssel](purpose-key.md); nur die Anwendung kann ihn entpacken, der KI-Dienst nicht. Seine Grenze steht in den [Grenzen je Schutzstufe](../reference/limits.md). Siehe [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md).
