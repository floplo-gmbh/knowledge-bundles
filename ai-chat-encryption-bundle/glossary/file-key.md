---
id: term:file-key
type: term
title: "Dateischlüssel"
term_de: "Dateischlüssel"
description: "Ein eigener Schlüssel je Datei, der nie für Neues wiederverwendet wird und die Datei verschlüsselt."
tags: [begriff]
relations:
  - predicate: defines
    target: concept:mailbox
status: draft
generated: { by: claude/sonnet-5.5, at: 2026-12-08T16:56:27+01:00 }
---

# Dateischlüssel

Ein eigener Schlüssel je Datei, der nie für Neues wiederverwendet wird. Eine Datei, die der [Hintergrundlauf](background-run.md) ohne Schlüssel abliefert, wird mit ihrem Dateischlüssel verschlüsselt, der Dateischlüssel an den [Briefkasten](mailbox.md) versiegelt und mit einer [Marke](mark.md) versehen. Beim ersten Öffnen verpackt die Anwendung ihn unter den [Nutzerschlüssel](user-key.md). Siehe [Briefkasten für spätere Ergebnisse](../concepts/mailbox.md).
