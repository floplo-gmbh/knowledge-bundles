---
id: concept:accountability
type: concept
title: "Grundsatz 10: Zugriffe nachvollziehen und Kompromittierung planen"
description: "Jede Freigabe und Entschlüsselung hinterlässt eine Spur, für den Ernstfall liegt ein Plan bereit, und Secrets werden dort gesucht, wo sie ungewollt landen."
tags: [grundsatz]
relations:
  - predicate: uses
    target: concept:guard-process
  - predicate: uses
    target: concept:defense-layers
  - predicate: uses
    target: concept:honest-limits
status: stable
generated: { by: claude/opus-5.5, at: 2026-12-02T14:59:56+01:00 }
sources:
  - id: owasp-secrets
    resource: https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html
    title: OWASP Secrets Management Cheat Sheet
  - id: nist-800-57
    resource: https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final
    title: NIST SP 800-57 Part 1 Rev. 5, Recommendation for Key Management
  - id: openssf-concise
    resource: https://best.openssf.org/Concise-Guide-for-Developing-More-Secure-Software
    title: OpenSSF Concise Guide for Developing More Secure Software
  - id: sops-key-management
    resource: https://getsops.io/docs/usage/key-management/
    title: SOPS Docs, Key management
  - id: session-history
    resource: https://www.backslash.security/blog/secrets-in-ai-agent-session-history
    title: "Your Keys Have a Second Home: Your AI Agent's Session History"
---

# Grundsatz 10: Zugriffe nachvollziehen und Kompromittierung planen

## Worum es geht

Die übrigen Grundsätze verhindern. Dieser hier sorgt dafür, dass man **merkt** und **handeln kann**, wenn die Verhinderung versagt. Drei Dinge gehören dazu:

- **Ein Protokoll je Freigabe und Entschlüsselung.** Es hält fest, wer wann welches Secret wofür freigegeben oder entschlüsselt hat. Das [Wächter](../glossary/guard.md)-Muster aus [Grundsatz 4](guard-process.md) ist der natürliche Ort dafür, weil jede Entschlüsselung durch ihn läuft.
- **Ein dokumentierter Plan für den Ernstfall.** Er sagt, was zu tun ist, wenn ein Schlüssel oder ein Wert abgeflossen sein könnte: Wer entscheidet, was wird als Erstes gesperrt, wo wird rotiert, wer wird informiert.
- **Suchen, wo Secrets ungewollt landen.** Vor dem Commit, in der bestehenden Historie und in den Sitzungsverläufen und lokalen Einstellungsdateien der [Coding-Agenten](../glossary/coding-agent.md).

## Warum

Der Schutz in diesem Bundle wirkt gegen Versehen und Umwege, nicht gegen einen entschlossenen Angreifer mit denselben Rechten (siehe [Bedrohungsmodell](threat-model.md)). Wo keine harte Grenze besteht, entscheidet die Entdeckung darüber, wie groß der Schaden wird.

Die gängigen Standards sehen das ebenso. Das OWASP Secrets Management Cheat Sheet verlangt ein Protokoll der Zugriffe und rät, bei Verdacht sofort zu rotieren. NIST SP 800-57 Teil 1 (Abschnitt 5.5.2) nennt ein Protokoll der Zugriffe auf Schlüssel im Klartext als Schutzmaßnahme und verlangt einen dokumentierten Plan für den Fall einer Kompromittierung. Das Scannen auf Secrets vor dem Commit empfehlen OWASP und OpenSSF.

Zwei Eigenheiten des Musters machen den Plan nötig:

- **Neu verschlüsseln ist keine Rotation.** Wer einen Wert kennt, kennt ihn weiter, auch wenn die Datei danach anders verschlüsselt ist. Ein abgeflossener Wert gilt erst als erledigt, wenn er beim Zieldienst ersetzt ist.
- **Ein Empfängerwechsel ändert den Datenschlüssel nicht von selbst.** Die SOPS-Dokumentation empfiehlt, beim Entfernen eines Empfängers einen neuen Datenschlüssel zu erzeugen, weil frühere Empfänger den alten besessen haben können. Bei einem kompromittierten Schlüssel nennt sie die Reihenfolge: Empfänger entfernen, Empfänger der Dateien aktualisieren, Datenschlüssel erneuern, erst danach die Werte selbst ändern.

Coding-Agenten legen Secrets selbst an Orten ab, die später gelesen oder geteilt werden. Nach einem Bericht von Backslash Security stammen rund drei Viertel der Secrets in Sitzungsdateien von Agenten aus Tool-Ergebnissen, also aus gelesenen Dateien und Befehlsausgaben, nur etwa jedes zehnte wurde getippt. Diese Ablagen gehören deshalb in das Scannen.

## Entscheidungen, die du triffst

- **Was steht im Protokoll, und wo liegt es?** Zeit, Anfrager, Name des Secrets und Zweck genügen. Nie der Wert selbst. Ein Protokoll, das derselbe Benutzer ändern kann, unter dem ein Agent läuft, belegt im Streitfall wenig. Optionen: eine Datei mit angehängten Einträgen, ein Protokollsystem außerhalb des Rechners, eine Ablage unter einem anderen Benutzer. Kostet: Betrieb und Pflege, und bei Ablage außerhalb ein Netzweg.
- **Wie genau ist der Zweck?** Ein Zweck, den das Programm selbst mitliefert, ist nur so verlässlich wie das Programm. Ein Zweck, den der Mensch bei der Freigabe sieht, ist belastbarer, kostet aber eine Rückfrage (siehe [Grundsatz 5](human-proof.md)).
- **Wie gehst du mit dem Plan um?** Schreib ihn so, dass er in Eile abgearbeitet werden kann, und übe ihn mindestens einmal. Kostet: Zeit, die sich erst im Ernstfall auszahlt.
- **Wo und wie oft wird gescannt?** Vor dem Commit, regelmäßig über die Historie, und über die Verläufe und Einstellungsdateien der Agenten. Kostet: Fehlalarme, und ein Fund in der Historie verlangt Rotation statt Löschen.

## Grenzen

- Ein Protokoll belegt Zugriffe, es verhindert sie nicht. Läuft der Angreifer als derselbe Benutzer, kann er das Protokoll je nach Ablage verändern.
- Muster-Scanner finden bekannte Formen und übersehen unbekannte. Sie sind eine Heuristik (siehe [Grundsatz 7](defense-layers.md)).
- Ein Plan ersetzt die Rotation nicht, wenn der Zieldienst keine bietet. Dann bleibt nur, den Wert dort anders zu begrenzen oder zu entziehen.
- Ob der Zweck eines Zugriffs stimmt, weiß nur der Mensch, der freigibt (siehe [Grundsatz 9](honest-limits.md)).

Zurück zum Anfang: [Bedrohungsmodell](threat-model.md).
