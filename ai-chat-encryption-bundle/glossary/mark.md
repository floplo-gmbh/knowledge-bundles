---
id: term:mark
type: term
title: "Marke"
term_de: "Marke"
description: "Ein HMAC über feste Angaben, der beweist, dass eine Angabe in der Datenbank nicht von jemandem ohne Schlüssel verändert wurde."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:mailbox
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-08T16:56:27+01:00 }
---

# Marke

Ein HMAC über feste Angaben, der beweist, dass eine Angabe in der Datenbank nicht von jemandem verändert wurde, der nur in die Datenbank schreiben kann. Der [Schlüsseldienst](key-service.md) setzt und prüft Marken für den [Briefkasten](mailbox.md) mit zwei [Zweck-Schlüsseln](purpose-key.md): die Marke Briefkasten-Schlüssel über Konto und öffentlichen Schlüssel, die Marke über einen versiegelten [Dateischlüssel](file-key.md) und mit dem Schlüssel der Marke Briefkasten-Schlüssel die Marke Auftrag über einen Bildauftrag, die ihn an das Konto bindet. Eine Rolle, die eine Marke nur prüft, darf sie nicht bilden. Die [Zustandsmarke](state-mark.md) für „wird ausgeschaltet“ und „aus“ bildet die Anwendung selbst aus R. Gegen den Betreiber mit Schlüsseldienst und Code hilft keine Marke. Siehe [Briefkasten für spätere Ergebnisse](../concepts/mailbox.md).
