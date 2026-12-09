---
id: term:read-window
type: term
title: "Lesefenster"
term_de: "Lesefenster"
description: "Die Zeit, in der der Server Klartext lesen kann, weil ihm der Schlüssel für eine Anfrage oder einen Lauf vorliegt; bei einem Lauf Wartefrist plus Lauf-Frist plus kurzer Nachlauf des Puffers."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:key-per-request
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T14:18:51+01:00 }
---

# Lesefenster

Die Zeit, in der der Server Klartext lesen kann: während einer Anfrage und während des [Laufs](run.md), den sie auslöst, dazu kurz beim Abholen eines fertigen Hintergrundbildes. Das Lesefenster eines Laufs ist Wartefrist plus Lauf-Frist, dazu der kurze Nachlauf des Puffers für gestreamte Antworten. Im [Tresor](vault.md) bleibt dieses Fenster bewusst bestehen, weil die KI Klartext braucht. Siehe [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md).
