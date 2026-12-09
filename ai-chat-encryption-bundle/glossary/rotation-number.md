---
id: term:rotation-number
type: term
title: "Wechselnummer"
term_de: "Wechselnummer"
description: "Der Zähler n, mit dem der Anfrage-Schlüssel R nach einer Frist wechselt; nicht geheim und nicht zu verwechseln mit einem Lauf des KI-Dienstes."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:key-per-request
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-09T13:33:19+01:00 }
---

# Wechselnummer

Der Zähler n im [Anfrage-Schlüssel](request-key.md) R_n = HKDF(Tresorschlüssel, „request“ und n). Er zählt die Wechsel von R und hat nichts mit einem [Lauf](run.md) des KI-Dienstes zu tun. Die Nummer ist nicht geheim; der Server speichert sie neben der Verpackung, und andere Geräte erfahren sie von ihm. Ein neuer [Tresorschlüssel](vault-key.md) beginnt wieder bei 0. Siehe [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md).
