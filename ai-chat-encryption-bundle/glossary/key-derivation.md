---
id: term:key-derivation
type: term
title: "Schlüsselableitung"
term_de: "Schlüsselableitung"
description: "Ein absichtlich langsames Rechenverfahren, das aus einem Passwort oder Wörtercode einen Schlüssel macht."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:vault-key
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T12:18:49+01:00 }
sources:
  - id: owasp-pw
    resource: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
    title: "OWASP Password Storage Cheat Sheet"
---

# Schlüsselableitung

Ein Rechenverfahren, das aus einem Passwort oder einem Wörtercode einen Schlüssel bildet und dabei absichtlich Zeit und Speicher verbraucht, zum Beispiel Argon2id. So wird Durchprobieren teuer. OWASP nennt als Mindestwerte für Argon2id unter anderem 19 MiB Speicher mit 2 Durchläufen.[^owasp-pw] Siehe [Ein Tresorschlüssel, drei Umschläge](../concepts/vault-key.md).

[^owasp-pw]: OWASP Password Storage Cheat Sheet, https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
