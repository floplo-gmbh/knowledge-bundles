---
id: term:e2e
type: term
title: "Ende-zu-Ende-Verschlüsselung"
term_de: "Ende-zu-Ende-Verschlüsselung"
description: "Verschlüsselung, bei der nur die beiden Endpunkte den Klartext sehen; hier nicht gegeben."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:threat-model
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T12:18:49+01:00 }
sources:
  - id: lumo
    resource: https://proton.me/blog/lumo-security-model
    title: "Proton, Lumo security model"
---

# Ende-zu-Ende-Verschlüsselung

Verschlüsselung, bei der nur Absender und Empfänger den Klartext sehen. Sie ist hier nicht möglich, weil das Modell auf dem Server rechnet und Klartext braucht. Auch Proton nennt sein Verfahren für einen KI-Chat deshalb nicht klassisch Ende-zu-Ende.[^lumo] Siehe [Bedrohungsbild](../concepts/threat-model.md).

[^lumo]: Proton, Lumo security model, https://proton.me/blog/lumo-security-model
