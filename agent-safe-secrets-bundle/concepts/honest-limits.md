---
id: concept:honest-limits
type: concept
title: "Grundsatz 9: Grenzen offen sagen"
description: "Ein Schutzmuster dokumentiert seine Grenzen offen, damit niemand mehr Sicherheit annimmt, als es liefert."
tags: [grundsatz]
relations:
  - predicate: uses
    target: concept:threat-model
  - predicate: decided_in
    target: decision:sandbox
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02T14:59:56+01:00 }
---

# Grundsatz 9: Grenzen offen sagen

## Worum es geht

Jedes Schutzverfahren hat Grenzen. Dieses hier sagt sie **offen** und an einer festen Stelle: Was es leistet, was es nicht leistet, und welche Annahmen dahinterstehen. Die gesammelte Liste steht in [Grenzen des Musters](../reference/limits.md). Jeder der übrigen Grundsätze benennt zusätzlich seine eigene Grenze.

## Warum

Ein Verfahren, das mehr zu versprechen scheint, als es hält, ist gefährlicher als eines mit ehrlich benannten Lücken. Wer die Grenze kennt, ergänzt eine Sandbox, schult den Umgang mit der Berührung oder wählt ein anderes Mittel. Wer sie nicht kennt, verlässt sich auf Schutz, der nicht da ist. Das gilt besonders gegenüber einem [Coding-Agenten](../glossary/coding-agent.md), der als derselbe Benutzer läuft (siehe [Bedrohungsmodell](threat-model.md)).

## Entscheidungen, die du triffst

- **Welche Restrisiken akzeptierst du bewusst?** Schreibe sie auf, mit Begründung. Ein bewusst akzeptiertes Risiko ist besser als ein unbemerktes.
- **Welche Grenze schließt du zusätzlich?** Etwa mit einer Sandbox oder einem getrennten Benutzer (siehe [Sandbox oder getrennter Benutzer](../decisions/sandbox.md)).

## Grenzen

- Offene Grenzen schließen keine Lücke. Sie machen sie nur sichtbar.
- Eine Liste veraltet. Neue Plattformen, Werkzeuge und Angriffe verschieben die Grenzen, und die Liste muss mitgepflegt werden.
- Bekannte Grenzen sind erst dann tragbar, wenn man merkt, dass sie ausgenutzt wurden, und weiß, was dann zu tun ist. Das behandelt [Grundsatz 10](accountability.md).

Weiter: [Grundsatz 10: Zugriffe nachvollziehen und Kompromittierung planen](accountability.md).
