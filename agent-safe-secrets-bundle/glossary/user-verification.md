---
id: term:user-verification
type: term
title: "Nutzerverifikation"
term_de: "Nutzerverifikation"
description: "Die Prüfung, dass die richtige Person vor dem Gerät steht, etwa per PIN oder Biometrie. Sie geht über die bloße Anwesenheit hinaus."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:human-proof
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02T14:59:56+01:00 }
sources:
  - id: webauthn-3
    resource: https://www.w3.org/TR/webauthn-3/
    title: Web Authentication Level 3 (W3C)
  - id: nist-800-63b
    resource: https://pages.nist.gov/800-63-4/sp800-63b.html
    title: NIST SP 800-63B-4, Authentication and Authenticator Management
---

# Nutzerverifikation

Die Prüfung, dass die richtige Person das Gerät bedient, etwa durch eine PIN oder Biometrie. Davon zu unterscheiden ist die **Anwesenheit**: Sie belegt nur, dass jemand das Gerät berührt hat, etwa durch Druck auf eine Taste. Ein [Mensch-Nachweis](human-proof.md) kann das eine oder das andere sein. Siehe [Grundsatz 5](../concepts/human-proof.md).
