---
id: term:mailbox
type: term
title: "Briefkasten"
term_de: "Briefkasten"
description: "Ein Schlüsselpaar je Konto: Der Server kann jederzeit etwas hineinlegen, aber nur mit dem Schlüssel lesen."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:mailbox
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-07T12:18:49+01:00 }
---

# Briefkasten

Ein Schlüsselpaar je Konto. Der öffentliche Teil liegt offen, der private Teil ist mit einem aus dem [Anfrage-Schlüssel](request-key.md) abgeleiteten [Teilschlüssel](sub-key.md) verpackt. So kann der Server später fertige Ergebnisse verschlossen ablegen, öffnen kann sie nur, wer R hat, also der Nutzer bei seiner nächsten Anfrage (Grenzen: [Grenzen je Schutzstufe](../reference/limits.md)). Siehe [Briefkasten für spätere Ergebnisse](../concepts/mailbox.md).
