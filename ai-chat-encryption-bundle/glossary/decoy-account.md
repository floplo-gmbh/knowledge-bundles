---
id: term:decoy-account
type: term
title: "Köder-Konto"
term_de: "Köder-Konto"
description: "Ein Konto, das niemand benutzt und kein planmäßiger Hintergrundlauf anfasst; jeder Abruf seines Schlüssels ist ein Alarm."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:account-brake
status: draft
generated: { by: claude/fable-5.2, at: 2026-12-09T09:26:20+01:00 }
---

# Köder-Konto

Ein Konto, das niemand benutzt und das kein planmäßiger [Hintergrundlauf](background-run.md) anfasst. Wird sein Schlüssel beim [Schlüsseldienst](key-service.md) abgerufen, kann das nur ein Fehler oder ein Angreifer sein; der Abruf meldet deshalb sofort, ohne Schwelle. Die Liste der Köder kennt nur die Stelle, die den Abruf sieht. Siehe [Bremse nach Konten vor dem Schlüsseldienst](../concepts/account-brake.md).
