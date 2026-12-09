---
id: term:proof-value
type: term
title: "Nachweiswert"
term_de: "Nachweiswert"
description: "Ein Wert, den der Browser aus dem Ergebnis der Schlüsselableitung neben dem Schlüssel des Umschlags bildet und an den Server schickt, damit dieser den Umschlag nur gegen Nachweis herausgibt."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:vault-key
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-09T13:33:19+01:00 }
---

# Nachweiswert

Aus dem Ergebnis der [Schlüsselableitung](key-derivation.md) bildet der Browser per HKDF zwei getrennte Werte: den Schlüssel des [Umschlags](envelope.md), der im Browser bleibt, und den Nachweiswert, der an den Server geht. Aus dem Nachweiswert lässt sich der Schlüssel des Umschlags nicht berechnen. Der Server speichert nur einen Hash des Nachweiswerts und gibt den Umschlag nur bei einem Treffer heraus; Fehlversuche zählt er. Siehe [Ein Tresorschlüssel, drei Umschläge](../concepts/vault-key.md).
