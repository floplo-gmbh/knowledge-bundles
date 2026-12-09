---
id: term:request-key
type: term
title: "Anfrage-Schlüssel"
term_de: "Anfrage-Schlüssel"
description: "Der Schlüssel R, den der Browser beim Entsperren aus dem Tresorschlüssel ableitet und mit jeder Anfrage auf Inhaltsrouten mitschickt."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:key-per-request
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-08T16:56:27+01:00 }
---

# Anfrage-Schlüssel

Der Schlüssel R, den der Browser beim Entsperren einmal aus dem [Tresorschlüssel](vault-key.md) ableitet (HKDF mit der Zweckangabe „request“) und mit jeder Anfrage auf Inhaltsrouten schickt. Aus R leitet der Server die [Teilschlüssel](sub-key.md) für Anwendung, KI-Dienst, [Briefkasten](mailbox.md) und den Prüfschlüssel der [Zustandsmarke](state-mark.md) ab. Den Tresorschlüssel selbst bekommen nur die [Steuer-Abläufe](control-flow.md). Wer R abgreift, liest über die Anwendung mit, bis der Nutzer „Alle anderen Geräte sperren“ auslöst; wer R abgreift und zugleich die Datenbank liest, hat den [Nutzerschlüssel](user-key.md) dauerhaft, und das Sperren hilft dagegen nicht (siehe [Grenzen je Schutzstufe](../reference/limits.md)). Siehe [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md).
