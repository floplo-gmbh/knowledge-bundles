---
id: term:recovery-words
type: term
title: "Wiederherstellungswörter"
term_de: "Wiederherstellungswörter"
description: "Wörter aus einer festen Liste, die einen Umschlag des Tresorschlüssels öffnen, wenn Passwort und Passkey fehlen."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:vault-key
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T12:18:49+01:00 }
---

# Wiederherstellungswörter

Eine Folge von Wörtern aus einer festen Liste, die einen [Umschlag](envelope.md) des [Tresorschlüssels](vault-key.md) öffnet, wenn Passwort und [Passkey](passkey.md) fehlen. Der empfohlene Startwert sind fünf Wörter aus einer Liste mit 7776 Wörtern (64,6 Bit, eigene Rechnung). Eine [Schlüsselableitung](key-derivation.md) macht das Durchprobieren teuer. Siehe [Ein Tresorschlüssel, drei Umschläge](../concepts/vault-key.md) und [Wie viele Wiederherstellungswörter?](../decisions/recovery-word-count.md).
