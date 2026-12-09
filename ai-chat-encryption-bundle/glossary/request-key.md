---
id: term:request-key
type: term
title: "Anfrage-Schlüssel"
term_de: "Anfrage-Schlüssel"
description: "Der Schlüssel R, den der Browser beim Entsperren aus dem Tresorschlüssel und der Wechselnummer ableitet und mit jeder Anfrage auf Inhaltsrouten mitschickt."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:key-per-request
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-09T13:33:19+01:00 }
---

# Anfrage-Schlüssel

Der Schlüssel R, den der Browser beim Entsperren und nach jedem Wechsel aus dem [Tresorschlüssel](vault-key.md) und der [Wechselnummer](rotation-number.md) ableitet (HKDF mit der Zweckangabe „request“ und der Nummer) und mit jeder Anfrage auf Inhaltsrouten schickt. Aus R leitet der Server die [Teilschlüssel](sub-key.md) für Anwendung, KI-Dienst, [Briefkasten](mailbox.md) und den Prüfschlüssel der [Zustandsmarke](state-mark.md) ab. Den Tresorschlüssel selbst bekommen nur die [Steuer-Abläufe](control-flow.md). Wer R abgreift, liest über die Anwendung mit, bis R nach einer Frist wechselt oder der Nutzer „Alle anderen Geräte sperren“ auslöst; wer R abgreift und zugleich die Datenbank liest, hat den [Nutzerschlüssel](user-key.md) dauerhaft, und weder der Wechsel von R noch das Sperren helfen dagegen (siehe [Grenzen je Schutzstufe](../reference/limits.md)). Siehe [Schlüssel nur während einer Anfrage oder eines Laufs](../concepts/key-per-request.md).
