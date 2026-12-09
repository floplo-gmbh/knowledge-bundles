---
id: term:passkey
type: term
title: "Passkey"
term_de: "Passkey"
description: "Ein Anmeldeschlüssel auf dem Gerät, der über die PRF-Erweiterung einen Zufallswert zum Öffnen eines Umschlags liefern kann."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:vault-key
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T12:18:49+01:00 }
sources:
  - id: mdn-prf
    resource: https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API/WebAuthn_extensions
    title: "MDN, WebAuthn extensions (prf)"
---

# Passkey

Ein Anmeldeschlüssel auf dem Gerät. Über die PRF-Erweiterung von WebAuthn liefert er je Eingabewert einen stabilen Zufallswert, der einen [Umschlag](envelope.md) des [Tresorschlüssels](vault-key.md) öffnen kann.[^mdn-prf] Ob dieser Wert bei synchronisierten Passkeys über Geräte gleich bleibt, ist in den gesichteten Quellen nicht belegt; der Gerätetest steht aus (siehe [Grenzen je Schutzstufe](../reference/limits.md)). Siehe [Ein Tresorschlüssel, drei Umschläge](../concepts/vault-key.md).

[^mdn-prf]: MDN, WebAuthn extensions (prf), https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API/WebAuthn_extensions
